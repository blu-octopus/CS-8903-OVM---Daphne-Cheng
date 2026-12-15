# GUIDeML — CS 8903 manuscripts

**Paper:** *Generative User Interface (UI) Design Markup Language (GUIDeML): Design Compliance in the Generative AI Era*

| File | Venue | Format |
| --- | --- | --- |
| `main.tex` | ACM TMIS (TMIS-12-2026-0161) | ACM `acmart` single-column review (`manuscript,screen,review`) |
| `main-TAI.tex` | IEEE Transactions on Artificial Intelligence | IEEE `IEEEtran` journal two-column (+ Impact Statement) |

OJCS is at the annual author quota; TAI is the IEEE alternate venue.

## Repo split

| Repo | Role |
| --- | --- |
| **This repo** (`CS-8903-OVM---Daphne-Cheng`) | Paper sources (`main.tex`, `main-TAI.tex`, figures, bibliography) |
| [`gui-markup-language`](https://github.com/blu-octopus/gui-markup-language) | GUIDeML toolkit, benchmarks, test data |

## Compile

**Overleaf:** pdfLaTeX. Set Main document to `main.tex` (ACM) or `main-TAI.tex` (IEEE TAI).

```bash
# ACM TMIS
pdflatex main && bibtex main && pdflatex main && pdflatex main

# IEEE TAI
pdflatex main-TAI && bibtex main-TAI && pdflatex main-TAI && pdflatex main-TAI
```

### TAI notes

- Required **Impact Statement** (100–150 words) is included after the abstract.
- Double-anonymous: set `\TAIanonymizetrue` near the top of `main-TAI.tex` before generating the submission PDF.
- Template uses stock `IEEEtran` journal mode (IEEE Author Center / template selector). Official `IEEEtai.cls` can replace it later if preferred.

### ACM TMIS checklist

1. Title on ScholarOne must match `\title{}` in `main.tex` exactly (**Design Compliance**).
2. Author names: **Vijay K. Madisetti**, Daphne Cheng.
3. No `(Fellow, IEEE)` on the ACM author list.
4. Single-column ACM review format.

## Layout

```
main.tex / main-TAI.tex
references.bib
figures/
acmart.cls + ACM-Reference-Format.bst   # ACM
IEEEtran.cls + IEEEtran.bst             # IEEE TAI
ieee-archive/                           # prior IEEE Access dump (not for submit)
```

## Related code

https://github.com/blu-octopus/gui-markup-language
