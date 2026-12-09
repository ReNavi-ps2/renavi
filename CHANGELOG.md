# Changelog

All notable changes in ReNavi compared with the last Sony release of PlayStation®BB Navigator (version 0.32, the Japanese HDD menu for PlayStation 2, 2002–2008).

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions follow [Semantic Versioning](https://semver.org/); preview builds carry the `-preview` suffix. Fixes after the first release arrive as over-the-air system updates and are listed here under their own versions.

## [0.1.1-preview] — 2026-12-09
Debug preview to find boot hangs on SATA adapters, GameStar and MemCard Pro 2. The same changes reach 0.1.0 consoles as system update 001-002-003.

### Added
- **Boot stage colours and kernel boot log:** each boot stage fills the screen with a colour (red, blue, green, yellow, black). After the colours come the kernel messages, shown until the splash. What each screen means: [README → If the console stops during boot](README.md#if-the-console-stops-during-boot).
- Disk image on USB: the Game Channel USB tab works; the drive is read through the IOP.
- Games and apps start when the system runs from a disk image on MMCE or USB, also on consoles without an HDD.
- **Reboot** from a disk image starts `PSBBN/BB_MMCE.ELF` or `BB_USB.ELF` next to the image again.
- Game Info shows the game's path.
- HOSDMenu is delivered by system updates and starts directly from the Power and HOSDMenu menus.

### Changed
- Linux kernel: virtual HDD boot from USB, faster exFAT, GameStar SSD support. Kernel updates also refresh the loader (`BB.ELF`, `osdboot.elf`) and, for an image on MMCE, `PSBBN/BB_MMCE.ELF`.
- Network setup: open-bn build of `netconf.so` (connection check, cancel and memory card fixes). No initial network setup without a network adapter; it is asked again only when the MAC address changes.
- OSDMenu MBR: MMCE/USB virtual HDD with ATA fallback; **Triangle** at boot starts wLaunchELF, **Square** starts HOSDMenu.
- The update licence dialog shows where the update comes from (USB drive or network mirror).
- System Settings: simpler left-aligned layout.
- The hardware report goes to the boot medium: MMCE when booted from MMCE, otherwise USB (not on SCPH-75000 and later).

### Fixed
- ISO files over 2 GiB on MMCE, USB and ATA are found; `CD`/`DVD` folder names in any letter case.
- PAL: the boot logo is centred, with no logo fragment in the bottom-right corner.

## [0.1.0-preview] — 2026-12

First public preview. Everything below is relative to Sony PSBBN 0.32.

### Hardware & storage
- **PS2 Slim support:** the whole system runs on Slim consoles, including late SCPH-9xxxx models. <!-- §184, §187 -->
- **Ethernet on every supported console:** Fat consoles with the Sony Network Adapter, Slim consoles, and late Slims with the "Deckard" IOP (SCPH-75000 and newer, tested on SCPH-77004). <!-- §184, §187 -->
- **USB on Deckard Slims:** USB interrupts are relayed to Linux through my own IOP module (`irqrelay.irx`), so USB devices enumerate again. <!-- §184 -->
- **Network on Deckard Slims:** Ethernet goes through IOP drivers (`ps2dev9`/`smap` plus my `smapnm.irx`), and Sony's DMA relay releases the DEV9 interrupt before they load. <!-- §184 -->
- **Boot without an internal HDD:** `mmcehd` runs the full Navigator from a disk image (`PSBBN/psbbn.img`) on an exFAT SD card in SD2PSX or MemCard PRO2, started with `BB_NOHDD.ELF`. <!-- §116, §117 -->
- If the MMCE image is missing or broken, the kernel falls back to the internal HDD. <!-- §116 -->
- MMCE image reads and writes are retried when they fail. <!-- §184 -->
- **MMCE as a storage device:** the `mmcefs` kernel filesystem mounts the SD card of SD2PSX / MemCard PRO2, and gamepads and memory cards keep working while it is mounted. <!-- §61, §72 -->
- Pulling out the MMCE card no longer freezes the gamepad (before, each button press waited for a one-second timeout). <!-- §184, DOCS_MMCE_DRIVER.md §8 -->
- **MMCE free space:** `df` and FTP show free space on the SD card with the SD2PSX firmware that has the new GETFREE command. On stock firmware everything else still works. <!-- §174, §187 -->
- **Third-party SATA adapters (GameStar):** ReNavi boots from an SSD through a GameStar adapter in PIO mode. The disk is probed late, just before the root filesystem is mounted. <!-- §189 -->
- Fixes for adapters without SPEED: a DEV9 settle delay, DMA starts at UDMA2 and drops to a slower mode on errors, and the SMAP probe exits cleanly when there is no network chip. <!-- §149, §76 -->
- The MBR retries loading the HDD driver up to five times, for slow SATA bridges that failed with "Failed to initialize IOP modules". <!-- §149 -->
- **exFAT:** a FatFs-based exFAT driver for USB drives, MMCE cards and a partition on the internal disk. <!-- §41, §74 -->
- **MBR partitions next to APA:** up to four MBR partitions in sector 0 (`hda60`–`hda63`) are mounted next to the APA layout, so an exFAT game partition can share the internal drive with ReNavi. <!-- §41, §74 -->
- **48-bit LBA:** the kernel addresses disks larger than 128 GiB. `pfsd` and the boot loader's HDD modules were updated for LBA48, and an endless loop and a partition-table corruption bug in `pfsd` were fixed. <!-- §25, §41, §149 -->
- UDMA mode is chosen from what the drive reports (UDMA 6/5/4) instead of always forcing UDMA6. <!-- §76, §77 -->
- APA partitions of 8–64 MB are supported by `pfsd` and by the package installer, which used to require at least 128 MB. <!-- §131 -->

### Kernel
- Linux 2.4.17 kernel maintained as its own project ([ReNavi-ps2/psbbn-kernel](https://github.com/ReNavi-ps2/psbbn-kernel)), with all branches merged into one `main`. <!-- §127, UPSTREAM.md -->
- ext3 built in; every system partition moved from ReiserFS to ext3 with `noatime`. <!-- §23, §34 -->
- `ps2fs` (APA/PFS) can write: Linux tools can mount and change PFS partitions. <!-- UPSTREAM.md, TODO.md -->
- PAL/NTSC is detected from the console settings (MECHACON Config 0) at boot, for both the Navigator and X11. <!-- §127 -->
- ○/✕ button roles follow the console language stored in NVRAM, not the DVD player region, so Japanese Slims no longer get ✕ as confirm by mistake. <!-- §17.5 -->
- `/proc/ps2sysvers` reports the MECHACON version and chip, BootROM date, serial number, EE and IOP revisions, and the DVD ROM build date. <!-- §154 -->

### Navigator (`bn`)
- **Built from source:** `bn` and its system scripts are compiled from [ReNavi-ps2/open-bn](https://github.com/ReNavi-ps2/open-bn) (based on Matteo Turri's work with CosmicScale fixes). They are no longer binary patches of Sony's executable. <!-- §159 -->
- Plain (unencrypted) AMX scripts load from anywhere. Private natives are allowed only for scripts in the system folders and in local channels. <!-- §9, §12, §162 -->
- All system scripts are installed as plain `.amx` files. This removes the RSA/DES decryption that cost about 1 s on the first opening of the Games channel. <!-- §164, §178 -->
- Channel pages no longer need a Sony signing key (`SCRIPT_KEYS`), so channels open from the disk (`file:`) or from any server. <!-- §16.4, §71 -->
- Translatable strings moved to external files (`strings.txt`), so translators no longer need to rebuild binaries. <!-- §125 -->
- The Navigator writes `/var/run/bn.ready` when the main menu is ready, so background services can wait for it. <!-- §185 -->
- Every native launch (games, apps, reboots) is logged to `/opt0/bn/bootnative.log`. <!-- §80 -->

### Speed & boot time
- `bn` starts about 7 s after power-on instead of 25 s. The ReiserFS journal replay (about 14 s after every button power-off) is gone with ext3. <!-- §22, §23, §34 -->
- The online version check at every boot was removed, and channels no longer depend on it. The Apache web server no longer runs on the console. <!-- §21 -->
- Faster `bn` start: in my tests the first frame appears after about 0.65 s instead of 1.9 s on a restart, and the main menu after about 2 s instead of 8 s on a cold start. <!-- §162 -->
- `bn` reserves about 5 MB of locked memory at start instead of 11 MB, and the rest grows on demand. This means much less swapping in the menu. <!-- §166 -->
- Module cache, picture cache and HTTP cache index are kept in memory, so online channels open much faster and offline channels open almost instantly. <!-- §163, §168, TODO.md -->
- Background services and game scanners start only after the main menu is ready, so they no longer slow down the first seconds (this matters most for MMCE image boot). <!-- §185 -->
- Switching the language no longer slows the next boot, because the language links are rebuilt more efficiently. <!-- §98 -->
- Frame pacing: a frame that comes late no longer waits for an extra vertical blank. <!-- §165 -->

### Games
- **Neutrino launcher:** PS2 games start through [Neutrino](https://github.com/rickgaiser/neutrino) from the `PP.LAUNCHER` partition. That partition is created on the console, with no PC needed. <!-- §50, §108, §182 -->
- **USB games:** ISO images on FAT32/exFAT USB drives are found automatically and start from the USB tab. <!-- §30, §57, §115 -->
- **MMCE games:** ISO images on the MMCE SD card get their own tab and start through Neutrino 1.9.0-beta. <!-- §63, §182 -->
- **Internal exFAT games:** ISO images on the exFAT partition of the internal disk (`ata0:`) appear on the HDD tab and start through Neutrino. <!-- §182 -->
- **HDL games:** games installed with hdl_dump (APA type `0x1337`) are listed on the HDD tab next to PFS applications. <!-- §63, §70 -->
- **PS1 games via [Ember](https://github.com/Gageformer/Ember):** `.cue`/`.bin` games in `EMBER/games/` on USB, MMCE and internal HDD exFAT partitions, with OpenBIOS included and copied to the device automatically. For the internal HDD the launcher finds the exFAT partition that holds the game. <!-- §190, §151, §182 -->
- Multi-disc PS1 games through `DISCS.TXT`, generated automatically. <!-- §155 -->
- Loose PS1 `.cue`/`.bin` files in the root of `EMBER/games/` are moved into their own folders automatically. <!-- §182 -->
- **Tabs:** Favorites, Recent, HDD, USB, MMCE, Disc and PS1 replace Sony's single long list (which hung at 800+ titles). Lists are sorted by title, ignoring case. <!-- §29, §35, §45, §63, §151 -->
- **Favorites** and **Recent** (the last launched games) work across all sources and are kept when the disk is rescanned. <!-- §29, §35 -->
- Game titles come from offline databases: about 13,000 PS2 serials and about 11,600 PS1 serials. <!-- §37, §151 -->
- The serial is read from `SYSTEM.CNF` inside the ISO, so a game is recognised whatever its file name. <!-- §188 -->
- **Cover art** for USB, MMCE, exFAT and PS1 games is downloaded from [psbbn-art-database](https://github.com/CosmicScale/psbbn-art-database) and saved next to the image, so it uses no space on the internal disk. You can add your own cover under the same file name. <!-- §49, §151, §182 -->
- **Per-game Neutrino settings** with global defaults: video mode (480p, 576p, 720p, 1080i), compatibility modes and the PS2 logo, with a reset option. Inspired by [PSBBN Nexus](https://github.com/Project-KOVA/psbbn-Nexus) (Project KOVA). <!-- §188 -->
- **A–Z jump:** R1 opens a letter grid, and L1 jumps to the previous letter. Inspired by [PSBBN Nexus](https://github.com/Project-KOVA/psbbn-Nexus) (Project KOVA). <!-- §188 -->
- 480p set in System Configuration is passed on to Neutrino and Ember. <!-- §158 -->
- Inserting a PS1/PS2 disc in the main menu opens the Games channel on the Disc tab instead of starting the game at once. <!-- §152 -->
- The HDD tab is rescanned incrementally instead of being rebuilt every time the channel opens. <!-- §159 -->
- Games channel tabs and menus are translated into all languages. <!-- §120, §188 -->

### Launching & boot menu
- **OSDMenu MBR** in `__mbr` replaces Sony's boot loader. It launches HDD applications the way Sony did, so PATINFO apps and Neutrino keep their partition mounted. <!-- §106, §107, §109a -->
- wLaunchELF (HOSDMenu entry, △ at boot, System Configuration item) is now [wLaunchELF R3Z](https://github.com/saildot4k/wLaunchELF_R3Z) v4.80. <!-- §191 -->
- **HOSDMenu** replaces the old HDD OSD. Power on goes straight to ReNavi; hold □ at boot for HOSDMenu. <!-- §143a, §146 -->
- HOSDMenu starts without the Free McBoot splash and has entries for BB Navigator, wLaunchELF, Disk Checker, R3 Configurator, Launch Disc, Restart menu and Shutdown. <!-- §145, §147 -->
- [R3 Configurator](https://github.com/saildot4k/R3CONFIGURATOR) is included to edit the HOSDMenu and MBR settings. <!-- §145 -->
- New **HOSDMenu** submenu in System Configuration: start wLaunchELF, R3 Configurator and other programs directly, without rebooting into HOSDMenu. <!-- §175 -->
- The boot loader starts in the console's own video mode (PAL, NTSC or 480p), so the TV no longer switches modes twice during boot. <!-- §183 -->

### Music & CD ripping
- **CD ripping fixed:** rips no longer stop at 1 % with crackling. The drive now rips at 4× instead of its maximum speed, which could not read audio. <!-- §99 -->
- Damaged and scratched discs are ripped to the end: unreadable blocks become silence instead of stopping the rip, and the rest of the data is bit-exact. <!-- §109 -->
- Album and track names, year and genre come from MusicBrainz, and album covers from the Cover Art Archive. <!-- §40 -->
- The Disc tab identifies the CD from the drive's table of contents. <!-- §111 -->
- The spectrum visualizer was fixed, and □ cycles its modes. <!-- §40 -->
- Fixed "There is an error in the contents of the PlayStation®BB Unit" when the channel started automatically with a new disc. <!-- §112 -->
- Favorites is the first tab, and the Music icon in the main menu opens the collection directly. <!-- §112, §113, §123 -->
- Ripped albums get the correct date even when the clock had been reset. <!-- §111 -->

### Video & photo
- **AVI (DivX/Xvid) playback** through [Simple Media System](https://github.com/NathanNeurotic/Simple-Media-System), started straight from the Video channel and returning to ReNavi afterwards. <!-- §46, §157 -->
- SMS gets the Navigator's video mode (NTSC, PAL, 480p or 1080i). <!-- §157, §181 -->
- Video and Photo channels: Favorites is a tab in the same row, and the main menu icons open the collection directly. <!-- §123 -->
- Fixed: the Video channel stuck on "Loading..." on 50 Hz (PAL) consoles. This bug was already in Sony's script. <!-- §180 -->
- Japanese video sorting options are now shown in the menu. <!-- §42.1 -->

### Display
- **Real 480p menus:** with Component output the menu is now true progressive 480p (before, it was always 480i), and the setting is stored in NVRAM. <!-- §14, §161 -->
- **1080i menu mode:** a new "Y Cb/Pb Cr/Pr 1080i" value for Component output. <!-- §175 -->
- **Widescreen 16:9 menus:** the menu uses an anamorphic camera, and the header and footer bars span the full width. <!-- §138, §139 -->
- The "Screen Size" setting is unlocked, and 16:9 is saved for games and the OSD. <!-- §16.9 -->
- Correct frame rate on PAL (50 Hz) and NTSC (60 Hz) consoles. 480p and Component always stay at 60 Hz. <!-- §127 -->
- The PS2 Linux desktop follows the Navigator's video mode (480p) and supports 16:9 (853 pixels wide in NTSC/PAL). <!-- §91, §139 -->
- Menu Latin text uses the same weight as kana and Cyrillic, and Cyrillic letter spacing was fixed. <!-- §17.9, §100 -->

### Network & online
- **HTTPS:** `bnproxy` gives the 2002 Navigator modern HTTPS (TLS 1.2 with SNI, Mozilla root certificates) for channels, updates and cover art. <!-- §38, DOCS_HTTPS_PROXY.md -->
- Online channels work again without Sony's servers, which have been shut down. <!-- §16, §21 -->
- Fixed "Connection failed. -50001" after network setup. The connection test checks a neutral host instead of Sony's dead update server. <!-- §59 -->
- New **Reconnect network** item, and a network watchdog (`rc.netwatch`) that brings the connection back after drops. <!-- §59 -->
- The router setup page was removed from the network wizard. <!-- §90 -->
- **Clock sync at boot:** network time (RFC 868, with an HTTP fallback) is written to the console clock and checked after writing. Time zone and daylight saving still come from the console settings, as in Sony's version. <!-- §24, §58, §81, §187 -->
- Fixed the "A date that is not supported" dialog: dates up to 2130 are accepted, and the clock sync no longer blocks the clock device while `bn` reads it. <!-- §69, §140 -->
- Server addresses (updates, cover art, music metadata, time) are set in one file, `servers.conf`. <!-- §56 -->

### Channels
- **Hall of Fame** channel for supporters (a 3D alley with a support QR code). The list is synced in the background from GitHub and works offline. <!-- §173, RELEASE_PLAN.md -->
- **Sony R&D Prototypes** — a channel no other PSBBN build has: the internal SCEI R&D distribution server (`bn-dist.rd.scei.sony.co.jp`) with prototype games and demos by Sony engineers (SameGame, NEW MENU, Water Demo, Sokoban, Lode Runner, Binary Land, Nuts & Milk and more), online and as a local channel, with Back and the help bar added. <!-- §16.7, §60, §78 -->
- Restored online channels from the v1.2.0 archive, with 54 broken scripts replaced by intact copies. <!-- §65 -->
- Channel links were changed to relative paths, so channels work from disk, a local server or a mirror. <!-- §67 -->
- Local channels on their own read-only partition (`/channels`) open without a network. <!-- §123 -->
- Back-button fixes: SCEJ and Namco no longer show a Japanese exit prompt, Capcom gets a working Back button, and Konami v2.0 gets Back and the bottom help bar. <!-- §60, §78 -->
- The built-in PlayStation®BB Guide was updated to Sony's 2008 online version, translations included. <!-- §20 -->
- **PKG Catalog** channel for homebrew and custom PKG packages, in Online Channels right after psbbn.ru, served from https://renavi-ps2.github.io/pkg-catalog/; the first package installs wLaunchELF R3Z into an 8 MB partition. <!-- §132, §191, DOCS_PKG_CATALOG.md -->

### Updates
- **Over-the-air system updates:** **Check for Updates** downloads ReNavi packages over HTTPS from GitHub Pages ([ReNavi-ps2/updates](https://github.com/ReNavi-ps2/updates)), using the Navigator's own update mechanism. <!-- §56, §129 -->
- **Offline updates from USB:** update files in an `update` folder on a FAT32/exFAT USB drive are used instead of the network. <!-- DOCS_SYSTEM_UPDATE.md -->
- ReNavi has its own version line (`002-002-xxx`). Updates install before the reboot, with no risky steps after it. <!-- §129 -->

### Languages
- **11 languages** on one image: English, Japanese, French, German, Spanish, Italian, Portuguese, Russian, Ukrainian, Hungarian and Simplified Chinese. <!-- §17, §124 -->
- The language is switched in System Configuration and applied at boot, including the main menu, channels, the BB Guide and the PS2 Linux desktop. <!-- §17.4, §94, §97 -->
- Languages without an NVRAM code (Hungarian, Ukrainian, Simplified Chinese) are stored in spare NVRAM bytes, so the OSD and games still see a valid language. <!-- §124 -->
- Fonts for Hungarian (ő, ű), Ukrainian and Chinese are switched with the language. <!-- §124 -->
- The language list in System Configuration scrolls correctly. <!-- §123 -->
- Translations come from the PSBBN Definitive Project, and the full Russian pack was rebuilt from it. <!-- §17, §124 -->

### Interface & visuals
- New boot splash (`bn_asap`) with the ReNavi logo, shown in PAL, NTSC, 480p and 1080i. <!-- §156, §177, §183 -->
- "ReNavi" header logo, a darker background layer, and the background layers no longer rotate. <!-- §177 -->
- **CoverFlow** main menu: a horizontal 3D carousel replaces Sony's scattered icon layout. <!-- §62, §66 -->
- Main menu order: Game, Hall of Fame, Internet, PS2 Linux, Music, Movie, Photo, Utility, Test, BB Navigator (About). <!-- §177 -->
- Sony-style icons for Hall of Fame (ReNavi) and PS2 Linux. <!-- §133, §177 -->
- The About screen shows the ReNavi version, translator credits and a support QR code, and exits back to the main menu. <!-- §123, RELEASE_PLAN.md -->
- Animated crystals in System Configuration. All of its items fit on one screen without scrolling. <!-- §154, §172 -->
- System Information shows model name, serial number, MAC address, DVD player, BootROM, MECHACON, EE and IOP versions. <!-- §154 -->
- Back in the main CoverFlow no longer leaves you on an empty screen, and disabled items keep the menu open. <!-- §123 -->
- **Power menu:** Shut Down, Reboot and Launch PS2 Linux. Shut Down flushes the disk cache and spins the drive down first. <!-- §140a, §142 -->
- **Colour themes:** System Configuration → Screen → Colour Theme: Classic Blue, Midnight Violet, Amber, Green, Red. Menu text, bars and crystals are recoloured; Classic Blue is Sony's original. Inspired by [PSBBN Nexus](https://github.com/Project-KOVA/psbbn-Nexus) (Project KOVA). <!-- §176, §179 -->

### System tools
- **FileShare (FTP):** a built-in FTP server (`ps2ftpd`), switched on in System Configuration, shares USB drives, MMCE, the internal exFAT partition, `__contents`, the music library and the databases. Files larger than 4 GB work. <!-- §153, §170 -->
- **SSH:** Dropbear 2020.81 for `ssh`/`scp`/`sftp`, and bash 2.05b instead of 1.14.7. <!-- §59, UPSTREAM.md -->
- `ps2hdd`: a native tool on the console to create, delete and check APA/PFS/exFAT partitions and to expand PFS and ext3 partitions. <!-- §125, §128, §171 -->
- A local hardware report for each console is written to `/var/log/hw/` (nothing is sent anywhere). <!-- §184 -->
- Telnet, FTP (inetd), SWAT and linuxconf are switched off. <!-- §93, §94 -->

### PS2 Linux desktop
- PS2 Linux is a menu item of its own (main menu and power menu) instead of being hidden in router setup. <!-- §90, §140a -->
- The desktop uses the console language. Russian works with `xterm` and a fixed GTK, and Japanese input starts only with the Japanese language. <!-- §92, §94 -->
- My own on-screen keyboard (`skbd`) opens with Select. <!-- §95 -->
- VNC is included for remote viewing of the desktop. The console is restarted from the Navigator power menu. <!-- §94, §96, §141 -->
- System cleanup: 54 unused packages and documentation removed (root partition use dropped from 78 % to 53 %), and `gcc` works again. <!-- §93, §94 -->

### Fixed Sony bugs
- Language and screen format were reset to Japanese/4:3 at every boot, because Sony's NVRAM read cleared them. <!-- §17.8 -->
- A directory listing with more than 1024 entries overflowed a buffer in `bn`. Lists are now capped at 800 entries. <!-- §25.2 -->
- Dates after 2030 were rejected with "A date that is not supported". <!-- §69 -->
- The Video channel hung on "Loading..." at 50 Hz. <!-- §180 -->
- CD ripping used a drive speed at which the drive cannot read audio. <!-- §99 -->
- Channels stopped working when the online update check failed. <!-- §21 -->
- The package installer refused partitions smaller than 128 MB. <!-- §131 -->

### Development
- **Network key presses (`padinj`):** a small `LD_PRELOAD` module for `bn` that presses gamepad buttons on request over SSH, so menus can be driven and tested remotely on a console or in PCSX2. <!-- §159, §160 -->
- **MMCE USB debug console (`ttyMC0`):** kernel console and shell over the USB port of SD2PSX with my firmware, for consoles without network. <!-- DOCS_MMCE_DRIVER.md §9 -->
- Every file changed from Sony 0.32 is listed in the release manifest, and changes to other people's projects are listed with their upstream status. <!-- §55 -->
- Kernel, open-bn, `bnproxy`, `bn_asap`, the game scanners and the other tools are built from source. Third-party components and licenses are in [THIRD_PARTY.md](THIRD_PARTY.md). <!-- §159, UPSTREAM.md -->


### Known issues
- On Slim SCPH-75000 and newer, cover art is not saved to USB drives yet. <!-- §187, DOCS_DECKARD_USB.md -->

[0.1.1-preview]: https://github.com/ReNavi-ps2/renavi/releases/tag/v0.1.1-preview
[0.1.0-preview]: https://github.com/ReNavi-ps2/renavi/releases/tag/v0.1.0-preview
