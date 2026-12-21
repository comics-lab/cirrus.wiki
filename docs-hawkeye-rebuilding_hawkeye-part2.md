That changes a critical assumption in the previous plan: **do not copy `/lib/modules` or `/lib/firmware` from the currently running OS**, because if the current Debian install is corrupt, copying files from it could carry corrupted kernel modules or binaries into your fresh `/dev/sda3` installation.

Instead, install the kernel, modules, and firmware **fresh from the official Raspberry Pi repository** inside the `chroot`. That way, **zero executable files, libraries, or kernel modules** are copied from the corrupt `/dev/sda2`—only your plain-text Wi-Fi `.nmconnection` file and a brand-new SSH public key.

> ⚠️ **WARNING: Single-Reboot Commitment & Boot Partition Integrity**
> Because the current install on `/dev/sda2` may not survive a reboot, **do not reboot** until you have verified that `/dev/sda3` has a freshly installed kernel, valid `/boot/firmware` files (`kernel8.img` / `initramfs8`), valid `600`-permission Wi-Fi credentials, and your new SSH public key.

Below is the **revised, clean-room Markdown runbook** where everything on `/dev/sda3` and `/boot/firmware` is freshly downloaded and verified before the single reboot.

---


# Remote Headless Raspberry Pi 4B Clean-Room Reinstall (`hawkeye`)

## 1. Clean-Room Strategy (Zero Binary Reuse from Corrupt OS)
* **Why this works safely:** Even when the root filesystem (`/dev/sda2`) is corrupt, the running Linux kernel in RAM stays alive until you reboot. We use that live session to partition `/dev/sda3`, bootstrap a 100% fresh Debian 13 (`trixie`) `arm64` filesystem from official mirrors, and install a brand-new Raspberry Pi kernel + firmware package directly into `/boot/firmware` (`/dev/sda1`).
* **What is preserved:** Only your plain-text Wi-Fi connection file (`/etc/NetworkManager/system-connections/*.nmconnection`).
* **What is replaced:** Every OS binary, library, kernel image, initramfs, and SSH key.

---

## 2. Pre-Flight: Generate New SSH Key on Your Local Machine
Run this on your **local workstation** first:
```bash
ssh-keygen -t ed25519 -C "hawkeye-clean-2026" -f ~/.ssh/id_ed25519_hawkeye
cat ~/.ssh/id_ed25519_hawkeye.pub

```

Keep that `ssh-ed25519 AAAA...` public key ready for Phase 4.

---

## 3. Phase 1: Extract & Inspect Wi-Fi Profile Before Touching Disk

On `hawkeye`, copy your Wi-Fi configuration to `/tmp` (in RAM) and inspect it to make sure it is plain-text and uncorrupted:

```bash
mkdir -p /tmp/wifi_safe
sudo cp /etc/NetworkManager/system-connections/* /tmp/wifi_safe/
sudo cat /tmp/wifi_safe/*

```

*Verification:* Confirm you can clearly read `[connection]`, `[wifi]`, `ssid=...`, `[wifi-security]`, and `psk=...` (plus `[ipv4]` settings) with no garbled characters. **If this file is corrupt or missing, stop and recreate a clean `.nmconnection` file manually before proceeding.**

---

## 4. Phase 2: Pivot-to-RAM & Create `/dev/sda3` (50GB) + `/dev/sda4`

If `apt` or `parted` on the corrupt OS works, run these commands; if `apt` fails due to filesystem corruption, download static binaries or skip straight to `parted`/`debootstrap` if already installed (`which parted e2fsck resize2fs debootstrap`).

```bash
# 1. Ensure partitioning & bootstrap tools are present
sudo apt update && sudo apt install -y parted e2fsprogs debootstrap psmisc

# 2. Pivot running root into a 2.5GB RAM disk so /dev/sda2 can be unmounted
sudo mkdir -p /tmp/tmproot
sudo mount -t tmpfs -o size=2500M tmpfs /tmp/tmproot
sudo cp -ax / /tmp/tmproot
sudo mkdir -p /tmp/tmproot/{proc,sys,dev,run,oldroot}

sudo pivot_root /tmp/tmproot /tmp/tmproot/oldroot
sudo mount --move /oldroot/proc /proc
sudo mount --move /oldroot/sys /sys
sudo mount --move /oldroot/dev /dev
sudo mount --move /oldroot/run /run

# 3. Stop desktop/background processes holding /oldroot open
sudo systemctl stop lightdm pipewire* wireplumber cron rsyslog dphys-swapfile 2>/dev/null
sudo swapoff -a
sudo umount /oldroot/boot/firmware
sudo umount /oldroot

```

*(If `umount /oldroot` says "target is busy", run `sudo fuser -vm /oldroot` and `sudo kill -9 <PID>` on non-network processes—never kill `sshd`, `NetworkManager`, or `wpa_supplicant`.)*

Now shrink `/dev/sda2` and create `/dev/sda3` (`PARTUUID=6de0065d-03`):

```bash
# 4. Repair/check /dev/sda2 and shrink to 500GB
sudo e2fsck -f -y /dev/sda2
sudo resize2fs /dev/sda2 500G
sudo parted -s /dev/sda resizepart 2 501GB

# 5. Create /dev/sda3 (50GB new OS) and /dev/sda4 (remaining ~380GB data)
sudo parted -s /dev/sda mkpart primary ext4 501GB 551GB
sudo parted -s /dev/sda mkpart primary ext4 551GB 100%
sudo partprobe /dev/sda

# 6. Format the new partitions
sudo mkfs.ext4 -F -L rootfs_clean /dev/sda3
sudo mkfs.ext4 -F -L data_store /dev/sda4

```

*Verification:* Run `lsblk -f` and verify `/dev/sda3` (`ext4`, `rootfs_clean`) and `/dev/sda4` (`ext4`, `data_store`) appear cleanly.

---

## 5. Phase 3: Clean-Room Bootstrap of Debian 13 (`trixie`)

Install a completely fresh base OS into `/dev/sda3` without copying any binaries from the old system:

```bash
# 1. Mount /dev/sda3
sudo mkdir -p /mnt/new_os
sudo mount /dev/sda3 /mnt/new_os

# 2. Bootstrap clean Debian 13 (trixie) arm64 base system
sudo debootstrap --arch=arm64 trixie /mnt/new_os [http://deb.debian.org/debian/](http://deb.debian.org/debian/)

# 3. Mount virtual filesystems and /boot/firmware (/dev/sda1)
sudo mount --bind /dev /mnt/new_os/dev
sudo mount --bind /dev/pts /mnt/new_os/dev/pts
sudo mount --bind /proc /mnt/new_os/proc
sudo mount --bind /sys /mnt/new_os/sys
sudo mkdir -p /mnt/new_os/boot/firmware
sudo mount /dev/sda1 /mnt/new_os/boot/firmware

```

*Verification:* Confirm `ls /mnt/new_os/bin /mnt/new_os/boot/firmware` succeeds without I/O errors.

---

## 6. Phase 4: Fresh Kernel, Firmware, Wi-Fi & SSH Setup (`chroot`)

Enter the clean environment:

```bash
sudo chroot /mnt/new_os /bin/bash

```

Inside `chroot`, install the official Raspberry Pi kernel, bootloader firmware, Wi-Fi stack, and SSH server fresh from the repositories:

```bash
# 1. Set up Debian Trixie & Raspberry Pi Foundation APT sources
cat << 'EOF' > /etc/apt/sources.list
deb [http://deb.debian.org/debian](http://deb.debian.org/debian) trixie main contrib non-free non-free-firmware
deb [http://deb.debian.org/debian-security](http://deb.debian.org/debian-security) trixie-security main contrib non-free non-free-firmware
deb [http://deb.debian.org/debian](http://deb.debian.org/debian) trixie-updates main contrib non-free non-free-firmware
EOF

apt update
apt install -y curl gnupg ca-certificates locales

curl -fsSL [https://archive.raspberrypi.com/debian/raspberrypi.gpg.key](https://archive.raspberrypi.com/debian/raspberrypi.gpg.key) | gpg --dearmor -o /usr/share/keyrings/raspberrypi-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/raspberrypi-archive-keyring.gpg] [http://archive.raspberrypi.com/debian/](http://archive.raspberrypi.com/debian/) trixie main" > /etc/apt/sources.list.d/raspi.list

# 2. Install FRESH Raspberry Pi kernel, bootloader firmware, Wi-Fi, and SSH
apt update
apt install -y --no-install-recommends \
  linux-image-rpi-v8 raspi-firmware raspberrypi-sys-mods \
  firmware-brcm80211 network-manager wpasupplicant wireless-regdb iw \
  openssh-server sudo systemd-timesyncd \
  curl wget vim nano htop tmux git ca-certificates

# 3. Set hostname
echo "hawkeye" > /etc/hostname
cat << 'EOF' > /etc/hosts
127.0.0.1       localhost
127.0.1.1       hawkeye
::1             localhost ip6-localhost ip6-loopback
EOF

# 4. Create admin user (replace <YOUR_USER> with your username)
USER_NAME="<YOUR_USER>"
useradd -m -s /bin/bash -G sudo,adm,dialout,cdrom,audio,video,plugdev,users,input,netdev,gpio,i2c,spi "$USER_NAME"
passwd "$USER_NAME"
echo "$USER_NAME ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/010_${USER_NAME}-nopasswd
chmod 440 /etc/sudoers.d/010_${USER_NAME}-nopasswd

# 5. Add your brand-new SSH public key & lock down sshd
mkdir -p /home/${USER_NAME}/.ssh
echo "<PASTE_YOUR_NEW_ED25519_PUBLIC_KEY_HERE>" > /home/${USER_NAME}/.ssh/authorized_keys
chown -R ${USER_NAME}:${USER_NAME} /home/${USER_NAME}/.ssh
chmod 700 /home/${USER_NAME}/.ssh
chmod 600 /home/${USER_NAME}/.ssh/authorized_keys

sed -i 's/^#*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i 's/^#*PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/^#*PubkeyAuthentication.*/PubkeyAuthentication yes/' /etc/ssh/sshd_config

# 6. Enable services for headless boot
systemctl enable ssh
systemctl enable NetworkManager
systemctl enable systemd-timesyncd

```

*Verification (while still in `chroot`):* Check that the fresh kernel and initramfs were written to `/boot/firmware`:

```bash
ls -lh /boot/firmware/kernel8.img /boot/firmware/initramfs8 /boot/firmware/bcm2711-rpi-4-b.dtb

```

*(Ensure all three exist and have non-zero sizes.)*

Exit the `chroot` (`exit`) and restore your verified plain-text Wi-Fi profile:

```bash
sudo mkdir -p /mnt/new_os/etc/NetworkManager/system-connections
sudo cp /tmp/wifi_safe/* /mnt/new_os/etc/NetworkManager/system-connections/
sudo chown -R root:root /mnt/new_os/etc/NetworkManager/system-connections/
sudo chmod 600 /mnt/new_os/etc/NetworkManager/system-connections/*

```

*Verification:* Run `sudo ls -la /mnt/new_os/etc/NetworkManager/system-connections/` and verify owner is `root:root` and mode is `-rw-------` (`600`).

---

## 7. Phase 5: Write `/etc/fstab` & Bootloader (`cmdline.txt`)

Configure `/mnt/new_os/etc/fstab` for `/dev/sda1` (`6de0065d-01`) and `/dev/sda3` (`6de0065d-03`):

```bash
sudo tee /mnt/new_os/etc/fstab << 'EOF'
proc                    /proc           proc    defaults          0       0
PARTUUID=6de0065d-01    /boot/firmware  vfat    defaults          0       2
PARTUUID=6de0065d-03    /               ext4    defaults,noatime  0       1
EOF

```

Update `/boot/firmware/cmdline.txt` to boot `PARTUUID=6de0065d-03`:

```bash
sudo cp /mnt/new_os/boot/firmware/cmdline.txt /mnt/new_os/boot/firmware/cmdline.txt.old_os

sudo tee /mnt/new_os/boot/firmware/cmdline.txt << 'EOF'
console=serial0,115200 console=tty1 root=PARTUUID=6de0065d-03 rootfstype=ext4 fsck.repair=yes rootwait cfg80211.ieee80211_regdom=US
EOF

```

*Verification:* Run these three checks before rebooting:

```bash
cat /mnt/new_os/boot/firmware/cmdline.txt      # Must show root=PARTUUID=6de0065d-03
wc -l /mnt/new_os/boot/firmware/cmdline.txt    # Must output 1
sudo blkid /dev/sda1 /dev/sda3                 # Confirm 6de0065d-01 and 6de0065d-03

```

---

## 8. Phase 6: Single Clean Reboot & Immediate Purge of Corrupt `/dev/sda2`

1. Unmount and flush writes:
```bash
sudo umount -R /mnt/new_os
sync

```


2. Reboot into your fresh system:
```bash
sudo reboot

```


3. Wait **60–90 seconds**, then connect via SSH with your new key:
```bash
ssh -i ~/.ssh/id_ed25519_hawkeye <YOUR_USER>@<PI_LAN_IP>

```


4. Verify the clean boot and immediately wipe the corrupt `/dev/sda2` partition so nothing ever mounts or executes from it:
```bash
lsblk -f
sudo wipefs -a /dev/sda2
sudo mkfs.ext4 -F -L archive_store /dev/sda2

```



```

<ElicitationsGroup message="If your current OS is too corrupted to run apt or debootstrap normally:">
  <Elicitation label="apt or dpkg is broken right now" query="What if apt update or apt install fails on the corrupt system before I can install debootstrap and parted?"/>
  <Elicitation label="Download this as a .md file" query="Generate this revised clean-room guide as a downloadable Markdown (.md) file."/>
  <Elicitation label="Verify /boot/firmware health first" query="How do I check if /dev/sda1 (/boot/firmware) has any FAT32 filesystem errors before writing the new kernel?"/>
</ElicitationsGroup>

```