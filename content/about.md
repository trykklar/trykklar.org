---
title: trykklar - About
description: About the trykklar project.
---

# About

trykklar (Danish for 'ready-to-print') is a free and open source PDF preflight engine for packaging
artwork.

## Why?

The core motivation is that most preflight-related tools require a commercial license (an example
set of tools is listed here):

- closed source: [callas](https://callassoftware.com), [Apryse](https://apryse.com),
  [PitStop Pro](https://www.enfocus.com/en/pitstop-pro) or
  [CLOUDFLOW](https://hybridsoftware.com/products/cloudflow/)
- AGPL-licensed: [ghostscript](https://ghostscript.com) or [MuPDF](https://mupdf.com), which require
  a commercial license when embedded in closed-source products or services

The gap trykklar aims to close: an embeddable, permissively licensed engine for packaging artwork
with a fully typed representation of the ISO 32000-1 without any silent defaults applied or errors
ignored under the hood:

- **Embeddable**: This allows to do the preflight checks and corrections as early as possible before
  an user must upload a 50MB artwork PDF for every preflight iteration to a backend. Trykklar allows
  to be embedded everywhere, where preflight checks should run: on received emails, APIs, Apps and
  in the Browser.
- **Permissive license**: Licensed under MIT or Apache-2.0, trykklar can be part of closed-source
  products and services without any commercial license or copyleft obligations.
- **No hidden defaults**: An example, a painted Form XObject (Do operator), that is referenced by
  the XObjects Resource Dictionary but not present in the document stream, will be ignored when
  traversing via the Apryse ElementReader through a Page Content (and other nested content types).
  That is completly fine and correct for a conform PDF viewer, but not for a preflight tool.
  Trykklar allows to see exactly, how the abstractions is working out in order to define custom
  behaviour on demand, since it trykklar is walking on operator level through the document.
- **Error handling**: Each field, resolved operator, graphics and content walker state is parsed in
  a lenient way to propagate the original error to the user, e.g. when the gs operator points to an
  ExtGState with an overprint field that is a string intead of a boolean, this exact error is set to
  the graphics state overprint such that further overprint evaluations must must consider that
  error.

## Goal

I would like to bring people in the printing industry together to have a solid and permissively
licensed PDF preflight engine, that helps them to build a lightweight preflight tool chain
everywhere, where needed.

My goal as a freelancer ([markusunkel.com](https://markusunkel.com)) is to develop strategies and
software for printing companies on top of trykklar to innovate instead of re-solving ISO specs that
have been solved for many years. For example, since 2026, EU's PPWR is a topic, that can be handled
straightforwardly from a preflight perspective, e.g. by requiring designers to use placeholders in
PDFs that will be replaced with the original content on demand, enforced by the recent PPWR spec.

The same model / goal is open to other professionals. By contributing to trykklar, they can build
credibility for their work and a business of their own on top of it. In best case a win-win; but we
all know the tension between nonprofit open-source and paid client work.
