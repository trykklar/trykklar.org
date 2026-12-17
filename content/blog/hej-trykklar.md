---
title: Hej trykklar
description: About the start of trykklar a FOSS PDF preflight engine
date: 2026-12-17
author: Markus Unkel
---

After several months of work I am happy to announce trykklar, the embeddable and FOSS PDF preflight
engine for packaging artwork. On the [home](/) and [about](/about) page the recent feature list,
motivation and goal is described.

![Logo of trykklar (Danish 'ready-to-print'). Created and rendered by the trykklar [brand](https://github.com/trykklar/trykklar/blob/main/brand/src/lib.rs) generator.](logo.svg "trykklar logo")

This initial blog post does not belong to any special milestone. At the time of writing the latest
version is [0.3.0](https://crates.io/crates/trykklar/0.3.0) that supports all ISO 32000-1 content
operators, also with Inline Image support after
[adding inline image parsing](https://github.com/J-F-Liu/lopdf/commit/7bc1a6d23164fb1abe77f097e305fde097aab725)
to the lopdf project, which is used for the underlying encoding and decoding of PDF content streams
and objects.

The core concepts and standards of this project (e.g. Error handling, ISO spec references in
comments, the content walker) will be introduced in this blog over the next weeks.

## Recent focus

- **trykklar-pdf**:
  - XMP Metadata Support (see related Info Object is implemented); focus will be on reading XMP and
    updating the ModDate on saving
- **trykklar**:
  - Inventory:
    - Minimal Line Width
    - Minimal Text Font Size
    - Content layer ordering (how the graphics objects are painted in relation to the optional
      content, e.g. beside the D entry order of having first Artwork and then the White OCG the page
      content can have anything defined, e.g. first a bunch of graphics objects belonging to the
      Artwork OCG, then some to White, then again to Artwork and so on); this is important to
      prevent downstream errors in the preflight tooling change up to the RIP
  - Report:
    - So far there is no reporting layer. By using trykklar, one has to implement processors that
      are evaluated at each operator where the content walker traverses through (see
      [inventory example](https://github.com/trykklar/trykklar/blob/main/trykklar-examples/examples/inventory/))
    - PDF/X4 Check, then GWG 2022 (except total area coverage, for that trykklar needs an ISO
      32000-1 complete rendering engine)
- **Demo**: I am planning to build a Web and Desktop app as showcase; right now GPUI looks promising
  to have a straightforward and frictionless implementation for long image lists, renderings and
  interactive parts. The web target of that App will be published on demo.trykklar.org.
- **Test suite**: For more trust into trykklar, a PDF test suite needs to be built by covering
  different public preflight related suites like the
  [Ghent PDF Output Suite](https://gwg.org/resources/ghent-pdf-output-suite/).

## Let's talk

You have questions, want to contribute or planning to be more flexible in the preflight chain
between designing and RIP at your printing company?

Feel free to use the mailing lists (see [home](/)) or contact me directly (see
[markusunkel.com](https://markusunkel.com)), since this project is in an early stage.
