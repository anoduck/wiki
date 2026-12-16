```text
#  ____  _ _     _
# | __ )(_) |__ | |_ _____  __
# |  _ \| | '_ \| __/ _ \ \/ /
# | |_) | | |_) | ||  __/>  <
# |____/|_|_.__/ \__\___/_/\_\
#   ___
#  ( _ )
#  / _ \/\
# | (_>  <
#  \___/\/
#  ____  _ _     _       _
# | __ )(_) |__ | | __ _| |_ _____  __
# |  _ \| | '_ \| |/ _` | __/ _ \ \/ /
# | |_) | | |_) | | (_| | ||  __/>  <
# |____/|_|_.__/|_|\__,_|\__\___/_/\_\
#
```


## BibTeX and biblatex

BibTeX and biblatex are the two mainstream systems for managing bibliographies in LaTeX documents. Both start from the same foundation — a plain-text `.bib` database of structured entries — but they differ in the program that processes the data and in how citation styles are defined and customized.

- **BibTeX** is the classic program (1985, Oren Patashnik). Formatting is controlled by `.bst` style files written in a specialized stack-based language.
- **biblatex** is a modern LaTeX package, paired with the **biber** backend program. Formatting is controlled by ordinary LaTeX macros and package options, making styles far easier to read and customize.

The two are **not interchangeable**: a document uses one system or the other.

---

### The shared `.bib` database

Both systems read the same `.bib` file format. Each entry has a type, a unique citation key, and field/value pairs:

```bibtex
@article{knuth1984,
  author  = {Donald E. Knuth},
  title   = {Literate Programming},
  journal = {The Computer Journal},
  year    = {1984},
  volume  = {27},
  number  = {2},
  pages   = {97--111},
  doi     = {10.1093/comjnl/27.2.97}
}

@book{lamport1994,
  author    = {Leslie Lamport},
  title     = {LaTeX: A Document Preparation System},
  publisher = {Addison-Wesley},
  edition   = {2nd},
  address   = {Reading, MA},
  year      = {1994}
}
```

Common entry types include `@article`, `@book`, `@inproceedings`/`@incollection`, `@phdthesis`/`@mastersthesis`, `@techreport`, `@unpublished`, and `@misc`. Standard fields are `author`, `title`, `year`, `journal`, `publisher`, `volume`, `number`, `pages`, `doi`, `url`, `note`, and others; not every field applies to every type.

Citation keys (`knuth1984` above) are arbitrary labels used to refer to the entry from the document text.

---

### The classic BibTeX workflow

With BibTeX, the style is a `.bst` file selected in the document, and the database is registered at the end of the document:

```latex
\documentclass{article}
\begin{document}
Literate programming began with \cite{knuth1984}.

\bibliographystyle{plain}   % style file: plain.bst
\bibliography{references}  % .bib file, WITHOUT extension

\end{document}
```

Compile sequence:

```
pdflatex → bibtex → pdflatex → pdflatex
```

Typical built-in styles: `plain`, `abbrv`, `alpha`, `unsrt`, plus journal-shipped ones like `ieeetr`, `acm`, `siam`, `IEEEtran`. For author-year citations, the `natbib` package adds `\citep` (parenthetical) and `\citet` (textual) on top of styles such as `plainnat` and `apalike`.

Strengths: works with every legacy template and journal that mandates a `.bst` file; universally available.

Weaknesses: `.bst` files are nearly impossible to read or modify; limited Unicode support; sorting is basically ASCII-only; no support for multiple or filtered bibliographies without extra packages.

---

### The biblatex workflow

With biblatex, the database is loaded in the preamble (with the `.bib` extension) and the style is a package option:

```latex
\documentclass{article}
\usepackage[backend=biber, style=authoryear]{biblatex}
\addbibresource{references.bib}  % WITH extension; may appear multiple times

\begin{document}
Literate programming began with \textcite{knuth1984}.

\printbibliography

\end{document}
```

Compile sequence:

```
pdflatex → biber → pdflatex → pdflatex
```

(Running `bibtex` by mistake is the most common cause of an empty bibliography.)

A `style=` option loads both the bibliography style (`.bbx`) and citation style (`.cbx`); `bibstyle=` and `citestyle=` set them separately. Available styles include `numeric` (the default), `authoryear`, `alphabetic`, `apa`, `ieee`, `chicago`, `verbose`, and many more.

Citation commands are semantic and style-aware: `\cite`, `\parencite` (parenthetical), `\textcite` (textual, "Knuth (1984) shows…"), `\autocite`, `\footcite`, plus `\nocite{key}` to list an entry without citing it (or `\nocite{*}` for everything).

Advantages over classic BibTeX:

- Full Unicode/UTF-8 support via biber — accented and non-Latin author names sort correctly
- Styles written in readable LaTeX macros; small tweaks (dropping URLs, changing punctuation) are one-liners in the preamble
- Flexible sorting (`sorting=`) and localization
- Multiple and filtered bibliographies without extra packages:

```latex
\printbibliography[type=online, title={Online Sources}]
\printbibliography[keyword=primary, title={Primary Sources}]
```

- Per-chapter/section bibliographies (`\printbibliography[segment=\theregment]` with `refsection`s)
- More entry types (`@online`, `@patent`, `@report`, `@dataset`…)

Limitations: biblatex cannot be combined with `natbib` or `cite`; journals that require submissions in a specific `.bst`-based format (or a `.bbl` file in their layout) usually cannot accept biblatex output; biber must be installed alongside the TeX distribution.

---

### Comparison table

| | BibTeX (classic) | biblatex |
|---|---|---|
| Backend program | `bibtex` | `biber` (or `backend=bibtex` for reduced functionality) |
| Style mechanism | External `.bst` files, stack-based language | LaTeX macros (`.bbx`/`.cbx`) and package options |
| Set style via | `\bibliographystyle{plain}` | `\usepackage[style=authoryear]{biblatex}` |
| Register database | `\bibliography{refs}` (no extension), in body | `\addbibresource{refs.bib}` (with extension), in preamble |
| Print the list | `\bibliography{refs}` | `\printbibliography` |
| Citation commands | `\cite`; `\citep`/`\citet` via natbib | `\parencite`, `\textcite`, `\autocite`, `\footcite`, … |
| Unicode | Poor | Full (with biber) |
| Multiple/filtered bibliographies | Extra packages needed | Built in (`\printbibliography[filter options]`) |
| Compile sequence | pdflatex → **bibtex** → pdflatex ×2 | pdflatex → **biber** → pdflatex ×2 |
| Compatibility | Every legacy template | Not usable with `natbib`/`cite`; some journals reject it |

---

### Which one to use

**Use BibTeX when:**

- The venue (journal, conference) provides or mandates a `.bst` file — if you are given one, you must use the BibTeX workflow
- You maintain an existing document full of natbib commands and have no reason to change
- Your build environment lacks biber

**Use biblatex when:**

- You start a new document (thesis, book, report) and nobody prescribes a `.bst`
- You need a demanding style such as APA 7 or Chicago, or want to tweak an existing style
- Your bibliography contains accented or non-Latin names, or you need locale-aware sorting
- You need multiple, filtered, or per-chapter bibliographies

### Switching from BibTeX to biblatex

1. Replace `\bibliographystyle{...}` and `\bibliography{references}` with `\printbibliography` placed where the list should appear.
2. Add to the preamble: `\usepackage[backend=biber, style=authoryear]{biblatex}` and `\addbibresource{references.bib}` — note the `.bib` extension, which `\bibliography` did not want.
3. Update the build to run `biber` instead of `bibtex` (configure your editor/Latexmk/CI accordingly).
4. Optionally, migrate citation commands: `\citep{...}` → `\parencite{...}`, `\citet{...}` → `\textcite{...}`.

The `.bib` file itself works with both systems unchanged (though biblatex offers additional types and fields).

---

### References

- [bibtex.org — BibTeX vs. biblatex](https://www.bibtex.org/Biblatex)
- [learnlatex.org — Citations and references](https://www.learnlatex.org/l/english/lesson-12.html)
- [The biblatex package documentation (CTAN)](https://ctan.org/pkg/biblatex)
- [Biber documentation (CTAN)](https://ctan.org/pkg/biber)

