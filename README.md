# Mohd Hasif — Resume

A single-page resume website for Mohd Hasif, Full-Stack Developer, built with plain HTML/CSS and deployed via GitHub Pages.

**Live site:** https://mohdhasif.github.io/hsresume/

## Enabling GitHub Pages (one-time setup)

This repo includes a GitHub Actions workflow (`.github/workflows/deploy-pages.yml`) that builds and deploys the site automatically on every push to `main` or `claude/resume-github-pages-h1mf64`. To activate it:

1. Go to the repo **Settings → Pages**.
2. Under **Build and deployment → Source**, select **GitHub Actions**.
3. Push to this branch (or re-run the workflow from the **Actions** tab) to trigger the first deployment.

Once enabled, the site stays in sync automatically — no further manual steps are needed.

## Local preview

Open `index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Structure

```
index.html              Resume page markup
assets/css/style.css    Styling
assets/img/profile.jpg  Profile photo
```
