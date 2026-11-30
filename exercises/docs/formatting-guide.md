# Exercises: formatting guide

The format of an exam-style exercise sheet built with `lecturenotes.cls` and
`studentnotes.sty`. [`template.tex`](../template.tex) contains every element
below once. Each rule is followed by its rationale.

## 1. Structure

| # | Element | Markup |
| :--- | :--- | :--- |
| 1 | Title page and contents | `\maketitle`, `\tableofcontents` |
| 2 | Instructions and information | `\papersection{Instructions and information}` |
| 3 | One section per paper or question type | `\papersection{Section A: ...}` |
| 4 | Answers and explanations | `\papersection{Answers and explanations}` |
| 5 | Questions by syllabus objective | `\papersection{Questions by syllabus objective}` and a table |
| 6 | Numerical verification | `\appendix` `\section{Numerical verification}` |
| 7 | References | `thebibliography` |

- **`\papersection` instead of `\part`.** The class numbers Parts from 0,
  and "Part 0 — Section A" reads oddly on an exam paper. `\papersection`
  draws the same ruled navy heading on a fresh page without a number, and
  lists it in the contents.
- **The instructions page imitates the real front cover**, with the
  examination's own rules (calculators, accuracy, total marks, timing) and
  one line saying that question numbers are links. *Rationale:* practising
  under the real instructions is part of the practice.
- **Sections follow the real papers**, e.g. "Section A: no calculator" and
  "Section B: calculator allowed", or "Section A: conventional questions" and
  "Section B: multiple-choice questions".

## 2. Questions and answers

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
  itself.
- **Questions are numbered automatically** with their own counter;
  cite one with `\ref{q:key}`.
- **Parts** use `qparts`, labelled **(a)**, **(b)**, … in both the question
  and the solution.
- **Every solution opens with a Key idea**, the one thing to notice, before
  any working; then the working one step per line, the answer with
  `\answer{...}`, and where useful a *Common slip*. *Rationale:* a student
  who only reads the first line of each solution should still learn the
  method.

## 3. Marks, working space and answer lines

| Command | Effect | Rule |
| :--- | :--- | :--- |
| `\mks{n}` | `[n]` at the right margin, dropping to the next line if the part ends near the margin | every part carries its marks, as on the real paper |
| `\workspace{len}` | blank vertical space for working | about 1.5 cm per mark; more for sketches |
| `\answerline[prefix]` | a right-aligned dotted answer line, e.g. `\answerline[$x =$]` | one per part with a final answer; two or three bare lines for "explain" parts |

Let a long question take a page to itself rather than split across a page
break; `\needspace` or `\clearpage` fixes a bad break once the sheet has been
rendered and inspected.

## 4. Mark-scheme codes

`\ms{code}` sets a code at the right margin of a line of text;
`\msalign{code}` does the same on a line of `align*`, where `\hfill` has no
effect. Use the examination's own convention, and give a key at the start of
the answers.

| Examination | Codes |
| :--- | :--- |
| Cambridge (IGCSE, A level) | M1 method; A1 accuracy, dependent on the M before it; B1 independent; FT follow-through |
| HKEAA (HKDSE) | 1M method; 1A accuracy, dependent on the M before it; 1 independent; f.t. follow-through |

**The codes for each part must sum to its marks.** This is worth checking by
script (see §7): it is the most common error in a hand-written mark scheme.

## 5. Multiple choice

`\mcoptions{A}{B}{C}{D}` sets the four options in a 2 × 2 grid inside a
`question`, so multiple-choice questions keep the two-way links. The rows are
10 pt apart, enough for stacked fractions. Each solution gives the letter,
the key idea, brief working, and why the most tempting wrong option is
wrong.

## 6. Figures in questions

A sketch question prints blank axes in its working space, as a real paper
does. Draw them (and any figure in a solution) with a script, at the size
they should print, and include a figure narrower than the text width with
`\includegraphics[scale=1]{...}`: the class otherwise stretches every figure
to `\linewidth`, which enlarges its labels.

## 7. Checking

Before a sheet is used:

1. every answer, including every multiple-choice distractor, is checked
   independently by computer, and the checks are listed in Appendix A;
2. the mark codes of each part sum to its marks;
3. both link targets, `q:<key>` and `a:<key>`, exist for every question (in a
   build with `\pdfcompresslevel=0 \pdfobjcompresslevel=0`, search the PDF
   for `(q:` and `(a:`);
4. the log has no warnings or overfull or underfull boxes, and every page has
   been looked at.
