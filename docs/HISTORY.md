# History of PlayStation®BB Navigator After Sony (2001–2026)

PlayStation®BB Navigator (PSBBN) had one of the longest afterlives of any console dashboard: launched in Japan in 2002, its last official Sony server stayed online for more than two decades before the community rebuilt it in open source.

---

## Timeline

### 2001–2002 — Early Japanese Linux Hacks & `akmem`
Before PSBBN became a household media hub in Japan, Sony's early Linux 2.2.19 BBN kernel (`xrhino`) introduced the `akmem` (*"Another Kernel Memory"*) driver. Developer **yoshac** documented and released [`akmem-20010710.tgz`](https://ps2-linux.tensioncore.com/projects/akmem.html) on `playstation2-linux.com` to dynamically reload development kernels on PS2.

Early Japanese enthusiasts on the official PS2 Linux Kit also experimented with enabling `telnet` and `ftp` in `/etc/inetd.conf` and modifying `/etc/rc.d/rc.sysinit` on the Navigator's `/dev/hda11` partition to boot PS2 Linux straight from the HDD without a DVD (documented later on [Qiita](https://qiita.com/Mipsel69ee/items/0e84ecba42122376614f)). However, most of the early Japanese scene focused on PS2 Linux itself rather than customizing the BB Navigator interface.

### 2002–2018 — Official Service & The Surviving Channels
Sony launched PlayStation BB Navigator in Japan in 2002 (`0.10` → `0.20` → `0.30` → `0.32`). While most third-party publisher channels went dark around 2008, three official channels remained reachable long afterward:
- **PlayStation Now!** (Sony's early PSN/PS Store prototype, opened **October 26, 2002**): stopped receiving content updates after **April 27, 2006**, yet remained online abandoned on Sony's server for years
- **SCEJ** (Sony Computer Entertainment Japan's official channel): officially removed from the PSBBN menu on **January 27, 2008**, yet its files remained hosted on Sony's server
- **KOEI TECMO / GAMECITY** (Koei's portal hosting news and the *Nobunaga's Ambition Online* demo): stayed online until **early summer 2018**

Alongside them, Sony's original system update server (`bbn01.jp.dnas.playstation.org`) quietly stayed online.

### 2012–2013 — `psx-planet.ru`, `krHACKen`, `POPStarter`, `AKuHAK`, and `vitas155`
In July 2012, hacker **krHACKen** started the [*PS2 HDD Dumps*](https://psxplanet.ru/forum/showthread.php?t=23033) thread on `psx-planet.ru`, dissecting PSBBN `0.20`, `0.30`, and `0.32`, KELF encryption/signing, HDDOSD+PSBBN images, and Sony's official update packages (`system_bnup*.dat`).

A major unintended legacy of this work was **POPStarter**: Sony's official PS1 emulator (`POPS`), originally extracted from a PSBBN software package, became the foundation of the PS2's most widely used PS1 loader for years.

Alongside krHACKen, **AKuHAK** (analyzing update packages and releasing **`PSBBN 2013 by AKuHAK`**) and **vitas155** actively tested and expanded the community builds.

### 2013–2022 — Keeping the Flame Alive (`psbbn.ru`)
After the initial 2012–2013 wave, **vitas155** launched `psbbn.w.pw` → **`psbbn.ru`**, building a portal modeled after the PSBBN UI that now hosts **14 restored online channels** (actively expanded through 2025–2026) and publishing working community builds. Despite not being a programmer by trade, vitas155 kept interest in BB Navigator alive for years through channel preservation and accessible packs.

### 2023–2026 — `CosmicScale` & The PSBBN Definitive Project
Beginning in 2023 as an English translation patch and growing into the **[PSBBN Definitive Project](https://github.com/CosmicScale/PSBBN-Definitive-Project)**, **CosmicScale** brought PSBBN to a massive modern YouTube audience — adding full multilingual support, an automated cover art database ([psbbn-art-database](https://github.com/CosmicScale/psbbn-art-database)), modern game installers, and widespread awareness of Sony's lost PS2 dashboard.

### Late 2026 — Sony's Final Shutdown & The Open-Source Wave
In November 2026, following a PHP exploit/attack, Sony finally shut down the last remaining 2002 PSBBN system update server and SCEJ channel — ending 24 years of official infrastructure.

That shutdown triggered an unprecedented parallel revival:
- **[open-bn](https://github.com/ReNavi-ps2/open-bn):** **Matteo Turri** and **CosmicScale** decompiled and reconstructed `bn` and its Small (`.bnx`) system scripts into buildable open source, freeing the community from fragile binary patches.
- **[PSBBN Nexus](https://github.com/Project-KOVA/psbbn-Nexus):** **dnunez** / Project KOVA pushed modern dashboard features and demonstrated the first proof-of-concept boot of PSBBN from an MMCE memory card (`SD2PSX` / `MemCard PRO2`).
- **[ReNavi](https://github.com/ReNavi-ps2/renavi):** **AKuHAK** returned to his 2013 project using AI-assisted reverse engineering to build an open-source, maintained PSBBN for every PS2 — Fat and Slim (including late `SCPH-7xxxx`), GameStar SATA, `mmcehd` without a hard drive, `bnproxy` HTTPS, and over-the-air updates directly to the console.
