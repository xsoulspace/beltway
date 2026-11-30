# Beltway landing site

This repository holds only the **built** static landing site. The sources live in [Arenukvern/swarm](https://github.com/Arenukvern/swarm) under `src/landing/`.

The site is served at **https://beltway.xsoulspace.dev** via GitHub Pages, deploying the `main` branch's `/docs` folder (GitHub Pages branch deployment only accepts `/` or `/docs` as the publish folder).

## Rebuild and publish

From the source repo (`~/xs/swarm`):

```bash
npm run publish:landing
```

That builds with a root base, replaces the contents of `docs/` here, and writes `CNAME` and `.nojekyll`. Then commit and push this repo:

```bash
cd ~/xs/beltway
git add docs README.md
git commit -m "chore: publish landing build"
git push
```

Pushing to `main` makes GitHub Pages pick up the new `docs/` contents automatically. There is no Actions workflow for this site — deployment is configured as **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder: `/docs`**.

## One-time GitHub setup

1. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
2. Branch: `main`, folder: **`/docs`**. Save.
3. **Settings → Pages → Custom domain**: `beltway.xsoulspace.dev`, then enable HTTPS.
4. DNS for `xsoulspace.dev`: add a `CNAME` record `beltway` → `arenukvern.github.io`.

`docs/CNAME` also carries the domain so the built artifact matches the configured custom domain.
