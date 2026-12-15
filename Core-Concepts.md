# How style choices interact

[English](https://github.com/ncepuee/TableView/wiki/Core-Concepts) · [简体中文](https://github.com/ncepuee/TableView/wiki/Core-Concepts-ZH) · [Home](https://github.com/ncepuee/TableView/wiki/Home) · [Table View](https://github.com/ncepuee/TableView) · [Releases](https://github.com/ncepuee/TableView/releases/latest)

## Decide which style wins

| Situation | Result |
| --- | --- |
| Formatting is paused or this note is excluded | The theme handles presentation. |
| Apply to every table is on | The note default temporarily takes precedence. |
| A table has an explicit display choice | That table keeps its choice. |
| A table follows its note | The note default applies, then the global setting. |

**Auto** clears a local line choice. **Follow note** clears the table's display override. **Follow global** clears the note's display override. A single or double rule button enables academic display.

## Table identity

Display choices use the vault-relative path, normalized header and occurrence among matching headers. Alignments use the path and table number. Use unique numbers and renumber with the pencil to transfer a saved alignment. Recheck settings after moving a note or reordering tables with identical headers.

---

[All pages](https://github.com/ncepuee/TableView/wiki/Home) · [Report an issue](https://github.com/ncepuee/TableView/issues/new/choose) · [MIT](https://github.com/ncepuee/TableView/blob/main/LICENSE)
