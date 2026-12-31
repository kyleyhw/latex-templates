# Exercises: formatting guide

The format of an exam-style exercise sheet built with `lecturenotes.cls` and
`studentnotes.sty`. [`template.tex`](../template.tex) contains every element
below once. Each rule is followed by its rationale.

## 1. Structure

| # | Element | Markup |
| :--- | :--- | :--- |
| 1 | Front cover: header, name and date, instructions, information, marking grid, links | `\examcover`, then the lists, `\markgrid`, `\examcontents` |
| 2 | One section per paper or question type | `\papersection{Section A: ...}` |
| 3 | Answers and explanations * | `\papersection{Answers and explanations}` |
| 4 | Questions by syllabus objective * | `\papersection{Questions by syllabus objective}` and a table |
| 5 | References * | `thebibliography` |

\* Only in the version with answers (§9).

- **`\papersection` instead of `\part`.** The class numbers Parts from 0,
  and "Part 0 — Section A" reads oddly on an exam paper. `\papersection`
  draws the same ruled navy heading on a fresh page without a number, and
  lists it in the contents.
- **A one-page front cover replaces the class's title and contents pages.**
  A real paper starts with a single cover saying what the paper is, how long
  it takes, how many marks it carries, and the rules; a mostly empty title
  page and a separate contents page delay the first question by two pages.
- **The cover imitates the real front cover**, with the examination's own
  rules (calculators, accuracy, total marks, timing) and, in the version with
  answers, one line saying that question numbers are links. *Rationale:* practising under the real
  instructions is part of the practice.
- **Sections follow the real papers**, e.g. "Section A: no calculator" and
  "Section B: calculator allowed", or "Section A: conventional questions" and
  "Section B: multiple-choice questions".

## 2. The front cover

```latex
\examcover{Course name\quad$\cdot$\quad Topic number}
  {Topic: Exercises}
  {\totalquestions{} questions\quad$\cdot$\quad \totalmarks{} marks\quad$\cdot$\quad ...}
\subsubsection*{Instructions}  ... itemize ...
\subsubsection*{Information}   ... itemize ...
\markgrid
\examcontents
```

| Command | Effect |
| :--- | :--- |
| `\examcover{course}{title}{summary}` | course and topic line, title over a navy rule, summary line, name and date lines; no running header on the cover |
| `\totalquestions`, `\totalmarks` | the number of questions and the total marks, counted from the questions themselves (`??` until the second run, like an unresolved reference) |
| `\markgrid` | the marker's grid: blocks of up to ten questions with their marks available and empty score boxes, then the total |
| `\examcontents` | one line of links to the sections with page numbers; nothing if the sheet has a single section |

- **The grid and the totals are built from the questions.** Each question
  adds up its `\mks` values and writes the total to the `.aux` file, so the
  grid appears on the second pdfLaTeX run and can never disagree with the
  marks printed on the questions. A question with no `\mks`, such as a
  multiple-choice question, counts as 1 mark.
- **The cover is set compactly** (small type, tight lists) so that it fits on
  one page. `\examcover` opens that setting and `\examcontents` closes it,
  so `\examcontents` must be the last thing on the cover.
- **Each `\papersection` records its title and page** for `\examcontents`,
  and sets the link target it jumps to.

## 3. Questions and answers

```latex
\begin{question}{q:key}
Stem of the question.
\begin{qparts}
  \item First part. \mks{2}
        \workspace{3cm}
        \answerline[$x =$]
\end{qparts}
\end{question}
...
\begin{solution}{q:key}
\textbf{Key idea.} The intuition, in one or two sentences.
...
\end{solution}
```

- **The key names both link targets.** Clicking "Question 3" jumps to its
  answer; clicking "Answer to Question 3" jumps back. Because the key, not the
  position, names the targets, a solution can sit anywhere after its
  question. Targets are raised by one line so that a jump shows the heading
  itself. In the version without answers the question headings are plain text.
- **Questions are numbered automatically** with their own counter;
  cite one with `\ref{q:key}`.
- **Parts** use `qparts`, labelled **(a)**, **(b)**, … in both the question
  and the solution.
- **Every solution opens with a Key idea**, the one thing to notice, before
  any working; then the working one step per line, the answer with
  `\answer{...}`, and where useful a *Common slip*. *Rationale:* a student
  who only reads the first line of each solution should still learn the
  method.

## 4. Marks, working space and answer lines

| Command | Effect | Rule |
| :--- | :--- | :--- |
| `\mks{n}` | `[n]` at the right margin, dropping to the next line if the part ends near the margin | every part carries its marks, as on the real paper |
| `\workspace{len}` | blank vertical space for working | about 1.5 cm per mark; more for sketches |
| `\answerline[prefix]` | a right-aligned dotted answer line, e.g. `\answerline[$x =$]` | one per part with a final answer; two or three bare lines for "explain" parts |

Let a long question take a page to itself rather than split across a page
break; `\needspace` or `\clearpage` fixes a bad break once the sheet has been
rendered and inspected.

## 5. Mark-scheme codes

`\ms{code}` sets a code at the right margin of a line of text;
`\msalign{code}` does the same on a line of `align*`, where `\hfill` has no
effect. Use the examination's own convention, and give a key at the start of
the answers.

| Examination | Codes |
| :--- | :--- |
| Cambridge (IGCSE, A level) | M1 method; A1 accuracy, dependent on the M before it; B1 independent; FT follow-through |
| HKEAA (HKDSE) | 1M method; 1A accuracy, dependent on the M before it; 1 independent; f.t. follow-through |

**The codes for each part must sum to its marks.** This is worth checking by
script (see §8): it is the most common error in a hand-written mark scheme.

## 6. Multiple choice

`\mcoptions{A}{B}{C}{D}` sets the four options in a 2 × 2 grid inside a
`question`, so multiple-choice questions keep the two-way links. The rows are
10 pt apart, enough for stacked fractions. Each solution gives the letter,
the key idea, brief working, and why the most tempting wrong option is
wrong.

## 7. Figures in questions

A sketch question prints blank axes in its working space, as a real paper
does. Draw them (and any figure in a solution) with a script, at the size
they should print, and include a figure narrower than the text width with
`\includegraphics[scale=1]{...}`: the class otherwise stretches every figure
to `\linewidth`, which enlarges its labels.

## 8. Checking

Before a sheet is used:

1. every answer, including every multiple-choice distractor, is checked
   independently by computer, by a script kept with the source, and the
   results are recorded in a test report: never in the sheet itself;
2. the mark codes of each part sum to its marks;
3. in the version with answers, both link targets, `q:<key>` and `a:<key>`,
   exist for every question (in a build with `\pdfcompresslevel=0 \pdfobjcompresslevel=0`, search the PDF
   for `(q:` and `(a:`);
4. the cover's totals (`\totalmarks`) agree with the total stated in the
   Information list, which is typed by hand;
5. the version without answers contains no solution heading or mark code
   (search the output of `pdftotext`);
6. the logs of both versions have no warnings or overfull or underfull boxes,
   and every page has been looked at.

## 9. Two versions from one source

| File | Builds |
| :--- | :--- |
| `<sheet>.tex` | the questions only, to work on |
| `<sheet>-with-answers.tex` | the same questions, then the answers, the objectives table and the references |

`<sheet>.tex` holds everything. The second file only switches the answers on:

```latex
\def\withanswers{}
\input{<sheet>}
```

- **`\ifshowanswers ... \fi`** surrounds the source from the answers section to
  just before `\end{document}`, and the cover's line about links to answers.
- **`\answerslabel`** ends the title and the cover title. It prints
  " with answers" in the second version and nothing in the first, so a printed
  sheet says which one it is.

*Rationale:* a sheet is often given out before its answers. One source means that
a correction to a question reaches both versions; with two separate files they
would drift apart. Build both after any change.
