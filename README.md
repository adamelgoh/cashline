# Cashline

[Open the interactive forecast](https://adamelgoh.github.io/cashline/)

**Can a business fund a new contract while waiting to get paid?** Cashline compares 13 weeks of cash flow with and without the deal. Change the payment dates, deposit or direct costs to see which terms protect the business’s cash reserve.

## Try the retrofit case

A fictional contractor earns $28,000 before overhead on a $100,000 job. The work finishes in week 5. Most of the payment arrives in week 8. The contractor wants to keep $25,000 in the bank.

| Terms | Final payment | Lowest weekly cash | Cushion above reserve |
| --- | --- | ---: | ---: |
| 20% upfront | Week 8 | $6,000 | −$19,000 |
| 39% upfront | Week 8 | $25,000 | $0 |
| 39% upfront | Week 10 | $18,000 | −$7,000 |
| 46% upfront | Week 10 | $25,000 | $0 |
| 50% upfront | Week 10 | $29,000 | +$4,000 |

Select **Apply 39% deposit** on the overview. Then open **Stress test** and compare the three- and five-week payment lags. The price stays fixed. The customer’s payment schedule determines how much work the contractor can fund.

## How it works

- **Overview** compares weekly closing balances and calculates the smallest whole-percent deposit that meets the reserve every week.
- **Weekly cash flow** shows how receipts, payroll, expenses and contract costs reconcile to closing cash.
- **Stress test** compares deposit and payment combinations, including receipts that fall beyond the forecast.
- **Export brief** creates a printable decision memo. You can also save the weekly data as CSV or the current inputs as JSON.

All sample companies and figures are fictional. The model uses whole US dollars and assumes full collection. Week-end balances can hide shortages between payments. Deal contribution excludes general overhead.

## Run locally

Open `index.html` in a browser. All code, fonts, sample data and icons are bundled in the file. The app processes inputs in your browser. Local storage keeps edits on that device when available. Export a case file to move your work between browsers.

A finance portfolio project by Adam Elgohary, developed with AI coding assistance.
