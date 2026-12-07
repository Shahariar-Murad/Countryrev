# Global Revenue Intelligence

Static dashboard ready for deployment with Netlify.

## Deploy from GitHub

1. Create an empty GitHub repository and push this folder to it.
2. In Netlify, select **Add new project** → **Import an existing project** → **GitHub**.
3. Select the repository.
4. Keep the publish directory as `.` (no build command is required), then deploy.

The dashboard starts empty. Upload your current reports directly in the page and click **Analyze reports**. It recognizes these exports by their columns, not their filenames:

- Crypto country revenue report (`.csv` or `.xlsx`)
- ZEN Settlement report (`.csv`)
- PayProcc Transactions report (`.csv`)
- BridgerPay Transactions report (`.csv`)

Files are parsed locally in the visitor's browser and are not uploaded to Netlify. The dashboard data is cleared when the page is refreshed or when **Upload new reports** is selected.
