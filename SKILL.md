---
name: ship-claude-design
description: Deploy Claude Design HTML exports as live Next.js websites. Use when the user wants to ship/deploy/launch a website from Claude Design files (HTML artifacts or zip bundle). Converts Claude Design output into a Next.js App Router project with full SEO (metadata API + dynamic OG images via next/og), sets up GitHub repo, and deploys to Vercel or Cloudflare (user's choice). Handles multi-page/multi-version designs by confirming routing names with the user. Drops unused pages.
version: 1.0.0
---

# Ship Claude Design

Turn Claude Design HTML exports into a deployed Next.js website.

## Workflow

### Step 1: Identify Design Files
Locate Claude Design output in the current session or workspace:
- **Single HTML file** — self-contained artifact (inline CSS + JS)
- **Zip bundle** — Claude Code handoff with source files

If multiple HTML files/versions exist → **confirm routing with user** (see Step 2).

### Step 2: Confirm Pages & Routes
Ask the user:
1. Which pages/versions to include (drop unused ones)
2. What URL route each page maps to (e.g. `/`, `/about`, `/pricing`)
3. Domain/project name for deployment

### Step 3: Scaffold Next.js Project
```bash
npx create-next-app@latest <project-name> --typescript --tailwind --app --src-dir=no --import-alias="@/*"
```
Convert HTML files to Next.js components → see `references/html-to-nextjs.md`

### Step 4: Set Up SEO
- Add metadata API in each `page.tsx` and root `layout.tsx`
- Create `opengraph-image.tsx` per page for dynamic OG images
→ see `references/seo-og-images.md`

### Step 5: Create GitHub Repo
```bash
git init && git add . && git commit -m "initial commit"
gh repo create <project-name> --public --source=. --remote=origin --push
```

### Step 6: Deploy
**Vercel** → `references/deploy-vercel.md`
**Cloudflare** → `references/deploy-cloudflare.md`

Ask user their preference if not specified.

## References

| Topic | File |
|-------|------|
| HTML → Next.js conversion | `references/html-to-nextjs.md` |
| SEO + OG images | `references/seo-og-images.md` |
| Deploy to Vercel | `references/deploy-vercel.md` |
| Deploy to Cloudflare | `references/deploy-cloudflare.md` |
