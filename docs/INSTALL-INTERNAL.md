# Installing Arch Linux ARM to the Internal eMMC (Replacing ChromeOS)

By default, `install.sh` installs Arch Linux ARM onto an external USB stick or SSD and leaves ChromeOS untouched on the internal storage (`/dev/mmcblk0`).

If you want to completely replace ChromeOS and boot Arch Linux ARM standalone from the internal 116.5 GB eMMC without keeping a USB drive connected, follow this guide after completing a working USB installation.

> **Warning:**
> - This procedure **completely erases ChromeOS** and all internal recovery partitions on `/dev/mmcblk0`. Returning to ChromeOS later will require creating a ChromeOS Recovery USB on another computer.
> - **Never press `Spacebar`** at the *"OS verification is OFF"* boot screen unless you have disabled the Spacebar wipe check in firmware GBB flags (`0x19`). Pressing `Spacebar` with default GBB flags re-enables OS verification and immediately wipes `/dev/mmcblk0`.

---

## Prerequisites

1. Boot into your working Arch Linux ARM USB installation (`Ctrl + U`).
2. Ensure you have a stable Wi-Fi connection (to fetch the ChromiumOS developer signing keys).
3. Install the required partitioning, signing, and cloning tools:
   ```bash
   sudo pacman -S --needed vboot-utils cgpt gptfdisk rsync git
   ```
4. Ensure no internal eMMC partitions are auto-mounted:
   ```bash
   sudo umount /dev/mmcblk0* 2>/dev/null || true
   ```

---

## Step 1: Partition the Internal Storage (`/dev/mmcblk0`)

Wipe the existing 14-partition ChromeOS GPT table and create a clean two-partition ChromeOS-compatible layout (`64 MB` kernel partition + remaining space for the `ext4` root filesystem):

```bash
# 1. Wipe existing GPT and initialize a ChromeOS-compatible GPT
sudo sgdisk --zap-all /dev/mmcblk0
sudo cgpt create /dev/mmcblk0

# 2. Create Partition 1 (64 MB ChromeOS Kernel) and mark it bootable for Depthcharge
sudo cgpt add -i 1 -t kernel -b 8192 -s 131072 -l "KERN-A" /dev/mmcblk0
sudo cgpt add -i 1 -S 1 -T 5 -P 10 /dev/mmcblk0

# 3. Create Partition 2 (Remaining ~116.4 GB for Arch Rootfs)
TOTAL_SECTORS=\$(sudo cgpt show /dev/mmcblk0 | grep "Sec GPT table" | awk '{print \$1}')
ROOT_START=139264
ROOT_SIZE=\$((TOTAL_SECTORS - ROOT_START - 64))
sudo cgpt add -i 2 -t data -b \(ROOT_START -s\)ROOT_SIZE -l "ROOT-A" /dev/mmcblk0

# 4. Write a valid Protective MBR so the Linux kernel exposes mmcblk0p1 and mmcblk0p2
printf "x\nn\nw\ny\n" | sudo gdisk /dev/mmcblk0

# 5. Format the root partition
sudo mkfs.ext4 -F -L "arch-root" /dev/mmcblk0p2
```

---

## Step 2: Re-Sign and Flash the Kernel (`sda1` → `mmcblk0p1`)

Extract the working signed kernel from your USB drive (`/dev/sda1`), update its `root=` boot parameter to point to the `PARTUUID` of `/dev/mmcblk0p2`, re-sign it with the ChromiumOS developer test keys, and flash it to `/dev/mmcblk0p1`:

```bash
mkdir -p ~/internal-install && cd ~/internal-install

# 1. Dump the working kernel from the USB drive (adjust /dev/sda1 if your USB uses another device name)
sudo dd if=/dev/sda1 of=old_kern.bin bs=4M status=progress

# 2. Update the kernel command line with mmcblk0p2's PARTUUID
NEW_PARTUUID=\$(sudo blkid -s PARTUUID -o value /dev/mmcblk0p2)
vbutil_kernel --verify old_kern.bin --verbose | grep -A1 "Config:" | tail -n1 | \
  sed -E "s|root=[^ ]+|root=PARTUUID=\$NEW_PARTUUID|g" > cmdline.txt

# 3. Fetch the ChromiumOS developer signing keys
git clone --depth=1 https://googlesource.com vboot_ref
cp vboot_ref/tests/devkeys/kernel_data_key.vbprivk .
cp vboot_ref/tests/devkeys/kernel.keyblock .
rm -rf vboot_ref

# 4. Repack, sign, and verify the new kernel
sudo vbutil_kernel --repack new_kern.bin \
  --config cmdline.txt \
  --signprivate ./kernel_data_key.vbprivk \
  --keyblock ./kernel.keyblock \
  --oldblob old_kern.bin \
  --version 1

vbutil_kernel --verify new_kern.bin

# 5. Flash the signed kernel to internal mmcblk0p1
sudo dd if=new_kern.bin of=/dev/mmcblk0p1 bs=4M status=progress
sync
```

---

## Step 3: Clone the Root Filesystem (`sda2` → `mmcblk0p2`)

Copy the running Arch Linux ARM installation onto `/dev/mmcblk0p2`, update `/etc/fstab` if needed, and clean up:

```bash
# 1. Mount internal rootfs and clone the system
sudo mkdir -p /mnt/internal
sudo mount /dev/mmcblk0p2 /mnt/internal

sudo rsync -aAXHv --info=progress2 \
  --exclude={"/dev/*","/proc/*","/sys/*","/tmp/*","/run/*","/mnt/*","/media/*","/lost+found","/home/alarm/internal-install"} \
  / /mnt/internal/

# 2. Update /etc/fstab if the USB device was hardcoded
sudo sed -i "s|/dev/sda2|PARTUUID=\$NEW_PARTUUID|g" /mnt/internal/etc/fstab

# 3. Sync, unmount, clean up, and power off
sync
sudo umount /mnt/internal
rm -rf ~/internal-install
sudo poweroff
```

---

## Step 4: Boot from Internal Storage

1. **Unplug the USB drive.**
2. Power on the Chromebook.
3. At the **"OS verification is OFF"** screen, press **`Ctrl + D`** (or wait 30 seconds) to boot directly into Arch Linux ARM from `/dev/mmcblk0p2`.
4. Verify your root mount after logging in:
   ```bash
   df -h /
   ```
