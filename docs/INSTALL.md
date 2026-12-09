# ReNavi Installation Guide

This guide covers downloading, checking and installing the ReNavi Public Preview disk image: `renavi-v0.1.1-preview.zip`, ~1 GB, which holds `psbbn.img` (**11.5 GiB** unpacked).

---

## 1. Before you start

> [!WARNING]
> **Back up first!** Writing the image to an internal HDD or SSD erases the whole drive and all its partitions. Double-check the target drive before you start writing.

Download from the Internet Archive: **[https://archive.org/details/renavi-ps2](https://archive.org/details/renavi-ps2)**
- `renavi-v0.1.1-preview.zip` (needed for HDD/SSD and MMCE)
- `BB_MMCE.ELF` (only for booting from the image on MMCE without an internal HDD)
- `BB_USB.ELF` (only for booting from the image on a USB drive without an internal HDD)
- `BB_GAMESTAR.ELF` (only for drives connected through a third-party SATA adapter such as GameStar)
- `SHA256SUMS`

---

## 2. Check the download

In the folder with the downloaded files:

**macOS / Linux:**
```sh
shasum -a 256 -c SHA256SUMS      # or on Linux: sha256sum -c SHA256SUMS
```

**Windows (Command Prompt):**
```bat
certutil -hashfile renavi-v0.1.1-preview.zip SHA256
certutil -hashfile BB_MMCE.ELF SHA256
certutil -hashfile BB_USB.ELF SHA256
certutil -hashfile BB_GAMESTAR.ELF SHA256
```
Compare the printed hashes with `SHA256SUMS`.

---

## 3. Unzip the image

You need about 12 GiB of free space. Skip this step if you write to an HDD/SSD with balenaEtcher: it takes the ZIP directly.

- **Windows:** right-click the ZIP → **Extract All…**
- **macOS:** double-click the ZIP.
- **Linux:** `unzip renavi-v0.1.1-preview.zip`

The result is `psbbn.img` (12,348,030,976 bytes).

---

## 4. Choose your installation method

### Option A. Internal HDD / SSD (Fat PS2 or modded Slim)

1. Connect the PS2 HDD/SSD to your PC with a USB-to-IDE/SATA adapter.
2. Write the image to the whole drive:
   - **Windows / macOS / Linux:** **[balenaEtcher](https://etcher.balena.io/)** — select `renavi-v0.1.1-preview.zip` (or `psbbn.img`) and the PS2 drive.
   - **Windows:** **[Rufus](https://rufus.ie/)** (DD image mode) or **Win32 Disk Imager** with `psbbn.img`.
   - **macOS:**
     ```sh
     diskutil list
     # find the PS2 drive (e.g. /dev/disk4 — NEVER your system disk!)
     diskutil unmountDisk /dev/diskN
     sudo dd if=psbbn.img of=/dev/rdiskN bs=4m status=progress
     ```
   - **Linux:**
     ```sh
     lsblk
     # find the PS2 drive (e.g. /dev/sdX — NEVER your system disk!)
     sudo dd if=psbbn.img of=/dev/sdX bs=4M status=progress conv=fsync
     ```
3. Eject the drive, put it into the PlayStation 2 and power on. On Fat consoles use the official Sony Network Adapter. With a third-party SATA adapter (GameStar) start ReNavi by launching `BB_GAMESTAR.ELF` from wherever you launch homebrew (the disk runs in PIO mode, slower than the Sony adapter).
4. The OSDMenu MBR boots straight into ReNavi. Hold **Square** during boot to open **HOSDMenu**.

> [!NOTE]
> The preview image is 11.5 GiB and is not resized automatically: space beyond 11.5 GiB stays unused on larger drives.

---

### Option B. MMCE without HDD (any PS2 with SD2PSX / MemCard PRO2)

1. Format an SD card (16 GB or more) as **exFAT**. FAT32 does not work: the image is larger than its 4 GB file limit.
   - Copy the image to a freshly formatted card so the file is not fragmented; fragmentation slows `mmcehd` down.
2. Create a `PSBBN` folder at the root of the card and copy the image there:
   ```text
   PSBBN/psbbn.img
   ```
   *(The kernel looks for `mmce0:/PSBBN/psbbn.img`, then `mmce1:/PSBBN/psbbn.img`.)*
3. Copy `BB_MMCE.ELF` into the same folder (`PSBBN/BB_MMCE.ELF`): **Reboot** in the Power menu starts it from there. You can also keep a copy wherever you launch homebrew from.
4. Insert the SD card into SD2PSX / MemCard PRO2, power on the PS2 and launch `BB_MMCE.ELF` with your usual launcher (FMCB, PS2BBL, OPL, wLaunchELF…).

   **USB drive instead of MMCE:** the same steps on an exFAT USB drive, with `BB_USB.ELF` (`PSBBN/psbbn.img` and `PSBBN/BB_USB.ELF`). System updates refresh `PSBBN/BB_MMCE.ELF` on MMCE by themselves; on a USB drive copy the new `BB_USB.ELF` from a PC.
5. Wait for ReNavi to start. MMCE is slower than an HDD (about 0.3–0.4 MiB/s), so the first boot takes a few minutes.

> [!CAUTION]
> Always shut down from the ReNavi menu instead of cutting power, and keep a copy of `psbbn.img` on your PC.

---

## 5. First steps after boot

1. **Language:** open **System Configuration** to choose the interface language.
2. **Network:** set up the Ethernet connection in System Configuration. ReNavi uses it to set the clock, download cover art and check for updates.
3. **Update:** **System Configuration → Check for Updates** installs the latest version.

---

## 6. Adding games

| Platform / source | Folder | Format |
|---|---|---|
| **PS2 on USB (FAT32 / exFAT)** | `DVD/` or `CD/` (or root) | `.iso` |
| **PS2 on MMCE (exFAT)** | `DVD/` or `CD/` | `.iso` |
| **PS2 on internal HDD** | installed to the HDD (PFS / HDL) or internal exFAT `DVD/` / `CD/` | `.iso` / HDL |
| **PS1 on USB, MMCE or internal HDD exFAT** | `EMBER/games/<Game Name>/` *(loose files in `EMBER/games/` are sorted automatically)* | `.cue` + `.bin` (multi-disc: `DISCS.TXT`) |

---

## 7. Updating from USB

For consoles without a network connection:

1. Download the update files from [ReNavi-ps2/updates](https://github.com/ReNavi-ps2/updates) (all files of the latest release).
2. Copy them into a folder named `update` at the root of a FAT32 or exFAT USB drive.
3. Plug the drive into the PS2, open **System Configuration → Check for Updates** and confirm the update.

Files found on the USB drive are used instead of the network. Remove the drive afterwards so later checks go online again.

---

## 8. Troubleshooting

- Questions and installation help: **[GitHub Discussions](https://github.com/ReNavi-ps2/renavi/discussions)**
- Known problems: **[Issues labelled `known-issue`](https://github.com/ReNavi-ps2/renavi/issues?q=is%3Aissue+label%3Aknown-issue)**
- Bug reports: **[GitHub Issues](https://github.com/ReNavi-ps2/renavi/issues)** — with SSH access to the console, attach `/tmp/bn_boot.log` and `/opt0/bn/bootnative.log` as the bug form asks.
