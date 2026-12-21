# Rebuilding Hawkeye completely online and via ssh.

## the initial prompt
```text
I need to update a server that I don't have physical access to (at this time) - I only have command line access  - my thoughts are as follows: 1) update partition table to establish /dev/sda3 with 200-300GB (or smaller) - 2) download installer media for most current version of rasberry pi debian OS. 3) copy installer setup to new partition. 4) use grub to point to this partition as a new bootable 5) boot to the installer media 6) using the CLI installer, install back to the original /dev/sda partition (which appears to have spanned sda1 and sda2) 7) install basic CLI OS headless server install 8) use grub to verify that the partition is bootable 9) reboot and then begin extended install. - - - - if I make any mistakes, I will have to arrange a visit to that office to get hands on to the console. at the moment, I use openVPN to gain access to the local network, then I use ssh to connect to that computer. - the system is a raspberry pi 4B with 8GB of ram with a 1TB HD. I need an action plan, installation guide, and step by step instructions (all written up into a single markdown document).
```

## the response
To upgrade a remote Raspberry Pi 4B over SSH/OpenVPN without physical access, you must avoid a critical architectural pitfall in your initial plan: **the Raspberry Pi 4 does not use GRUB, and it does not have a standard interactive Debian CLI installer that works cleanly over SSH without a custom preseed or initrd setup.**

Furthermore, shrinking a live root filesystem (`/dev/sda2`) over SSH is extremely risky—if the partition table update fails or the filesystem corrupts, the Pi will drop offline permanently.

### The Safer, Proven Approach: "A/B Partition Pivot" via `debootstrap`

Instead of booting an external installer ISO via GRUB, you can install the latest **Raspberry Pi OS (Debian 13 "Trixie" / Bookworm Lite 64-bit)** directly from inside your currently running OS into a new partition (`/dev/sda3` and `/dev/sda4`), configure your OpenVPN and SSH keys *before* rebooting, and point the Pi's bootloader (`cmdline.txt` / `config.txt`) to the new root partition.

If anything goes wrong, or if you want to clean up the old partitions later, you have full control—and because you configure networking *before* rebooting, you won't lose SSH access.

> ⚠️ **WARNING: High Risk of Lockout**
> Because you are modifying boot configurations and network interfaces remotely, a single typo in `cmdline.txt`, `/etc/fstab`, or your OpenVPN/SSH configuration will render the device unreachable until someone physically accesses the office. Double-check all UUIDs and network configurations before executing `reboot`.

---

# Remote Headless Raspberry Pi 4B OS Upgrade Guide

## 1. Architecture & Pre-Flight Reality Check

* **Bootloader:** The Raspberry Pi 4B uses a proprietary GPU-first bootloader stored on EEPROM, reading from the FAT32 boot partition (`/dev/sda1`, mounted at `/boot/firmware` or `/boot`). It does **not** use GRUB.
* **Storage Layout:** On a standard 1TB USB/SATA drive, `/dev/sda1` is the FAT32 boot partition (~512MB) and `/dev/sda2` is your current ext4 root filesystem.
* **The Strategy:**
1. Shrink `/dev/sda2` (or use unallocated space) to create `/dev/sda3` (a new 30GB–50GB root partition for the fresh OS) and optionally `/dev/sda4` (for bulk data).
2. Use `debootstrap` to install a clean, headless Raspberry Pi OS (64-bit) into `/dev/sda3` while the current OS is still running.
3. Chroot into `/dev/sda3` to install the Raspberry Pi kernel, bootloader firmware, SSH, and OpenVPN client, copying over your exact `.ovpn` profile and `authorized_keys`.
4. Update `/boot/firmware/cmdline.txt` to point `root=` to `/dev/sda3` and reboot.
5. Once verified online via OpenVPN/SSH, wipe `/dev/sda2` and repurpose it as storage.



---

## 2. Phase 1: Reconnaissance & Safety Net

Run these commands on the remote Pi to verify your exact current setup before touching any partitions.

```bash
# 1. Check current OS, architecture, and kernel
uname -a
cat /etc/os-release

# 2. Check exact disk layout, mount points, and UUIDs
lsblk -f
df -h

# 3. Verify how /boot is mounted (either /boot or /boot/firmware)
mount | grep sda1

# 4. Back up critical network, SSH, and VPN configs to a safe directory
mkdir -p ~/migration_backup
sudo cp -r /etc/openvpn ~/migration_backup/
sudo cp -r /etc/ssh ~/migration_backup/
cp -r ~/.ssh ~/migration_backup/user_ssh
cp /etc/fstab ~/migration_backup/
cp /boot/firmware/cmdline.txt ~/migration_backup/ 2>/dev/null || cp /boot/cmdline.txt ~/migration_backup/
cp /boot/firmware/config.txt ~/migration_backup/ 2>/dev/null || cp /boot/config.txt ~/migration_backup/

```

*Verification:* Confirm `lsblk -f` shows `/dev/sda1` (vfat) and `/dev/sda2` (ext4), and verify `~/migration_backup` contains your OpenVPN certificates/configs and SSH keys.

---

## 3. Phase 2: Partitioning `/dev/sda`

*Note: You cannot shrink a mounted `ext4` root filesystem (`/dev/sda2`) while it is actively mounted as `/`. If `/dev/sda2` currently spans the entire 1TB drive, you must first inspect if there is free space. If there is **no** free space on `/dev/sda`, shrinking `/` live requires a pivot to `tmpfs` (RAM)—which is possible since you have 8GB of RAM.*

### Option A: You Already Have Unallocated Space on `/dev/sda`

If `sudo parted /dev/sda print free` shows at least 30GB of unallocated space:

```bash
# Create a 50GB partition for the new OS (/dev/sda3)
sudo parted /dev/sda mkpart primary ext4 <START_MB> <END_MB>
sudo partprobe /dev/sda
sudo mkfs.ext4 -L rpi_new_root /dev/sda3

```

### Option B: `/dev/sda2` Uses the Entire 1TB Drive (Pivot-to-RAM Shrink)

Because you have 8GB of RAM, you can temporarily pivot the running OS into RAM (`tmpfs`) so `/dev/sda2` can be safely unmounted, checked, and shrunk.

```bash
# 1. Install required tools
sudo apt update && sudo apt install -y parted e2fsprogs debootstrap

# 2. Create a temporary RAM root (2GB)
sudo mkdir /tmp/tmproot
sudo mount -t tmpfs -o size=2G tmpfs /tmp/tmproot

# 3. Copy minimal live OS into RAM
sudo cp -ax / /tmp/tmproot
sudo mkdir -p /tmp/tmproot/{proc,sys,dev,run,oldroot}

# 4. Pivot root into RAM (Keep your SSH session alive!)
# Note: Restart SSH daemon inside the new root or rely on existing TCP socket
sudo pivot_root /tmp/tmproot /tmp/tmproot/oldroot
mount --move /oldroot/proc /proc
mount --move /oldroot/sys /sys
mount --move /oldroot/dev /dev
mount --move /oldroot/run /run

# 5. Stop services holding locks on /oldroot and unmount /dev/sda2
sudo systemctl stop openvpn* cron rsyslog
sudo umount -l /oldroot/boot/firmware 2>/dev/null || sudo umount -l /oldroot/boot
sudo umount -l /oldroot

```

*(If `umount /oldroot` reports "target is busy", run `fuser -vm /oldroot` to identify and stop remaining processes holding files open).*

Once `/dev/sda2` is unmounted:

```bash
# 6. Check filesystem integrity and shrink /dev/sda2 to 500GB
sudo e2fsck -f /dev/sda2
sudo resize2fs /dev/sda2 500G

# 7. Resize partition boundary in parted (500GB = ~512000MB)
sudo parted /dev/sda resizepart 2 512000MB

# 8. Create /dev/sda3 (50GB for new OS) and /dev/sda4 (remaining space)
sudo parted /dev/sda mkpart primary ext4 512001MB 563200MB
sudo parted /dev/sda mkpart primary ext4 563201MB 100%
sudo partprobe /dev/sda

# 9. Format the new OS partition
sudo mkfs.ext4 -L rpi_root_new /dev/sda3

```

*Verification:* Run `lsblk -f` and verify `/dev/sda3` exists, is formatted as `ext4`, and has a valid `UUID` and `PARTUUID`.

---

## 4. Phase 3: Install Fresh Raspberry Pi OS via `debootstrap`

Now mount `/dev/sda3` and bootstrap a clean 64-bit Debian/Raspberry Pi OS environment into it.

```bash
# 1. Mount the new target root
sudo mkdir -p /mnt/new_os
sudo mount /dev/sda3 /mnt/new_os

# 2. Bootstrap Debian (bookworm or trixie - using bookworm for standard RPi OS 64-bit stability)
sudo debootstrap --arch=arm64 bookworm /mnt/new_os http://deb.debian.org/debian/

# 3. Bind system filesystems for chroot
sudo mount --bind /dev /mnt/new_os/dev
sudo mount --bind /dev/pts /mnt/new_os/dev/pts
sudo mount --bind /proc /mnt/new_os/proc
sudo mount --bind /sys /mnt/new_os/sys

# 4. Mount the existing boot partition into the new OS
sudo mkdir -p /mnt/new_os/boot/firmware
sudo mount /dev/sda1 /mnt/new_os/boot/firmware

```

*Verification:* `ls /mnt/new_os` shows standard Linux directories (`bin`, `etc`, `usr`, `var`), and `ls /mnt/new_os/boot/firmware` shows `config.txt` and `kernel8.img`.

---

## 5. Phase 4: Configure Kernel, Bootloader, SSH, and OpenVPN in `chroot`

Enter the new OS and configure everything needed for remote access **before** rebooting.

```bash
sudo chroot /mnt/new_os /bin/bash

```

Inside the `chroot` environment, run the following:

```bash
# 1. Add Raspberry Pi Foundation repositories for official kernel & firmware
apt update && apt install -y curl gnupg ca-certificates
curl -fsSL https://archive.raspberrypi.com/debian/raspberrypi.gpg.key | gpg --dearmor -o /usr/share/keyrings/raspberrypi-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/raspberrypi-archive-keyring.gpg] http://archive.raspberrypi.com/debian/ bookworm main" > /etc/apt/sources.list.d/raspi.list

# 2. Update and install kernel, bootloader tools, SSH, OpenVPN, and networking
apt update
apt install -y raspberrypi-kernel raspberrypi-bootloader openssh-server openvpn network-manager sudo

# 3. Set hostname and create your administrative user
echo "rpi4-server" > /etc/hostname
useradd -m -s /bin/bash -G sudo <YOUR_USERNAME>
passwd <YOUR_USERNAME>
echo "<YOUR_USERNAME> ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/010_user-nopasswd

# 4. Enable essential services at boot
systemctl enable ssh
systemctl enable NetworkManager
systemctl enable openvpn@<YOUR_VPN_CONFIG_NAME>

```

Exit the `chroot` temporarily (`exit`) to copy your verified SSH and OpenVPN configurations into the new OS:

```bash
# 5. Copy SSH keys and OpenVPN profile from your backup
sudo cp -r ~/migration_backup/openvpn/* /mnt/new_os/etc/openvpn/
sudo mkdir -p /mnt/new_os/home/<YOUR_USERNAME>/.ssh
sudo cp ~/migration_backup/user_ssh/authorized_keys /mnt/new_os/home/<YOUR_USERNAME>/.ssh/
sudo chown -R 1000:1000 /mnt/new_os/home/<YOUR_USERNAME>/.ssh
sudo chmod 700 /mnt/new_os/home/<YOUR_USERNAME>/.ssh
sudo chmod 600 /mnt/new_os/home/<YOUR_USERNAME>/.ssh/authorized_keys

```

*Verification:* Inspect `/mnt/new_os/etc/openvpn/` to confirm your `.conf` or `.ovpn` file (renamed to `.conf` inside `/etc/openvpn/client/` or `/etc/openvpn/` depending on your systemd unit) is present and references valid certificate paths.

---

## 6. Phase 5: Configure `/etc/fstab` and Bootloader (`cmdline.txt`)

This is the most critical step. You must ensure the new OS mounts `/dev/sda3` as `/` and `/dev/sda1` as `/boot/firmware`.

```bash
# 1. Get exact PARTUUIDs for sda1 and sda3
sudo blkid /dev/sda1 /dev/sda3

```

Write `/mnt/new_os/etc/fstab` using the exact `PARTUUID` values returned above:

```bash
sudo tee /mnt/new_os/etc/fstab << 'EOF'
proc            /proc           proc    defaults          0       0
PARTUUID=<SDA1_PARTUUID>  /boot/firmware  vfat    defaults          0       2
PARTUUID=<SDA3_PARTUUID>  /               ext4    defaults,noatime  0       1
EOF

```

Now update `/boot/firmware/cmdline.txt` (keep a backup copy on `/dev/sda1` first):

```bash
# 2. Backup existing cmdline.txt
sudo cp /mnt/new_os/boot/firmware/cmdline.txt /mnt/new_os/boot/firmware/cmdline.txt.bak

# 3. Inspect current cmdline.txt
cat /mnt/new_os/boot/firmware/cmdline.txt

```

Edit `/mnt/new_os/boot/firmware/cmdline.txt` so that **only** the `root=PARTUUID=...` parameter is changed to `<SDA3_PARTUUID>`. Ensure the entire file remains on **a single line** with no line breaks:

```text
console=serial0,115200 console=tty1 root=PARTUUID=<SDA3_PARTUUID> rootfstype=ext4 fsck.repair=yes rootwait

```

*Verification:* Run `cat /mnt/new_os/boot/firmware/cmdline.txt | wc -l` — it MUST output `1` (or `0` if no trailing newline). Verify `PARTUUID=<SDA3_PARTUUID>` matches `blkid /dev/sda3` character-for-character.

---

## 7. Phase 6: Reboot & Post-Boot Verification

1. Unmount the chroot filesystems cleanly:
```bash
sudo umount -R /mnt/new_os
sync

```


2. Trigger the reboot:
```bash
sudo reboot

```


3. Wait 60–90 seconds for the Raspberry Pi 4B to boot, bring up Ethernet/Wi-Fi, establish the OpenVPN tunnel, and start `sshd`.
4. Connect via SSH over your VPN tunnel:
```bash
ssh <YOUR_USERNAME>@<PI_VPN_IP>

```


5. Verify you are running on the new OS and `/dev/sda3`:
```bash
lsblk -f
cat /etc/os-release

```


*Verification:* `/` is mounted on `/dev/sda3`, and `/dev/sda2` is unmounted.

---

## 8. Phase 7: Clean Up & Reclaim Old Partition (`/dev/sda2`)

Once you are completely satisfied with the new system and have confirmed all remote access services survive a second test reboot:

```bash
# Optional: Mount old /dev/sda2 briefly if you need to recover any leftover application data
sudo mkdir -p /mnt/old_os
sudo mount /dev/sda2 /mnt/old_os

# When finished, unmount and reformat /dev/sda2 as clean data storage
sudo umount /mnt/old_os
sudo mkfs.ext4 -L data_storage /dev/sda2

```

---
---
---


That changes a critical assumption in the previous plan: **do not copy `/lib/modules` or `/lib/firmware` from the currently running OS**, because if the current Debian install is corrupt, copying files from it could carry corrupted kernel modules or binaries into your fresh `/dev/sda3` installation.

Instead, install the kernel, modules, and firmware **fresh from the official Raspberry Pi repository** inside the `chroot`. That way, **zero executable files, libraries, or kernel modules** are copied from the corrupt `/dev/sda2`—only your plain-text Wi-Fi `.nmconnection` file and a brand-new SSH public key.

> ⚠️ **WARNING: Single-Reboot Commitment & Boot Partition Integrity**
> Because the current install on `/dev/sda2` may not survive a reboot, **do not reboot** until you have verified that `/dev/sda3` has a freshly installed kernel, valid `/boot/firmware` files (`kernel8.img` / `initramfs8`), valid `600`-permission Wi-Fi credentials, and your new SSH public key.

Below is the **revised, clean-room Markdown runbook** where everything on `/dev/sda3` and `/boot/firmware` is freshly downloaded and verified before the single reboot.

---


# Remote Headless Raspberry Pi 4B 
- Clean-Room Reinstall (`hawkeye`)
---
---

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