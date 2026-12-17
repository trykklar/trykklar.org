---
title: trykklar
description: An embeddable, free and open-source PDF preflight engine.
---

An embeddable, free and open-source **PDF preflight engine** for the printing industry, built in
pure Rust and ready to provide a foundation to accelerate preflight innovation:

- Crafted slowly and sustainably, line by line, without LLMs to ensure high quality, long-term
  maintainability and responsibility by Humans
- **Runs everywhere**: in the browser, in your sdk or on the server without any commercial license
  issues or costs
- Providing a high-level as well as a fine-grained access to the PDF document, content streams,
  operators and graphics states by following the PDF specification
  [ISO 32000-1](https://pdfa.org/resource/iso-32000-1)

## Latest news

```{blog}
```

## Project Resources

- Source code: [sr.ht/~maunke/trykklar](https://sr.ht/~maunke/trykklar)
- Mirror: [github.com/trykklar/trykklar](https://github.com/trykklar/trykklar)
- Mailing lists:
  - [trykklar-devel](https://lists.sr.ht/~maunke/trykklar-devel) for development discussion and
    patches
  - [trykklar-discuss](https://lists.sr.ht/~maunke/trykklar-discuss) for end-user discussion and
    questions
  - [trykklar-announce](https://lists.sr.ht/~maunke/trykklar-announce) for announcements
    (low-volume)
- Issue tracker: [todo.sr.ht/~maunke/trykklar](https://todo.sr.ht/~maunke/trykklar)
- Docs (crates):
  - [trykklar-pdf](https://docs.rs/trykklar-pdf): the low-level PDF 32000-1 spec abstractions and
    utilities
  - [trykklar](https://docs.rs/trykklar): the high-level preflight tooling

## Features

Flat list of high and low-level features in PDF preflight context. An ISO 32000-1 complete rendering
engine is not part of 0.X minor versions, this will be introduced with the first stable version.

- **Lenient Content Walker**: Fully typed iterator over each content stream operator including
  graphics state handling
- Nested content walking: From Page, FormXObject and TilingPattern
- **ISO 32000-1 conform without silent defaults or fallbacks** in order to have a high quality
  fundament for a preflight engine; Exact ISO spec citing on all objects to know how ISO 32000-1
  related rules are implemented.
- Low-level PDF **inspection on operator level**
- Inventory helpers to get e.g. the painted bbox or painted colorspace of graphics objects
- (Nested) Optional Content book keeping
- Clear mapping between user and physical space via page user unit
- **Content stack tracking** to know where in a nested content stream an operator is located, e.g.
  in a tiling pattern within a form xobject
- RGBA preview rendering of pages and images (xobject or inline), backed by
  [hayro](https://github.com/LaurenzV/hayro)
- **Content writer on page, form xobject and tiling pattern objects**, allowing to write back the
  raw operator (read from the content walker) or custom operators
- Mutable object abstraction over several preflight relevant objects like Info, FormXObjects,
  OCProperties and many more.
- **Runs in the browser**, compiles to WebAssembly

## Security

Please do not report security issues through the public mailing list or the issue tracker. See
[Security Policy](/security-policy) for how to report a vulnerability privately.

Founded and maintained by [Markus Unkel](https://markusunkel.com).
