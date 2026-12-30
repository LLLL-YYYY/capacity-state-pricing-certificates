# Capacity-state certificates for exact continuous and finite-precision choice-based pricing

This repository archives the reproduction code, numerical comparisons and exact proof records for the extended R9 study. It is a research artifact, not a copy of the reference authors' software or raw survey data. The target paper is compared directly with Haering, Legault, Torres and Bierlaire, *Computers & Operations Research* 192 (2026), 107480, DOI: https://doi.org/10.1016/j.cor.2026.107480.

## Contents and verification

- `R6_original_proof_part*.zip`: original four-price continuous and binary64 proof archives (independent ZIP volumes).
- `R6_reviewer_experiments.zip`: numerical MILP, heterogeneous capacities, paired ablation, figure regeneration.
- `R7_extended_proof_part*.zip`: coordinate fixation and adaptive search, including extended stress and replay records.
- `R8_prefix_proof.zip`: five- and six-price incumbent-conditioned prefix certificates.
- `R9_speed_validation.zip`: latest actual author comparisons, source, replay scripts, and logs for twelve additional exact ledgers.
- `R9_figure_reproduction.zip`: updated vector architecture and timing graph script with the underlying summary JSONs.
- `PROOF_SUMMARY.json`, `paired_bha_summary.json`, `paired_bea_summary.json`: directly readable final result indices.
- `THEORY_R9.md`, `README_R9_CN.md`: mechanism and detailed protocol.
- `SHA256SUMS.txt`: digest of the artifact payloads. This manifest excludes itself.

From the directory containing these repository files:

```sh
sha256sum -c SHA256SUMS.txt
mkdir -p reproduction
for f in R6_original_proof_part*.zip R6_reviewer_experiments.zip R7_extended_proof_part*.zip R8_prefix_proof.zip R9_speed_validation.zip; do
  unzip -oq "$f" -d reproduction
done
cd reproduction
bash build_r9.sh
export OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1
python r9/author_prepare.py
python r9/build_repeat.py
python r9/matched_heuristic_v2.py
python r9/matched_exact.py
python r7/replay12_parallel.py r9/r9_hall_parallel_877.json
python r7/replay12_parallel.py r9/adaptive_extension_20_5_6_876.json
python r7/replay12.py r9/paired_official_*.json r9/exact_official_50_5_4_619.json r9/large_exact_official_*.json
```

Install Python 3.12 with NumPy, SciPy, Pandas and Matplotlib, C++17/GCC, GMP, Julia 1.11.7 and Combinatorics.jl 1.0.3. See the archived README files for previous-stage verification. Archives intentionally retain historical logs and checkpoint scripts; later stages should overlay earlier versions in the order shown. The independent ZIP volumes can be opened individually. For the updated diagrams, extract the figure archive separately and create an empty `figures` directory before running `python plot_r9_figures.py`.

Original source is fetched at commit `3ca4cddebb2c94dc19c6048dec7147e3a661cd69` from https://github.com/transp-or/scalable_choice_based_optimization_w_decomposition_and_breakpoints; parking data are obtained from https://transp-or.epfl.ch/data/parking.dat (SHA-256 cdc0de0528701c8ff3fde4bd7d4e4aff18b219b6c08856eb7dfe0f652c5c307c). Swissmetro data are retrieved from the pinned reference repository and verified by digest. No raw survey respondent records, third-party source files, compiled libraries or unpublished author declarations are included.

## Scope of the results

The new certificates cover 12 additional continuous cases, totaling 334,950 replayed proof nodes. The five- and six-price examples (250 and 100 rows, respectively) have attained strict rational maxima; the additional 250-row four-price example has a certified supremum and a nearby feasible witness. The earlier four-price binary64 results remain distinct.

The actual reference BHA and BEA runs use identical regenerated input matrices, capacities, priorities and bounds. Their numerical tie evaluator is not the strict rational ranking convention. The reported process-CPU ratios are same-machine three-repeat summaries. BHA CPU time improves on 12/12, wall time on 11/12; BEA CPU time improves on 6/7 completed pairs. The five-price multiworker comparison is not a matched-thread comparison. A timeout is not a completed exact result. The 50,000-row result is a feasible heuristic value, not a certified global optimum.

The repository is public for examination and reproducibility of the manuscript. Original third-party data and software remain subject to their respective terms.
