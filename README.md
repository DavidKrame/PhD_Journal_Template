# PhD Research Journal — LaTeX Template

## What this is

A structured LaTeX template for recording PhD research progress,
month by month.  The main file (`main.tex`) compiles everything;
each month lives in its own file under `months/`.

Inspired by my PhD journal: the goal is to write *enough detail
to reconstruct your reasoning six months later*, while keeping the
structure consistent enough that you can navigate the document quickly.

---

## File structure

```
main.tex                   ← compile this file
months/
  _MonthTemplate.tex       ← copy this when starting a new month
  November2025.tex         ← worked example (fully filled in)
  December2025.tex         ← minimal stub
  January2026.tex          ← minimal stub
  February2026.tex         ← ...
  March2026.tex
  April2026.tex
  May2026.tex
  June2026.tex
  July2026.tex
  August2026.tex
  September2026.tex
  October2026.tex
figures/                   ← put your images here 
```

---

## How to start a new month

1. Copy the template:
   ```
   cp months/_MonthTemplate.tex months/February2026.tex
   ```
2. Fill in the `\part` heading and the **Month Overview** section first —
   even bullet points are fine.
3. Uncomment the matching `\input` line in `main.tex`.
4. Add sections throughout the month as you work.

---

## Writing conventions

| Pattern | When to use |
|---|---|
| `\section{\uline{Title}}` | Main topic, paper summary, or experiment |
| `\subsection*{...}` | Sub-topic within a section (unnumbered) |
| `\subsection{References Consulted}` | **Always** close a section with this |
| `\section*{Supervisor Feedback}` | Email or meeting notes |
| `\section*{End-of-Month Assessment}` | Written at the end of the month |

### Status macros

Defined in `main.tex` — use them consistently:

| Macro | Colour | Meaning |
|---|---|---|
| `\done{text}` | teal | Completed, result is solid |
| `\todo{text}` | red | Must do, possibly urgent |
| `\plan{text}` | blue | Intended for this or next month |
| `\question{text}` | orange | Open question, revisit later |

---

## Tips from experience

- **Write the overview on Day 1** of the month, not Day 30.
  Even a rough task list gives you something to measure against.
- **One section per paper/topic** — resist the urge to merge.
  Separate sections are much easier to find later.
- **Record supervisor feedback verbatim** (or nearly so) in the
  `Supervisor Feedback` section.  Paraphrasing loses nuance.
- **Close every section with references**, even if it is just one URL.
- **Use `\question{}` liberally** — unresolved questions that are
  written down are questions that eventually get answered.
- **Figures go in `figures/`** with descriptive names, e.g.
  `figures/ac_dc_comparison_nov2025.png`.

---

## Compiling

```bash
pdflatex main.tex
pdflatex main.tex   # second pass for table of contents
```

Or with latexmk (recommended):
```bash
latexmk -pdf main.tex
```
