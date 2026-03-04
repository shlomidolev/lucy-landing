# Lucy Landing Page — SecretSkyDB

Private AI assistant landing page for [SecretSkyDB](https://www.secretskydb.com).

> **⚠️ PROPRIETARY SOFTWARE** — All rights reserved. See [LICENSE](LICENSE).
> Protected by US Patents [9,742,739](https://patents.google.com/patent/US9742739B2) and [10,467,389](https://patents.google.com/patent/US10467389B2).

---

## Quick Deploy to GitHub Pages

### 1. Create the repo

```bash
cd lucy-landing-site
git init
git add .
git commit -m "Initial landing page"
git branch -M main
git remote add origin https://github.com/secretskydb/lucy-landing.git
git push -u origin main
```

### 2. Enable GitHub Pages

1. Go to **Settings → Pages** in the repo
2. Source: **Deploy from a branch**
3. Branch: **main** / **(root)**
4. Click **Save**
5. Wait 1–2 minutes — site will be live at `https://secretskydb.github.io/lucy-landing/`

### 3. Set up custom domain (optional but recommended)

#### In GitHub:
The `CNAME` file is already included pointing to `lucy.secretskydb.com`.

#### In your DNS provider (where secretskydb.com is managed):
Add a **CNAME record**:
```
Type:  CNAME
Name:  lucy
Value: secretskydb.github.io
TTL:   3600
```

Then in GitHub **Settings → Pages → Custom domain**, enter `lucy.secretskydb.com` and enable **Enforce HTTPS**.

DNS propagation takes 5–30 minutes. After that, `https://lucy.secretskydb.com` will serve the landing page.

---

## Updating the Page

Edit, commit, push — that's it:

```bash
# Edit index.html (or any file)
git add .
git commit -m "Update hero text"
git push
```

GitHub Pages auto-deploys on every push to `main`. Changes go live in ~30 seconds.

---

## File Structure

```
lucy-landing-site/
├── index.html      # Main landing page (Lucy demo + architecture)
├── terms.html      # Terms of Use (IP protection)
├── CNAME           # Custom domain config for GitHub Pages
├── LICENSE          # Proprietary license
├── robots.txt      # SEO + blocks AI training crawlers
└── README.md       # This file
```

---

## Connecting the Lucy PWA

In `index.html`, find the "Launch Lucy" button handler and replace the placeholder:

```javascript
// Find this line:
alert('Replace this with your Lucy PWA URL!...');

// Replace with:
window.open('https://YOUR-LUCY-WORKERS-URL.workers.dev', '_blank');
```

---

## IP Protection Layers

1. **HTML copyright header** — Visible in source, asserts ownership
2. **Terms of Use** — Legally prohibits reverse engineering, copying, competitive use
3. **Proprietary LICENSE** — No open-source license; all rights reserved
4. **robots.txt** — Blocks AI training crawlers (GPTBot, CCBot, ClaudeBot, etc.)
5. **Patents** — US 9,742,739 and 10,467,389 cover the core architecture
6. **Landing page only** — This repo contains NO Lucy source code; the PWA is served separately from Cloudflare Workers

---

## Security Note

This repo contains **only the marketing/landing page**. It does NOT contain:
- Lucy PWA source code
- Shamir Secret Sharing implementation
- Share node communication protocols
- Embedding or RAG pipeline code
- Any cryptographic implementation details

The Lucy PWA is deployed separately via Cloudflare Workers and is not part of this repository.

---

## Contact

- Email: contact@secretskydb.com
- Tel: +1-929-545-1806
- Web: https://www.secretskydb.com
