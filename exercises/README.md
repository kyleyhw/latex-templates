# Exercises

An exam-style exercise sheet built on `lecturenotes.cls` with the
`studentnotes.sty` add-on: a one-page front cover in the manner of an
examination paper (instructions, information and a marking grid built from
the questions' marks), structured and multiple-choice sections with marks
and working space, and an answer section whose solutions are linked to their
questions in both directions and carry mark-scheme codes. One source builds
two sheets, one with the questions only and one with the answers.

```
exercises/
├── template.tex              every element once, with placeholder questions; builds the questions only
├── template.pdf              template.tex, compiled
├── template-with-answers.tex two lines: template.tex with the answers switched on
├── template-with-answers.pdf template-with-answers.tex, compiled
├── lecturenotes.cls          copy of ../lecture-notes/lecturenotes.cls
├── studentnotes.sty          copy of ../lecture-notes/studentnotes.sty
├── README.md                 this file
└── docs/
    └── formatting-guide.md   every element, with its rationale
```

The class and the add-on are copies, so that this directory is
self-contained like the others; keep them identical to the files in
`../lecture-notes/` (the compile test checks this).

## Documentation

- [Formatting guide](docs/formatting-guide.md): the sheet's structure, the
  front cover and marking grid, the two versions, the question and answer machinery, marks and mark-scheme codes, working space,
  multiple choice, figures in questions, and checking.
- [Student notes add-on](../lecture-notes/docs/student-notes.md): the notes
  elements of `studentnotes.sty`.

## Usage

Copy the directory, rename `template.tex` and `template-with-answers.tex`
(and the file name in the `\input` of the second), and replace the
placeholder questions. Build with two pdfLaTeX passes (contents, the question–answer links
and the "x of y" footer need the second):

```bash
pdflatex template.tex && pdflatex template.tex
```

```bash
pdflatex template-with-answers.tex && pdflatex template-with-answers.tex
```

The results are [`template.pdf`](template.pdf) and
[`template-with-answers.pdf`](template-with-answers.pdf).
