# SIRACLE: Spectrum sensing benchmark

Research companion to Gupta, J., Saini, V., and Agarwal, A. K. (2027), *Physical Communication*, 82, 103539. DOI: https://doi.org/10.1016/j.phycom.2026.103539

This package preserves the existing simulation source, deterministic seeds, processed aggregate results, configuration, and tests. The final publisher PDF, confidential peer-review correspondence, original workspace environment and credentials are excluded.

## Quick start
Download and extract [SIRACLE-benchmark-v1.0.0.zip](SIRACLE-benchmark-v1.0.0.zip). Use Python 3.11. Open a terminal in the extracted repository:

    python -m venv .venv
    # Windows: .venv\Scripts\activate
    # macOS/Linux: source .venv/bin/activate
    python -m pip install -r RA_AVSS_Research/requirements.txt
    python demo.py --trials 100 --snr -10 --alpha 0.005
    cd RA_AVSS_Research
    python -m pytest -q
    python scripts/verify_project.py

The demo is a new small illustrative Gaussian experiment using the original detectors, NOT a published numerical result. It uses matched, independent, proper complex Gaussian paired samples and reports empirical rates and sensing samples. Results will vary with the seed and trial count. Under the stated null assumptions SIRACLE controls repeated monitoring; a non-crossing at the budget is inconclusive, not a vacancy certificate.

## Published results and reruns
- phycom_work/experiment/transfer_rates.csv and transfer_paired.csv: frozen transfer results. parameter_ablation.csv: joint parameter grid; theorem_applies flags the guaranteed conditions.
- phycom_work/baseline_results: published-comparator aggregate results and exact manifest.
- RA_AVSS_Research/results/revision: original revision CSV, figures, and manifests. Earlier experiments differ from final transfer comparisons; consult the article and companion README for scope.
- Run from the repository root: python phycom_work/experiment/run_phycom_confirmation.py --fig2-only (redraws the existing operating figure from CSV).
- Full reruns: python phycom_work/experiment/run_phycom_confirmation.py; python phycom_work/baseline_experiments.py; python phycom_work/calibration_headroom.py. These can be compute intensive; use a disposable working copy because outputs are overwritten.
- Core experiment runners: from RA_AVSS_Research, run python scripts/run_full_experiments.py and then scripts/run_revision_experiments.py, scripts/run_second_revision_experiments.py, and scripts/run_version3_experiments.py. Large raw arrays and TIFFs are intentionally omitted from this compact archive; rerun to generate them.

## Scientific limits
The paper reports a matched-exchangeability guarantee and bounded independent Gaussian mismatch guarantee under specified conditions, rather than guaranteed vacancy, universal superiority, or robustness to arbitrary drift. Fixed-window energy-ratio sensing had higher power in the tested Gaussian settings and tuned soft betting did better in the tested block-Rayleigh cases. Computational and calibration costs constrain use.

## Citation
See CITATION.cff; cite the article when referring to the method or published experiments.

## License
Original code and software documentation: MIT. Original simulation-result CSVs: CC BY 4.0 (see DATA-LICENSE.md). No publisher PDF is included.

## Verification
On Python 3.11.5 with the pinned dependencies, 72 tests passed, the 100-trial illustrative demo ran, the 15 source PNGs and completed run manifest were verified, and the Figure 2 redraw command completed. Full Monte Carlo reruns were not performed for this release; included aggregate data preserves the existing outputs.

