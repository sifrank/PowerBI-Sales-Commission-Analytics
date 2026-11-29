# Power BI Sales Commission Analytics

## Project Overview

A sales compensation reporting mockup designed to illustrate how quota attainment, territory revenue, commission earnings, minimum guarantees, payout caps, and bonuses can be brought together in a single quarterly and fiscal-year view.

This project demonstrates business intelligence design and financial reporting logic for sales performance and compensation analysis.

**Data disclaimer:** All employee names, territories, quotas, revenue, rates, commission amounts, guarantees, and bonuses in this example are fictional and intended solely for portfolio demonstration. This is a static SVG dashboard mockup, not an interactive Power BI report or a representation of any employer's actual compensation plan.

## Dashboard Preview

![John Doe Commission Detail Dashboard](Commission%20Detail%20Dashboard.svg)

## Business Rules Illustrated

- **Quota attainment:** Actual revenue divided by quota, displayed by quarter and fiscal year.
- **Quota commission:** Illustrative 2% commission on actual revenue.
- **Territory coverage:** Revenue generated multiplied by a 7% commission rate.
- **Commission earned:** Quota attainment commission plus territory coverage commission.
- **Quarterly guarantee:** Three monthly guarantee amounts of $2,450, or $7,350 per quarter.
- **True-up:** When earned commission is below the quarterly guarantee, a true-up brings the quarterly commission payout up to the guarantee. When earned commission exceeds the guarantee, the earned amount is paid instead.
- **Quarterly commission cap:** $15,000 per quarter.
- **Annual commission payout cap:** $50,000, tracked cumulatively against commission payouts after guarantee true-ups; bonuses are excluded from the cap calculation.
- **Other bonuses:** $500 per quarter, with the $250 bank bonus shown as a component of that total (not an additional amount).

## Annual Reconciliation

| Metric | FY total |
|---|---:|
| Quota | $1,125,000 |
| Actual revenue | $1,052,330 |
| Quota attainment | 94% |
| Quota attainment commission | $21,047 |
| Territory coverage revenue | $161,000 |
| Territory coverage commission | $11,270 |
| Commission earned | $32,317 |
| Commission payout after guarantee | $33,598 |
| Other bonuses, including bank bonus | $2,000 |
| **Total payout** | **$35,598** |

The fiscal-year commission payout of $33,598 is below the illustrative $50,000 annual commission cap, leaving $16,402 of commission-cap capacity. The $2,000 in other bonuses is added after the commission cap calculation, bringing total payout to $35,598. Quarterly and fiscal-year values are shown in the dashboard for reconciliation.

## Technical Skills Demonstrated

- Power BI-style dashboard layout and information hierarchy
- Sales compensation and quota attainment reporting
- Commission and guarantee calculations
- Quarterly and fiscal-year aggregation
- Financial reconciliation and validation
- Synthetic data design and documentation

## Project Files

- `Commission Detail Dashboard.svg` — static portfolio dashboard mockup.

## Potential Next Development Steps

This visual mockup could be extended into a fully interactive Power BI project by adding a synthetic transaction-level dataset, a documented commission rules table, SQL transformations, a semantic model, and DAX measures for attainment, earned commission, guarantee true-ups, caps, and total payout.

## Author

Business Intelligence Developer | Power BI | SQL | DAX | Analytics
