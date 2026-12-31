# Student notes add-on

The optional package [`studentnotes.sty`](../studentnotes.sty) adapts
`lecturenotes.cls` for notes and exercise sheets written for school students.
It changes nothing in the class: a note loads it straight after the class.

```latex
\documentclass{lecturenotes}
\usepackage{studentnotes}
```

[`student-template.tex`](../student-template.tex) uses every element for
notes once; [`../../exercises/`](../../exercises/README.md) uses the
exercise-sheet elements. The class's own elements and rules are in the
[formatting guide](formatting-guide.md), and they all still apply.

## Why an add-on rather than a change to the class

The class is written for readers with a mathematical background: compact
paragraphs, statements in the theorem–proof style, and no worked examples as
such. A school student reading alone needs more room on the page, the
intuition before the definition, worked examples that end in a clear answer,
and practice in the form of the real examination. These additions live in a
separate package so that the class stays unchanged for its original purpose
and either can be updated without touching the other.

## Elements for notes

| Command / environment | Purpose | Rationale |
| :--- | :--- | :--- |
| `bigidea` | shaded box headed **Big idea**: the intuition, in two or three plain sentences | placed *before* the definition it motivates, so that the reader knows why the definition is needed before meeting it |
| `example[name]` | numbered worked example on the class's shared counter | an example is located by its number like any statement (Example 4.7 sits between Definition 4.6 and Method 4.8) and cited with `\cref` |
| `\answer{...}` | the example's final answer on a line of its own, after a bold **Answer:** | the reader can find the result of every example at a glance |
| `method[name]` | the class's boxed `algorithm`, headed **Method** | "Method" reads naturally to a student; "Algorithm" does not |
| paragraph skip | 10 pt instead of the class's 6 pt | a little under one blank line at 11 pt: each step of an argument is visibly separate |

## Elements for exercise sheets

See [`exercises/docs/formatting-guide.md`](../../exercises/docs/formatting-guide.md):
`\ifshowanswers`, `\answerslabel`, `\examcover`, `\markgrid`, `\examcontents`, `\totalmarks`,
`\totalquestions`, `question`, `solution`, `qparts`, `\mks`, `\workspace`,
`\answerline`, `\ms`, `\msalign`, `\mcoptions`, `\papersection`.

## Voice

The add-on supports a style; it does not enforce one. The notes it was written
for introduce each idea with a puzzle the reader's existing tools cannot
settle, show why each definition is forced by what we want to keep true,
check results against known cases, state the moral of each section in one
sentence, and follow each idea with a short *Quick check* whose answer is in
a footnote. The puzzles go inside the sections, where they arrive with their
context, not on the title page: there the subtitle names the syllabus and the
section the note covers.
