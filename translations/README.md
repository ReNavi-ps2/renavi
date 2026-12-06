# Translating ReNavi

ReNavi ships the PlayStation BB Navigator in 11 languages: English, Japanese, French, German,
Spanish, Italian, Portuguese (Brazil), Russian, Ukrainian, Hungarian and Chinese (Simplified).
Most texts come from the translators of the [PSBBN Definitive Project](https://github.com/CosmicScale/PSBBN-Definitive-Project);
ReNavi adds its own menus and screens on top. This kit lets you fix an existing language or
start a new one, without any tools beyond a spreadsheet or a text editor.

Before you start, say hello in [Discussions → Translations](https://github.com/ReNavi-ps2/renavi/discussions/categories/translations),
so two people don't translate the same language at once.

## What is in the kit

`renavi-translation-kit[-<code>]-<date>.zip`:

| File | What it is |
| --- | --- |
| `strings.tsv` | Every translatable string in one table (UTF-8, tab-separated). **This is what you edit.** |
| `base_en/` | The English XML files in their original layout (`script/…`), for context and for people who prefer editing XML. |
| `<code>/` | Only in a kit made for an existing language: that language's current XML files. |
| `README.md` | This file. |

Columns of `strings.tsv`:

- `file` — where the string lives: an XML path (`script/game/game.xml`), `table:<name>` (ReNavi's own
  strings: main menu, Game channel tabs, language names, …) or `desktop` (PS2 Linux desktop menus).
- `key` — the element and attribute (`TEXT#msggame_title.value`, `menu#optmenu1/item[2].value`,
  `TEXTAREA#textvalue/LINE[3].text`). Never change it; it is how your text finds its place.
- `en` — English text.
- `<code>` or `translation` — **your text**. In a kit for an existing language it already holds the current translation.
- `status` — `missing` (no translation yet) or `same` (identical to English: check it).
- `max_bytes` — hard limit in UTF-8 bytes, where one exists (Cyrillic and accented letters take 2 bytes, CJK 3).
- `note` — hints. A string used in several files appears once (`same key in N more files`);
  your translation goes to all of them. `feega service (closed): low priority` marks screens of a
  Sony online service that no longer exists.

What is translated where:

| Area | Files |
| --- | --- |
| Main menu | `table:top/labels.tsv` (the key is the Russian working label) |
| Channels and screens | `script/game`, `music`, `movie`, `photo`, `mailer`, `utility`, `system`, `help`, `edclient` |
| PlayStation BB Guide | `script/guide/**` (the largest part, ~1700 strings) |
| FEEGA guide | `script/feegaguide/**` |
| ReNavi screens | `script/utility/sysconf.xml`, `fileshare.xml`, `table:game_favorites.tsv`, `table:netconf_linux.tsv`, `table:strings.tsv` |
| Language names | `table:sysconf_languages.tsv` (how each language is called in *your* language) |
| Your credit | `table:credits.tsv` (one line shown in *About PlayStation BB Navigator*) |
| PS2 Linux desktop | `desktop` (optional) |

Not in the kit: pictures with text (some guide images, mail textures, the on-screen keyboard help) and
fonts. They are Sony artwork edited by the Definitive team; if a picture needs translating, tell us in Discussions.

## How to translate

**Spreadsheet (recommended).** Open `strings.tsv` in LibreOffice Calc, Google Sheets or Excel
(UTF-8, separator: tab, string delimiter: `"`). Fill the translation column, leave every other
column as it is, then save/download as **tab-separated values, UTF-8**. Rows you leave empty keep
the current text. You may sort, filter or hide rows; do not delete columns or change `file` and `key`.

**XML.** Copy `base_en/` (or `<code>/`), translate only the text between quotes in `value="…"`,
`label="…"`, `circle/cross/triangle/square="…"`, `close="…"` and inside `<LINE>…</LINE>` /
`<TEXT>…</TEXT>`. Keep the file names, the folder layout and UTF-8 encoding. The table rows
(`table:` and `desktop`) still have to be done in `strings.tsv`.

## Rules

1. Keep ids, keys, tags and attribute names unchanged. Do not add or remove `<LINE>` elements.
2. Keep placeholders exactly as they are, in the same number: `%s`, `%d`, `%02d`, `%ERRORNO`,
   `%VER`, `$FEEGA`, and guide markup like `@@FONT size=…@@`, `@@IMG …@@`, `@@ACTION …@@`.
3. `\n` (backslash + n) is a line break on screen. You may move it to wrap your text, but keep the
   text short enough for the box. `¶` in `strings.tsv` marks a real line break inside a text block: keep it.
4. In XML, write `&` as `&amp;`, `<` as `&lt;`; inside `"…"` write `"` as `&quot;`. In `strings.tsv` just type the characters.
5. Respect `max_bytes`. Elsewhere there is no hard limit, but space is fixed: menu items, tabs and
   buttons should be about as long as the English text; dialog texts may be up to ~20 % longer.
6. The button glyphs `○` `×` `△` `□` stay as they are. Product and brand names (PlayStation, Neutrino,
   MMCE, USB, FTP, PS2 Linux) stay untranslated.

## Characters and fonts

The menu font covers the characters of the current languages: English, French, German, Spanish,
Italian, Portuguese (Western European accents), Russian and Japanese. Ukrainian, Hungarian and
Simplified Chinese use their own font. Anything else — e.g. Hungarian `ő ű` in the default font, Polish
`ł ś ż`, Czech `ř ě`, Turkish `ğ ş`, Ukrainian `ї є ґ` — needs an extra TrueType font for the language;
we add it when we build the pack, just say which letters you use. Not possible at the moment: Korean
(no Hangul font tested), right-to-left scripts (Arabic, Hebrew) and scripts that need shaping (Thai, Indic).

The PS2 Linux desktop (`desktop` rows) uses old X11 fonts: Latin-1 (Western European) or Cyrillic KOI8-R only.

## Testing

- **No console:** just send the files. We build a test pack and post screenshots from PCSX2.
- **PCSX2:** ReNavi runs in PCSX2 from an HDD image with your own PS2 BIOS. Switch the language in
  *System Configuration → Language*; it takes effect after a restart. We can send you a test pack for your image.
- **Console:** we send you a test pack (`language-pak-<code>.tar.gz`) with install instructions.

Check especially: text that runs out of its box, `?` or empty squares instead of letters, menus
that look empty (a broken placeholder or XML quote).

## Submitting

- Open a [Translation issue](https://github.com/ReNavi-ps2/renavi/issues/new?template=translation.yml):
  language and code, fixes or new language, your `strings.tsv` (or a zip of your XML folder) attached
  or linked, the kit date you started from, how you tested, and the name for the credits.
- Or open a pull request against `ReNavi-ps2/renavi` adding your file under `translations/<code>/`.
- Partial work is welcome: corrections of a few strings can be listed in the issue as `key` + new text.
- Questions and coordination: [Discussions → Translations](https://github.com/ReNavi-ps2/renavi/discussions/categories/translations).

## Credits and licence

Every language pack shows its translators in *About PlayStation BB Navigator* (`table:credits.tsv`),
and they are listed in the release notes. Use the name or nickname you want to be shown; no e-mail
addresses. Existing Definitive translations keep their original authors; when you correct a language,
your name is added next to theirs.

The translations and language packs are licensed under **GPL-3.0**. By submitting you agree that your
translation is distributed with ReNavi under the GPL-3.0 licence.

## For maintainers

```sh
python3 tools/build_lang_packs.py                      # packs are the source of the kit
python3 tools/make_translation_kit.py [--lang rus]     # -> release/translations/*.zip
python3 tools/make_translation_kit.py --import strings.tsv|DIR --lang rus
```

The import writes to `release/translations/import-<code>/` and never touches `lang_packs/`:
`overrides/<code>/…xml` → copy to `lang_packs/overrides/<code>/`; `tables/*.tsv` → full copies of the
`lang_packs` tables with the language column/row → diff and copy; `sysconf.xml`, `bn_poweroff.xml`,
`boot_elf.xml` changes go to `tables/sysconf_custom.tsv`; `desktop/<code>.tsv` → `lang_packs/desktop/`
then `tools/build_desktop_lang.py`. `REPORT.txt` lists placeholder mismatches, byte-limit violations and
files that are generated by other tools (`fileshare.xml`, the six 2008 guide files) — port those
changes into the generator. Then run `build_top_xml.py`, `patch_game_favorites.py --lang-packs`,
`patch_netconf.py --xml lang_packs/overrides`, `build_lang_packs.py`.

A new language additionally needs: a language id (Sony ids 6 `dut`, 9 `kor`; extended ids 14+ with
`CNF_LANG_COUNT` raised in open-bn `src/app/syscnf.cpp`),
an entry in `rc.bnlang` and `sysconf_languages.tsv`, `DERIVED` (base `eng`) in `build_lang_packs.py`,
a font if the default one lacks letters, and columns/rows in all `lang_packs/*.tsv`.

What the kit contains: text only — XML of the built `eng` pack (Definitive English + ReNavi files) and
ReNavi's own tables. Never in a kit: the `jpn` pack and `Backup_032orig_*` (Sony's Japanese), images,
textures, fonts, binaries, PS2 Linux files, and no Japanese text at all: strings that are still Japanese in
the English base (feega screens) are left out of `strings.tsv` and blanked in `base_en/`, Japanese XML
comments are removed (kana/kanji count in the zip must be 0; `・` and `【】` stay as English typography).
