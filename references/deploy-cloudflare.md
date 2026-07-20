# Deploy to Cloudflare Workers

> Uses `@opennextjs/cloudflare` adapter (replaces deprecated `next-on-pages`).

## Option A: New Project (Fastest)
```bash
npm create cloudflare@latest -- my-next-app --framework=next --platform=workers
cd my-next-app
npm run deploy
```

## Option B: Existing Next.js Project
```bash
# Auto-migrate (recommended)
npx @opennextjs/cloudflare migrate

# Or manual install
npm install @opennextjs/cloudflare
npm install -D wrangler
```

### Required files after migration:

**`wrangler.jsonc`**
```jsonc
{
  "name": "my-next-app",
  "compatibility_date": "2024-09-23",
  "compatibility_flags": ["nodejs_compat"],
  "main": ".open-next/worker.js",
  "assets": { "directory": ".open-next/assets", "binding": "ASSETS" }
}
```

**`open-next.config.ts`**
```ts
import type { OpenNextConfig } from '@opennextjs/cloudflare'
export default { default: { override: { wrapper: 'cloudflare-node' } } } satisfies OpenNextConfig
```

**`package.json` scripts:**
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "preview": "opennextjs-cloudflare build && wrangler dev",
    "deploy": "opennextjs-cloudflare build && wrangler deploy"
  }
}
```

**`.gitignore`** — add `.open-next`

## Deploy Commands
```bash
npm run preview    # Test in Cloudflare workerd runtime locally (REQUIRED before deploy)
npm run deploy     # Build + deploy to production
```

## Environment Variables
```bash
# Set secret
wrangler secret put MY_SECRET

# Or in .dev.vars for local dev (gitignored)
echo "MY_VAR=value" >> .dev.vars
```

In `wrangler.jsonc`:
```jsonc
{
  "vars": { "NEXT_PUBLIC_API_URL": "https://api.example.com" }
}
```

## Custom Domain
```bash
wrangler domains add yourdomain.com
# or in Cloudflare dashboard → Workers & Pages → your worker → Domains & Routes
```

## GitHub + Auto-Deploy
```bash
# Push to GitHub
gh repo create <name> --public --source=. --push

# Add GitHub Action: .github/workflows/deploy.yml
```

```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci && npm run deploy
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

## Wrangler Requirements
- Version: 3.99.0+ (v4 recommended)
- `compatibility_date`: `2024-09-23` minimum
- `nodejs_compat` flag required

## Vercel vs Cloudflare
| | Vercel | Cloudflare |
|--|--------|------------|
| Setup | Faster | More config |
| Runtime | Node.js | V8 workerd |
| Free tier | Generous | Very generous |
| Edge | Yes | Yes (global) |
| Next.js support | Native | Via OpenNext |
