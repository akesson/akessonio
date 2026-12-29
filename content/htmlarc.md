+++
title = "Parse once: a memory-mapped DOM in Rust"
date = 2026-12-29
description = "htmlarc stores parsed HTML in one memory-mapped file, so a new CSS query doesn't parse anything. How the format works, and what it measures against scraper."
[extra]
responsive_tables = true
+++

*I wrote htmlarc a long time ago as part of another project, and recently dusted it off
with the help of AI. This article is written with AI help too.*

[htmlarc](https://github.com/akesson/htmlarc) is a Rust library that packs a corpus of
HTML into one file of pre-parsed DOMs. Finding every link to a PDF in 833,000 Common Crawl
pages takes 12 seconds. With [scraper](https://crates.io/crates/scraper) it takes 91
seconds on the same 14 cores.

Most of that gap is parsing. scraper has to parse the pages again for each new question,
and htmlarc doesn't. Building the archive takes about 2 minutes, so htmlarc is ahead from
the second question. If you only have one, use scraper.

## Why I built it

htmlarc started inside Polyglot, a multilingual dictionary I built partly on Wiktionary's
HTML dumps. At first I kept one file per page, and that was very slow. I archived Polyglot
and kept this part.

You run into the same problem whenever you have to choose what to extract before you
parse. When you think of a new question afterwards, you start over. An archive of parsed
pages can answer questions you hadn't thought of when you built it.

## Using it

```sh
cargo add htmlarc-archive htmlarc-dom
```

Write an archive, then query it:

```rust
use htmlarc_archive::{ArchiveWriter, MmapArchive};
use htmlarc_dom::{css::parse_css, prelude::*};

// Parse once
let mut writer = ArchiveWriter::create("pages.htmlarc")?;
for (key, html) in pages {
    writer.push(key, HtmlDoc::parse(&html)?)?;
}
writer.finish()?;

// Query as often as you like
let archive = MmapArchive::open("pages.htmlarc")?;
let mut links = parse_css("a[href]")?;
for i in 0..archive.len() {
    let doc = archive.doc(i);
    for a in doc.root().select(&mut links) {
        println!("{}: {:?}", doc.key(), a.get_attribute("href"));
    }
}
```

`MmapArchive` is `Sync`, so threads can share one. With rayon, counting on all cores is:

```rust
let n: usize = (0..archive.len())
    .into_par_iter()
    .map_init(
        || parse_css("a[href]").unwrap(),
        |links, i| archive.doc(i).root().select(links).count(),
    )
    .sum();
```

## A DOM without pointers

A DOM is normally a tree of pointers, which mean nothing once you write them to disk.
htmlarc stores each document as a flat array of fixed-size node records that refer to
each other by index:

```text
tag                     1 byte
parent, prev, next      2 bytes each
first child, last child 2 bytes each
classes, attributes     2 bytes each
                       15 bytes per node
```

Documents with more than about 59,000 nodes use 3-byte links, which makes a record 20
bytes. Tag, class and attribute names live once in side tables. A query looks up its class
names there first, and after that, matching a node only compares integers.

The array means the same thing on disk as in memory. Opening an archive maps the file, and
queries read the records in place through [rkyv](https://rkyv.org). No step turns bytes
into nodes first.

Text is stored separately, compressed with zstd in blocks of about 16 KiB. A block is
decompressed only when a query reads it, so counting links never touches the text.

## What's in this crawl?

`htmlarc probe`, part of the command-line tool, shows how the pages in a corpus are
built. You pick elements with CSS selectors, and it merges the matching structure of all
documents into one tree. Here are the nested tables in one Common Crawl file from 2024,
34,464 pages:

```console
$ htmlarc probe crawl.htmlarc -p 'table => CssTerse'
ᵃtable²⁵²⁹⁸
  ᵇtable⁷⁴³⁵
    ᶜtable⁴¹⁰⁶
      ᵈtable²⁸⁶²
        ᵉtable²⁷⁴³
          ᶠtable¹¹⁴⁹
            ᵍtable⁴⁵⁸
              ʰtable⁸⁶⁵
                ⁱtable²²³
                  ʲtable²³³
                    ᵏtable⁶³
                      ˡtable⁶¹
                        ᵐtable¹⁸
```

The letter is the depth and the number is the count. Some pages still nest tables 13 levels
deep. With `@words` after the format, probe also lists the documents behind each line, and
those 18 innermost tables come from three pages.

You can also ask about how elements combine. A form that submits with GET puts its fields
in the URL, which is a bad place for a password:

```console
$ htmlarc probe crawl.htmlarc \
    -p 'form[method="get"], input[type="password"] => CssTerse'
ᵃinput⁵⁰⁵⁸
ᵃform²⁷⁵⁴²
  ᵇform¹³
  ᵇinput¹⁷
```

17 password fields sit inside a GET form. Some of those pages may submit with a script
instead, but it's a short list to check. The query also found 13 GET forms inside another
GET form, which HTML doesn't allow. Forms without a `method` use GET too, and this
selector doesn't count them.

Each query takes a fraction of a second once the archive is in the file cache.

## How it performs

I measured htmlarc against scraper 0.29, which parses with html5ever, on an Apple M4 Pro
with 14 cores and 48 GB of RAM. Both used every core.

### 833,000 pages from disk

These are 24 Common Crawl files. scraper reads the `.warc.gz` files, and htmlarc 0.2.2
reads an archive built from them. Nothing was in memory beforehand.

<!-- table: 42rem -->

| Question | scraper | htmlarc | speedup |
|---|---:|---:|---:|
| Find links to PDFs | 91 s | 12 s | 8× |
| Find all links | 90 s | 13 s | 7× |
| Count images without alt text | 86 s | 11 s | 8× |

Building the archive takes 2 minutes and 4 seconds, once. It takes up 67 GB, against 28 GB
for the compressed crawl files, so it doesn't fit in memory and every question reads it from
disk. Most of those 11 to 13 seconds are spent waiting for the disk.

To get these times, call `archive.prefetch(range)` for each batch of pages before you query
it. That tells the operating system what to read next.

The times are means of two runs. I measured scraper the day before htmlarc.

### 5,000 pages in memory

This is what's left when the disk isn't involved. Each task runs three selectors:
`a[href]`, `h1, h2, h3` and `table tr td:first-child`. The times are for 417 MB of HTML from
Common Crawl, with htmlarc 0.2.1. The last column is the speedup on 9,567 small Wiktionary
pages, 52 MB.

<!-- table: 54rem -->

| Task | scraper | htmlarc | speedup | on Wiktionary |
|---|---:|---:|---:|---:|
| Extract | 313 ms | 18.9 ms | 17× | 12× |
| Count | 316 ms | 5.6 ms | 56× | 27× |
| Count, scraper's trees in memory | 19.8 ms | 5.6 ms | 3.5× | 2.0× |

Building the archive takes 1.97 seconds on one core. Against scraper on all 14 cores, you
earn that back after about seven questions.

Keeping every scraper tree in memory is the fastest way to use scraper here, but the
process peaked at 3.2 GB, including 0.4 GB for the HTML. The htmlarc process peaked at
0.2 GB, and the archive is still there after a restart.

Read the tables with these in mind:

- **The allocator matters to scraper.** The second table uses the system allocator. With
  mimalloc on both sides, scraper's count drops to 284 ms and the speedup to 52×. The first
  table uses mimalloc for both.
- **The parsers don't return identical results.** On the 5,000 Common Crawl pages the match
  counts differ by up to 0.5%, and on Wiktionary they match exactly. On the 833,000 pages the
  link counts agree within 0.1%, but scraper finds 5% fewer images without alt text.
- **An archive isn't always smaller than plain HTML.** The 5,000 Common Crawl pages shrink
  from 417 to 277 MB. Wiktionary grows from 52 to 69 MB.

The scripts and raw timings are in the repo, for the
[large corpus](https://github.com/akesson/htmlarc/tree/main/benchmarks/crawl) and the
[small one](https://github.com/akesson/htmlarc/tree/main/benchmarks/rust-compare).

## Try it

```sh
cargo install htmlarc --locked
htmlarc pack ./pages -o pages.htmlarc
```

It needs Rust 1.96 and a C compiler, because zstd is C. The
[README](https://github.com/akesson/htmlarc) also covers `htmlarc-convert`, which builds
archives from Common Crawl WARC files and Kiwix ZIM files. If you work in Python, there are
bindings on PyPI that return Arrow tables.

htmlarc is licensed under the AGPL, with a
[commercial license](https://github.com/akesson/htmlarc/blob/main/COMMERCIAL.md) for
closed-source products and hosted services. There is no free support or roadmap. I'm
available for paid work on it.
