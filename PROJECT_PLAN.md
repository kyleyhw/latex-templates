# Project Development Plan
This document outlines the planned phases and tasks for developing latex-templates.

## Phase 1: Lecture notes
1.  [completed] Distil the formatting of an existing lecture-note series into a written specification.
    - [completed] Document skeleton, statement system, typography, figures, tables, references
    - [completed] Design values with rationale
2.  [completed] Native LaTeX class reproducing the design (`lecture-notes/lecturenotes.cls`).
3.  [completed] Generic `template.tex` exercising every element with placeholder text.
4.  [completed] Compile and render verification (`tests/reports/lecture-notes-compile.md`).

## Phase 2: CV
5.  [completed] Extract the layout machinery of an existing CV into a reusable template, with placeholder content and no personal information.
    - [completed] Vertical rhythm: four declared lengths, `\cventrygap` / `\cvlistgap`, `cvcolumns`
    - [completed] Eight section files, one per structural archetype, no archetype repeated
6.  [completed] Build scripts for macOS/Linux and Windows (`cv/build.sh`, `cv/build.ps1`).
7.  [completed] Formatting guide (`cv/docs/`): rhythm and its failure modes, section-file convention, verification, optional variant strategies.
8.  [completed] Compile and layout verification (`tests/reports/cv-compile.md`).


## Phase 3: School-level notes and exercise sheets
9.  [completed] `lecture-notes/studentnotes.sty`: optional add-on for school students (Big idea and Method boxes, numbered examples with answer lines, spacing), generalised from its use in a tutoring series.
    - [completed] `student-template.tex` and `docs/student-notes.md`
10. [completed] `exercises/`: exam-style exercise-sheet template (one-page front cover with an automatic marking grid since 2026-11-30) on the class and the add-on: question/solution links both ways, marks, working space, answer lines, mark-scheme codes (Cambridge and HKEAA conventions), multiple-choice grid.
    - [completed] `template.tex`, `README.md`, `docs/formatting-guide.md`
    - [completed] Two versions from one source, without and with answers (`template-with-answers.tex`).
11. [completed] Compile verification of both (`tests/reports/student-notes-compile.md`, `tests/reports/exercises-compile.md`).
12. [completed] Removed the numerical-verification appendix from all templates; checks are recorded in test reports, never in PDFs (formatting guide §1 principle 3, §15).
