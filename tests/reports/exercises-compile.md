# Exercises: compile, link and copy verification

**Date:** 2026-11-30 · **Runtime:** 1.31 s total (pass 1: 0.61 s, pass 2: 0.71 s) ·
**Engine:** pdfTeX 3.141592653-2.6-1.40.25 (TeX Live 2023, Debian packages)

## What was done

`exercises/template.tex` was compiled from a clean directory with two
`pdflatex -interaction=nonstopmode -halt-on-error` passes. The log was
inspected and every page was rendered to PNG (pdftoppm, 50 dpi) and
inspected. A copy was compiled with PDF compression off, so that the link
destinations could be read from the file. The directory's copies of the
class and the add-on were compared with the originals byte for byte.

## Why

- **Links:** the template's defining feature is the two-way link between each
  question and its answer, and a missing target fails silently: the PDF still
  compiles, but the click goes nowhere.
- **Copies:** the directory carries copies of `lecturenotes.cls` and
  `studentnotes.sty` to stay self-contained, so they must not drift from the
  originals.

## Test data rationale

The template contains one structured question with two parts, marks, working
space and answer lines, and one multiple-choice question with `\mcoptions`.
That is one question of each kind the links must serve. Its solutions use
both `\ms` (a code on a line of text) and `\msalign` (a code inside
`align*`), the two placements of a mark-scheme code.

## Checks and results

| Check | Method | Result |
| :--- | :--- | :--- |
| Compiles | exit code of both passes | ✓ 0, 0 |
| No diagnostics | `Warning`, `!` and over/underfull lines in the log | ✓ 0 |
| Two-way links | destinations `(q:q:quadratic)`, `(a:q:quadratic)`, `(q:q:mc)`, `(a:q:mc)` present in the uncompressed build | ✓ all four |
| Marks sum | codes in each solution against `\mks`: (a) M1 A1 = 2, (b) B1 M1 A1 = 3 | ✓ |
| Mark codes placed | `\ms` and `\msalign` codes at the right margin in the rendered answers | ✓ |
| Copies identical | `cmp` of `exercises/lecturenotes.cls` and `exercises/studentnotes.sty` against `lecture-notes/` | ✓ identical |
| Page structure | rendered pages: title, contents, instructions, Section A, Section B, answers, objectives with appendix | ✓ 7 pages |

No failures.
