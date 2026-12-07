# Global Revenue Intelligence

Static dashboard ready for deployment with Netlify.

## Deploy from GitHub

1. Create an empty GitHub repository and push this folder to it.
2. In Netlify, select **Add new project** → **Import an existing project** → **GitHub**.
3. Select the repository.
4. Keep the publish directory as `.` (no build command is required), then deploy.

The dashboard is fully static: `index.html` loads the included `data.js` file. Replace `data.js` when the underlying reporting data needs to be refreshed, then commit and push; Netlify will redeploy automatically.
