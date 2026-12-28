
# Credit Card Repayment Model Specification

## Inputs

- Starting balance (B₀)
- Annual percentage rate (APR)
- Minimum payment rule
- Repayment strategy
- Additional monthly payment
- Fixed monthly payment
- Optional new monthly charges (C), default $0
- Desired repayment period (N)

## Monthly Interest

Monthly rate:

r = (APR / 100) / 12

Monthly interest:

Iₜ = round(Bₜ₋₁ × r, 2)

All monetary calculations will use consistent cent rounding. The future calculation engine will store money as integer cents.

## Minimum Payment Rules

1. Default: The greater of $25 or 1% of the opening balance plus interest, capped at the amount owed.
2. FCAC-style: The greater of $25 or 2% of the opening balance, capped at the amount owed.
3. Custom: The greater of a user-selected dollar floor or percentage of the opening balance, capped at the amount owed.

Justification: Minimum payment calculations vary across credit card issuers, so offering multiple rules makes the calculator more flexible and realistic.

## Repayment Strategies

| Strategy | Payment calculation |
|---|---|
| Minimum only | Current minimum payment |
| Minimum plus extra | Current minimum plus additional payment |
| Fixed amount | Greater of the fixed amount or required minimum |
| Lock in first minimum | First month's minimum payment |

All payments are capped at the balance plus accrued interest. A warning will appear if the locked payment falls below the current minimum; this treatment requires faculty approval.

## Balance Update

Bₜ = Bₜ₋₁ + Iₜ - Pₜ + C

New monthly purchases are added after the payment.

Calculations stop when the ending balance reaches zero or after 600 months.

## Target Repayment Period

For a desired repayment period of N months:

P = (r × B₀) / (1 - (1 + r)^(-N))

For 0% APR:

P = B₀ / N

This formula assumes no new purchases and ignores cent rounding.

## Monthly Versus Daily Compounding

Example assumptions:

- Starting balance: $2,000
- APR: 24%
- Comparison period: 30 days
- Daily interest convention: 365 days per year
- No payments or additional purchases

Monthly interest:
2,000 × (0.24 / 12) = $40.00

Daily compounded interest:
2,000 × ((1 + 0.24 / 365)^30 - 1) = $39.83

Difference: $0.17

The calculations were verified in Excel using the workbook
Monthly_vs_Daily_Interest.xlsx. Monthly interest was $40.00,
while daily compounded interest over 30 days was $39.83.
The monthly model produced $0.17 more interest in this example.

Justification: Monthly interest is easier to explain and implement while providing a transparent approximation of repayment costs. Actual issuer calculations may differ.

## Warning Messages

Fixed payment below minimum:

"Your selected payment is below the minimum required. The calculation will use the minimum payment instead."

Balance not decreasing:

"Interest and new purchases are preventing your balance from decreasing."

The 600-month limit:

"The balance was not fully repaid within 600 months."

Justification: Warning messages prevent misleading repayment estimates and explain why a balance may not decrease.

## Input Limits

| Input | Accepted values |
|---|---|
| Starting balance | $1–$100,000 |
| APR | 0%–40% |
| Fixed monthly payment | Nonnegative amount |
| Additional payment | Nonnegative amount |
| New monthly charges | Nonnegative amount |
| Custom minimum floor | Nonnegative amount |
| Custom minimum percentage | 0%–100% |
| Repayment period | 1–600 whole months |

Additional limits are proposed for faculty approval.

Error messages:

- Enter a balance between $1 and $100,000.
- Enter an APR between 0% and 40%.
- Payment amounts cannot be negative.
- Enter a valid repayment period.

Justification: Input limits prevent invalid calculations and unrealistic repayment estimates.

## Outputs

- Months until repayment
- Total interest paid
- Total amount paid
- Monthly repayment schedule
- Warning messages

Each monthly schedule will include starting balance, interest, minimum payment, actual payment, new purchases, ending balance, and cumulative interest.

## Implementation

All calculations will be stored in js/engine.js, independently of the website interface.

Calculations will be verified against an independently developed reference spreadsheet before implementation.

## References

- Professor Li's Credit Card Education Website RA Work Guide, December 11, 2026.
- Experian: https://www.experian.com/blogs/ask-experian/how-is-your-credit-card-minimum-payment-calculated
- CFPB: https://www.consumerfinance.gov/ask-cfpb/what-is-a-daily-periodic-rate-on-a-credit-card-en-46/

Status: Draft for faculty review and approval.
