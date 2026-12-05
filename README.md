# Md. Tahamid Hasan — Portfolio

A responsive, static portfolio website built with HTML, CSS and vanilla JavaScript. No build step, backend, or paid hosting is required.

## Run locally
Open `index.html` in a browser, or run a local server from this directory:

```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## Deploy for free

### Option 1 — GitHub Pages (recommended)
GitHub Pages hosts static websites for free on public repositories.

1. Create/sign in to GitHub: https://github.com
2. Create a **public** repository named `tahamidcse.github.io` (or another repository name).
3. Upload `index.html`, `styles.css`, `script.js`, and this README to the repository root.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then Save.
7. Wait for the deployment status/link to appear. For a user site named `tahamidcse.github.io`, the URL is `https://tahamidcse.github.io`.

You do not need GitHub Student Developer Pack to use GitHub Pages. The Student Developer Pack may provide additional partner offers; check current eligibility and offers at https://education.github.com/pack.

### Option 2 — Cloudflare Pages
1. Push this folder to a GitHub repository.
2. Sign in at https://dash.cloudflare.com and open **Workers & Pages**.
3. Choose **Create application → Pages → Connect to Git**.
4. Select your repository.
5. For a plain HTML site, leave the build command empty and set the output directory to `/` (or the repository root, as requested by the setup screen).
6. Deploy. Cloudflare provides a free `*.pages.dev` address.

### Option 3 — Netlify Drop
1. Visit https://app.netlify.com/drop.
2. Drag the whole project folder onto the page.
3. Netlify publishes it and gives you a free `*.netlify.app` URL.

## Before publishing
- Confirm the email and social profile links.
- Add real project repository/demo links where available.
- Add a downloadable CV PDF if you want a CV button.
- Check the site on mobile and desktop.
- The fonts and Lucide icons load from CDNs; the page itself is static. If you prefer fully offline operation, remove the Google Fonts and Lucide CDN tags and use system fonts / text icons.

## Content note
The portfolio content is based on the supplied CV. Project descriptions are intentionally concise and do not claim unverified employment or project metrics.
