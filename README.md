<p align="center">
  <img src="logo.svg" alt="ModelTeX-grammar logo" width="440">
</p>

# ModelTeX-grammar

> **Status:** In development (WIP)

**Syntax / Railroad Diagrams (Wirth 1977 / EBNF / SQLite style) for LaTeX / TikZ** — part of the [ModelTeX](https://xexeo.github.io/ModelTeX/) family. Because syntax railroad diagrams are recursive compositional track trees (sequences, alternatives, optionals, and loops), `grammardiagram` renders directly on `tikzpicture` while reusing `modeltex-base` for `\ModelTeXDeclareStyle` / `\ModelTeXSetStyle` and `\diagramfit`.

- **Web page (EN):** https://xexeo.github.io/ModelTeX-grammar/
- **Página Web (PT-BR):** https://xexeo.github.io/ModelTeX-grammar/pt/

## Planned Scope

- **Terminals & Non-terminals:** Rounded stadium pills (`\GTerm`) and rectangular production boxes (`\GNonTerm`), plus literal/keyword highlights and inline comments (`\GComment`).
- **Compositional Railroad Combinators:** Sequences (`\GSeq`), optional bypasses (`\GOpt`), multi-way choices (`\GChoice` / `\GAlt`), zero-or-more / one-or-more repetition loops with optional separator on the return track (`\GLoop`, `\GZeroOrMore`).
- **Styling & Monochrome:** Global/scoped restyling via `\ModelTeXSetStyle`, local `color=` overrides, and strict black-and-white `[monochrome]` output verified on both `pdfLaTeX` and `LuaLaTeX`.

## Repository Structure

- `modeltex-grammar.dtx` / `modeltex-grammar.ins` — Single literate source (manual, package, and executable test suite).
- `examples/` — Standalone TikZ example sources (see [`examples/README.md`](examples/README.md)).
- `docs/` — GitHub Pages site, compiled PDF manual, and rendered PNG gallery (see [`docs/README.md`](docs/README.md)).

## Author & License

Geraldo Xexéo — Programa de Engenharia de Sistemas e Computação, COPPE, Universidade Federal do Rio de Janeiro.
Licensed under LPPL 1.3c or later.
