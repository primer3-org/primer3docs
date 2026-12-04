# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

The single source of truth for Primer3 tag documentation. Hand-edited XML files are turned by a Perl script into the manual and help pages that ship in the sibling Primer3 projects. Never edit the generated HTML/JSON by hand. Edit the XML and regenerate.

## Commands

Requires Perl with `XML::LibXML` (`cpanm XML::LibXML`, or `libxml2-dev` and CPAN).

```sh
./create_tag_files_and_docs.pl   # writes everything into script_output/ (gitignored)
./check_tags_and_doc.pl          # compares documented tags against ../read_boulder.c
```

There are no tests. To check a change, regenerate and diff `script_output/` against the copies currently in the consumer repos (see below). `check_tags_and_doc.pl` reads `../read_boulder.c` relative to the working directory. Run it from a copy placed inside primer3's `src/`, or adjust the path: in this workspace the file is at `../primer3core/src/read_boulder.c`. It prints "Tag not read by Primer3" and "Tag missing in Docs" mismatches.

## Sources → outputs

Inputs (all must have root element `primer3Doc` and match `primer3_doc_schema.xsd`; the generator validates each file against it and stops on the first error):
- `primer3_input_tags.xml`: input tags (`<tag>` with `tagName`, optional `oldTag`/`oldTagName`+`version`, `dataType`, `default`, `description`). The comment at the top of the file shows a template tag.
- `primer3_output_tags.xml`: output tags (uses `optional` = `Y` to mark with `(*)`).
- `primer3_command_line.xml`: `primer3_core` command-line flags.
- `primer3plus_tags.xml`: Primer3Plus-only `P3P_*` tags.
- `primer3_textblocks.xml`: prose chapters (`<textBlock>` with `id`, `head`, `text`), stored alphabetically by id.

Outputs in `script_output/` and where they are copied:
- `primer3_manual.htm` → primer3core `src/primer3_manual.htm`
- `manual.html` (Jekyll front matter, no header/footer) → primer3homepage
- `primer3web_help.htm` → primer3web
- `primer3plusHelp.html` → primer3plus `client/src/`
- `default_settings.json` → primer3plus `server/settings_files/`
- `tag_definitions.xml`, `tags_list.txt`: helper lists (tag arrays, old→new tag map, defaults)

## How the generator works (create_tag_files_and_docs.pl)

- **Version and title strings** (`$scriptP3Version`, P3Plus/P3Web titles, `$scriptP3Years`) are hard-coded in the block at the top of the script. Update them for each release.
- **Chapter order** for each output is set by the arrays `@textblocksOrder` (manual), `@textblocksPrimer3WebHelp` and `@textblocksPrimer3PlusHelp`. A new textblock appears only after its id is added to the relevant array. Textblocks with an empty `head` get no chapter number or TOC entry.
- **Tag sections are injected after specific textblock ids**: `commandLineTags` (CLI flags), `sequenceTags` (`SEQUENCE_*` table and descriptions), `globalTags` (`PRIMER_*`), `programTags` (`P3_*`), `p3pTags` (`P3P_*`, Primer3Plus only), `outputTags` (all output tags). Input tags are routed to a section **by name prefix**, so the prefix decides where a new tag is documented.
- **Markup in descriptions/text** (inside CDATA): `<p3t>TAG</p3t>` becomes an anchor link to that tag, `<link>url</link>` becomes an external link, and `<br />` becomes `<br>`. Every tag heading is an anchor named after the tag.
- **Primer3Plus defaults differ from Primer3 defaults.** `changeP3PSettings()` overwrites the `default` of selected input tags (the `%upVal` hash) in memory. It runs *after* the manual, web help and tags_list are generated and *before* the Primer3Plus help and `default_settings.json`, so the call order in the main section matters. Keep only real differences in `%upVal` (not values that equal the Primer3 default or differ only in notation). When you change `%upVal`, also update the two lists in the `differencePrimer3vsPrimer3Plus` textblock by hand; they use the order and values that the script prints.
- `default_settings.json` maps each tag to `[default, dataType]` ("empty" and "not set" become ""), adds an old→new tag `replace` map, and appends the hard-coded server settings/mispriming library list from `attach_to_p3p_json()`. Double quotes in `default`/`dataType` are stripped, and the script prints a warning when it does this.
- Each of the three HTML outputs repeats the same assembly loop (manual, Primer3Web, Primer3Plus). A change to how sections render usually has to be made in all three functions.

## Conventions

- Refer to other chapters by their title (for example `see "GENERAL THOUGHTS ON PRIMER BINDING"`), never by number: the three HTML outputs contain different chapters, so the numbers differ.
- Tag names are part of Primer3's I/O format and other tools parse them. When renaming a tag, keep the old name as an `<oldTag>` entry with the version it was retired in, so the `replace` map and the migration docs stay correct.
- The README mentions `primer3_tag_definitions.xml` and a `reference_docs/` folder. Neither exists; the input tag file is `primer3_input_tags.xml`.
