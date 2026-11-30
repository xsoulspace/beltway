# Beltway landing site

This repository holds only the **built** static landing site. The sources live in [Arenukvern/swarm](https://github.com/Arenukvern/swarm) under `src/landing/`.

The site is served at **https://beltway.xsoulspace.dev** via GitHub Pages.

## Rebuild and publish

From the source repo (`~/xs/swarm`):

```bash
npm run publish:landing
```

That builds with a root base, replaces the contents of `landing/` here, and writes `CNAME` and `.nojekyll`. Then commit and push this repo:

```bash
cd ~/xs/beltway
git add landing .github README.md
git commit -m "chore: publish landing build"
git push
```

Pushing to `main` triggers `.github/workflows/deploy-landing.yml`, which uploads `landing/` and deploys it with `actions/deploy-pages@v4`.

## One-time GitHub setup

1. Repo **Settings → Pages → Build and deployment → Source: GitHub Actions**.
2. **Settings → Pages → Custom domain**: `beltway.xsoulspace.dev`, then enable HTTPS.
3. DNS for `xsoulspace.dev`: add a `CNAME` record `beltway` → `arenukvern.github.io`.

`landing/CNAME` also carries the domain so the artifact matches the configured custom domain.
