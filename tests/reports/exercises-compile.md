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

## Revision 2026-11-30: one-page front cover

**Runtime:** 1.12 s (pass 1: 0.56 s, pass 2: 0.56 s), from a clean directory.

**What changed.** The title page and contents page were replaced by a one-page
front cover: `\examcover`, the instructions and information, `\markgrid`
and `\examcontents`, added to `studentnotes.sty` (v1.1). The template is now
5 pages instead of 7.

**Why it was tested.** The marking grid and the cover's totals are built from
the questions' marks through the `.aux` file. A fault there fails silently:
it shows wrong numbers, or a grid that never appears. In development, a
robust command (`\rule`) expanded inside a repeated `\edef` looped forever
and killed every second run. That fault is fixed by using a primitive strut
(`\vrule`).

| Check | Method | Result |
| :--- | :--- | :--- |
| Compiles, settles | exit codes; warnings per pass from a clean directory | ✓ pass 1 has the expected undefined-reference warnings; pass 2 has 0 |
| Grid and totals | rendered cover: Question 1 = 5 marks (2 + 3 from its parts), Question 2 = 1 mark (multiple choice, no `\mks`), total 6; summary line "2 questions · 6 marks" | ✓ |
| Section links | `(ps:1)`–`(ps:4)` destinations in an uncompressed build; the cover line lists each section with its page | ✓ |
| Question links | `(q:q:quadratic)`, `(a:q:quadratic)`, `(q:q:mc)`, `(a:q:mc)` | ✓ |
| Cover fits one page | rendered page 1 | ✓ |
| Copies identical | `cmp` of both `studentnotes.sty` copies, and of both `lecturenotes.cls` copies | ✓ |
| Student-notes template unaffected | `lecture-notes/student-template.tex`, two passes | ✓ 0 warnings |

## Revision 2026-11-30: no verification appendix

At the author's decision, the numerical-verification appendix was removed from the template. Checks belong in a script and test report kept with the source, never in the PDF; the formatting guide (§1 principle 3 and §15) records the rule. The template was rebuilt from a clean directory with two passes: exit 0, no warnings, no over/underfull boxes, and no "Numerical verification" text in the PDF.
