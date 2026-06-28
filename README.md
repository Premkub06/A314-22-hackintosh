# Hackintosh - Acer Aspire 3 A314-22 (AMD Ryzen 5 3500U)

macOS Sonoma on an Acer Aspire 3 A314-22. Got it working after a lot of trial and error — posting this so hopefully nobody else has to go through the same pain.

Tested on **macOS Sonoma 14.8.7**.

---

## Specs

| Component | Details |
|-----------|---------|
| CPU | AMD Ryzen 5 3500U |
| iGPU | AMD Radeon Vega 8 |
| RAM | 4GB DDR4 2400MHz (soldered, not upgradeable) |
| Storage | WD PC SN530 512GB NVMe |
| WiFi | Intel Wireless-AC 3168NGW |
| Bluetooth | Intel Wireless-AC 3168 |
| Display | 14" FHD 1080p |
| Audio | Realtek |
| LAN | Realtek RTL8111 |

---

## What works and what doesn't

| Feature | Status | Notes |
|---------|--------|-------|
| WiFi | Working | AirportItlwm |
| Bluetooth | Working | IntelBTPatcher |
| Keyboard | Working | |
| Touchpad | Working | gestures work |
| Audio | Working | AppleALC |
| USB | Working | |
| Camera | Working | |
| Battery indicator | Working | |
| Sleep | Partial | hit or miss |
| GPU acceleration (NootedRed) | Disabled by default | see note below |
| AirDrop | Not working | Intel WiFi limitation |
| Screen sharing | Not working | |
| HDMI | Untested | |

> **About NootedRed:** This EFI has NootedRed disabled. On 4GB RAM it causes kernel panics because macOS doesn't leave enough headroom. If your machine has 8GB RAM, you can enable it — instructions at the bottom.

---

## Before you start

Things you'll need:

- USB drive — size depends on your install method. If you're using the offline installer (recommended), you need at least 16GB. A smaller drive works if you're only putting the recovery image.
- A machine to prepare the USB
- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) — for the macrecovery script
- [gibMacOS](https://github.com/corpnewt/gibMacOS) — downloads the full macOS installer offline
- [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) — generates serial numbers
- [Smokeless_UMAF](https://github.com/DavidS95/Smokeless_UMAF) — to unlock VRAM settings in BIOS

Note: WiFi doesn't work in macOS Recovery, so the installer won't have internet access by default. If your install method requires internet (e.g. online recovery), you'll need a workaround — USB tethering from an Android phone works well for this.

---

## BIOS settings

Press **F2** on boot. Change these:

| Setting | Value |
|---------|-------|
| Boot Mode | UEFI |
| Secure Boot | Disabled |
| AMD-SVM | Disabled |
| AMD-IOMMU | Disabled |

---

## Unlock VRAM with Smokeless UMAF

The stock Acer BIOS doesn't expose VRAM size settings, but you can unlock them using Smokeless UMAF. This step is optional but recommended if you plan to enable NootedRed later.

Format a small USB as FAT32, download Smokeless UMAF from the repo above, and copy the files to the USB root. Boot from it using F12.

Navigate to:
```
Device Manager
  -> AMD CBS
    -> NBIO Common Options
      -> GFX Configuration
        -> UMA Mode: UMA_SPECIFIED
        -> UMA Frame Buffer Size: 512MB (minimum for NootedRed)
```

Press F10 to save. Note that some BIOS versions don't show the UMA options — if you can't find them, skip this step and continue without it.

---

## Preparing the USB

### Partition layout

The USB needs 3 partitions. Run `lsblk` first to find your USB device, then:

```bash
sudo fdisk /dev/sdX
```

In fdisk:
```
g
n -> 1 -> enter -> +1G -> t -> 1 -> 1
n -> 2 -> enter -> +2G -> t -> 2 -> 1
n -> 3 -> enter -> enter
w
```

Format them:

```bash
sudo mkfs.fat -F 32 -n "EFI" /dev/sdX1
sudo mkfs.fat -F 32 -n "RECOVERY" /dev/sdX2
sudo mkfs.exfat -n "MACOS" /dev/sdX3
```

> Partition 3 needs to be exFAT because the installer is larger than FAT32's 4GB file limit.

### Download macOS

```bash
git clone https://github.com/corpnewt/gibMacOS.git
cd gibMacOS
python3 gibMacOS.py
```

Select **macOS Sonoma 14.x** — it'll download `InstallAssistant.pkg` (~13GB).

### Copy recovery files

```bash
git clone https://github.com/acidanthera/OpenCorePkg.git
cd OpenCorePkg/Utilities/macrecovery/
python3 macrecovery.py -b Mac-827FAC58A8FDFA22 -m 00000000000000000 download

sudo mkdir -p /mnt/recovery
sudo mount /dev/sdX2 /mnt/recovery
sudo mkdir -p /mnt/recovery/com.apple.recovery.boot
sudo cp com.apple.recovery.boot/* /mnt/recovery/com.apple.recovery.boot/
sudo umount /mnt/recovery
```

### Copy the installer

```bash
sudo mkdir -p /mnt/macos
sudo mount /dev/sdX3 /mnt/macos
sudo cp gibMacOS/macOS\ Downloads/publicrelease/*/InstallAssistant.pkg /mnt/macos/
sudo umount /mnt/macos
```

### Set up the EFI

Generate your serial numbers first:

```bash
git clone https://github.com/corpnewt/GenSMBIOS.git
cd GenSMBIOS
python3 GenSMBIOS.py
# Choose 3 -> MacBookPro16,3
# Write down Serial, MLB, and SmUUID
```

Clone this repo and copy the EFI:

```bash
sudo mkdir -p /mnt/efi
sudo mount /dev/sdX1 /mnt/efi

git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
sudo cp -r YOUR_REPO/EFI /mnt/efi/
sudo cp /mnt/efi/EFI/OC/OpenCore.efi /mnt/efi/EFI/Boot/BOOTx64.efi
```

Copy `config-sample.plist` to `config.plist` and fill in your serials:

```bash
cp /mnt/efi/EFI/OC/config-sample.plist /mnt/efi/EFI/OC/config.plist
nano /mnt/efi/EFI/OC/config.plist
```

Search for these keys and replace the placeholder values:
- `SystemSerialNumber`
- `MLB`
- `SystemUUID`

```bash
sudo umount /mnt/efi
```

---

## Installation

Plug the USB into the A314-22, press **F12** at boot, and select the USB.

In the OpenCore picker, press **Space** if you don't see the recovery option — it might be hidden. Select **RECOVERY (external) (dmg)** and wait. It takes a while, especially the first boot into recovery.

Once you're in macOS Recovery, open **Utilities -> Terminal** and erase the SSD:

```bash
diskutil eraseDisk APFS "Macintosh HD" GPT disk0
```

Plug in your Android phone and enable USB Tethering, then start the install:

```bash
/Volumes/Untitled/Install\ macOS\ Sonoma.app/Contents/Resources/startosinstall \
  --volume /Volumes/Macintosh\ HD \
  --agreetolicense \
  --rebootdelay 0
```

The machine will reboot a few times during installation. Each time it reboots, go back into OpenCore and select **macOS Installer** — keep doing this until that option disappears and only **Macintosh HD** remains.

---

## After installation

Boot into macOS, open Terminal, and move the EFI from the USB to the SSD so you don't need the USB anymore:

```bash
diskutil list
sudo mkdir /Volumes/EFI
sudo mount -t msdos /dev/disk0s1 /Volumes/EFI
sudo diskutil mount diskXs1   # X = your USB disk number from diskutil list
cp -r /Volumes/RECOVERY/EFI /Volumes/EFI/
```

---

## Enabling NootedRed (8GB RAM required)

If you have 8GB RAM and want GPU acceleration, mount the EFI and edit config.plist:

```bash
sudo mkdir /Volumes/EFI
sudo mount -t msdos /dev/disk0s1 /Volumes/EFI
nano /Volumes/EFI/EFI/OC/config.plist
```

Find the `NootedRed` entry and change `<false/>` to `<true/>`, then reboot.

On 4GB RAM this will crash. Don't bother trying.

---

## Credits

- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
- [Smokeless_UMAF](https://github.com/DavidS95/Smokeless_UMAF)
