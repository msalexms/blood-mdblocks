<p align="center"><img src=".github/header.svg" alt="blood-mdblocks: Markdown as a flat list of blocks to draw" width="100%"></p>

# blood-mdblocks

[![CI](https://github.com/msalexms/blood-mdblocks/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-mdblocks/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-mdblocks?color=d3202f)](https://github.com/msalexms/blood-mdblocks/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-mdblocks.svg)](https://bloodpkg.org/pkg/msalexms/blood-mdblocks/)

**Markdown as a flat list of blocks, for Blood programs that draw it themselves.**

`parse` turns a document into items from top to bottom: a paragraph, a heading, a row of a table, a piece of code, a picture. What is around them (lists, quotes, folds) is already worked out as a margin, a marker and bars, so a window or a terminal only has to lay out the items it shows. The CommonMark and GFM parsing is that of Blood's own `md` package; this library adds what documents have besides, and the shape that a view needs. It does no I/O.

## Features

- One flat list: scrolling a long document means laying out only the visible items.
- Styled text as runs over one string, with their links.
- Every item says where it is in the source, and `toggle_task` ticks a box there.
- Front matter, footnotes, GitHub alerts, `$math$` as its source, definition lists, `:rocket:` names and `{#ids}`.
- The HTML that readmes use: centred parts, pictures with a width, `<kbd>`, `<sub>`, `<details>` and more.
- Ids of headings as GitHub makes them, to follow links inside the document.
- It never fails: what it doesn't understand stays as text.

## Install

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.1.3`](https://github.com/msalexms/blood-mdblocks/tree/v0.1.3); with Blood 0.0.19, [`v0.1.2`](https://github.com/msalexms/blood-mdblocks/tree/v0.1.2). Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep { name: "mdblocks", source: .Git { url: "https://github.com/msalexms/blood-mdblocks", tag: "v0.1.4" } }
]
```

Then run `blood pkg lock`.

## Quick start

```blood
/// `source` as plain text, with its margins.
fn plain(source: str) -> str {
    let out = ""
    let doc = mdblocks.parse(source)
    for item in doc.items {
        out.push(std.text.repeat("  ", item.indent.to_u64()))
        if item.marker is .Text { text } { out.push("$text ") }
        match item.kind {
            .Text { inline, .. } => out.push(inline.text)
            .Code { text, .. } => out.push(text)
            .Row { cells, .. } => { for cell in cells { out.push("${cell.text}\t") } }
            .Picture { alt, .. } => out.push("[$alt]")
            .Rule => out.push("---")
        }
        out.push("\n")
    }
    out
}
```

## Guide

### Items

`indent` and `gap` are the left margin and the space above, in ems: multiply them by the size of your text. `marker` goes in the margin, at the left of the first line. Each `Bar` is the line at the left of a quote; items in a row with the same `quote` share one, and its `tint` says whether it is an alert.

### Text

`Inline.text` is the whole text. Each `Run` goes from the end of the one before to its own `end`, with its style as bits (`BOLD`, `ITALIC`, `CODE`, `LINK`...) and the number of its link, which starts at 1. Bare web addresses are links too. A `\n` inside is a line break to keep.

### Tables

Rows are items, so a long table scrolls as the rest. `Doc.tables` has the alignment of the columns, and their longest text and word, which is enough to choose the widths without looking at every row.

### Links and folds

`find_anchor("#some-heading")` gives the item that a link inside the document goes to. An item with `opens` is the title of a `<details>`: change `folds[n].open` when it is clicked. `is_hidden` says which items not to show, and `reveal` opens what is around one.

### Pictures

A picture of the disk is an item, with its address as written. One on the web is shown as a link instead, because fetching it tells its server who is reading.

## API

| API | What it does |
| --- | --- |
| `parse(source)` | The `Doc`: `items`, `tables`, `folds` and `anchors` |
| `Item` | `kind`, `indent`, `gap`, `marker`, `bars`, `centred`, `fold`, `opens`, `src` |
| `Kind` | `Text`, `Code`, `Row`, `Picture` or `Rule` |
| `Inline`, `Run` | Text with its styles and links |
| `Marker` | `None`, `Text { text }` or `Task { done, at }` |
| `Doc.is_hidden(i)`, `Doc.reveal(i)` | Whether an item is in a closed fold, and opening those around it |
| `Doc.find_anchor(name)` | The item of a heading, a note (`fn:name`) or an HTML id |
| `Doc.item_at(byte)` | The item that shows a place of the source |
| `toggle_task(source, at)` | The source with that box ticked or cleared |
| `slug(title)`, `find_url(text)`, `percent_decode(text)`, `is_web(url)` | The small parts, on their own |

## Platforms

Linux and Windows; it is plain Blood. CI tests it on Linux.

## Limits

- Footnotes are shown at the end, wherever they were written.
- Math is not laid out: its source is given, marked as `MATH`.
- Unknown HTML tags are dropped and their text stays; HTML tables become text.
- Code comes in parts of 400 lines.

## Development

```sh
blood test
```

## Related

- [blood-highlight](https://github.com/msalexms/blood-highlight): colours for the code inside.
- [blood-textcodec](https://github.com/msalexms/blood-textcodec): reads documents in other encodings.

## Licence

MIT, see [LICENSE](LICENSE).
