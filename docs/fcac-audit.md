# FCAC benchmark audit — Week 1

Observation date: December 27, 2026. AI-assisted live form tests; Julie independently reproduced Case A and provided a screenshot matching the figures. Cases B and C were run live by ChatGPT and remain for Julie to reproduce if personal verification is required. Review the audit before committing. Source: [FCAC Credit Card Payment Calculator](https://itools-ioutils.fcac-acfc.gc.ca/CCPC-CPCC/CCPC-CPCC-eng.aspx). No real borrower data.

## Inputs and behavior
FCAC takes a starting balance, annual interest rate (%), minimum dollar floor, minimum percentage of balance, monthly extra above minimum, and fixed monthly payment. It chooses the greater of the floor or percentage amount for the first minimum. A Calculate button submits inputs and shows results. It assumes an existing carried balance with no grace period, no additional transactions, and excludes optional fees. The card issuer's actual method may differ.

## Three live tests

| Case | Balance | APR | Minimum floor | Minimum % | First minimum | Extra | Fixed |
|---|---:|---:|---:|---:|---:|---:|---:|
| A — default | $1,000 | 18% | $10 | 3% | $30 | $5 | $100 |
| B — medium | $2,000 | 24% | $25 | 3% | $60 | $50 | $100 |
| C — high APR | $5,000 | 29.99% | $25 | 4% | $200 | $100 | $300 |

All results below were displayed by FCAC; months are conversions of the displayed years/months. Currency shown by Canadian tool; no FX comparison. The options within each case share identical balance, APR and minimum rule.

| Case | Strategy | Months | Interest | Total paid | Reported savings vs. min |
|---|---|---:|---:|---:|---:|
| A | Minimum | 120 | $798.89 | $1,798.89 | — |
| A | Minimum + $5 | 74 | $512.52 | $1,512.52 | $286.37 |
| A | Fixed $100 | 11 | $91.62 | $1,091.62 | $707.26 |
| B | Minimum | 143 | $2,886.99 | $4,886.99 | — |
| B | Minimum + $50 | 31 | $637.81 | $2,637.81 | $2,249.17 |
| B | Fixed $100 | 26 | $579.75 | $2,579.75 | $2,307.24 |
| C | Minimum | 178 | $7,652.97 | $12,652.97 | — |
| C | Minimum + $100 | 37 | $2,158.91 | $7,158.91 | $5,494.06 |
| C | Fixed $300 | 22 | $1,548.27 | $6,548.27 | $6,104.70 |

Two reported savings differ by one cent from subtraction of displayed rounded interest values (A fixed: $707.27 by subtraction; B minimum+extra: $2,249.18). Record as observed; intermediate rounding may explain it, but internal precision was not verified. Preserve reported values rather than silently correcting. In B, the extra strategy starts at $110 but declines as the balance falls; the $100 fixed strategy does not decline except final payoff. In C, both start at $300 but the extra strategy later declines.

## Updated feature comparison

| Feature | Observed in FCAC | Proposed project |
|---|---|---|
| Minimum, minimum + extra, fixed | Yes | Match |
| Minimum floor vs percentage | Yes; both inputs editable | Add explicit U.S.-style 1% + interest and custom rule |
| Immediate outputs | Calculate button required for payoff results | Live update |
| Result summaries, diagrams, savings, schedule | Yes: numerical table, case-specific plain-language summaries, Payment Diagrams section and printable schedule option | Accessible side-by-side cards, balance trend chart and schedule |
| Specific payoff horizon | No target-month input observed | Payment needed for chosen months |
| Personalized suggestions | Partial: case-specific savings summaries, example biweekly option and low-rate card illustration; not a broad ranked set | Rank eligible scenarios by modeled savings |
| New purchases | No matching input; assumptions exclude further transactions | Optional monthly charges and warning |
| Cash buffer | No savings or buffer input observed | Borrower-saver scenario |
| Research explanations | Consumer information links; no behavioral research modules observed | Cited, short learning modules |
| Mobile, keyboard, privacy | Not audited on phone or with network analysis; do not claim failure | Test phone, keyboard, zoom and no third-party requests |
| Reduced APR | Illustrates a 12% APR card with $30 annual fee when applicable; not a configurable APR decrease | Optional customizable 3/5 point scenario |
| Balance transfer | No fee/promo inputs observed | Stretch |
| Avalanche/snowball | No multiple-card inputs observed | Stretch |

Important correction to work guide: FCAC provides more than general advice or just numbers; it calculates individualized-to-input example savings, displays summaries, and offers other saving strategies. The FCAC lower-rate feature exists in limited form. The proposed advantages should be framed as greater flexibility, more scenarios, accessibility and research context rather than first-ever summaries or rate examples.

Scope: This was a feature and three-case numerical observation, not a mathematical reverse-engineering audit or a full accessibility/privacy compliance test. The printable schedule option and diagram section were visible; no report export, mobile test, or network audit was completed. Week 2 separately verifies expected cases against the independently built reference model and benchmark. All figures are illustrative estimates, not financial advice.

## Verification status

- Case A: AI-assisted live test and Julie’s independent screenshot agree on all displayed results.
- Cases B and C: actual live FCAC tests performed with AI assistance; Julie has not yet independently reproduced them.
- Add this file at docs/fcac-audit.md after the professor grants repository access. Update the AI-use log to record the assistance and any changes.
