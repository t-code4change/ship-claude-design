# ship-claude-design

**A Claude Code skill that deploys your Claude Design to a live website — automatically.**

Claude Design is great at creating beautiful UIs. But it can't deploy them. This skill bridges that gap: one conversation turns your design files into a production Next.js website with full SEO, a GitHub repo, and a live URL on Vercel or Cloudflare.

---

## What It Does

```
Claude Design output (HTML / zip bundle)
         ↓
   Next.js App Router project
         ↓
   Full SEO + OG images
         ↓
   GitHub repo (public or private)
         ↓
   Live URL on Vercel or Cloudflare
```

No manual setup. No copy-pasting. Just tell Claude to ship it.

---

## Features

- **Smart HTML conversion** — Parses Claude Design HTML exports (inline CSS + JS) into proper React components, TypeScript-typed, structured for Next.js App Router
- **Full SEO out of the box** — Metadata API configured per page (`title`, `description`, `openGraph`, `twitter`), dynamic OG images generated via `next/og` (1200×630 px), `robots.ts` + `sitemap.ts` auto-created
- **Multi-page support** — If your Claude Design session has multiple pages or versions, the skill confirms with you: which pages to keep, what URL each gets, which to drop
- **Dual deployment targets** — Choose Vercel (`vercel --prod`) or Cloudflare Workers via `@opennextjs/cloudflare` — or let Claude ask you
- **GitHub integration** — Creates and pushes to a GitHub repo automatically using `gh` CLI
- **Inline styles → Tailwind** — Converts Claude's inline CSS to Tailwind utility classes; complex styles preserved as CSS Modules

---

## Installation

### Prerequisites

Make sure you have [Claude Code](https://claude.ai/code) installed with skill support.

### Install the skill

**Option A — Clone directly into your skills directory:**

```bash
cd ~/.claude/skills   # or your project's .claude/skills/
git clone https://github.com/tuanpham-dev/ship-claude-design
```

**Option B — Copy the skill folder:**

Download and place the `ship-claude-design/` folder inside your `.claude/skills/` directory:

```
your-project/
└── .claude/
    └── skills/
        └── ship-claude-design/   ← here
            ├── SKILL.md
            └── references/
```

### Also required

```bash
npm install -g vercel          # for Vercel deployment
npm install -g wrangler        # for Cloudflare deployment
gh auth login                  # GitHub CLI authentication
```

---

## Usage

Once installed, simply tell Claude Code what you want:

```
"Deploy my Claude design to Vercel"
"Ship this design as a website on Cloudflare"
"Turn my Claude Design output into a Next.js site and push to GitHub"
"Create a website from these HTML files and deploy it"
```

Claude will automatically activate this skill and walk you through the process.

### Example conversation

```
You: I just finished my landing page design in Claude Design.
     Can you deploy it as a real website?

Claude: I'll use the ship-claude-design skill to deploy your design.
        I can see 3 HTML files — a homepage, about page, and pricing page.

        Before I proceed, let me confirm the routing:
        1. homepage.html → / (root)
        2. about.html    → /about
        3. pricing.html  → /pricing

        Is this correct? Any pages to drop or rename?

You: Looks good! Deploy to Vercel.

Claude: [scaffolds Next.js project, converts HTML, sets up SEO,
         creates GitHub repo, deploys to Vercel]

        ✓ GitHub: https://github.com/you/your-project
        ✓ Live URL: https://your-project.vercel.app
```

---

## What Gets Generated

### Project structure
```
your-project/
├── app/
│   ├── layout.tsx              ← Root layout with shared nav/footer
│   ├── page.tsx                ← Homepage
│   ├── opengraph-image.tsx     ← Dynamic OG image (1200×630)
│   ├── robots.ts               ← robots.txt
│   ├── sitemap.ts              ← sitemap.xml
│   ├── about/
│   │   ├── page.tsx
│   │   └── opengraph-image.tsx
│   └── pricing/
│       ├── page.tsx
│       └── opengraph-image.tsx
├── components/
│   ├── Header.tsx
│   ├── Footer.tsx
│   ├── HeroSection.tsx
│   └── ...                     ← One component per <section>
└── public/
    └── images/                 ← Extracted from base64
```

### SEO per page
```tsx
export const metadata: Metadata = {
  title: 'Page Title | Brand',
  description: 'Page description',
  openGraph: { title: '...', images: ['/og-image'] },
  twitter: { card: 'summary_large_image' },
}
```

### Dynamic OG image
```tsx
// app/opengraph-image.tsx
import { ImageResponse } from 'next/og'

export default function Image() {
  return new ImageResponse(
    <div style={{ /* your design branding */ }}>
      Brand Name
    </div>,
    { width: 1200, height: 630 }
  )
}
```

---

## Deployment Options

### Vercel
- Fastest setup
- Auto-deploys on every `git push`
- Preview URLs for every branch
- Free tier is generous for most projects

### Cloudflare Workers
- Global edge network (lower latency worldwide)
- Uses [`@opennextjs/cloudflare`](https://opennext.js.org/cloudflare) adapter
- Requires `npm run preview` step before deploy (tests in actual workerd runtime)
- Very generous free tier

---

## Requirements

| Tool | Version | Purpose |
|------|---------|---------|
| Claude Code | Latest | Runs the skill |
| Node.js | 18+ | Next.js requirement |
| Git | Any | Version control |
| `gh` CLI | Any | GitHub repo creation |
| `vercel` CLI | Any | Vercel deployment |
| `wrangler` | 3.99.0+ | Cloudflare deployment |

---

## Limitations

- Claude Design HTML must be exported (not just previewed)
- Complex JavaScript interactions may need manual review
- Base64 embedded images are extracted automatically, but very large images (>500KB each) may hit OG image bundle limits
- Cloudflare deployment requires `nodejs_compat` flag (handled automatically)

---

## How It Works

This skill uses [Claude Code's skill system](https://docs.claude.com/en/docs/claude-code/skills) — a set of markdown reference files that give Claude specialized knowledge and workflows. When triggered, Claude loads the relevant references and executes the deployment workflow step by step, asking for confirmation at key decision points (page routing, deployment target, project name).

No black boxes. Every command is visible in your terminal.

---

## Contributing

Issues and PRs welcome. The skill is intentionally kept minimal — each reference file is under 140 lines so it stays fast to load and easy to read.

```
references/
├── html-to-nextjs.md       ← Conversion rules and patterns
├── seo-og-images.md        ← Next.js metadata + OG image setup
├── deploy-vercel.md        ← Vercel CLI workflow
└── deploy-cloudflare.md   ← Cloudflare Workers deployment
```

---

## License

MIT
