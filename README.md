# FlipCheck — When Is a Counterfactual Actually Actionable?

> **CS 725 · Foundations of Machine Learning** — A model can be flipped easily. FlipCheck asks whether the change that flips it could actually be done.

FlipCheck trains income classifiers (`<=50K` vs `>50K`), generates counterfactuals that flip the prediction, and then independently checks each suggestion against an explicit actionability policy. It measures the gap between *changing a model's answer* and *suggesting an admissible action* — it does not claim that following a suggestion will raise real income.

## How it works

```
Profile (<=50K) ──► Fixed classifier ──► Counterfactual search ──► Policy validator ──► Verdict
                                          ├─ Unconstrained: any feature may change
                                          └─ Constrained:   hours-per-week only (+1…+15, ≤65)
```

| Verdict | Meaning |
|---|---|
| `PASS` | No hard rule flagged the candidate (not proof of real-world feasibility) |
| `CAUTION` | Hard rules pass, but a practical limit is unverified (e.g. >10 extra hrs/week) |
| `BLOCKED` | Hard violation — immutable feature changed, hours out of range, or occupation changed without access |

The validator ([warning_system.py](cs725_starter/warning_system.py)) is transparent rules from [policy.json](cs725_starter/policy.json), not a second ML model. Immutable at decision time: `age`, `education-num`, `marital-status`, `capital-gain`. Actionable: `hours-per-week`. Conditional: `occupation`.

**Classifiers:** Logistic Regression and Random Forest (scikit-learn, threshold 0.5) on 6 features — `age`, `education-num`, `hours-per-week`, `capital-gain`, `occupation`, `marital-status`.

## What the demo shows (synthetic data, 100 negative queries/model)

| Classifier | Generator | Flips | Feasible flips |
|---|---|---:|---:|
| Logistic Regression | Unconstrained | 100/100 | 0/100 |
| Logistic Regression | Constrained | 17/100 | 17/100 |
| Random Forest | Unconstrained | 99/100 | 7/100 |
| Random Forest | Constrained | 14/100 | 14/100 |

Unconstrained search almost always flips the model — largely by editing history (age, education, capital gains). Once those edits are banned, far fewer flips survive. *Descriptive only:* the two searches use different candidate spaces/budgets, so this is not a causal effect of constraints. Full numbers: [classifier_metrics.json](cs725_starter/outputs/classifier_metrics.json) · [comparison_summary.csv](cs725_starter/outputs/comparison_summary.csv)

## Quick start

```bash
cd cs725_starter
python -m pip install -r requirements.txt

python run_demo.py --dataset synthetic        # trains models, runs experiment, builds dashboard
python -m pytest -q                           # tests for generator + validator
python inspect_profile.py --profile example_profile.json --dataset synthetic
```

Then open `cs725_starter/demo_dashboard.html` (offline, interactive) in a browser.

**Charts** (from the repo root, after a run):

```bash
python generate_graphs.py --results-dir cs725_starter/outputs --output-dir graphs
# open graphs/index.html  →  8 charts as PNG + SVG, with manifest and summary CSVs
```

**Real UCI Adult data:** place the official `adult.data` and `adult.test` in `cs725_starter/data/` (already bundled here), then run `python run_demo.py --dataset adult`. Synthetic mode uses 6,000 fabricated Adult-like rows from [data_pipeline.py](cs725_starter/data_pipeline.py) — a software demo, never to be reported as UCI Adult findings.

## Project structure

```
.
├── README.md                  # this file
├── generate_graphs.py         # saved outputs → 8 publication charts + gallery
├── graphs/                    # generated charts (PNG/SVG), index.html, manifest
└── cs725_starter/
    ├── run_demo.py            # train → evaluate → generate → validate → dashboard
    ├── data_pipeline.py       # UCI Adult loader + synthetic data generator
    ├── counterfactual.py      # auditable grid-search generators (not DiCE)
    ├── warning_system.py      # rule-based actionability validator
    ├── policy.json            # machine-readable strict policy (adult_strict_hypothetical_v1)
    ├── inspect_profile.py     # score one custom profile + its counterfactuals
    ├── make_dashboard.py      # builds the offline demo_dashboard.html
    ├── example_profile.json   # sample input for inspect_profile.py
    ├── data/  models/  outputs/
    └── reference_toy/         # minimal toy example of the counterfactual idea
```

Key outputs in `cs725_starter/outputs/`: `classifier_metrics.json` (accuracy/F1/AUC, confusion matrix), `per_query_results.csv` (one row per query × method), `comparison_summary.csv`, `demo_example.json` (one worked case), `query_examples.json`, `run_metadata.json`.

## Limitations

- A flip is a change in a **model score**, not a verified probability of earning more.
- `PASS` means only that this declared policy raised no flag; real feasibility is untested.
- No returned candidate means this small grid search failed — not that no counterfactual exists.
- Cost is in arbitrary effort units (1 per extra hour, 20 per occupation change), not money.
- Excluding `race`/`sex`/`fnlwgt` etc. keeps the prototype small; it is not a fairness claim.

## Next steps

Same DiCE generator for both methods with matched candidate/time budgets, an independent validator, strict vs relaxed policy comparison, a plausibility proxy, and sensitivity analysis.

---
*Data: Becker & Kohavi (1996), [Adult — UCI ML Repository](https://doi.org/10.24432/C5XW20) (CC BY 4.0). Detailed prototype notes: [cs725_starter/README.md](cs725_starter/README.md) · TA walkthrough: [cs725_starter/TA_DEMO.md](cs725_starter/TA_DEMO.md)*
