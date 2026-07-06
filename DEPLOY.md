# Deploying Kept

Kept is a static PWA — plain files, no build step. Any static host with
HTTPS works. Three are pre-configured below. **HTTPS is required** for the
service worker, install prompt, and (on Android/desktop Chromium) the
share-target to work.

Files that matter: `index.html`, `sw.js`, `manifest.json`, `icon.svg`.
All internal paths are **relative**, so hosting under a sub-path (like
GitHub Pages' `/kept/`) works without edits.

---

## Option A — GitHub Pages

Config: [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml) (+ `.nojekyll`).
Deploys automatically on every push to `main`.

```bash
# from the kept folder, once:
gh repo create kept --public --source=. --remote=origin --push

# enable Pages to build from the GitHub Actions workflow:
gh api -X POST repos/:owner/kept/pages -f build_type=workflow

# after it finishes (Actions tab), your URL:
gh api repos/:owner/kept/pages --jq .html_url
```

Live at `https://<you>.github.io/kept/`. Push again to redeploy.

---

## Option B — Netlify

Config: [`netlify.toml`](netlify.toml).

```bash
npm i -g netlify-cli
netlify login          # opens browser to authenticate
netlify deploy --prod  # pick "current folder" as publish dir
```

Or: drag the `kept` folder onto https://app.netlify.com/drop.
Live at `https://<name>.netlify.app`.

---

## Option C — Vercel

Config: [`vercel.json`](vercel.json).

```bash
npm i -g vercel
vercel login   # opens browser to authenticate
vercel --prod  # accept the defaults (no build, output = current dir)
```

Live at `https://<name>.vercel.app`.

---

## After it's live

- Open the site in Chrome/Edge → you'll get an **Install** option.
  Installed, Kept opens standalone and registers in the OS **share sheet**.
- Sharing a product link to Kept adds it to your wishlist automatically
  (via the manifest `share_target`, which routes to `index.html?url=…`).
- The plain URL form works everywhere as a fallback:
  `https://<your-host>/index.html?add=<link>`

### Platform notes
- **Android / desktop Chromium:** full share-target support.
- **iOS Safari:** installable + offline, but Web Share *Target* isn't
  supported yet — use the `?add=` URL fallback there.
