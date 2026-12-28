# Courier Badi

[![Fontbakery](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FLaPingvino%2Fcourier-badi%2Fgh-pages%2Fbadges%2Foverall.json)](https://LaPingvino.github.io/courier-badi/fontbakery/fontbakery-report.html)
[![Latest Release](https://img.shields.io/github/v/release/LaPingvino/courier-badi)](https://github.com/LaPingvino/courier-badi/releases/latest)
[![License: OFL-1.1](https://img.shields.io/badge/License-OFL%201.1-lightgreen.svg)](https://scripts.sil.org/OFL)

Courier Badi is an adapted version of the amazing Courier Prime font made by Quote-Unquote Apps. The purpose here is to add
missing characters that can be relevant to Bahá'í usage in a very wide sense. This font has been adapted under the terms of
the OFL and as it hasn't been made originally for Google Fonts, it might miss some of the requirements at least at first.
I am correcting the Google Fonts and other Fontbakery requirements over time, probably fixing some bugs here and there.

## About

I am a Bahá'í, customer support agent by trade and programmer in my free time and former jobs. I am a long time big fan of the Fountain screenplay markup language and have written a command line tool for this that uses Courier Prime to generate screenplay PDFs.

## Building

Fonts are built automatically by GitHub Actions - take a look in the "Actions" tab for the latest build.

If you want to build fonts manually on your own computer:

* `make build` will produce font files.
* `make test` will run [FontBakery](https://github.com/googlefonts/fontbakery)'s quality assurance tests.
* `make proof` will generate HTML proof files.

The proof files and QA tests are also available automatically via GitHub Actions - look at https://LaPingvino.github.io/courier-badi.

## Design & engineering notes

Non-obvious design decisions (the monospace model, **zero-width combining
marks** and their GPOS anchors, the generated Arabic shaping features, the
Hebrew and Devanagari imports, stylistic sets, Cyrillic mark centering) are documented in
[documentation/design-notes.md](documentation/design-notes.md).
Arabic OpenType features are generated from the UFO by `scripts/arabic-features`
(Go) — run `make arabic-features` after changing Arabic glyphs.

## Changelog

**27 December 2026. Version 1.110**
- **Sheva na mudgash (U+05C8).** The Unicode 18 point for a vocal sheva
  in texts that distinguish sheva na from sheva naḥ: the sheva's two
  dots drawn fatter and squared, so it reads as distinct from the
  default sheva at text sizes. Same placement, anchors and zero advance
  as the ordinary sheva; it counts as a below vowel for the meteg /
  below-accent side-by-side placement.

**24 November 2026. Version 1.109**
- **Lam-alef forms with a vowel on the lam.** A harakah, shadda or dagger
  alef between lam and alef (لَا لّا لٰا, فَلَّا, السَّلَام) no longer keeps the two
  apart: the ligature skips marks (`IgnoreMarks`), and each mark sits on its
  own letter's part of the ligature (new ligature-component anchors: the
  lam's on the right stroke, the alef's on the left; a mark after the alef,
  لاَ, moves there from the cell's centre). A tatweel or ZWNJ between them,
  and ٱ ڵ ڶ, still stay apart. See design-notes, "Arabic shaping".

**24 November 2026. Version 1.108**
- **Devanagari headline ends overlap their neighbours.** Every headline end
  of a cluster glyph now runs 20 units past its edge (ink only, never
  advance), as the pads' already did, so neighbours overlap by 40 instead
  of meeting edge to edge (20 at a cluster's edge before). A glyph whose
  ink overhangs its cell (ी, its hook back over the consonant) is now
  measured from the cell's edge, so its headline reaches the edge too (in
  हिन्दी, दी stopped 16 short of द's headline). See design-notes, "Joining
  strokes overlap, never meet".

**24 November 2026. Version 1.107**
- **Devanagari shapes in two thirds of the time**, with the same result. The
  contextual lookups are written as one format-2 subtable where feaLib had
  made one format-3 subtable per rule (the Lekhan width sums had 1453
  each; GSUB 4660 contextual subtables, now 43), so a shaper no longer
  tries them one by one at every glyph (`scripts/context-format2.py`).
  HarfBuzz and go-text shape 42,000 texts the same in all four styles.
- **Unhinted TTFs** in fonts/unhinted/ttf, for programs that embed the
  font and do not hint (Lexington, Accolade): the same fonts without their
  TrueType instructions, 2.4–2.7 MB a style instead of 4.0–4.8 MB.

**23 November 2026. Version 1.106**
- **The pads' headline drawn left of their origin.** The pads that carry
  the headline between two clusters of a word are drawn left of their
  origin and placed their width on (GPOS), as a mark's ink is. (Made for
  gaps seen in downscaled previews of Lexington's PDFs; measured at 600 dpi
  in poppler and Ghostscript, 1.105's headline was continuous too. The
  change is harmless and stays.)

**23 November 2026. Version 1.105**
- **Devanagari in Lekhan monospace** (docs/LEKHAN.md): a simple cluster
  (a consonant or a vowel with its signs: आ कि ला कः) takes one cell, a
  conjunct (two or more consonants joined by the virama: क्ष त्न स्क्री र्य)
  two, drawn as one double-width glyph. 1.103 gave every letter and
  spacing vowel sign a cell (कि two, स्क्री four) with the headline
  stretched between the pieces. Each cluster is now the donor's own
  proportional drawing scaled across to fill its cells (condensed or
  widened, the stems kept), worked out per syllable in the font's features;
  the remainder is headline before and after it inside a word.
- **docs/LEKHAN.md**, the rule as a short public spec (CC0): the story, the
  typewriter lineage, the rule in Unicode terms (extended grapheme clusters
  with GB9c), test vectors (docs/lekhan-vectors.txt) and a reference
  function (Lexington's Go package `lekhan`, which Accolade and Lexington
  count cells with).
- `scripts/check-devanagari.py` checks every vector, 6500 clusters and words
  and a Hindi sample against the Lekhan width, and that no conjunct is a
  narrow glyph with a stretched headline; `documentation/lekhan-specimen.py`
  draws every cluster type on the cell grid (out/lekhan-specimen.pdf).

**23 November 2026. Version 1.104**
- **The 2023 merge fitted.** The Arabic, Greek and extended Latin merged from
  No Name Fixed in 0.500 came over as they were; like the Hebrew and the
  Devanagari they are now fitted to the Latin by one script,
  `scripts/fit-merge.py` (run once on the Regular; Bold and Italic follow).
  See documentation/design-notes.md, "The 2023 merge, fitted".
- **Greek.** The capitals the Latin has (Α Β Ε Ζ Η Ι Κ Μ Ν Ο Ρ Τ Υ Χ, and Ϝ)
  are the Latin letters; the others lose No Name Fixed's slab serifs and are
  built from the Latin's parts (Γ is L turned over, Λ V turned over, Π, Ξ,
  Σ from its stems and bars, Θ Φ Ψ from its O and U), at its cap height
  (1187, was 1251-1276). The small letters are recentred in the cell (they
  sat 77 units left), scaled to the Latin's x-height (924, was 883),
  ascenders and descenders, with the Latin's stroke (150 / 144). The accents
  have the weight of the Latin's; polytonic capitals carry their breathing
  or tonos beside the letter, which is narrowed where the cell has no room.
  ; and · are the Latin semicolon and middle dot.
- **Vietnamese and the other extended Latin** (ǎ ǐ ǒ ǔ ǘ ȁ ḏ ḫ ṃ ạ ấ ẩ ơ ư
  ợ ữ …) are built from the Latin letters and the Latin's own accents, like
  á and č; a second Vietnamese accent sits at the circumflex's upper right.
  ơ and ǫ use the Latin o (they had No Name Fixed's smaller one), and the
  horn is a real stroke (it was half a comma). New accent shapes drawn from
  the Latin's: hook above, horn, double grave, inverted breve.
- **Arabic** keeps 1.102's height and the 1.103 language systems; its stroke
  is the Latin's (150, was 141; thickened sideways only, the joins kept),
  and the stem ends that 1.102's shortening flattened (alef, lam, the
  horns of beh and teh, the deep tails) are round again, as deep as the
  Latin's; the remaining square corners are rounded like the Latin's.

**23 November 2026. Version 1.103**
- **Devanagari.** Hindi, Marathi, Nepali and Sanskrit, adapted from Noto Sans
  Devanagari (OFL) with its OpenType shaping (nukt, akhn, rphf, rkrf, blwf,
  half, cjct, pres, abvs, blws, psts; abvm/blwm from its anchors; the donor
  needs no pstf, vatu or haln: its rakar forms are rkrf ligatures):
  every Hindi conjunct, reph, nukta, candrabindu. Monospaced the way the
  editor counts: a cluster takes one cell per letter and per spacing vowel
  sign (ा ि ी ो ौ ः), none for a mark, so क्ष and कि take two cells, धर्म
  three; a conjunct is drawn across its cells, the headline runs on over
  the empty part of a cell and stops at a word's edges, and the i-matra's
  hook reaches over the whole cluster. Scaled into the 12 pt screenplay line
  (headline at 1000, the signs under a letter shortened); the stroke is the
  Latin's. See documentation/design-notes.md, "Devanagari".

**23 November 2026. Version 1.102**
- **Arabic fits the screenplay line.** A screenplay is single-spaced at 12 pt
  (six lines to the inch); the Arabic's tall letters, deep tails and large
  vowel marks overran it, so cue, parenthetical and dialogue lines touched.
  `scripts/fit-arabic.py` shortens the ascenders and the deep tails with one
  vertical map for every Arabic letter (the joins still meet; the advance is
  unchanged; the strokes keep their weight), keeps reh, zain, waw and noon
  clearly below the line, brings the dots closer to their letters (not so
  close that the Bold fuses them), and draws
  the vowel marks at about the size of the Latin accents. The marks sit 50
  units from the letter (24 on a shadda) instead of the shaper fallback's
  128, a kasra under the letter's ink where it falls rather than under its
  whole glyph. Bare Arabic now spans −495 … 1402 units (was −1024 … 1845).
  Stacked marks over tall letters (the shadda and vowel on the lam of اللّه)
  and a kasra under the deep letters still reach past the line, so heavily
  vowelled lines can still touch where those meet; see
  documentation/design-notes.md.
- **Hebrew dagesh** is drawn 184 units across (was 148, the size of the
  vowel points), so it reads at 12 pt in yod and lamed and in every other
  letter; in yod it sits a little closer to the stem.

**21 November 2026. Version 1.101**
- **Hebrew points without GPOS.** Renderers that apply no GPOS (PDF writers
  such as Lexington's, other simple renderers) draw a mark where its outline
  is drawn; the points are now drawn where they read: the **shin dot** over
  shin's right arm and the **sin dot** over its left arm (they looked alike
  in the middle) and the **holam** above-left of the vav's head (it sat on
  the stem). The dagesh stays centred: in vav (shuruq), zayin, yod and final
  nun such a renderer should use the presentation forms (U+FB35 and the
  rest), as Lexington's PDF writer now does.
- **Holam male** is placed above-left of the vav's head with GPOS as well,
  clear of the stem, and U+05BA (holam haser for vav) further left, so the
  two read apart. The **dagesh in yod** sits beside the yod at its height,
  as in the donor's precomposed form, instead of under it (where it read
  as "!"). Every other mark is placed by the GPOS exactly as in 1.100,
  as are the presentation forms (U+FB2A/FB2B shin/sin with dot, U+FB35 shuruq,
  U+FB4B holam male, …), which follow the same anchors.

**21 November 2026. Version 1.100**
- **Hebrew.** All Hebrew letters, final forms, Yiddish ligatures and
  punctuation (maqaf, sof pasuq, geresh, gershayim, …), adapted from Cousine's
  Hebrew (OFL) and fitted to Courier Badi: the same 1228 cell, a height between
  x-height and caps, the Latin's monoline stems (150 vertical / 144
  horizontal) and its rounded terminals. Bold and Italic follow automatically.
- **Niqqud and cantillation.** Every point and cantillation mark is positioned
  per letter by the font's first GPOS (`mark`/`mkmk`): shin and sin dots,
  dagesh and shuruq, holam (and holam male on vav), vowels under final kaf and
  final nun, stacked cantillation. Meteg or a below accent after a below vowel
  sits **beside** the vowel instead of under it, as in the donor.
- **Presentation forms** U+FB1D–FB4F are composites of their letter and marks,
  placed exactly where the GPOS would put them, and **U+05EF ׯ** (yod
  triangle) is built from three yods.
- **Other scripts keep their mark placement.** Until now Latin, Greek,
  Cyrillic and Arabic marks were placed by the shaper's fallback, which
  switches off once a font has a GPOS; they now carry anchors that reproduce
  that placement (Arabic within 19 units), so they work the same in HarfBuzz
  and now also in shapers that never had a fallback. The dotted circle ◌ takes
  marks of every script.
- **Bold marks keep their clearance.** The Bold's anchors move with its
  dilation, so marks don't crowd the heavier letters.
- Build: `make build` no longer ships stale static fonts (the instance UFOs
  are regenerated every build); the virtualenv's dead entry points were
  repaired. New scripts: `import-hebrew.py`, `fit-hebrew.py` (with `--check`),
  `make-mark-anchors.py`, `check-mark-parity.py`; `scripts/arabic-features`
  now also writes the Hebrew languagesystem and the GDEF base class.

**20 July 2026. Version 1.010**
- **Submission-ready split.** The shipping family is now a clean **wght + ital**
  variable font (`CourierBadi[wght].ttf` + `CourierBadi-Italic[wght].ttf`) with
  four static instances — this passes the Google Fonts Fontbakery profile with
  **0 errors and 0 failures**. The experimental **contrast (XOPQ)** axis moved
  to a **bonus** build (`make contrast-vf`, its own family) shipped only in the
  release and previewed by an interactive [specimen](contrast-specimen.html), so
  it never blocks the clean submission.
- **Contrast axis actually modulates.** Previously the XOPQ endpoints at regular
  weight aliased the plain Regular, so the axis did nothing until Bold. It now
  has a weight-neutral contrast sibling at every weight (thick verticals, thin
  horizontals via `scripts/make-contrast-master.py`), so it reads across the
  whole range.
- **Arabic joins fixed.** The seen/sheen/sad widening left the baseline
  connectors ~26 units short of the cell edge (the stem inset was pulling the
  join strokes in), so letters didn't quite touch. Connectors are now pinned to
  the edge and every positional form joins flush.
- **Descending italic `f`.** The genuine cursive `f` is back in the Italic and
  interpolates cleanly (the roman `f` is kept at its two-contour structure rather
  than being merged by overlap-removal).

**20 July 2026. Version 1.000**
- **Variable font.** Two variable fonts (upright + italic) with a **wght** axis
  (400–700) and an **XOPQ** axis (88–130) that tunes vertical-stroke thickness —
  i.e. the contrast/modulation from the 0.950 experiment, mapped onto the
  registered parametric axis. Four static instances (Regular/Bold/Italic/Bold
  Italic) ship alongside. Version reaches 1.000 (clearing the last version
  check). All font-correctness checks pass; the remaining Fontbakery items are
  Google-Fonts-submission packaging (statics + VFs under one family) and the GF
  checks' known crashes on parametric axes.

**20 July 2026. Version 0.950**
- Experimental **Contrast** sample: a directional emboldening (thick verticals,
  thin horizontals via `make-bold --contrast`) that turns the offset imbalance
  into stroke modulation. Also normalized all contour winding via skia-pathops
  so the Bold thickens uniformly across every script and accent.

**20 July 2026. Version 0.900**
- Added **Bold** and **Bold Italic** (issue #8). The Bold is generated from the
  Regular by dilating the outlines (`scripts/make-bold.py`); because the font is
  strictly monospace the advance widths don't change, so bolding behaves like a
  grade and never reflows text. Also widened the sad/dad loop to match the seen
  (the loop counter was mis-detected as a dot). STAT now declares wght + ital.

**20 July 2026. Version 0.800**
- Reintroduced the **Italic** (issue #8). It is generated from the corrected
  Regular as a sheared oblique (`scripts/make-italic.py`), so it inherits every
  fix and harmonises the `a`; the genuine descending italic `f` is grafted from
  `sources/italic-overrides/`. Added a STAT table declaring the `ital` axis.

**20 July 2026. Version 0.750**
- Widened the cramped seen/sheen/sad teeth family (google/fonts#6491,
  @eliheuer). The teeth are spread ~1.5× to the **same width in every positional
  form** and kept inside the cell: isolated/final let the free tail smuggle out
  on the left; initial/medial stretch only the teeth cluster and compress the
  connectors (held at the cell edge, so joins line up and nothing overhangs). An
  x-direction inset keeps the stroke **monolinear**, and the dots keep their
  shape and are only repositioned. Covers seen/sheen/sad/dad and every dotted
  variant via `scripts/widen-seen-family.py`.

**20 July 2026. Version 0.700**
- Arabic shaping overhaul: lam-alef ligatures now form correctly, Pashto and
  other extended letters link up (addresses the google/fonts#6491 Pashto
  report), via a new generated feature pipeline (`scripts/arabic-features`, Go).
- Fontbakery: all correctness FAILs resolved (the version-string check will
  report until the 1.000 release below); several WARNs cleared.
- Combining marks made zero-width overlays; added a `meta` table; PANOSE,
  fsType, vertical metrics and copyright corrected.
- Cyrillic: recentered symmetric top diacritics (breve/dieresis/macron).
- Added coverage: capital koppa, Ukrainian ʼ, Vietnamese combining horn, and
  Church Slavic archaic Cyrillic. New `ss01` "Dotless kaf" stylistic set.
- See [documentation/design-notes.md](documentation/design-notes.md).

Roadmap: **0.800** reintroduces the Italic; **1.000** ships a wght/ital
variable font (and bumps the version to satisfy the last Fontbakery check).

**24 October 2025. Version 0.600**
- Complete Arabic features enhancement through 5 incremental levels
- Extended Arabic character support (Unicode 075x range)
- Comprehensive contextual forms (.fina, .init, .medi) for Arabic script
- Enhanced language support for Arabic (ARA), Farsi (FAR), and Urdu (URD)
- 625 lines of OpenType features with 320 optimized substitution rules
- Added incremental enhancement automation tool
- Production-ready Arabic typography with backward compatibility

**13 October 2024. Version 0.529**
- Prerelease Greek improvements

**22 July 2023. Version 0.520**
- Fixed the gaps in Italic. Corrected skew for Italic. Corrected position of Bahá'í star in Italic.

**14 July 2023. Version 0.510**
- Corrected the width of the merge so it is actually true monospace. Kinda breaks the catalan middle dot,
  not sure what to do about that, might add a ligature for that later.

**13 July 2023. Version 0.500**
- Merged in Arabic, Greek and extended Latin from No Name Fixed, thanks for the suggestion @Eli Hauser.
  The fit is surprisingly good, but I will probably fix up some characters like the u used for Vietnamese
  and some Greek characters that look too thin, if the monospace limitations permit this.

**13 July 2023. Version 0.400**
- Cyrillic merged in from Novikov's Courier Prime fork

**4 July 2023. Version 0.300**
- Dot below letters added

**4 July 2023. Version 0.200**
- Combining diacritics and capital sharp s added

**4 July 2023. Version 0.100**
- Bahá'í star added

## License

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is available with a FAQ at
https://scripts.sil.org/OFL

Note that this project is a derivative of Courier Prime, also released under this same license
but with the reserved name Courier Prime Source. The Hebrew is adapted from Cousine
(Copyright 2026 The Cousine Project Authors, https://github.com/googlefonts/cousine;
designer Steve Matteson), released under the same license. Courier itself is a public domain name and
Badi is a name from Bahá'í history.

## Repository Layout

This font repository structure is inspired by [Unified Font Repository v0.3](https://github.com/unified-font-repository/Unified-Font-Repository), modified for the Google Fonts workflow.
