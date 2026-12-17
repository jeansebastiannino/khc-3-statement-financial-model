# The Kraft Heinz Company (KHC) | 3-Statement Financial Model (2026E–2030E)

> 🌐 Read in [Español](README.es.md)

## 1. Introduction and Scope

This document describes the structure, key projection assumptions (drivers), and results of the three-statement financial model for **The Kraft Heinz Company (NASDAQ: KHC)**. This model was developed in **Excel**, using the [**Annual Report Form 10-K 2025**](data/KHC_Annual_Report_10K_2025.pdf?raw=true) submitted to the SEC (reported in $ millions) as the single source of historical data, covering **2023A–2025A** for the `Income Statement` and `Cash Flow Statement`, and **2024A–2025A** for the `Balance Sheet`. Its purpose is to establish the core drivers and accounting adjustments required to project the company's financial statements for five years (**2026E–2030E**) under a normalized base case, complying with **FP&A** standards and ensuring dynamic balance sheet reconciliation.

[📥 **Download the Financial Model in Excel**](KHC_3-Statement_Financial_Model_2026E-2030E.xlsx?raw=true)

### Model Previews

![Income Statement](images/IS_preview.png)

![Balance Sheet](images/BS_preview.png)

![Cash Flow Statement](images/CF_preview.png)

---

## 2. Model Structure

An integrated three-statement financial model was implemented, structured through logical `Schedules` and driver-based to project future performance based on historical trends, efficiency metrics, regulatory parameters, and normalization adjustments:

- **Schedules:** Contains the operational (`Net Sales`, `Cost of Products Sold`, `OpEx`, `Net Working Capital`), capital, financing, and tax (`CapEx`, `D&A & PP&E`, `Debt & Interest`, `Tax Rate`), and accounting reconciliation (`Retained Earnings`, `Other Cash Flow Items`, `Restricted Cash`) modules.
- **Income Statement:** Projects profitability (from `Net Sales` to `Net Income`) by consolidating the impacts of the operational and financial `Schedules`.
- **Balance Sheet:** Reflects the financial position (assets, liabilities, and equity) integrating a dynamic balancing control (`Balance Check`).
- **Cash Flow Statement:** Reconciles net income with actual cash generation using the indirect method, isolating non-cash items and capital requirements.

---

## 3. Key Projection Assumptions (Drivers)

- **Net Sales:** Revenue projection by segment based on annual net sales growth. For the `North America` segment, a flat growth (**0.00%**) was set to avoid dragging the atypical contraction of the last year (`-4.90%`). For the `International Developed Markets` (**0.11%**) and `Emerging Markets` (**1.77%**) segments, the last historical rate was projected, as their values are consistent with the natural growth rate of each market.
- **Cost of Products Sold:** Direct cost (`COGS`) projected by segment as a percentage of sales. The last historical rate (**66.69%**) is applied to reflect the company's current direct cost structure, considering the impact of the inflationary pressure observed in **2025A** and maintaining a conservative stance given the projected uncertainty for the **2026E** fiscal year (p. 28 of the 10-K).
- **OpEx:** Recurring operating expenses (`SG&A`, excluding impairments) are projected as a percentage of sales using the last historical rate (**14.72%**) to maintain the company's current expense structure and ensure consistency between the stabilization of projected net revenues and operating income. Due to their non-recurring nature, `Goodwill` and intangible asset impairment losses (**$9,306M** in **2025A**) and `Other expense/(income)` are projected at **$0**, normalizing `Operating Income` starting in **2026E**.
- **Net Working Capital:** Projection of accounts receivable (`DSO`: **33 days**), inventories (`DIO`: **69 days**), and accounts payable (`DPO`: **93 days**), anchored to the last historical year to reflect the current state of the company's cash conversion cycle, in relation to inventory optimization measures and the extension of payment terms to suppliers (pp. 34 and 35 of the 10-K), as well as the increased future risk of uncollectible accounts and longer collection cycles (p. 14 of the 10-K). For its calculation, a **360-day** commercial year is assumed, which averages the fiscal year-ends (52/53 weeks) by the company. Regarding prepaid expenses (**1.00%**) and accrued marketing (**2.95%**), they were projected as a percentage of sales using historical averages to link them, due to their operational nature, to the company's activity level.
- **CapEx, D&A & PP&E:** Projected as a percentage of sales, using historical averages (**3.66%** and **3.72%**, respectively) to smooth both the atypical decrease in capital expenditure and the atypical increase in its depreciation that occurred in **2025A**. The `PP&E` adds `CapEx` and subtracts `D&A` in the roll-forward to transfer the correct net balance to the `Balance Sheet`.
- **Debt & Interest:** For the projection of the company's total debt (current and non-current), a **100%** refinancing (roll-over) is assumed in the roll-forward, given the maturity in June 2026 of **$1,900M** in senior notes (p. 36 of the 10-K), recording symmetrical issuances and repayments for that amount. For the rest of the period, a zero projection is recorded, maintaining a stable capital structure (**$21,219M**). For its breakdown on the balance sheet, the last historical rate of **8.99%** corresponding to the short-term portion over total debt was kept constant. Likewise, the implied interest rate (**4.61%**) was kept stable to project interest expense (**$978M**). Accounting adjustments (`FX` effects and other non-cash items) were projected at zero to avoid unreal fluctuations. Interest payable (**30.15%**) was projected as a normalized percentage of interest expense.
- **Tax Rate:** Given the historical volatility of the effective tax rate, the U.S. statutory tax rate (**21.00%**) reported by the company (p. 73 of the 10-K) was used to calculate the tax provision.
- **Retained Earnings:** The projected balance in the roll-forward directly feeds the retained earnings on the `Balance Sheet`. Declared common stock dividends come from the historicals provided by the company in the consolidated statement of equity (p. 54 of the 10-K) and are projected constant at **$1,906M** annually (anchored to the total declared in **2025A**). Since estimated annual net income exceeds the period's dividend, the full charge is assumed within the retained earnings roll-forward, progressively reducing the accumulated deficit without projecting further return of capital charges (`APIC`) as recorded in **2025A**.
- **Other Cash Flow Items:** Secondary non-cash, investing, and financing accounts were grouped as adjustments (historical plugs) in the historical years and are projected at **$0** from **2026E** onward, purifying the projected flow from atypical or non-operational items. Under `Other NWC items`, the model records only a transition adjustment of **`-$11M`** in **2026E** (reflecting the `-$3M` change in `Interest payable` and the `-$8M` elimination of `Liabilities held for sale`) and normalizes to **$0** starting in **2027E**.
- **Restricted Cash:** The **2025A** base year presented a **$329M** mismatch between the final balance of the `Cash Flow Statement` and the liquid cash of the `Balance Sheet`. This difference was identified as restricted cash resulting from a consolidated remaining balance of funds for the payment of employee medical benefits through trusts. This balance was recorded at the end of the fiscal year in other current (**$164M**) and non-current (**$165M**) assets on the `Balance Sheet` (p. 88 of the 10-K) and reconciled in the ending balance of the `Cash Flow Statement` (p. 57 of the 10-K). To integrate the model, this concept was incorporated as a constant (flat) schedule from **2026E** and was subtracted directly from the final flow balance, absorbing the mismatch and ensuring an exact balance check.

---

## 4. Key Projection Results (2026E–2030E)

- **Revenue and operating profitability:** `Net Sales` rises from **$24,942M** (**2025A**) to **$25,220M** (**2030E**). After normalizing non-recurring impairment charges, `Operating Income` shifts from **-$4,669M** (**2025A**) to stabilize between **$4,647M** and **$4,689M**, while `Net Income` recovers to a range of **$2,898M–$2,931M** annually.
- **Cash generation and liquidity:** The model projects `Operating Cash Flow` of **$3,793M–$3,868M** annually (equivalent to `Free Cash Flow` of **$2,878M–$2,945M** after deducting `CapEx`), sufficient to cover annual dividends (**$1,906M**) without new net debt and raise `Cash and cash equivalents` from **$2,615M** (**2025A**) to **$7,694M** (**2030E**).
- **Equity recovery and balance sheet reconciliation:** Net earnings retention reverses the `Retained Earnings` deficit from **-$4,629M** (**2025A**) to positive territory in **2030E** (**$415M**), lifting `Total Equity` from **$41,777M** to **$46,821M** with `Balance Check = OK` across the entire projected series.

---

### Disclaimer

This model is strictly for informational and portfolio demonstration purposes. It does not constitute financial advice or an investment recommendation regarding The Kraft Heinz Company (KHC). The projections represent hypothetical estimates based on public historical data. The author assumes no responsibility for the use of this material.
