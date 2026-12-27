# Shivam Singh — Portfolio

Personal portfolio and resume site for Shivam Singh, Staff Software Engineer specializing in platform engineering, enterprise identity, software licensing, and industrial SaaS with .NET, React, and Azure.

Live site: https://www.shivamsingh.dev

## Stack

- Next.js (App Router) and React
- TypeScript
- Self-hosted fonts: DM Sans, Space Grotesk, Space Mono
- Deployed on Vercel; the apex domain redirects to `www`

## Run locally

```bash
pnpm install
pnpm dev
```

## Build and verify

```bash
pnpm typecheck
pnpm build
pnpm start
```

## Project layout

- `src/data/portfolio.ts` — profile, career, skills, and platform content (single source of truth for site copy)
- `src/App.tsx` — page interface
- `src/components/Terminal.tsx` — interactive terminal component
- `src/app/` — routes, metadata, sitemap, robots, and global styles
- `src/seo.ts` — canonical URL, page metadata, and structured data
- `public/resume.pdf` — current resume, linked from the site
- `public/profile.pdf` — printable profile, retained for existing direct links
- `scripts/profile-pdf.html` — source for the printable profile
- `docs/audits/` — periodic portfolio audits and their findings

## Content rules

- One spelling locale (US English) and one canonical fact set across site, resume, and profile.
- Metrics are stated honestly: current internal/beta status is distinguished from rollout potential.
- No customer data, private diagrams, or confidential deployment details.

## License

All rights reserved. Content and design are not licensed for reuse.
