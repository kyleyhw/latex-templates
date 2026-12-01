# Lecture notes: compile and render verification

**Date:** 2026-09-23 · **Runtime:** 1.52 s total (pass 1: 0.76 s, pass 2: 0.76 s) ·
**Engine:** pdfTeX 3.141592653-2.6-1.40.25 (TeX Live 2023, Debian packages)

## What was done

`lecture-notes/template.tex` was compiled from a clean directory with two
`pdflatex -interaction=nonstopmode -halt-on-error` passes. The log, the aux
file and the resulting PDF were then inspected programmatically, and every
page was rendered to PNG (PyMuPDF, 70 dpi) and inspected visually against
the design the class was built to reproduce.

## Why

The class is a template: its defects would propagate into every note built
on it. Clean compilation does not establish correct *behaviour*. The three
defects recorded below all compiled with exit code 0, or failed only on the
second pass, and were found only by inspecting the aux file or the rendered
pages.

## Test data rationale

`template.tex` uses every element of the format exactly once:

- all seven statement kinds;
- `\cref` and `\Cref` against sections, subsections, statements, an
  equation, a figure and the appendix;
- a Part 0, a middle Part and a closing Part;
- a notation table, the verification table, both box types, a framed
  result, a figure with credit, and the bibliography.

Coverage is therefore complete by construction. The filler text is short on
purpose: it stresses the page-break and float logic (a figure that does not
fit before a forced `\clearpage`), which a long note would rarely exercise.

## Checks and results

| Check | Method | Result |
| :--- | :--- | :--- |
| Compiles | exit code of both passes | ✓ 0, 0 |
| No diagnostics | count of `!` errors, `Warning` lines and over/underfull boxes in the log | ✓ 0 / 0 / 0 |
| Cross-reference kinds | kind recorded in each of the 18 `@cref` entries in the aux file | ✓ each statement records its own kind (`lemma`, `fact`, `ln@algorithm`, …) |
| Contents | rendered page 2 | ✓ "Part 0 — …" entries bold, sections numbered "0." with leaders, appendix "Appendix A: …", black entries |
| Bookmarks | PDF outline | ✓ Parts at level 1; numbered sections, the appendix and References at level 2, each with its own target |
| Page structure | first text lines of each of the 7 pages | ✓ title page; contents; front matter; each Part at the top of a fresh page |
| Headers and footers | rendered pages | ✓ title left, series right, "x of y" footer; none on the title page |
| Links | link annotations in the PDF | ✓ 38 internal links |
| Metadata | PDF title/author | ✓ "Title of the Note" / "Author Name" |

## Failures found and fixed

1. **Every statement cited as "Theorem".** The aux file recorded
   `[theorem]` as the kind of every counter-sharing statement, so
   `\cref{lem:x}` would print "Theorem 0.2". *Cause:* the statements were
   declared before `cleveref` was loaded. *Fix:* the declarations moved to
   after `cleveref`; the aux file now records each environment's own kind.
2. **`\Cref` to a section failed on the second pass** ("Argument of
   `\cref@hyperlink` has an extra }"). *Cause:* only the lower-case
   `\crefformat` was set for sections, and `cleveref` derived the capitalised
   form by upper-casing the format's first token, which is the link
   argument. *Fix:* the `\Cref…` formats are set explicitly.
3. **Part entries in the contents read "0 Title"**, not "Part 0 — Title".
   *Cause:* `titlesec` leaves `article`'s `\part` contents writer in place,
   and that writer omits `\numberline`. *Fix:* `\part` is hand-written.
4. **A figure was deferred to a centred float-only page, and the algorithm's
   first step ran into its heading.** *Fix:* figure placement is `htb`, and
   float-only pages are top-aligned. The algorithm environment starts a
   paragraph after its heading, because an `amsthm` body that opens with a
   list otherwise attaches the heading to the first item.

## Caveat

Verified on TeX Live 2023 only. MiKTeX was not tested. The class avoids the
one package combination known to break there (`colortbl` with some
`array.sty` releases), but compatibility is not demonstrated.

## Revision 2026-11-30: no verification appendix

At the author's decision, the numerical-verification appendix was removed from the template. Checks belong in a script and test report kept with the source, never in the PDF; the formatting guide (§1 principle 3 and §15) records the rule. The template was rebuilt from a clean directory with two passes: exit 0, no warnings, no over/underfull boxes, and no "Numerical verification" text in the PDF.

## Revision 2026-12-01: syllabus and section in the subtitle

**Runtime:** clean rebuild 1.5 s (`latexmk -C`, then `latexmk -pdf`, two pdfLaTeX passes).

At the author's decision, the subtitle no longer holds "the one question this note answers". On its own on the title page, such a question often read as forced. The subtitle now names the course or syllabus and the section the note covers, on two lines. Intuition questions stay inside the sections. The formatting guide (§3 and the §18 class reference), `docs/student-notes.md` (Voice) and the class's header comment record the change; the class code is unchanged. Rebuilt from a clean directory: exit 0, no warnings, no over/underfull boxes. The text of page 1, extracted with `pdftotext`, is the title, the two subtitle lines, the author and the date, with no question.

**Follow-up (same day).** The subtitle was shortened to one line in three parts, e.g. "CIE 0606 (2028–2030) · Topic 4 · Objectives 4.1–4.5", without repeating the title. Rebuilt from clean: exit 0, no warnings, no over/underfull boxes.

**Second follow-up (2026-12-01).** The class now sets the subtitle in regular weight, normal size and dark grey (`\maketitle` in `lecturenotes.cls`), and the parts are separated by vertical bars: "CIE 0606 (2028–2030) | Topic 4 | Objectives 4.1–4.5". Bold navy at the title's colour made the reference line compete with the title. Rebuilt from clean: exit 0, no warnings, no over/underfull boxes.
