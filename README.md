# book

`book` sets a book: chapters and parts, the opening pages, a running head, and the cover, also as one sheet for the printer of a
paperback. Where a book says nothing it looks as one of LaTeX's class `book` does.

```text
\usepackage{book}
```

It comes with texish. A project with a manifest names it, with the version that it is set with:

```sh
texish add book
```

It loads [`document`](https://github.com/texish/texish/blob/v0.0.5/docs/reference/packages/document.md), so sections, lists, figures, tables, quotations, notes, the index and all else on that page are written in
the same way. This page has what a book adds and what it changes.

- [A small book](#a-small-book)
- [What is different from `document`](#what-is-different-from-document)
- [Front matter, main matter, back matter](#front-matter-main-matter-back-matter)
- [Chapters](#chapters)
- [Appendices](#appendices)
- [Parts](#parts)
- [The opening pages](#the-opening-pages)
- [Epigraphs](#epigraphs)
- [The contents and the lists](#the-contents-and-the-lists)
- [The running head and the page number](#the-running-head-and-the-page-number)
- [The size of the page](#the-size-of-the-page)
- [Covers](#covers)
- [The cover on one sheet](#the-cover-on-one-sheet)
- [Settings and styles](#settings-and-styles)
- [Messages](#messages)
- [What it does not do](#what-it-does-not-do)

## A small book

```texish
\usepackage{book}

\title{The Beach at Low Water}
\author{Ann Lee}
\date{2026}

\frontmatter
\maketitle
\copyrightpage{Copyright © 2026 Ann Lee

All rights reserved.}
\tableofcontents

\chapter{Preface}
This book began as a list.

\mainmatter
\chapter{The Walk}\label{walk}
\section{Morning}
We set out at first light.

\chapter{What We Found}
In \autoref{walk} we were still dry.

\backmatter
\chapter{Sources}
The harbor library.
```

This gives a title page, the copyright page on the back of it, the contents, a preface without a number, two numbered chapters and a last chapter
without a number. The front matter has the page numbers i, ii, iii; the numbers begin again at 1 with "The Walk". Every chapter opens on a right-hand
page, and an empty page is put before it where that needs one.

A book of several files has a main file with the lines above and `\input{walk}` in place of each chapter.

## What is different from `document`

- Chapters stand above the sections, and parts above the chapters.
- Sections, figures, tables, listings and equations are numbered within the chapter: Section 1.2, Figure 1.1. In a chapter without a number they
  are counted without one before them, and its sections have no numbers.
- Numbers go down to the subsection, 1.1.1, and so do the contents. `\setcounter{secnumdepth}{3}` and `\setcounter{tocdepth}{3}` have the
  subsubsections too. A chapter is level 0 and a part -1.
- The document is printed on both sides: the margins change sides, and the outer one is the wider. `\geometry{twoside=false}` makes it
  one-sided.
- The pages of a book of two sides are filled to the foot, so that the two you see at once end level: the spaces around headings, formulas and
  lists stretch, and those between paragraphs a little. A page that ends early, as the last of a chapter, is not stretched. `\raggedbottom` after the
  package has every page end where its text does, as those of a one-sided book do, where `\flushbottom` fills them.
- There is a running head, with the page number at its outer edge.
- `\maketitle` gives the title a page of its own.
- A `\marginpar` is as wide as the outer margin has room for, from 50 to 125 points.
- The contents, the lists of figures and tables, the bibliography, the glossary and the index each begin a chapter.
- The list of works is called "Bibliography", and web addresses have the color of the text.

## Front matter, main matter, back matter

```text
\frontmatter
\mainmatter
\backmatter
```

| Command | Page numbers | Chapters |
|---|---|---|
| `\frontmatter` | i, ii, iii, from i | without numbers |
| `\mainmatter` | 1, 2, 3, from 1 | numbered |
| `\backmatter` | go on | without numbers |

Each begins a new page. They are not needed: a book without them has numbered chapters and pages from 1.

## Chapters

```text
\chapter{title}
\chapter[short title]{title}
\chapter*{title}
\chapter*[contents]{title}
```

Begins a chapter on a new right-hand page, with "Chapter 1" and the title under it.

- The **short title** is for the contents, the running head and the outline of the PDF.
- With a **star** the chapter has no number and is not in the contents. `contents` puts it there. It is in the outline always.

In the front and the back matter `\chapter` has no number and is in the contents.

```texish
\chapter*[contents]{Before We Begin}
A chapter of the main matter without a number.
\chapter[Sand]{Sand, and What Lies under It}
\section{Grains}
This is Section 1.1.
```

`\set chapterside {any}` has chapters open on the next page, whichever side it is:

```texish
\set chapterside {any}
\chapter{The Walk}
Text.
\chapter{What We Found}
This is on page 2.
```

A design of your own is a `\chapterlayout`. It is given the number, which is empty where the chapter has none, and the title:

```texish
\renewcommand{\chapterlayout}[num, title]{
  \rightline{\inplace\chapterstyle\if {given(num)}\inplace\chapternumberstyle\num\fi}
  \vspace{4pt}
  \hrule
  \vspace{10pt}
  \leftpar{\inplace\chapterstyle\title}
}
\chapter{The Walk}
Text.
```

## Appendices

```text
\appendix
```

The chapters after it are Appendix A, Appendix B, and their sections A.1, A.2.

```texish
\chapter{The Walk}
See \autoref{tables}.
\appendix
\chapter{Tables of the Tide}\label{tables}
\section{May}
Text.
```

`\backmatter` may follow for the chapters without numbers.

## Parts

```text
\part{title}
\part[short title]{title}
\part*{title}
```

A part is a page with "Part I" and its title. Chapters go on being numbered through all parts. `\part*` has no number and is not in the contents.

```texish
\tableofcontents
\part{The Sea}
\chapter{Tides}
Text.
\part{The Shore}
\chapter{Sand}
This is Chapter 2.
```

## The opening pages

Write them in this order, between `\frontmatter` and the contents. Each can be left out. None has a running head or a page number, though all of
them are counted.

| Command | What it makes |
|---|---|
| `\halftitle` | a right-hand page with the title alone. `\set halftitlesubtitle {1}` adds the subtitle |
| `\maketitle` | the title page, with what `\title`, `\subtitle`, `\author` and `\date` say |
| `\copyrightpage{text}` | the back of the title page, with small text at its foot |
| `\dedication{text}` | a right-hand page with centered text in italics |

A page of your own begins with `\openpage`, which ends the page and goes on at the next right-hand one, as a chapter does. In a book that
is not two-sided it goes on at the next page.

```texish
\title{The Beach at Low Water}
\subtitle{Nine mornings}
\author{Ann Lee}
\frontmatter
\halftitle
\maketitle
\copyrightpage{
Copyright © 2026 Ann Lee

First edition
}
\dedication{For the harbor master}
\tableofcontents
\mainmatter
\chapter{The Walk}
Text.
```

## Epigraphs

```text
\epigraph{text}{source}
```

Written after a `\chapter`, it sets a quotation at the right over the text, and under it the source after a dash. With an empty source there is no dash.

```texish
\chapter{Tides}
\epigraph{Time and tide wait for no man.}{Old saying}
The sea comes and goes.
```

## The contents and the lists

`\tableofcontents`, `\listoffigures`, `\listoftables`, `\listoflistings` and `\printindex` are those of [`document`](https://github.com/texish/texish/blob/v0.0.5/docs/reference/packages/document.md#the-table-of-contents), and each is a
chapter. The bibliography, the glossary and the index are in the contents; the contents and the lists of figures, tables and listings are not.

In a book with parts, the appendices and the back matter are set off from the last part by a space.

## The running head and the page number

A page on which a chapter or a part opens has no running head, and its number in the middle of the foot. On the others the number is at the outer edge of the
head, and at the inner edge a book printed on both sides has the chapter on the left-hand page, "CHAPTER 1. TIDES", and the section on the right-hand page,
"1.2. LOW WATER"; it is the section in which the page begins. A one-sided book has the chapter. The empty page before a chapter has nothing on it.

A long title in capitals may be wider than the page, and there is a warning then. Give the chapter a short one:

```texish
\chapter[Of Tides]{Of the Tides, and of What the Sea Leaves on the Sand When It Goes Out}
Text. \clearpage
The head says "Chapter 1. Of Tides", in capitals.
```

`\chapterheadlayout` and `\sectionheadlayout` say how a chapter and a section are named there. Each is given the number, "Chapter 1" or "1.2", which is
empty where there is none, and the title. This has the title alone, as it is written:

```texish
\renewcommand{\chapterheadlayout}[num, title]{\title}
\renewcommand{\sectionheadlayout}[num, title]{\title}
\chapter{The Walk}
Text. \clearpage
More text.
```

To make another head, define `\runninghead`, and `\footline` for the foot. The page number is a part of the first, so write `\thepage` in one of them:

```texish
\geometry{a5paper, margin=18mm}
\renewcommand{\runninghead}{\inplace\headlinestyle\ifrecto{\hfil\the\headsubmark}{\the\firstmark\hfil}}
\renewcommand{\footline}{\inplace\footlinestyle\hfil\thepage\hfil}
\chapter{The Walk}
\section{Morning}
Text. \clearpage
More text. \clearpage
The last page.
```

`\firstmark` is the title of the chapter, `\headsubmark` that of the section in which the page begins, and `\firstsubmark` that of the first section
that begins on it. `\ifrecto` is told under [Printing on both sides](https://github.com/texish/texish/blob/v0.0.5/docs/reference/packages/document.md#printing-on-both-sides).

## The size of the page

The text and the margins go by the paper, as in LaTeX: on letter paper the text is 345 by 550 points, with 107 points at the spine and 160 outside. The paper
and margins of your own are set with `\geometry`, after `\usepackage{book}`:

```texish
\geometry{paper=6x9, inner=0.9in, outer=0.7in, top=0.8in, bottom=0.8in}
\chapter{The Walk}
Text.
```

`inner` is the margin at the spine. A page size without a unit is in inches.

A book whose artwork runs to the edge of the paper is made with a bleed, before its first page:

| Option | What it does |
|---|---|
| `bleed=3mm` | the sheet is larger by that much at each outer edge, and what is drawn beyond the page is kept as far as that. Nothing on the page moves |
| `innerbleed=3mm` | the same at the spine, where a two-sided document has none otherwise |
| `marks` | marks where the sheet is to be cut, and where a cover is to be folded |

## Covers

```text
\frontcover[background]{drawing}
\backcover[background]{drawing}
```

Each makes a page that is all cover: no margins, no head, and no page number, and the page after it is numbered as if there were no cover. The **background** is a
color.

The drawing is made as in a `\picture` the size of the page. Its origin is the corner at the lower left, and y runs up. `coverwidth` and `coverheight` are the
size of the page, and `coverbleed` is the bleed. `\at` sets text at a point.

```texish
\geometry{paper=6x9}
\title{The Beach at Low Water}
\author{Ann Lee}
\frontcover[midnightblue]{
  \stroke{gold}
  \line{40 {coverheight / 2} {coverwidth - 40} {coverheight / 2}}
  \at[anchor=center]{(coverwidth / 2, 0.7 * coverheight)}{\fontsize{26}\bfseries\color{white}\thetitle}
  \at[anchor=center]{(coverwidth / 2, 0.2 * coverheight)}{\fontsize{14}\color{white}\theauthor}
}
\frontmatter
\maketitle
\mainmatter
\chapter{The Walk}
Text.
\backcover[midnightblue]{
  \at[anchor=center]{(coverwidth / 2, 0.6 * coverheight)}{\color{white}\parbox{3in}{Nine mornings on the sand.}}
}
```

Artwork that is to reach the edge of the paper is drawn as far as `coverbleed` beyond it. The background is painted so already.

```text
\barcodearea{content}
```

In the drawing of the back cover, keeps a white rectangle clear at the foot, beside the spine. The content is a bar code, as `\isbn` of the package `barcode` makes, or
nothing where the printer adds one.

## The cover on one sheet

```text
\coversheet[spine=0.7in, spinetext=down]{ … }
\coversheet[pages=312, pagethickness=0.0025in]{ … }
\spine[background]{drawing}
```

The printer of a paperback wants the back cover, the spine and the front cover side by side. `\coversheet` makes that sheet from the `\backcover`, the `\spine` and the
`\frontcover` in its body. Their order does not matter. It is a file of its own, and the paper is the size of one page of the book.

- **spine**: the width of the spine. Or give both
- **pages**: the number of pages, and **pagethickness**: the thickness of one page, which is half that of a leaf.
- **spinetext**: `down`, the default, has the spine read from the head of the book to its foot; `up` the other way.

The drawing of the spine is made lying on its side: `spinelength` is its length and `spinewidth` its height.

```texish
\geometry{paper=6x9, bleed=0.125in, marks}
\title{The Beach at Low Water}
\author{Ann Lee}
\coversheet[pages=312, pagethickness=0.0025in]{
  \backcover[midnightblue]{
    \at[anchor=center]{(coverwidth / 2, 0.6 * coverheight)}{\color{white}\parbox{3in}{Nine mornings on the sand.}}
    \barcodearea{}
  }
  \spine[midnightblue]{
    \at[anchor=center]{(spinelength / 2, spinewidth / 2)}{\fontsize{16}\bfseries\color{white}\thetitle}
  }
  \frontcover[midnightblue]{
    \at[anchor=center]{(coverwidth / 2, 0.7 * coverheight)}{\fontsize{26}\bfseries\color{white}\thetitle}
  }
}
```

This gives one sheet, 13.03 by 9.25 inches and the room for the marks around it.

Ask the printer for the thickness of a page, or for the width of the spine.

## Settings and styles

[Styling](https://github.com/texish/texish/blob/v0.0.5/docs/styling.md) explains the names. Those of sections, lists, captions and the like are on the page of
[`document`](https://github.com/texish/texish/blob/v0.0.5/docs/reference/packages/document.md#settings-and-styles). [`\headingfont`](https://github.com/texish/texish/blob/v0.0.5/docs/reference/packages/typefaces.md) is the typeface of
the headings, and the rest is in the main family of the document.

### Chapters and parts

| Name | What it is | `chapter` | `part` |
|---|---|---|---|
| `\…style` | the title | `\headingfont` `\Huge` bold | the same |
| `\…numberstyle` | the word and the number, over that | `\headingfont` `\huge` bold | the same |
| `…above` | the space above, from the first line of the page | 50pt | 0pt plus 1fil |
| `…below` | the space below | 40pt | 0pt plus 1fil |
| `…numbersep` | between the number and the title | 20pt | 20pt |
| `\…layout{num}{title}` | the arrangement | flush left | centered |
| `\…name` | the word | Chapter | Part |
| `…side` | the page it opens on, `right` or `any` | `right` | `right` |
| `\thechapter`, `\thepart` | the number as it is printed | 1, 2, 3; in an appendix A, B, C | I, II, III |

`\thesection` is the number of a section, `\thechapter.\numeral{\value{section}}`, and may be defined anew as these may. What it is defined as is printed in the
heading, in references and in the contents. So it is with the [other numbers of `document`](https://github.com/texish/texish/blob/v0.0.5/docs/reference/packages/document.md#sections), `\thefigure`, `\thetable`,
`\thelisting` and `\theequation`, which have the chapter's number before their own.

### The opening pages

| Name | What it is | Default |
|---|---|---|
| `\titlestyle`, `\subtitlestyle` | the title page | `\headingfont` `\LARGE` and 13, as in `document` |
| `\authorstyle`, `\datestyle` | its other lines | main family `\large`, as in `document` |
| `titlesep`, `subtitlesep`, `authorsep` | the spaces between them | .2em, 3em, 1.5em |
| `titleblockabove`, `titleblockbelow` | the space above and below | 60pt plus 1fil; 19.6pt plus 1fil |
| `\halftitlestyle`, `\halftitlesubtitlestyle` | the half-title | `\headingfont` 17 and 12 regular |
| `halftitlesubtitle` | 1: the subtitle is there too | 0 |
| `halftitlesep` | between the two | 8pt |
| `halftitleabove`, `halftitlebelow` | the space above and below | 0pt plus 1fil; 0pt plus 2fil |
| `\halftitlelayout{title}{subtitle}` | the arrangement | centered |
| `\copyrightpagestyle` | the copyright page | main family, 8 regular, lines 10 points apart, ragged right |
| `\dedicationstyle` | the dedication | italic |
| `dedicationabove` | the space above it | 0.33 of the height of the text |

### Epigraphs, heads and contents

| Name | What it is | Default |
|---|---|---|
| `\epigraphstyle`, `\epigraphsourcestyle` | the text and the source | italic; nothing |
| `epigraphwidth` | its width, a part of that of the text | 0.55 |
| `epigraphtextsep` | between the text and the source | 3pt |
| `epigraphbelow` | the space below | 18 |
| `\epigraphlayout{text}{source}` | the arrangement | at the right |
| `\headlinestyle` | the running head | main family, 10 slanted |
| `\runninghead` | its layout | the page number outside, the title inside |
| `\chapterheadlayout{number}{title}`, `\sectionheadlayout{number}{title}` | a chapter and a section in it | in capitals, the number with a stop |
| `\footlinestyle` | the page number, at the head and at the foot | main family, 10 regular |
| `\folionumber{n}` | the numerals of the pages, set by the three matters | 1, 2, 3 |
| `\contentspartstyle`, `\contentschapterstyle` | a line of the contents | main family `\large` bold; bold |
| `\contentspartpagestyle`, `\contentschapterpagestyle` | the page in it | that of the text, `\large` and bold, and bold |
| `contentspartabove`, `contentschapterabove` | the space above it | 2.25em plus 1pt; 1em plus 1pt |
| `contentspartindent`, `contentschapterindent` | how far in it begins | 0 |
| `contentspartnumbersep` | between the number of a part and its title | 1.35em |
| `contentschapternumberwidth` | the room for the number of a chapter | 1.5em |
| `contentspartdots`, `contentschapterdots` | dots before the page, `on` or `off` | off |
| `\contentspartlayout`, `\contentschapterlayout`, each `{num}{title}{page}` | the arrangement | |
| `contentssectionindent`, `contentssubsectionindent`, `contentssubsubsectionindent` | the same for the lines of `document` | 1.5em, 3.8em, 7em |
| `contentssectionnumberwidth`, `contentssubsectionnumberwidth`, `contentssubsubsectionnumberwidth` | the room for their numbers | 2.3em, 3.2em, 4.1em |
| `figurelistchapterabove`, `tablelistchapterabove`, `listinglistchapterabove` | the space between the figures of two chapters in their list | 10pt; that of the figures |
| `contentsendmatterabove` | the space above the appendices and the back matter in a book with parts | 2.25em plus 1pt |

### Covers

| Name | What it is | Default |
|---|---|---|
| `coverwidth`, `coverheight`, `coverbleed` | in a drawing: the size of the page, and the bleed | read only |
| `spinelength`, `spinewidth` | in the drawing of a spine: its size | read only |
| `barcodewidth`, `barcodeheight` | the rectangle of `\barcodearea` | 2in, 1.2in |
| `barcodesep` | its distance from the spine and the foot | 0.25in |
| `barcodefill` | its color | white |
| `\frontcovername`, `\backcovername` | what a viewer calls the two pages | Cover, Back Cover |

## Messages

**`\coversheet needs the width of the spine, spine=, or both pages= and pagethickness=`**. Give one or the other.

```texish error
\coversheet[pages=312]{
  \frontcover[navy]{}
}
```

```text
\coversheet needs the width of the spine, spine=, or both pages= and pagethickness= (line 1, column 1):
```

**`\spine belongs in \coversheet, with the front and the back cover`**. A book file has no spine; put the covers into a `\coversheet`.

```texish error
\spine[navy]{}
```

```text
\spine belongs in \coversheet, with the front and the back cover (line 1, column 1):
```

**`chapterside and partside are right or any`**. The setting has some other word.

```texish error
\set chapterside {left}
\chapter{The Walk}
```

```text
chapterside and partside are right or any, not 'left' (line 2, column 1):
```

**`\barcodearea: what is in it is … inches, and the room that is kept clear is …`**. Make the bar code smaller, or set `barcodewidth` and `barcodeheight`.

## What it does not do

- `\dedication`, `\copyrightpage` and the covers do not appear in the contents or in the outline.
- Page numbers do not begin again with a part or a chapter, and chapters not with a part. For that write
  `\counterwithin{chapter}{part}`.
- Notes are at the foot of the page. For exercises with their solutions at the end of the book, use [`exercises`](https://github.com/texish/exercises/blob/v1.1.0/README.md).
- The text is at 10 points whatever the paper. Choose the size with `\fontsize`.
