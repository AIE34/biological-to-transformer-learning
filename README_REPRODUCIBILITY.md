# Reproduction guide

## Tools

- Python 3.13 or later
- NumPy, PyTorch, Matplotlib
- TeX Live with `pdflatex` and `bibtex`
- Internet access when fetching public source data and rerunning human-data analyses

Reference environment: PyTorch 2.11, NumPy 2.5, Matplotlib 3.11, two CPU threads. Numerical differences may occur across platforms.

## Build the manuscript

The complete versioned LaTeX source and figures are in the Zenodo archive: https://doi.org/10.5281/zenodo.25288007. The main manuscript source is also available in `paper/B2T.tex`.

```text
pdflatex -halt-on-error B2T.tex
bibtex B2T
pdflatex -halt-on-error B2T.tex
pdflatex -halt-on-error B2T.tex
```

## Synthetic analyses

Run from `code/`, directing generated outputs to a disposable working copy because scripts regenerate tables and figures:

```text
python directional.py
python verify.py
python experiment.py
python branch.py
python update.py
python reversal.py
python reversal.py --grouped
python reversal_report.py
python report.py
python check.py
```

The synthetic work covers 260 model-fit conditions across sequence prediction, imposed masks, shared updates and relational transfer. These are computational demonstrations, not independent human replications or evidence of biological validity.

## Public human-data analyses

The versioned archive includes a `reproduce.py` pipeline and all Python scripts. It obtains event tables from OpenNeuro `ds003772` v1.0.1 and published network-analysis summaries from Kao et al.'s fixed public commit (`50713004b891d420b38a61e5b5df53506767b21a`) in a disposable working directory. These source files are not redistributed in this repository.

## Interpretation limits

1. The behavioral dataset covers 32 participants and one task family; person-held-out folds do not establish generalization to new skills, sites or populations.
2. Published NMF network components were estimated across the entire cohort. Downstream fitting holds out people, but the representation is transductive. The temporal guard does not undo upstream preprocessing.
3. Sparse-label analyses mask recorded responses; participants actually completed the original task. They do not estimate the effect of reducing reporting during data acquisition.
4. Some sensitivity schedules followed inspection of initial results. Participant-resampling intervals condition on fixed fitted predictions and omit retraining and selection uncertainty.
5. The adaptive public baseline outperformed neural-feature students on the studied task. This result is specific to this measurement, teaching objective and task; it does not falsify every B2T design.
6. No new human experiment was conducted. The matched-continuation study is proposed future work.
