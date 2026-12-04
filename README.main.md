# Physical Activity Research Center

This repository holds the **static** Physical Activity Research Center website, built for **GitHub Pages** from the `docs/` folder on `main`.

This project prepares the public site content on GitHub Pages ahead of a planned move from the current hosted environment. The **paresearchcenter.org** domain is intended to use this deployment when that transition happens—this repo is the basis for that site, not a separate mirror of it.

**Prepared:** August 2026

## Static site notice

This deployment is **read-only HTML**, not WordPress. Pages, images, and downloads from the export are kept so visitors can still browse the site after migration. Features that depended on WordPress or the previous host **are not available**:

- **News and blog updates** — no new posts after export; existing articles remain as published.
- **User registration and login** — accounts, admin login, and the dashboard are removed.
- **Content management** — no admin interface to create or edit pages, posts, or media.
- **RSS and comment feeds** — feed endpoints from the WordPress era are not maintained.
- **Interactive / server-side features** — forms, plugins, and backend services that required WordPress or hosting infrastructure no longer run.

Layout and links are preserved where possible so the site stays usable as the public face of PARC on GitHub Pages.

## Search

Search uses a **client-side index** built from the static HTML pages. It replaces WordPress search in a simplified form and **results may differ** from what the WordPress site showed in ranking, wording, and which pages appear. Results are shown on the `/search/` page.

## Development

Site updates are built on branch **`refactor/cleaningup-code`** (source export, build scripts, and maintenance tools). That branch publishes static files into **`docs/`** on **`main`**.

Build steps: render HTML from templates, remove unused plugins and MonsterInsights tracking, install client-side search, then copy **`dist/`** → **`docs/`**.

## Custom domain vs GitHub Pages URL

Asset and link paths depend on how the site is served. Rebuild whenever you switch:

| Serving as | Public URL | Build flag | `docs/CNAME` |
|---|---|---|---|
| Custom domain (site root) | `https://paresearchcenter.org/` | `--site-base ""` | `paresearchcenter.org` |
| Default GitHub Pages project URL | `https://<user>.github.io/paresearchcenter/` | `--site-base /paresearchcenter` | remove file (and clear custom domain in Pages settings) |

**Rebuild can be done directly** in the repository that hosts GitHub Pages (on a branch that has `src/` and `scripts/`). You do **not** need the fork workflow for a path-base switch.

```powershell
pip install -r requirements.txt

# Custom domain at site root:
python src/refactor.py build --site-base ""
Set-Content -Path dist/CNAME -Value "paresearchcenter.org" -NoNewline

# Or default GitHub Pages project URL:
# python src/refactor.py build --site-base /paresearchcenter
# Remove-Item -ErrorAction SilentlyContinue dist/CNAME

python scripts/cleanup_dist.py
python scripts/patch_search_page.py
python scripts/rebuild_search_index.py
python scripts/install_site_search_js.py
python scripts/build_archive_pages.py
```

Then replace `docs/` with the rebuilt `dist/` on `main`, commit, and push to the Pages remote. After 1–3 minutes, hard-refresh the live URL and confirm CSS loads.

Changing only the custom domain in **Settings → Pages** (without rebuilding) will break styles and links.
