# Hosting & Deployment Guide (`hosting.md`)

This repository builds a 100% static site with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) into `./site`. Because there is no server runtime or database, hosting can run on **Cloudflare Workers (Static Assets)**, **GitHub Pages**, or both at the same time during a domain transition.

---

## 1. Cloudflare Workers Setup (Primary Target)

The site uses **Cloudflare Workers with Static Assets** (`wrangler.jsonc`) and **Workers Builds** (connected via the Cloudflare GitHub App). No Worker JavaScript/Python code is executed at request time—static files are served directly from Cloudflare's edge.

### Dashboard Build Settings
When connecting this repository in **Cloudflare Dashboard → Workers & Pages → Create → Import a repository**:

- **Build command:**
  ```bash
  SITE_URL="" pip install -r requirements.txt && SITE_URL="" mkdocs build --strict --site-dir ./site
  ```
  *(Or set `SITE_URL` under **Settings → Build → Build Variables and Secrets**—use an empty value `""` while on `*.workers.dev`, then change it to `https://your-custom-domain.ca/` once your custom domain is attached. Overriding `SITE_URL` removes the `/Canadian-SAR-Technology-Hub/` GitHub Pages subpath so `404.html` and canonical URLs resolve from `/`.)*
- **Deploy command (Production / `main`):**
  ```bash
  npx wrangler deploy
  ```
- **Non-production / Preview command (Pull Requests & branches):**
  ```bash
  npx wrangler preview
  ```
- **Python version:** Automatically pinned to `3.12` via `.python-version`.

With these settings, pushes to `main` deploy to production and Pull Requests automatically receive a comment with a live `*.workers.dev` Preview URL (which sends `X-Robots-Tag: noindex` automatically).

---

## 2. Attaching the Custom Domain & Retiring GitHub Pages

While no custom domain is configured yet, `.github/workflows/deploy.yml` keeps updating `https://bradley-parker.github.io/Canadian-SAR-Technology-Hub/` on every push to `main` so existing bookmarks keep working.

Once your custom domain is ready on Cloudflare:

1. **Attach the Custom Domain in Cloudflare:**
   - Go to **Workers & Pages → `canadian-sar-technology-hub` → Settings → Domains & Routes → Add → Custom Domain** and enter your domain (DNS must be on Cloudflare).
2. **Update `site_url` in `mkdocs.yml`:**
   - Change the default in `mkdocs.yml` from the `github.io` URL to your custom domain:
     ```yaml
     site_url: !ENV [SITE_URL, "https://your-custom-domain.ca/"]
     ```
3. **Turn off GitHub Pages (when you no longer want `github.io` live):**
   - In GitHub, go to **Settings → Pages** and under **Build and deployment → Source**, switch from **GitHub Actions** to **Deploy from a branch → None** (or click **Unpublish site** under the active deployment menu).
   - Remove or disable `.github/workflows/deploy.yml` so GitHub Actions stops running Pages deployments on `main`.
   - *(Optional)* Simplify `.github/workflows/validate-pr.yml` to just run `mkdocs build --strict` without uploading the `.zip` artifact or posting the artifact comment, since Cloudflare Workers Builds will post live PR preview links.

---

## 3. How to Move Back to GitHub Pages (Rollback Guide)

If you ever need to leave Cloudflare and move production hosting back to **GitHub Pages**, the site requires zero content changes:

### Step 1: Update `site_url` in `mkdocs.yml`
- **If returning to the default `github.io` URL:**
  ```yaml
  site_url: !ENV [SITE_URL, "https://bradley-parker.github.io/Canadian-SAR-Technology-Hub/"]
  ```
- **If keeping a custom domain on GitHub Pages:**
  1. Keep `site_url` set to `https://your-custom-domain.ca/`.
  2. Create `docs/CNAME` containing just your domain name (e.g., `your-custom-domain.ca`).

### Step 2: Ensure `.github/workflows/deploy.yml` Exists
If `.github/workflows/deploy.yml` was previously deleted after migrating to Cloudflare, restore it:

```yaml
name: Deploy Documentation to GitHub Pages

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt
      - run: mkdocs build --strict --site-dir ./site
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./site
      - id: deployment
        uses: actions/deploy-pages@v4
```

### Step 3: Enable GitHub Pages in Repository Settings
1. In GitHub, open **Settings → Pages**.
2. Under **Build and deployment → Source**, select **GitHub Actions**.
3. Trigger a build by pushing to `main` or clicking **Run workflow** on **Deploy Documentation to GitHub Pages** under the **Actions** tab.

### Step 4: Point Custom Domain DNS to GitHub Pages (if using a custom domain)
1. In Cloudflare (or your DNS registrar), remove the Worker Custom Domain route and point DNS to GitHub Pages ( ensure Cloudflare proxy is set to **DNS only / grey cloud** while GitHub provisions its Let's Encrypt certificate):
   - **Apex domain (`example.ca`):** `A` records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   - **Subdomain (`www` or `hub.example.ca`):** `CNAME` record to `bradley-parker.github.io`.
2. In GitHub **Settings → Pages → Custom domain**, enter the domain, wait for the DNS check, and check **Enforce HTTPS**.

### Step 5: Disconnect Cloudflare Workers Builds
- In Cloudflare Dashboard → **Workers & Pages → `canadian-sar-technology-hub` → Settings → Build**, disconnect the Git repository (or delete the Worker).
- You can optionally delete `wrangler.jsonc` and `.python-version` from the repository root.
