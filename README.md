# Biological-to-Transformer Learning

**Can Neural Supervision Teach Reusable Predictive States?**

Initial research release `0.1.0`, prepared for feedback and further revision before journal submission. This is a preprint, not a peer-reviewed or accepted manuscript.

- [Manuscript PDF](paper/B2T.pdf)
- [LaTeX source and references](paper/)
- [Reproduction guide](README_REPRODUCIBILITY.md)
- [Code](code/)
- [Aggregate results](results/)
- [Citation](CITATION.cff)

Two people can give the same answer yet respond differently to the next piece of evidence. Can recordings of human learning teach a Transformer to anticipate such revisions after the recording channel is removed? We formulate Biological-to-Transformer learning (B2T) as transfer of a state defined by predictions under possible continuations. We derive conditions for linear measurements to cover future queries, show why behavior alone need not distinguish a learned rule from a hidden initial condition, and obtain a cost threshold for additional measurements in a controlled Gaussian system. In a synthetic transfer task, paired supervision reduces revision error from 0.2640 to 0.0695, but a calibrated public statistic reaches 0.0684. We then test the architecture against 15,358 human decisions from 32 participants. A teacher given earlier reports improves prediction while it retains access to them; little of this advantage survives in a student given only public outcomes. In an exploratory analysis of imaging-derived network states, a correctly paired student scores 7.068 absolute error, compared with 7.065 using another participant's features and 6.925 for an adaptive public filter. The network basis was estimated across the cohort. These results distinguish a useful supervision target from a useful biological source and identify the controls needed to establish that recordings save explicit teaching.

## Data and interpretation

No participant-level event records, imaging, imaging-derived matrices, participant predictions, or fitted weights are included. The OpenNeuro behavioral data are version-pinned and marked CC0 by the source dataset. Published network summaries are obtained from the authors' public repository at a fixed commit when reproducing the analysis. See `NOTICE.md` and the reproduction guide.

The human analyses are exploratory retrospective secondary analyses. The released network representation was estimated across the full participant cohort, so downstream held-out predictions do not establish inductive neural transfer. No new human experiment was conducted; the prospective matched-continuation study is a proposal. The public adaptive baseline outperformed the neural-feature students on the studied task. Sensitivity schedules were examined after initial results.

## Release

- GitHub source: https://github.com/AIE34/biological-to-transformer-learning
- Version tag: `v0.1.0`
- Zenodo DOI: assigned after archive publication; will be linked here and in `CITATION.cff`.

See `README_REPRODUCIBILITY.md` for methods, source-data acquisition, software requirements and limitations. Licenses cover original manuscript text/figures (CC BY 4.0) and code (MIT); third-party materials retain their own terms.
