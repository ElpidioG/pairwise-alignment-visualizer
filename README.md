# Pairwise Alignment Visualizer

Aligns two sequences and shows how the alignment is built, step by step.

**Status:** in progress · Level 3 · Real data and public APIs · Project 8 of my [bioinformatics portfolio](https://github.com/ElpidioG?tab=repositories)

**Live demo:** coming soon

## Features

- [ ] Needleman–Wunsch (global) and Smith–Waterman (local) implemented from scratch
- [ ] Results checked against `Bio.Align.PairwiseAligner`
- [ ] Sliders for match, mismatch and gap scores
- [ ] Scoring-matrix heatmap with the traceback path highlighted
- [ ] Identity %, gaps and aligned strings

## Tech stack

- Python 3
- Streamlit
- Biopython
- NumPy
- Plotly
- pytest

**Concepts:** Dynamic programming, sequence alignment, heatmaps

## Run locally

```bash
git clone https://github.com/ElpidioG/pairwise-alignment-visualizer.git
cd pairwise-alignment-visualizer
pip install -r requirements.txt
streamlit run app.py
```

Run the tests with `pytest`.

## Project structure

```
pairwise-alignment-visualizer/
├── app.py              # Streamlit app
├── data/               # sample input files
├── tests/              # pytest tests
├── requirements.txt
└── README.md
```

## What I learned

_To be written when the project is finished._

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
