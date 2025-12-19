# Deployment to Netlify

This document explains how to deploy this static site to Netlify and perform quick checks.

## Quick steps

1. Make sure the repository is pushed to a Git host (GitHub/GitLab/Bitbucket).
2. Ensure `index.html` is in the project root and assets are in `assets/`.
3. Log in to Netlify and create a new site from Git (choose this repo and `main` branch).
4. For a plain static site: leave **Build command** blank and set **Publish directory** to `.`.

## Using Netlify CLI (optional)

Install Netlify CLI:

```bash
npm i -g netlify-cli
```

Login:

```bash
netlify login
```

Preview locally:

```bash
netlify dev
```

Deploy to production from the project root:

```bash
netlify deploy --prod --dir=.
```

## SPA routing / redirects

For single-page apps add this file `_redirects` to the project root with the content:

```
/* /index.html 200
```

Or the equivalent in `netlify.toml` (already added).

## Headers & Security

A `_headers` file and `netlify.toml` have been added to set common security headers (HSTS, X-Frame-Options, etc.). Adjust as needed.

## CI (optional)

A simple GitHub Actions workflow is included to validate that `index.html` exists on push.

## Final checks before going live

- Open the site URL from Netlify and verify it loads over HTTPS.
- Check browser console and network for errors (404/500).
- Test mobile responsiveness and run Lighthouse if desired.

