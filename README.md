# Mia Web3 Portfolio

Simple static portfolio for remote Web3 Growth Data Analyst, Business Analyst, Product Analyst, and Operations Analyst job search.

## Files

- `index.html` - Single-page portfolio.
- `styles.css` - Responsive styling.
- `assets/dashboard-preview.png` - Local visual asset used in the hero section.
- `notion-portfolio.md` - Copy-ready Notion version.

## Preview Locally

Open this file in a browser:

```text
portfolio/index.html
```

If you prefer a local server:

```bash
cd portfolio
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

## Deploy To GitHub Pages

1. Create a new GitHub repository, for example `mia-web3-portfolio`.
2. Upload the contents of this `portfolio/` folder to the repository root.
3. In GitHub, go to `Settings` -> `Pages`.
4. Set `Build and deployment` to `Deploy from a branch`.
5. Select branch `main` and folder `/root`.
6. Save. GitHub will publish the site after the Pages build finishes.

The final URL will look like:

```text
https://YOUR_GITHUB_USERNAME.github.io/mia-web3-portfolio/
```

## Replace Before Publishing

In `index.html`, replace these placeholders:

- `LinkedIn profile URL`
- `Resume PDF URL`

Optional:

- Add a Notion project-detail link.
- Add public links to Web3 media accounts or the OmniDeFi-Nexus repository/demo if available.
