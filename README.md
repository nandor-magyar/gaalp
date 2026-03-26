# gaalp

**Grafana as a landing page** — a minimal static site that embeds a public Grafana dashboard full-screen with a small nav for extra pages.

<!-- Screenshot placeholder: replace with an actual screenshot once deployed -->
<!-- ![gaalp screenshot](screenshot.png) -->

---

## Quickstart

```bash
# 1. Clone (or use "Use this template" on GitHub)
git clone https://github.com/your-org/gaalp my-site
cd my-site

# 2. Set your Grafana URL in hugo.toml (see below)

# 3. Preview locally
hugo server
# → open http://localhost:1313
```

Requires [Hugo](https://gohugo.io/installation/) (extended edition not needed).

---

## Configuration

Everything you need to touch is in `hugo.toml`.

### Grafana URL

```toml
[params]
  grafana_public_url = "https://your-grafana.example.com/public-dashboards/abc123"
```

Generate a public dashboard link in Grafana:
**Dashboard → Share → Public dashboard → Enable → Copy URL**

The URL is embedded as a full-screen iframe on the homepage. Grafana controls whether it allows embedding; make sure the public dashboard feature is enabled on your Grafana instance.

### Site title

```toml
title = "Your GaaLP name"
baseURL = "https://your-domain.example.com/"
```

### Navigation

Add, rename, or remove nav items:

```toml
[[menus.main]]
  name = "Home"
  url = "/"
  weight = 1

[[menus.main]]
  name = "About"
  url = "/about/"
  weight = 2

# Add more pages here
[[menus.main]]
  name = "Status"
  url = "/status/"
  weight = 3
```

Each entry needs a corresponding file in `content/`, e.g. `content/status.md`.

### Analytics

Edit `layouts/partials/analytics.html` and paste any snippet there — Umami, Plausible, Google Analytics, Fathom, etc. Leave it empty to disable analytics entirely.

---

## Adding pages

1. Create `content/your-page.md`:

```markdown
---
title: "Your Page"
description: "A short description."
---

Your content here. Markdown and raw HTML both work.
```

2. Add an entry to `[[menus.main]]` in `hugo.toml`.

The `content/about.md` is a working example with a grid panel layout you can copy.

---

## Deploy

### Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/your-org/gaalp)

`netlify.toml` is already configured. Connect your repo and Netlify builds automatically on push.

### Cloudflare Pages

1. Connect your repo in the Cloudflare Pages dashboard
2. Build command: `hugo --minify`
3. Output directory: `public`
4. Environment variable: `HUGO_VERSION = 0.147.2`

### Any static host

```bash
hugo --minify
# Upload the contents of public/ to your host
```

---

## Use as a GitHub template

Click **"Use this template"** on GitHub to create your own copy without forking. Adopters get a clean history and just need to set their Grafana URL to have a working site.

---

## Migration notes

**What was reused from the original project:**
- All layout files, CSS variables, and dark theme
- Topbar styling and structure
- Iframe implementation

**What was simplified for adoption:**
- Nav items moved from hardcoded HTML to `hugo.toml` menus
- About page content moved from a layout file to `content/about.md`
- Analytics replaced with a generic empty partial (`layouts/partials/analytics.html`)
- Docker/nginx deployment removed (static hosting is simpler)
- Brand-specific content and JSON-LD removed

**Files you'll touch most often:**
| File | Purpose |
|------|---------|
| `hugo.toml` | Site title, Grafana URL, nav items |
| `content/about.md` | About page content |
| `layouts/partials/analytics.html` | Analytics snippet |
| `content/*.md` | Any additional pages |
