# Student notes add-on: compile and render verification

**Date:** 2026-11-30 · **Runtime:** 1.20 s total (pass 1: 0.61 s, pass 2: 0.59 s) ·
**Engine:** pdfTeX 3.141592653-2.6-1.40.25 (TeX Live 2023, Debian packages)

## What was done

`lecture-notes/student-template.tex`, which loads `lecturenotes.cls` and
`studentnotes.sty`, was compiled from a clean directory with two
`pdflatex -interaction=nonstopmode -halt-on-error` passes. The log was
inspected for diagnostics, and every page was rendered to PNG (pdftoppm,
50 dpi) and inspected.

## Why

The add-on must work on top of the unmodified class. Its numbered
environments share the class's statement counter and must cite with the
right kind ("Example 1.3", "Method 1.2"), which depends on being declared
after `cleveref`, as the class's own statements are.

## Test data rationale

`student-template.tex` uses every element the add-on provides for notes once:
`bigidea`, a `definition` (from the class, to show the shared counter),
`method`, `example` with `\answer`, a *Quick check* with a footnote, and a
`summary` carrying the moral. It cross-references each kind with `\cref`.

## Checks and results

| Check | Method | Result |
| :--- | :--- | :--- |
| Compiles | exit code of both passes | ✓ 0, 0 |
| No diagnostics | `Warning`, `!` and over/underfull lines in the log | ✓ 0 |
| Shared counter and kinds | rendered text: Definition 1.1, Method 1.2, Example 1.3, each cited by `\cref` with its own kind | ✓ |
| Page structure | rendered pages: title, contents, front matter, one Part per page | ✓ 6 pages |
| Elements render | Big idea box, Method box, Answer line, footnoted quick check, summary | ✓ |

No failures.

## Revision 2026-11-30: no verification appendix

At the author's decision, the numerical-verification appendix was removed from the template. Checks belong in a script and test report kept with the source, never in the PDF; the formatting guide (§1 principle 3 and §15) records the rule. The template was rebuilt from a clean directory with two passes: exit 0, no warnings, no over/underfull boxes, and no "Numerical verification" text in the PDF.

## Revision 2026-12-01: syllabus and section in the subtitle

**Runtime:** clean rebuild 1.5 s (`latexmk -C`, then `latexmk -pdf`, two pdfLaTeX passes).

At the author's decision, the subtitle no longer holds "the one question this note answers". On its own on the title page, such a question often read as forced. The subtitle now names the course or syllabus and the section the note covers, on two lines. Intuition questions stay inside the sections. The formatting guide (§3 and the §18 class reference), `docs/student-notes.md` (Voice) and the class's header comment record the change; the class code is unchanged. Rebuilt from a clean directory: exit 0, no warnings, no over/underfull boxes. The text of page 1, extracted with `pdftotext`, is the title, the two subtitle lines, the author and the date, with no question.

**Follow-up (same day).** The subtitle was shortened to one line in three parts, e.g. "CIE 0606 (2028–2030) · Topic 4 · Objectives 4.1–4.5", without repeating the title. Rebuilt from clean: exit 0, no warnings, no over/underfull boxes.

**Second follow-up (2026-12-01).** The class now sets the subtitle in regular weight, normal size and dark grey (`\maketitle` in `lecturenotes.cls`), and the parts are separated by vertical bars: "CIE 0606 (2028–2030) | Topic 4 | Objectives 4.1–4.5". Bold navy at the title's colour made the reference line compete with the title. Rebuilt from clean: exit 0, no warnings, no over/underfull boxes.
