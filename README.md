# Michele Rausch — portfolio

A single self-contained page. All images, fonts and scripts are inline, so there is
nothing to build and nothing to install.

Live at: https://shesells-seashells.github.io/mish-portfolio/

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site |
| `og.png` | Link preview image (1200×630) |
| `favicon.png` | Browser tab icon |
| `icon-192.png` | Smaller tab / Android icon |
| `apple-touch-icon.png` | Icon when saved to an iPhone home screen |
| `README.md` | This file |

## Publishing on GitHub Pages

1. In the repo, choose **Add file → Upload files** and drag in all six files.
2. Commit.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source** to
   *Deploy from a branch*, branch `main`, folder `/ (root)`. Save.
4. Wait about a minute, then reload. The address appears at the top of that page.

## Using your own domain

1. Add a file named `CNAME` to the repo containing just your domain, e.g. `michelerausch.com`.
2. At your registrar, add these DNS records:
   - Four `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One `CNAME` record for `www` → `shesells-seashells.github.io`
3. In **Settings → Pages**, enter the domain and tick **Enforce HTTPS** once the
   certificate is issued.
4. The two `og:image` / `twitter:image` lines near the top of `index.html` still point
   at the github.io address — update them to the new domain so link previews keep working.

## Updating later

Replace `index.html` in the repo. Pages redeploys within a minute or so.
