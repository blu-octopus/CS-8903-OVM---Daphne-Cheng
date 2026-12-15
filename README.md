# GUIDeML — ACM TMIS manuscript (CS 8903)

**Paper source of truth** for *Generative User Interface (UI) Design Markup Language (GUIDeML): Design Compliance in the Generative AI Era* (TMIS-12-2026-0161).

Format: ACM `acmart` **single-column review** (`manuscript,screen,review`). After acceptance, switch to `acmsmall,screen`.

## Repo split (no duplicates)

| Repo | Role |
| --- | --- |
| **This repo** (`CS-8903-OVM---Daphne-Cheng`) | ACM paper only (`main.tex`, figures, bibliography) |
| [`gui-markup-language`](https://github.com/blu-octopus/gui-markup-language) | GUIDeML toolkit, benchmarks, test data, how to run |

Do not copy the bench into this repo, and do not keep a second live copy of `main.tex` in the code repo.

## Compile

**Overleaf:** New Project → Upload Project (zip this folder, or sync only these files). Settings → Compiler = **pdfLaTeX**, Main document = `main.tex`.

**Local:**

```bash
pdflatex main
bibtex main
pdflatex main
pdflatex main
```

## ScholarOne checklist (desk-reject items)

1. Title on ScholarOne must match the `\title{}` in `main.tex` exactly (**Design Compliance**, not “UI Design Compliance”).
2. Author names must match accounts: **Vijay K. Madisetti** (with middle initial), Daphne Cheng. Vijay must update his ScholarOne account if it still shows “Vijay Madisetti”.
3. No `(Fellow, IEEE)` on the author list (removed).
4. Single-column ACM review format (`\documentclass[manuscript,screen,review]{acmart}`).

## Layout

```
main.tex                 ACM manuscript
references.bib
figures/                 paper figures only
acmart.cls + ACM-*.bst   ACM class + bibliography style
acm*.bbx/.cbx/.dbx       ACM biblatex support
ieee-archive/            previous IEEE Access Overleaf dump (not for submit)
```

## Related code

Install and run the benchmark from the sibling public repo:

https://github.com/blu-octopus/gui-markup-language
