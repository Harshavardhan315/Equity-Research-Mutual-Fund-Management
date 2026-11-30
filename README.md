# Equity Research & Mutual Fund Management

Fundamental screening, DCF valuation and a model portfolio for mid- and small-cap Indian equities.

**Finance & Economics Club, IIT Guwahati | Oct 2024 – Apr 2025**

---

## Overview

This project studies mid- and small-cap Indian companies and turns the research into an investment proposal for a small student-managed fund. It covers three stages:

1. **Screening:** 50+ companies across 9 sectors scored on five fundamental filters.
2. **Valuation:** 5-year free cash flow (FCFF) DCF models for three shortlisted companies, one each from infrastructure, auto and defence.
3. **Portfolio:** a 16-stock model portfolio for a Rs 50,000+ corpus, with position limits, monitoring rules and a 15% CAGR target.

## Key results

| Company | Sector | DCF value / share | Reference price (May 2025) | Difference | Call |
|---|---|---|---|---|---|
| NCC Ltd | Infrastructure | Rs 241 | Rs 229 | +5% | HOLD |
| JK Tyre & Industries | Auto & Ancillaries | Rs 380 | Rs 378.50 | 0% | HOLD |
| Cochin Shipyard | Defence & Shipbuilding | Rs 297 | about Rs 1,750 | -83% | Valuation-stretched |

- **Call rule:** BUY above +15%, HOLD between -10% and +15%, otherwise not supported by DCF.
- NCC and JK Tyre look roughly fairly valued; Cochin Shipyard's market price reflects its large defence order pipeline, not guided cash flows.
- Cochin Shipyard is capped at 3% of the portfolio and built in two tranches.

## Methodology

**Screening filters** (1 point each, at least 4 of 5 to shortlist):

| Filter | Threshold |
|---|---|
| 3-year revenue CAGR | at least 12% |
| ROCE | at least 15% |
| Debt to equity | at most 0.8x |
| P/E | at most 25x |
| Promoter holding | at least 50% |

**DCF approach:**

- Base year FY25 (audited), forecast FY26E to FY30E.
- FCFF = NOPAT + D&A - capex - change in working capital.
- WACC from CAPM (risk-free 6.4%, equity risk premium 6.0%, company-specific beta) and after-tax cost of debt.
- Terminal value by Gordon growth at 5%.
- WACC x terminal growth sensitivity tables for each company.

**Portfolio rules:**

- Near equal weight across 16 stocks and 9 sectors; no stock above 8%, no sector above 15%.
- Require at least a 15% margin of safety to DCF value for new entries.
- Review triggers: a 20% fall from cost, a guidance cut, debt to EBITDA above 3x, or rising working-capital days.
- Semi-annual rebalancing.

## Repository structure

```
.
├── README.md
├── Equity_Research_Mutual_Fund_Management_Report.docx   # Full written report
└── Equity_Research_Mutual_Fund_Management.xlsx          # Screener, DCF and portfolio workbook
```

## Tools and skills used

Excel (DCF, sensitivity tables, screener scoring), SQL and Python for data handling, company filings, earnings-call transcripts and broker research for inputs.

## Data sources

Company results and earnings-call transcripts (NCC, JK Tyre, Cochin Shipyard), BSE/NSE filings, ICICI Direct and Emkay research notes, Business Standard, Value Research and Quartr earnings summaries. Full list is in the report appendix.

## Assumptions and limitations

- Growth rates, margins, betas, the equity risk premium and terminal growth are analyst assumptions based on company guidance and broker estimates.
- Terminal value is 70 to 77% of enterprise value in all three models, so results are sensitive to WACC and growth.
- Only three companies have full DCF models; the rest of the shortlist is screened on the five filters only.
- A hindsight check in the report compares forecasts with results published later (NCC FY26 revenue came in below the forecast), and the process was tightened as a result.
- The 15% CAGR is the target set in the proposal. Add realised performance here when available:

| Period | Fund value (Rs) | CAGR |
|---|---|---|
| Start | 50,000 | n/a |
| (fill in) | | |

## Disclaimer

This is an educational project. It is not investment advice and does not recommend buying or selling any security.

## Author

**Poshala Harsha Vardhan**
B.Tech, Chemical Science and Technology, IIT Guwahati
Email: v.poshala@iitg.ac.in | LinkedIn: linkedin.com/in/Poshala Harsha Vardhan
