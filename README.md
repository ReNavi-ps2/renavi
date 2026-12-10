<p align="center">
  <img src="docs/images/banner.png" alt="ReNavi CoverFlow main menu" width="100%">
</p>

<h1 align="center">ReNavi</h1>

<p align="center">
  <img src="https://img.shields.io/badge/status-Public%20Preview-blue" alt="Public Preview">
  <img src="https://img.shields.io/badge/PS2-Fat%20%26%20Slim-informational" alt="PS2 Fat & Slim">
  <img src="https://img.shields.io/badge/storage-HDD%20%7C%20USB%20%7C%20MMCE-informational" alt="HDD | USB | MMCE">
</p>

<p align="center">
  <b>PlayStation®BB Navigator reborn for every PlayStation 2 — Fat &amp; Slim, HDD / USB / MMCE.</b><br>
  Open-source navigator (<code>open-bn</code>), maintained Linux 2.4 kernel, multilingual interface, restored channels and over-the-air updates.
</p>

<p align="center">
  <a href="#what-is-renavi">What is ReNavi</a> ·
  <a href="#features">Features</a> ·
  <a href="#download">Download</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#updates">Updates</a> ·
  <a href="#bug-reports-and-known-issues">Bug reports</a> ·
  <a href="#support--hall-of-fame">Support</a> ·
  <a href="#credits">Credits</a> ·
  <a href="#license">License</a>
</p>

<table>
<tr>
<td width="50%"><img src="docs/images/boot.gif" alt="Boot splash, CoverFlow main menu and Navigator menu"></td>
<td width="50%"><img src="docs/images/channels.gif" alt="Channels, music, Hall of Fame and About"></td>
</tr>
<tr>
<td align="center"><b>Boot splash and CoverFlow</b></td>
<td align="center"><b>Channels, music and Hall of Fame</b></td>
</tr>
<tr>
<td width="50%"><img src="docs/images/settings.gif" alt="System Configuration: languages, 16:9 and 1080i, colour themes, network, power options, HOSDMenu"></td>
<td width="50%"><img src="docs/images/ftp_linux.gif" alt="FileShare FTP server and PS2 Linux desktop"></td>
</tr>
<tr>
<td align="center"><b>System Configuration: languages, 16:9 / 1080i, themes, power</b></td>
<td align="center"><b>FileShare (FTP) and PS2 Linux desktop</b></td>
</tr>
</table>

> [!NOTE]
> **Public Preview:** ReNavi is released early as a working preview so it can be tried on real hardware. Fixes arrive as over-the-air (OTA) system updates straight to the console. Current problems are tracked in [Issues](https://github.com/ReNavi-ps2/renavi/issues?q=is%3Aissue+label%3Aknown-issue).

---

## What is ReNavi

**ReNavi (by AKuHAK)** is my reworking of Sony's PlayStation®BB Navigator, the Japanese-only HDD menu of 2002–2008, for **both Fat and Slim** PlayStation 2 consoles. I built it mostly on my own; it was inspired by the [PSBBN Definitive Project](https://github.com/CosmicScale/PSBBN-Definitive-Project) and [PSBBN Nexus](https://github.com/Project-KOVA/psbbn-Nexus).

- **Runs on PS2 Slim and on consoles without an HDD:** a maintained Linux 2.4.17 kernel ([ReNavi-ps2/psbbn-kernel](https://github.com/ReNavi-ps2/psbbn-kernel)) with Ethernet on every model (Fat, Slim and the late SCPH-7xxxx Slim), third-party SATA adapters such as GameStar, and **MMCE disk-image boot (`mmcehd`)** that runs the whole Navigator from an exFAT SD card in SD2PSX / MemCard PRO2. Image boot is tested and works on real hardware; it is slower than an HDD and a few HDD-only functions are not available.
- **Open-source `bn` (`open-bn`):** the Navigator is built from source in [ReNavi-ps2/open-bn](https://github.com/ReNavi-ps2/open-bn), a heavily tweaked fork with a large number of fixes and new features, instead of binary patches.
- **Much faster:** quicker startup, online channels load significantly faster, and offline channels open almost instantly.
- **OTA system updates:** the Navigator's own **Check for Updates** menu installs new versions over HTTPS (via `bnproxy` and GitHub Pages) or from a USB drive, without taking the drive out of the console.
- **Play from anywhere:** PS2 games from the **internal HDD (PFS & HDL)**, **USB (FAT32 / exFAT)**, **MMCE** or disc via **Neutrino**, and PS1 games via **Ember**, sorted into tabs with **Favorites** and **Recent**.
- **Multilingual:** English, Japanese, Russian, German, French, Spanish, Italian, Portuguese and more, switchable in System Configuration. More languages will come through updates.

---

## Features

### Games
- **3D CoverFlow and tabs:** CoverFlow view with **Favorites**, **Recent**, **HDD**, **USB**, **MMCE**, **Disc** and **PS1** tabs.
- **Automatic library and cover art:** background scanners (`usbgames`, `mmcegames`, `ps1games`, `hdlgames`) match game serials against offline PS2/PS1 title databases. Covers are downloaded from CosmicScale's [psbbn-art-database](https://github.com/CosmicScale/psbbn-art-database).
- **PS1 via Ember:** `.cue`/`.bin` games in `EMBER/games/` on USB, MMCE and the internal HDD (exFAT), multi-disc games through `DISCS.TXT`.
- **Per-game Neutrino settings and A–Z jump:** video mode, compatibility modes and the PS2 logo per game or globally; R1 opens a letter grid for long lists. Inspired by [PSBBN Nexus](https://github.com/Project-KOVA/psbbn-Nexus) (Project KOVA).

### Music & video
- **Audio CD ripping, fixed:** correct track boundaries; damaged and scratched discs are ripped too (unreadable blocks become silence instead of aborting the rip).
- **CD metadata:** album and track names from MusicBrainz, covers from the Cover Art Archive, spectrum visualizer.
- **Video:** AVI (DivX/Xvid) playback through **Simple Media System (SMS)** straight from the Video channel, with Favorites.

### Display
- **480p and 1080i menus:** native 480p over Component/RGB and a 1080i menu mode, automatic PAL/NTSC detection, and widescreen **16:9**.
- **Colour themes:** Classic Blue, Midnight Violet, Amber, Green and Red in System Configuration. Inspired by [PSBBN Nexus](https://github.com/Project-KOVA/psbbn-Nexus) (Project KOVA).
- **ReNavi look:** own boot splash (`bn_asap`), ReNavi header logo, Sony-style icons for Hall of Fame and PS2 Linux, darker background, one-press access to Hall of Fame, PS2 Linux and About.

### System & network
- **Speed:** module and HTTP caches in memory, plain AMX scripts, faster `bn` startup — online channels open much faster and offline channels almost instantly.
- **Online again:** `bnproxy` gives the 2002 Navigator modern HTTPS (TLS 1.2), restoring online channels, clock sync at boot and connection checks.
- **Channels:** **Hall of Fame** for supporters, the unique **Sony R&D Prototypes** channel, restored online channels with Back-button fixes, and **PKG Catalog** for homebrew packages (first package: wLaunchELF R3Z, hosted on GitHub Pages).
- **FileShare (FTP) and SSH:** FTP server (`ps2ftpd`) switchable in System Configuration for USB, MMCE, internal exFAT, music and the HDD content partition; Dropbear SSH for debugging.
- **Power menu and HOSDMenu:** shut down, reboot, reboot to HOSDMenu, PS2 Linux desktop (`qvwm`).

---

## Download

**Internet Archive:** [https://archive.org/details/renavi-ps2](https://archive.org/details/renavi-ps2)

| File | What it is |
|---|---|
| `renavi-v0.1.1-preview.zip` | Disk image `psbbn.img`, ~1 GB download (11.5 GiB unpacked) for internal HDD/SSD and MMCE. Opens with the built-in unzip of Windows and macOS. |
| `BB_MMCE.ELF` | Boots ReNavi from the disk image on MMCE (SD2PSX / MemCard PRO2); no internal HDD needed |
| `BB_USB.ELF` | Boots ReNavi from the disk image on a USB drive; no internal HDD needed |
| `BB_GAMESTAR.ELF` | Boots ReNavi from an SSD/HDD connected through a third-party SATA adapter (GameStar) |
| `SHA256SUMS` | Checksums of the files above |

---

## Requirements

| Setup | What you need |
|---|---|
| **Fat PS2 (SCPH-1xxxx / 3xxxx / 5xxxx)** | Official Sony Network Adapter + IDE HDD/SSD of 16 GB or more, and a USB-to-IDE/SATA adapter to write the image from a PC. |
| **Fat PS2 with a third-party SATA adapter (GameStar)** | SATA SSD/HDD of 16 GB or more + PC adapter; ReNavi starts with `BB_GAMESTAR.ELF` (disk runs in PIO mode, slower than the Sony adapter) |
| **Slim PS2 with internal HDD mod** | Internal HDD/SSD of 16 GB or more + PC adapter |
| **Any PS2 without HDD (MMCE)** | **SD2PSX** or **MemCard PRO2** + exFAT SD card of 16 GB or more + any way to launch an ELF |
| **Any PS2 without HDD (USB)** | exFAT USB drive of 16 GB or more + any way to launch an ELF |

> [!NOTE]
> On Slim SCPH-75000 and newer, cover art is not saved to USB drives yet; covers for games on the HDD and MMCE work.

---

## Installation

> [!WARNING]
> Writing the image to an internal HDD/SSD **erases all partitions and data** on that drive. Back it up first.

- **Internal HDD / SSD:** check `SHA256SUMS`, then write `renavi-v0.1.1-preview.zip` to the drive with **balenaEtcher** (it takes the ZIP as is), or unzip it and write `psbbn.img` with Rufus / `dd`. Put the drive back into the PS2 and power on — the OSDMenu MBR boots straight into ReNavi (hold **Square** at boot for HOSDMenu). Space beyond 11.5 GiB stays unused in this preview.
- **Third-party SATA adapter (GameStar):** write the image the same way, connect the drive through the adapter, and launch `BB_GAMESTAR.ELF` from wherever you launch homebrew.
- **MMCE or USB without HDD:** unzip, copy `psbbn.img` to an **exFAT** SD card (MMCE) or USB drive as `PSBBN/psbbn.img`, put `BB_MMCE.ELF` (SD card) or `BB_USB.ELF` (USB drive) next to it in `PSBBN/`, and launch that ELF from wherever you launch homebrew. Games and apps start from the image too; **Reboot** in the Power menu starts the ELF from `PSBBN/` again.

Step-by-step commands for Windows, macOS and Linux, and the game folder layout: **[docs/INSTALL.md](docs/INSTALL.md)**.

---

## Updates

- **Over the network:** open **System Configuration → Check for Updates**. The console downloads the packages over HTTPS from [ReNavi-ps2/updates](https://github.com/ReNavi-ps2/updates) and installs them.
- **From USB (no network):** download the update files from [ReNavi-ps2/updates](https://github.com/ReNavi-ps2/updates), copy them into an `update` folder at the root of a FAT32/exFAT USB drive, plug it into the console and run **Check for Updates**. Files found on the USB drive are used instead of the network. See [docs/INSTALL.md](docs/INSTALL.md#7-updating-from-usb).

---

## Bug reports and known issues

- **Known issues:** listed in [Issues with the `known-issue` label](https://github.com/ReNavi-ps2/renavi/issues?q=is%3Aissue+label%3Aknown-issue). Please check there before installing.
- **Bugs and feature requests:** [GitHub Issues](https://github.com/ReNavi-ps2/renavi/issues) (bug and feature forms are provided). Include your **console model**, **storage** (HDD / USB / MMCE), **ReNavi version** and, if possible, a photo of the screen.
- **Questions and installation help:** [GitHub Discussions](https://github.com/ReNavi-ps2/renavi/discussions).
- **Translations:** download the [translation kit](translations/), translate `strings.tsv` in any spreadsheet and send it with the [translation form](https://github.com/ReNavi-ps2/renavi/issues/new?template=translation.yml). Translations are GPL-3.0.

### If the console stops during boot
This build shows each boot stage as a screen colour, each held for at least half a second. If the console hangs, the colour tells where. Please add it to the bug report, together with a photo of the screen.

| Screen | Stage | Where it hangs |
|---|---|---|
| Black or the previous screen, before red | ReNavi's loader has not started | OSDMenu MBR, or the program you use to launch `BB_*.ELF` |
| **Red** | The loader is running: I/O processor (IOP) reset, USB, network adapter, HDD drivers | Usually the drive or the SATA adapter |
| **Red, then black** | Setting the video mode | Video mode or the TV signal |
| **Purple** | Video mode set | Right after the video mode, before reading the disk |
| **Blue** | Reading the boot configuration and the Linux kernel | Reading the disk, the disk image or the MMCE card |
| **Green** | IOP reset for Linux, Linux IOP modules | |
| **Yellow** | Starting the kernel | |
| **Black** (about 1 second) | The kernel has started | Before its first messages |
| **White text on black** | Kernel messages | The last lines show what it was doing. Take a photo of the whole screen |
| ReNavi splash, then the menu | Boot finished | |

If the console boots but something goes wrong later, it writes a hardware report about a minute after boot. The report goes to `ReNavi_logs/` on the USB drive (not on SCPH-75000 and later) or, if you boot from MMCE, on the MMCE card. Attach it to the bug report.

---

## For developers

ReNavi is a normal Linux 2.4 system underneath, so it can be debugged without opening the console:

- **Network (SSH):** Dropbear runs on the console. Log in as `bn` and use `sudo` for root; boot and launch logs are in `/tmp/bn_boot.log` and `/opt0/bn/bootnative.log`. Change the default password if the console is on a shared network.
- **MMCE USB console:** with my SD2PSX firmware the kernel console and a shell are available on the USB port of the SD2PSX (`ttyMC0`, a second USB serial device on the PC). Useful on consoles without network and for boot problems.
- **Network key presses (`padinj`):** a small `LD_PRELOAD` module for `bn` presses gamepad buttons on request over SSH, so menus can be driven remotely and screenshots taken in scripts — on a console or in PCSX2.
- **PCSX2:** the full image runs in PCSX2 (`-bios`, HDD image, network on); boot and menu tests run there before real hardware.

The tools are published together with the sources. Questions: [GitHub Discussions](https://github.com/ReNavi-ps2/renavi/discussions).

---

## Support & Hall of Fame

ReNavi is free and will stay free. Donations pay for test consoles, adapters, storage, capture hardware and development time:

- 💖 **GitHub Sponsors:** [github.com/sponsors/AKuHAK](https://github.com/sponsors/AKuHAK)
- ☕ **Ko-fi:** [ko-fi.com/akuhak](https://ko-fi.com/akuhak)
- ▶️ **YouTube:** [@AKuHAK1](https://www.youtube.com/@AKuHAK1)

Supporters who agree to be listed appear in the **[Hall of Fame](https://github.com/ReNavi-ps2/support/blob/main/HALL_OF_FAME.md)** here and in the **Hall of Fame** channel on the console. The support QR code is in **System Configuration → About** and in the Hall of Fame channel.

---

## Credits

Full component list with versions and licenses: [THIRD_PARTY.md](THIRD_PARTY.md).

**Navigator**
- **Matteo Turri** — [open-bn](https://github.com/MatteoTurri/open-bn), the source reconstruction of `bn` and its system scripts.
- **CosmicScale** — the [psbbn-art-database](https://github.com/CosmicScale/psbbn-art-database) cover art; the [PSBBN Definitive Project](https://github.com/CosmicScale/PSBBN-Definitive-Project), source of the translations, tweaks for open-bn.
- **PSBBN Definitive translators** — the translations behind the language packs.
- **dnunez** — [PSBBN Nexus](https://github.com/Project-KOVA/psbbn-Nexus) the PSBBN-from-MMCE proof of concept that `mmcehd` follows, and the ideas behind colour themes, per-game Neutrino settings and the A–Z jump.
- **psbbn.ru** — preservation of the original online channels.

**Kernel** ([ReNavi-ps2/psbbn-kernel](https://github.com/ReNavi-ps2/psbbn-kernel), PS2 Linux 2.4.17, GPL-2.0)
- **AKuHAK** — many fixes and additions: 48-bit LBA, exFAT, MBR partitions, MMCE (`mmcefs`, `mmcehd`), slim SCPH-7xxxx network and USB, safe power-off.
- **Mega Man (jur)** — the `ps2fs` APA/PFS driver, Ethernet on slim consoles, NFS root over TCP, DVD-Video reads.
- **CosmicScale** — X/O swap on Western consoles, DVD remote control, built-in ext2.
- **Andrew Church** — SMAP DMA transmit rework. **Rick Gaiser** — a kernel fix.

**Loaders and homebrew**
- **Rick Gaiser** — [Neutrino](https://github.com/rickgaiser/neutrino).
- **pcm720** — [OSDMenu](https://github.com/pcm720/OSDMenu) (MBR, HOSDMenu).
- **MMCE developers** — [ps2-mmce/mmceman](https://github.com/ps2-mmce/mmceman) and the [sd2psXtd firmware](https://github.com/sd2psXtd/firmware) for SD2PSX.
- **Gageformer** — [Ember](https://github.com/Gageformer/Ember); **PCSX-Redux** — [OpenBIOS](https://github.com/pcsx-redux/nugget/tree/main/openbios).
- **NathanNeurotic** — [Simple Media System](https://github.com/NathanNeurotic/Simple-Media-System).
- **saildot4k** — [R3CONFIGURATOR](https://github.com/saildot4k/R3CONFIGURATOR).
- **R3Z3N (saildot4k), pcm720, El Isra** — [wLaunchELF R3Z](https://github.com/saildot4k/wLaunchELF_R3Z) (AFL-2.0), the built-in file manager.
- **ps2dev / ps2homebrew** — ps2sdk, [hdl-dump](https://github.com/ps2homebrew/hdl-dump), [pfsshell](https://github.com/ps2homebrew/pfsshell).
- **dropbear**, **BearSSL**, **SQLite**, **FatFs**, Mozilla root certificates — see [THIRD_PARTY.md](THIRD_PARTY.md).

**Data and services**
- **niemasd** — [GameDB-PS2](https://github.com/niemasd/GameDB-PS2) and [GameDB-PSX](https://github.com/niemasd/GameDB-PSX); **Wikidata** — series labels.
- **MusicBrainz** and the **Cover Art Archive** — CD metadata and album art, fetched at run time.
- **[PS2 Linux archive](https://ps2linux.no-ip.info/playstation2-linux.com/)** — web archive of playstation2-linux.com, source of the PS2 Linux packages.
- **Larry Ewing** and **The GIMP** — Tux; the PS2 Linux menu icon is a redrawn Tux.

---

## License

- Documentation and my code in this repository: **GPL-3.0** ([LICENSE](LICENSE)).
- The Linux kernel: **GPL-2.0**, in [ReNavi-ps2/psbbn-kernel](https://github.com/ReNavi-ps2/psbbn-kernel).
- Third-party components keep their own licenses; see [THIRD_PARTY.md](THIRD_PARTY.md).

## Sony content

> [!IMPORTANT]
> ReNavi is an independent fan project, not affiliated with, endorsed or sponsored by Sony Interactive Entertainment. "PlayStation" and "PlayStation BB Navigator" are trademarks of Sony Interactive Entertainment Inc.
>
> This repository contains no Sony software. Everything that comes from Sony's original PSBBN — the navigator binaries, `BB.ELF`, textures, menus and channel files — is present only inside the disk image on the Internet Archive. The image is a preservation build, provided as is and free of charge, and will be removed at the request of the rights holder.
