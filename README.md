# Multi-Page Portfolio Website

A responsive four-page portfolio website built with HTML, CSS and vanilla JavaScript.

## Pages
- `index.html` — Home
- `projects.html` — Three project cards with preview images and descriptions
- `about.html` — Introduction, interests and learning focus
- `contact.html` — Email and GitHub contact links
- `404.html` — Custom not-found page

## Before publishing
1. Open `contact.html` and replace `YOUR_EMAIL@example.com` with your real email.
2. Check the About page and edit the skills/interests so they accurately describe you.
3. On `projects.html`, replace generic GitHub profile links with each project's exact repository and live demo URLs, if available.
4. Make sure you can explain every project description in your own words.

## Run locally
Open `index.html` in a browser. For a local server, use VS Code's Live Server extension.

## Publish with GitHub Pages
1. Create a GitHub repository (for example, `multi-page-portfolio`).
2. Upload the contents of this folder to the repository root. `index.html` must be in the root, not inside another nested folder.
3. On GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then Save.
6. Wait for the deployment and open the Pages URL shown in Settings → Pages. It will usually look like `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Lighthouse check
Open the deployed site in Chrome, press F12 → Lighthouse, select Mobile and Desktop as needed, then Generate report. The SVG previews are lightweight and the site uses responsive CSS. Google Fonts are loaded externally; if you want fully offline fonts, remove the `@import` line at the top of `assets/style.css`.

## Submission
Submit:
- Live website URL from GitHub Pages or Netlify
- GitHub repository URL
