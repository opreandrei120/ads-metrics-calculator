# AdCalc · Ads Metrics Calculator

A small offline calculator with a Romanian interface for students and marketers working with Google Ads and Meta Ads reports. Enter campaign totals to calculate five metrics and download a CSV. No installation, account, API key or connection to an ad platform is required.

## Try it

1. Download `index.html` and open it in a browser.
2. Select RON, MDL, EUR, USD or GBP. This changes the unit label only.
3. Click **Șterge datele** to clear the sample. Enter spend, attributed revenue, impressions, clicks and conversions for the same period. Use the same attribution settings throughout.
4. Choose **Descarcă raportul CSV** to save a report, or **Încarcă exemplul** to restore the fictional example.

Use whole numbers for impressions and clicks. Other fields accept up to two decimals, with a comma or a point. Use spaces to group thousands, for example `1 250,50`. Leave unknown values blank. A dash means a required input is missing or invalid, or the denominator is zero. CSV exports use commas between fields and decimal points for numbers.

## Check the example

With 1,250 RON spent, 5,250 RON in attributed revenue, 50,000 impressions, 1,500 clicks and 45 conversions, the results are as follows.

| Metric | Formula | Example |
| --- | --- | ---: |
| Return on ad spend (ROAS) | Revenue / spend | 4.20× |
| Cost per conversion (CPA) | Spend / conversions | 27.78 RON |
| Click-through rate (CTR) | Clicks / impressions × 100 | 3.00% |
| Cost per click (CPC) | Spend / clicks | 0.83 RON |
| Click-based conversion rate (CVR) | Conversions / clicks × 100 | 3.00% |

ROAS measures attributed revenue relative to ad spend. It does not account for product costs or profit margins. Click-based rates can differ from platform reports that count other interactions.

## Privacy and contributions

The calculator runs locally without analytics or external libraries. It does not send campaign data to a server. Keep exported reports private and use fictitious numbers when reporting issues. To suggest a fix, open an issue with sample inputs and the expected result.

## License

[MIT](LICENSE)
