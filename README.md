# IFRS 9 ECL model in Python

A small, runnable expected credit loss (ECL) model for IFRS 9 / AASB 9. It goes from loan data to a scenario-weighted ECL in one notebook, using a synthetic mortgage book.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/atcreditrisk/ifrs9-ecl-python/blob/main/Build_an_IFRS_9_ECL_Model.ipynb)

**To run it:** open it in Colab, then choose **Runtime > Run all**. There is nothing to install or upload.

**New to Colab?** Follow the [step-by-step guide with screenshots](https://atcreditrisk.blogspot.com/2026/12/run-ifrs-9-ecl-model-in-your-browser-no.html). Google will warn you that it did not write this notebook, which is normal for notebooks loaded from GitHub.

## What does the notebook do?

1. Creates a synthetic loan history (75,000 loan-years) and a current book (5,000 loans, $1.94 billion)
2. Fits a probability of default (PD) model and tests it on years it has not seen
3. Adds three economic scenarios and converts the PD to a point-in-time view
4. Assigns Stage 1, 2 and 3
5. Calculates loss given default (LGD) and ECL
6. Runs seven checks on the result
7. Shows what happens when you change an assumption

## What result should I get?

| Scenario | Weight | ECL |
|---|---|---|
| Baseline | 60% | $1.39m |
| Mild downturn | 30% | $1.91m |
| Severe | 10% | $4.41m |
| **Weighted** | | **$1.85m** |

![ECL by scenario, synthetic data](ecl_by_scenario.png)

Using the baseline alone would understate ECL by 25%, because losses rise faster in bad times than they fall in good times.

## Who is it for?

Analysts, accountants and auditors who want to understand how an ECL model works, or who are preparing for a credit risk interview.

## What does it leave out?

It is simplified on purpose. It has no cure or payment-holiday rules, no LGD estimated from actual recoveries, no risk grades, no cycle index estimated from default history, and no explanation of ECL movements between periods.

The full version covers those steps, with a 50,000-loan synthetic book, automated tests and a guide for each step: [IFRS 9 ECL Modelling](https://atcreditrisk.gumroad.com/l/ifrs9-ecl-modelling) (paid). It comes as a Claude skill, and its Python scripts can also be run without Claude.

## Learn more

- [10 ECL Interview Questions](https://atcreditrisk.gumroad.com/l/ecl-interview-questions) (free PDF)
- [How to Build an IFRS 9 ECL Model Step by Step](https://atcreditrisk.blogspot.com/2026/12/how-to-build-ifrs-9-ecl-model-step-by.html)
- [Stress Testing IFRS 9 ECL for ICAAP](https://atcreditrisk.blogspot.com/2026/12/stress-testing-ifrs-9-ecl-for-icaap.html)
- [How to Select Risk Drivers for a PD Model](https://medium.com/@atcreditrisk/how-to-select-risk-drivers-for-a-pd-model-543f754e347c)

## Run it on your own computer

```
pip install -r requirements.txt
jupyter notebook Build_an_IFRS_9_ECL_Model.ipynb
```

## Please note

All data is synthetic. No figure comes from a real lender. This is general educational material, not accounting, regulatory or career advice. Made by AT Credit Risk with AI assistance.

You may use and adapt the notebook for your own learning. Please do not resell it.
