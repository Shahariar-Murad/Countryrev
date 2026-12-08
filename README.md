# Global Revenue Intelligence

Static dashboard ready for deployment with Netlify.

## Deploy from GitHub

1. Create an empty GitHub repository and push this folder to it.
2. In Netlify, select **Add new project** → **Import an existing project** → **GitHub**.
3. Select the repository.
4. Keep the publish directory as `.` (no build command is required), then deploy.

The dashboard starts empty. Upload one or more current reports and click **Analyze reports**. Files can be selected together or added in multiple selections before analysis. The dashboard recognizes exports by their columns, not their filenames:

- Crypto country revenue report (`.csv` or `.xlsx`)
- ZEN Settlement report (`.csv`)
- PayProcc Transactions report (`.csv`)
- BridgerPay Transactions report (`.csv`)

Multiple files from the same source can also be combined. Duplicate provider records are checked before aggregation.

### Revenue treatment

- Revenue is **gross customer revenue**.
- ZEN refund rows are excluded from revenue, payment-event totals, country totals, channel totals, and Excel exports. Refunds are retained only as a reconciliation-quality count/amount.
- ZEN Card transactions are excluded from revenue and payment-event/channel totals based on the `payment_channel` field. Non-card methods such as Apple Pay, Google Pay, BLIK, PayPal, and other payment channels are counted.
- ZEN payment channel is taken from the `payment_channel` field; `payment_method` is retained only as secondary detail.
- PayProcc uses reported USD `Amount` for USD rows and `Applied Amount (USD)` for local-currency rows, with exchange-rate conversion only as a fallback.
- Files are parsed locally in the visitor's browser and are not uploaded to Netlify.
- Dashboard data is cleared when the page is refreshed or when **Upload new reports** is selected.
