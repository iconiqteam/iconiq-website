# ICONIQ Website — Deploy on Vercel

Static site, zero build step. Files: `index.html` (whole site, embedded CSS), `vercel.json` (clean URLs + security headers).

## Option A — Drag & drop (fastest, 2 minutes)
1. Go to https://vercel.com and sign up / log in (GitHub, GitLab, Bitbucket or email).
2. Dashboard → **Add New… → Project**.
3. Choose the drag-and-drop / upload option if shown, or use the CLI below. Drag the whole `iconiq-website` folder in.
4. Framework preset: **Other**. Build command: none. Output directory: `.` (root).
5. **Deploy**. You get a live `*.vercel.app` URL in under a minute.

## Option B — GitHub import (best for updates)
1. Create a GitHub repo (e.g. `iconiq-website`), upload `index.html` + `vercel.json`.
2. Vercel → **Add New… → Project → Import** that repo.
3. Framework preset **Other**, no build command, deploy.
4. Every future `git push` auto-deploys. This is the recommended route.

## Option C — Vercel CLI
```bash
npm i -g vercel
cd iconiq-website
vercel        # preview deploy, follow prompts
vercel --prod # production deploy
```

## Add your custom domain
1. Vercel project → **Settings → Domains → Add** → type your domain (e.g. `iconiq.<your-tld>`) → Add.
2. Vercel shows the exact DNS records to create. Copy them **exactly as shown** — typically:
   - Apex/root domain: an **A record** (`@`) pointing to the IP Vercel displays (historically `76.76.21.21`).
   - `www` subdomain: a **CNAME record** (`www`) pointing to the target Vercel displays (historically `cname.vercel-dns.com`).
   Always use the values in your dashboard over the examples above — Vercel occasionally changes them.
3. At your registrar (where you bought the domain) → DNS settings → add those records. Delete any conflicting A/CNAME records for `@`/`www` first.
4. Back in Vercel, wait for the domain status to show **Valid**. DNS usually propagates in minutes, up to a few hours.
5. **HTTPS is automatic** — Vercel issues and renews the SSL certificate once DNS validates. Nothing to configure.
6. Optional: set the apex domain to redirect to `www` (or vice versa) in Settings → Domains.

## Updating content later
- Edit `index.html` (all copy, services, FAQ, links live in this one file).
- GitHub route: commit + push → auto-deploy. Drag-drop route: re-upload the folder. CLI: `vercel --prod`.
- Keep claims honest: demo work labelled demo, no invented clients/results.

## Checklist before sharing the link
- [ ] Replace nothing domain-specific in copy (site intentionally uses brand name ICONIQ only).
- [ ] Test email + LinkedIn buttons on mobile.
- [ ] Add the live URL to LinkedIn Featured, Fiverr gigs and email signature.
