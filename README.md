# FlipCheck

**Can you actually do what the model suggests?**

FlipCheck is a small Python project that tests this question.

It builds a model that predicts if a person earns `<=50K` or `>50K`. Then it tries to find the smallest change that would flip the prediction to `>50K` — for example, working a few more hours a week.

But flipping a model is easy if you cheat. You can just say *"be 20 years older"* or *"already have a degree"*. No one can do that today.

So FlipCheck has a second step: a simple set of rules that checks if a suggestion is realistic or not.

## A quick example

| Suggestion | Model flips? | FlipCheck says |
|---|---:|---|
| Age 30 → 50 | Yes | ❌ Blocked — you can't change your age |
| Hours 35 → 60 hrs/week | Yes | ❌ Blocked — too big a jump (max +15, up to 65) |
| Hours 35 → 42 hrs/week | Yes | ✅ Pass — small, allowed change |
| Hours 35 → 48 hrs/week | Yes | ⚠️ Caution — allowed, but +13 hrs may not be easy in real life |

That is the whole idea: **a good suggestion should flip the model *and* be something a person could actually do.**

## How it works

1. **Train** — Two models (Logistic Regression and Random Forest) learn from 6 fields: age, education, work hours, capital gain, job, and marital status.
2. **Suggest** — For people predicted as `<=50K`, FlipCheck searches for a changed profile the model scores as `>50K`. It tries two ways:
   - *Without rules* — any field can change.
   - *With rules* — only work hours can change (+1 to +15 hrs, max 65/week).
3. **Check** — Every suggestion is checked against the rules in [policy.json](cs725_starter/policy.json):
   - `PASS` — no rule broken
   - `CAUTION` — allowed, but hard in practice (e.g. a big jump in hours)
   - `BLOCKED` — breaks a hard rule (changing age, education, marital status, or capital gain; changing job without a way into that job)
4. **Report** — Results are saved as JSON/CSV, plus an offline dashboard and charts you can open in a browser.

The rule checker is plain code in [warning_system.py](cs725_starter/warning_system.py) — not another ML model — so you can read exactly why something was blocked.

## Key findings

> **Read this first:** the numbers below are from the built-in **synthetic demo data** (6,000 fabricated rows, 100 queries per model, seed 42). They show the pipeline works and illustrate the flip-vs-feasibility gap — they are **not evidence about real people**. For a citable result, re-run with `--dataset adult` (see [Demo data vs real data](#demo-data-vs-real-data)) and quote those numbers instead. Full methodology, discussion, and the course report/slides are submitted via the course portal and are intentionally not in this repo.

**Classifiers** (synthetic hold-out, n=1,500):

| Model | Accuracy | F1 (>50K) | ROC AUC |
|---|---:|---:|---:|
| Logistic Regression | 0.790 | 0.432 | 0.781 |
| Random Forest | 0.787 | 0.395 | 0.763 |

**Counterfactuals** (100 predicted `<=50K` profiles per model):

| Model | Method | Flipped | Passed rules |
|---|---|---:|---:|
| Logistic Regression | Without rules | 100/100 | 0/100 |
| Logistic Regression | With rules | 17/100 | 17/100 |
| Random Forest | Without rules | 99/100 | 7/100 |
| Random Forest | With rules | 14/100 | 14/100 |

![Flip rate vs feasible flip rate](graphs/04_flip_vs_feasible.png)

What this shows:

- **Flipping is easy; flipping feasibly is hard.** Almost every unconstrained suggestion changes the model's mind, but 93–100% break the actionability rules — most often by changing age, education, or capital gain.
- **Constraining the search trades coverage for validity.** Restricting changes to `hours-per-week` (+1 to +15, max 65) flips far fewer profiles (14–17%), but every flip it returns passes the checker.
- **The gap, not either number alone, is the finding.** Reporting only flip rate would overstate how useful model suggestions are by roughly 6x on this demo.
- **Caveat on the comparison:** the two searches use different candidate budgets and the constrained search pre-filters rule-breaking candidates, so "100% of constrained flips pass" is partly by construction. Treat this as a demonstration; a fair head-to-head needs the same generator and budget for both methods (see [Ideas for later](#ideas-for-later)).

Reproduce these tables from `cs725_starter/outputs/classifier_metrics.json` and `cs725_starter/outputs/comparison_summary.csv` after a run; more charts are in [graphs/index.html](graphs/index.html).

## Try it

You need Python 3.10+.

```bash
cd cs725_starter
pip install -r requirements.txt

# Train the models and run the full experiment
python run_demo.py --dataset synthetic

# Run the tests
python -m pytest -q
```

Then open `cs725_starter/demo_dashboard.html` in your browser. It works offline — click through real generated cases and compare suggestions with and without rules.

**Check one person:**

```bash
python inspect_profile.py --profile example_profile.json --dataset synthetic
```

Edit [example_profile.json](cs725_starter/example_profile.json) to try your own profile.

**Make the charts** (from the repo root, after a run):

```bash
python generate_graphs.py --results-dir cs725_starter/outputs --output-dir graphs
# then open graphs/index.html
```

## Demo data vs real data

By default it runs on **fake data** — 6,000 made-up, Adult-like rows so you can try everything right away. It proves the code works, not anything about real people.

To use the real [UCI Adult](https://doi.org/10.24432/C5XW20) data, put `adult.data` and `adult.test` in `cs725_starter/data/` (copies are already there) and run:

```bash
python run_demo.py --dataset adult
```

## What you get

Results land in `cs725_starter/outputs/`:

| File | What is in it |
|---|---|
| `classifier_metrics.json` | How well each model did (accuracy, F1, ROC AUC) |
| `comparison_summary.csv` | How many suggestions flipped the model, and how many passed the rules |
| `per_query_results.csv` | One row per person tried, for both methods |
| `demo_example.json` | One full worked example |
| `demo_dashboard.html` | Interactive page to explore the results (in `cs725_starter/`) |

See [Key findings](#key-findings) above for the summary tables. Note those numbers come from the synthetic demo run, not the real Adult data.

## Project layout

```
generate_graphs.py        # turns saved results into charts
graphs/                   # generated charts + gallery page
cs725_starter/
  run_demo.py             # train → suggest → check → save → dashboard
  data_pipeline.py        # loads real data, makes the fake demo data
  counterfactual.py       # searches for profile changes that flip the model
  warning_system.py       # the rule checker (Pass / Caution / Blocked)
  policy.json             # the rules, in one readable file
  inspect_profile.py      # try a single profile
  make_dashboard.py       # builds the offline dashboard
  data/  models/  outputs/
```

## Good to know

- Flipping the model does **not** mean the person's real income will go up. The model only learned patterns in past data.
- `PASS` just means "no rule in our short list complained" — not "this will definitely work for you".
- If FlipCheck finds nothing, it means *this search* found nothing — not that no good change exists.
- The "cost" in the results is a rough effort score (1 point per extra hour, 20 for changing jobs), not money.
- Rules are easy to change: edit [policy.json](cs725_starter/policy.json) and the checker follows.

## Ideas for later

- Use a stronger suggestion engine (e.g. DiCE) with the same search budget for both methods, so the comparison is fairer.
- Add a strict vs relaxed rules comparison.
- Check that suggested profiles also look like real people in the data.

---
Built with Python, pandas, and scikit-learn. Data credit: Becker & Kohavi (1996), *Adult*, UCI Machine Learning Repository (CC BY 4.0). More detail: [prototype notes](cs725_starter/README.md).
