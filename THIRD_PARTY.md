# Third-party components

For every component that ends up on the console or a USB drive: version, license, source in `release/sources/`, and what I changed. Archive checksums are in `release/sources/SHA256SUMS`. My changes to homebrew projects (forks) are tracked in `UPSTREAM.md`.

## Bundled programs and data

| Component | Version | License | Source | Where in the build | Changes |
|---|---|---|---|---|---|
| Linux kernel and `exfat.o` | my build | GPL-2.0 | kernel repository (see `UPSTREAM.md`) | `__system:/p2lboot/vmlinux`, `/lib/modules/2.4.17_mvl21/kernel/fs/exfat/` | My own project based on Sony's PS2 Linux kernel; see `UPSTREAM.md`. |
| [Neutrino](https://github.com/rickgaiser/neutrino) | v1.9.0-beta3 | AFL-3.0 | release `neutrino_v1.9.0-beta3.7z` | `PP.LAUNCHER:/neutrino/` | **Unmodified.** `neutrino.elf` is wrapped into the HDLoader KELF layout as `neutrino.kelf` (`tools/launcher/prepare_direct_neutrino.py`); `modules/` and `config/` are copied as released. Delivered by OTA updates. |
| [OSDMenu](https://github.com/pcm720/OSDMenu) (MBR, HOSDMenu) | fork `sony-like-hdd-launch` `0f5e7c9` | MBR: AFL-3.0; HOSDMenu (patcher): Free McBoot License | [AKuHAK/OSDMenu](https://github.com/AKuHAK/OSDMenu) | `__mbr` (signed), `__system:/osdmenu/hosdmenu.elf`, `PP.HDD:/EXECUTE.KELF` | **Modified**, see `UPSTREAM.md`. |
| [Ember](https://github.com/Gageformer/Ember) (by Gageformer) | v0.8 | Ember Licence 1.0 | `ember.elf` + `LICENSE.txt` ([Gageformer/Ember](https://github.com/Gageformer/Ember)) | `PP.LAUNCHER:/ember/` | **Unmodified.** Bundled complete with `LICENSE.txt`; uses OpenBIOS (`bios.bin`) unless user supplies a retail BIOS. |
| [OpenBIOS](https://github.com/pcsx-redux/nugget/tree/main/openbios) (PCSX-Redux / Nugget) | `2026-11-26` (`pcsx-redux` dev) | MIT | [pcsx-redux/nugget](https://github.com/pcsx-redux/nugget) | `PP.LAUNCHER:/ember/bios.bin` | **Unmodified** 512 KiB `openbios.bin` renamed to `bios.bin`; auto-copied to `<USB\|MMCE\|HDD exFAT>:/EMBER/bios.bin` if absent. |
| [BearSSL](https://bearssl.org/) | 0.6 | MIT | `bearssl-0.6.tar.gz` | `bnproxy` (`/usr/local/bin/bnproxy`) | **Unmodified**, built statically (`tools/bnproxy/build.sh` checks the archive's SHA-256). |
| Mozilla root certificates (`cacert.pem`, curl.se) | 2026-10-20 | MPL-2.0 | `tools/bnproxy/cacert.pem` | `bnproxy` (`ta.h`) | Converted to BearSSL trust anchors (`tools/bnproxy/gen_ta.py`); the set of roots is unchanged. |
| [dropbear](https://matt.ucc.asn.au/dropbear/dropbear.html) | 2020.81 | MIT | `dropbear-2020.81.tar.bz2` | ssh server, `scp`, `dbclient`, `dropbearkey` on the console | **Modified:** PS2 Linux port, `patches/dropbear/dropbear-2020.81-ps2linux.patch` (see `UPSTREAM.md`). |
| [hdl-dump](https://github.com/ps2homebrew/hdl-dump) | `32c296c` | GPL-2.0 | `hdl-dump-32c296c.tar.gz` | `tools/launcher/hdloader_kelf_{header,footer}.bin` | The `hdloader_kelf_header` and `hdloader_kelf_footer` arrays from `kelf.h` are saved to binary files **unchanged**. The wrapper layout (header + ELF + zeros + footer, 2026464 bytes) is reproduced in `tools/launcher/make_launcher_part.py` after `hdl.c` (`modify_header`, `boot.elf`). Files containing this data are distributed under GPL-2.0. |
| [R3CONFIGURATOR](https://github.com/saildot4k/R3CONFIGURATOR) | v1.3.2 | GPL-3.0 | release `SYS_R3CONFIGURATOR.zip` | `hdd0:__sysconf:pfs:/R3CONFIGURATOR/r3configurator.elf`, HOSDMenu menu item | **Unmodified.** Configurator for HOSDMenu `OSDMENU.CNF` and OSDMenu MBR `OSDMBR.CNF` (journal §145). |
| [wLaunchELF R3Z](https://github.com/saildot4k/wLaunchELF_R3Z) (by R3Z3N/saildot4k, pcm720, El Isra; fork of [wLaunchELF](https://github.com/ps2homebrew/wLaunchELF)) | v4.80 (tag `4.80`, `39fb5bc`) | AFL-2.0 (upstream wLaunchELF `LICENSE`; the R3Z repository has no license file of its own) | release asset `WLE-R3Z.ELF` (md5 `98c491cc…`), source `wLaunchELF_R3Z-4.80.tar.gz` | `PP.ULE` (`PATINFO`: `hdd0:PP.ULE:PATINFO`, HOSDMenu and `top.xml` item "wLaunchELF", △ in OSDMenu MBR); PKG Catalog package `LAUNCHELF.pkg` (`PP.LAUNCHELF.LOCAL.WLER3Z`) | **Unmodified.** The standard (non-DS34) packed ELF is wrapped into the HDLoader KELF layout as `launcher/test/ppule/PATINFO.KELF` (`tools/launcher/prepare_ppule.py`); the PKG (`tools/pkgstore/make_pkg.py`) also carries `list.ico`/`del.ico` from the release's `APP_WLE-R3Z.psu`, and the catalog picture is that icon's texture. Replaces the older packed wLaunchELF build from the original install (journal §191). |
| [SQLite](https://www.sqlite.org/) | 2.8.17 | public domain | `sqlite-source-2_8_17.zip` | `/opt0/bn/usbgames/sqlite` | **Unmodified**, console shell built (`tools/usbgames/build_sqlite.sh`). |
| [FatFs](http://elm-chan.org/fsw/ff/) | R0.15 | BSD-1-Clause (FatFs license) | `ps2hdd-1.0-src.tar.gz` (`src/upcase.c`) | `ps2hdd` (`/usr/local/sbin/ps2hdd`) | **Unmodified** `ff_wtoupper()` from `source/ffunicode.c` (types only), used to build the exFAT up-case table exactly as FatFs `f_mkfs` does; the license notice is kept in the file. |

## Data files built into the release

| Data | Version | License | Source | Where | Changes |
|---|---|---|---|---|---|
| [GameDB-PS2](https://github.com/niemasd/GameDB-PS2) (serials, titles, publishers, genres, dates) | release `2026-07-16_20-23-50` | GPL-3.0 | `gamedb/PS2.data.tsv` | `/opt0/bn/usbgames/gamedb.tsv` | Derived data (`tools/gamedb/build_gamedb.py`): serial, title, developer, publisher, genre and date columns; serials normalised to `SLPS_732.31`; trailing dots and `N/A` removed from genres, `/` aligned; titles and publishers replaced with TitlesDB data where available; franchise columns added. `gamedb.tsv` is distributed under GPL-3.0. |
| TitlesDB_PS2 from the PSBBN Definitive archive | `12e93c9` (2026-10-29) | GPL-3.0 | `gamedb/TitlesDB_PS2.csv` | `gamedb.tsv` | English titles and publishers used unchanged. |
| [GameDB-PSX](https://github.com/niemasd/GameDB-PSX) + `TitlesDB_PS1.csv` | release `2026-01-21_05-53-27` / Definitive `12e93c9` | GPL-3.0 | `gamedb/PSX.data.tsv`, `TitlesDB_PS1.csv` | `/opt0/bn/ps1games/gamedb_ps1.tsv` | Derived PS1 database (`tools/gamedb/build_ps1_gamedb.py`) for `ps1games.sh`, distributed under GPL-3.0. |
| [Wikidata](https://www.wikidata.org/) series labels (P179) | query 2026-11-04 | CC0 | `gamedb/wikidata_ps2_series.tsv` | franchises in `gamedb.tsv` | Used for title matching. |
| Icon `APP_NHDDL_LST.ico` from the PSBBN Definitive archive | `12e93c9` | GPL-3.0 | `PSBBN-Definitive-Project/icons/ico/` | `PP.LAUNCHER` (`list.ico`, `del.ico`) | **Unmodified.** |
| Icons `APP_DEFAULT_LST.ico`, `APP_DEFAULT_DEL.ico` from the PSBBN Definitive archive | `12e93c9` | GPL-3.0 | `PSBBN-Definitive-Project/icons/ico/` | `tools/pkgstore/art/list.ico`, `del.ico` (default icons for `make_pkg.py` packages) | **Unmodified.** |

## Taken from the PSBBN Definitive archive
From the [PSBBN Definitive Project](https://github.com/CosmicScale/PSBBN-Definitive-Project) (CosmicScale, GPL-3.0) ReNavi takes only:
- **Translations** (by CosmicScale and the Definitive translators). `tools/build_lang_packs.py` builds minimal language packs from them; my own corrections are in `lang_packs/overrides/`. Distributed under GPL-3.0.
- `TitlesDB_PS2` / `TitlesDB_PS1` and three icons, listed in the data table above.

The Definitive installation scripts are not used. Other files that the Definitive archive also contains come from their original authors, not from Definitive: textures, menus, channel files and `BB.ELF` are Sony's (see [Sony content](#sony-content)); Neutrino comes from its author (table above); the PS2 Linux packages come from the PS2 Linux archive (below).

## PS2 Linux packages
Some applications were installed from the [PS2 Linux archive](https://ps2linux.no-ip.info/playstation2-linux.com/), a web archive of the former playstation2-linux.com site (Linux for PlayStation 2 / PS2 Linux Kit). They are not my work and are not modified.

| Package | Version | License | Where | Source |
|---|---|---|---|---|
| Eterm | 0.8.11-3 | BSD-style | `launcher/test/rpm/` | PS2 Linux mirror |
| gdb | 4.17-4 | GPL-2.0 | `launcher/test/rpm/` | PS2 Linux mirror |
| strace | 4.2-3 | BSD-style | `launcher/test/rpm/` | PS2 Linux mirror |
| sudo | 1.6.3p3-5 | BSD-style (sudo license) | `launcher/test/rpm/` | PS2 Linux mirror |
| openssl, openssh, openssh-server | 0.9.6b-18, 3.4p1-1 | OpenSSL/SSLeay, BSD | `launcher/hda3/root/refcount/` (installed by my installer) | PS2 Linux distribution |
| XFree86 `xterm` (+ `XTerm` app-defaults already present) | 3.3.6-1aEE | X11 (MIT) | `/usr/X11R6/bin/xterm` | **Unmodified.** The file belongs to the installed `XFree86` package but was missing on the console image; restored from the PS2 Linux `XFree86-3.3.6-1aEE` RPM. Used as the terminal for non-Japanese desktop languages. |
| VNC viewer (`vncviewer`, `vncpasswd`, `vncconnect`, `Vncviewer` app-defaults) | 3.3.3r2, mipsel build 1.0 | GPL-2.0 | `/usr/local/bin/`, `/usr/X11R6/lib/X11/app-defaults/` | **Unmodified** binaries from `vnc-3.3.3r2_mipsel_linux_1.0.tar` (PS2 Linux community build). GPL source: `sources/vnc-3.3.3r2_unixsrc.tgz` (AT&T Laboratories Cambridge Unix source distribution; taken from the NetBSD pkgsrc distfiles mirror, SHA-512 and size match pkgsrc `net/vnc/distinfo`). |
| GTK+ `libgdk-1.2.so.0` | 1.2.10 (PS2 Linux) | LGPL-2.0 | `/usr/lib/libgdk-1.2.so.0` | **Modified:** 3 instructions in `gdk_char_width_wc` (no abort in KOI8-R and other single-byte locales), applied by `tools/patch_libgdk_koi8.py` to the user's own copy. LGPL: the patch script is the modification; GTK+ 1.2.10 source is public. |
| XFree86-devel headers | 3.3.6-1aEE | X11 (MIT) | build time only (`skbd`, `xclick`) | Not installed and not shipped. |

**Recommended:** do not re-host these RPMs. Have the installer download them from the mirror (or ask the user to supply them), and list the mirror URL here. If they are bundled anyway, GPL packages (gdb) need their source RPMs alongside. Mirror: <https://ps2linux.no-ip.info/playstation2-linux.com/>.

## Online services used at run time
The console contacts these services while running. Nothing from them is bundled; data is fetched on the user's console. Each service has its own terms of use, and the release notes should name them.

| Service | Used by | What for | Data terms |
|---|---|---|---|
| [psbbn-art-database](https://github.com/CosmicScale/psbbn-art-database) (CosmicScale, via `raw.githubusercontent.com`) | `usbgames.sh` → `bnproxy -g` | game cover art for USB games | no license file in the repository, so covers are never bundled |
| [MusicBrainz](https://musicbrainz.org/) web service `/ws/2` | `musicinfo` | album/track names by CD Disc ID and TOC | core data CC0; API rate limits and User-Agent rules apply |
| [Cover Art Archive](https://coverartarchive.org/) | `musicinfo` | album cover art | images belong to their copyright holders; fetched for personal use only |
| `google.com`, `cloudflare.com` (HTTP `Date` header) | `rc.timesync` | setting the clock at boot | — |
| [psbbn.ru](https://psbbn.ru) channel server (community) | `top.xml` menu | online channels | community server, not mine |

Build-time sources (run on the PC, not on the console): GameDB-PS2 releases via the GitHub API, Wikidata SPARQL (`tools/gamedb/build_gamedb.py`).

## Not distributed with the build
- **psbbn-art-database** covers: downloaded on the console at run time (see above).

## My own code
Scripts and programs in `server/tools/` (except the items above) were written by me for this build. The PS2 Linux desktop programs that run on the console — `skbd` (on-screen keyboard toggled by the pad's Select button) and `xclick` (XTest helper) — together with their helper scripts are also packed as `sources/ps2linux-desktop-tools.tar.gz` (`tools/skbd/`, `tools/xclick/`, `patch_libgdk_koi8.py`, `build_desktop_lang.py`, `ps2_desktop.py`). They are licensed under GPL-3.0 (see `LICENSE`). Code that contains hdl-dump data (`tools/launcher/`) must be distributed under terms compatible with GPL-2.0.

`ps2hdd` (`tools/ps2hdd/`: APA/PFS/exFAT partitioning, `mkfs.pfs`, `fsck.pfs`, PFS and ext2/ext3 (`__linux.N`) expansion, `mkfs.exfat` for PS2 Linux) is my own code, packed as `sources/ps2hdd-1.0-src.tar.gz`. It contains no ps2sdk code: the APA and PFS on-disk formats and algorithms follow ps2sdk (`iop/hdd/libapa`, `libpfs`, `apa`, `fsck`, AFL-2.0) and the kernel's `Documentation/filesystems/ps2fs-format.md`, re-implemented in C89 for the PS2 Linux toolchain. The ext2/ext3 growth code follows the ext2 on-disk format; no e2fsprogs code is used. The only third-party code is FatFs `ff_wtoupper()` (see the table above).

`ember_boot` (`tools/ember_boot/`, built as `PP.LAUNCHER:/ember/launcher.elf`, source archive `sources/ember-boot-src.tar.gz`) is my unified Neutrino + Ember dispatcher; it embeds the `loader.elf` ELF loader from `OSDMenu/utils/loader/` (AFL-2.0) and loads IRX drivers dynamically from `PP.LAUNCHER:/neutrino/modules/`.

`bn_asap` (`tools/bn_asap/`, built as `/sbin/bn_asap` and `/opt0/bn/bn_asap`, source archive `sources/bn-asap-src.tar.gz`) is my standalone C89 boot splash replacement written from scratch against the PS2 Linux `/dev/ps2gs` and `/dev/ps2event` kernel interfaces (`ps2_gs_linux.h`), with procedural textures and vector geometry generated by `gen_assets.py`.

## Sony content
Everything that comes from Sony's original PSBBN — the navigator binaries (`bn`, `.bnx`, `player.so`, `osdboot`, `BB.ELF`), textures, menu and channel files, and the ISP icons in `opt0/bn/script/texture/PSP/` recovered from old PSBBN hard disks — is not part of this repository and is not covered by its license. It exists only inside the disk image on the Internet Archive, which is published as a preservation build, as is and free of charge, and will be removed at the request of the rights holder. My changes to Sony files are made by patch scripts in `tools/` (see `MANIFEST.md`) or by rebuilding `bn` from `open-bn`.
