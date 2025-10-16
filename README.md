# Corey Construction Marketing Platform

Warm, quietly authoritative marketing site for Corey Construction. Built with Next.js App Router, Tailwind, and shadcn-style components to support commercial, builder, and residential personas.

## Quick Start

```bash
npm install
node scripts/generate-meta.js   # refresh meta registry
npm run dev
```

- Dev server: `http://localhost:3000`
- Forms submit to `/api/contact` with console logging until real integrations are wired.

## Required Environment Variables

| Key | Purpose |
| --- | --- |
| `NEXT_PUBLIC_GA_ID` | GA4 measurement ID for analytics events. |
| `SENDGRID_KEY` | Outbound email relay for the universal form. |
| `HUBSPOT_TOKEN` | CRM handoff token for form submissions. |
| `SLACK_WEBHOOK` | Slack channel notifications for inbound leads. |

Create an `.env.local` with the keys above before running `npm run dev`.

## Content & Metadata Workflow

1. Add or update JSON files inside `content/meta/**` to describe each route (title, description, image, canonical URL, optional robots).
2. Run `node scripts/generate-meta.js` to regenerate `generated/meta/registry.(json|ts)`.
3. Confirm every page imports `<MetaTags>` and `<StructuredData>` helpers.

### AI Content Updates

Use `scripts/update-content.js` to capture prompt-driven changes for agents:

```bash
node scripts/update-content.js /commercial "Add a CTA for facility managers preparing 2025 budgets."
```

Requests are stored in `v0/agents/requests/` for asynchronous follow-up.

## Linting & Validation

```bash
npm run lint        # header check + Next lint + Prettier
npm run lint:schema # jsonld-lint against generated schema files
npm run verify:meta # ensure every page renders MetaTags and StructuredData
```

GitHub Actions runs the commands above plus the meta generator on every push/PR.

## Image Pipeline

1. Drop source images in `public/images`.
2. Run `node scripts/optimize-images.js` to create WebP/AVIF + LQIP assets in `public/images/generated`.
3. Reference images through `next/image` which uses the custom loader in `lib/imageLoader.ts`.

## Structured Data & Rich Results

- JSON-LD blocks are assembled with `lib/schema.ts` and embedded per-page.
- Validate structured data by visiting [Google Rich Results Test](https://search.google.com/test/rich-results) and supplying the deployed URL.

## Update Deployment Copy

All key personas rely on risk-aligned messaging. When updating copy, ensure:

- CTAs respect the “jab, jab, jab, right hook” philosophy.
- Tone remains warm and quietly authoritative.
- Segmented pages continue to speak directly to either onsite or offsite stakeholders as documented in `AGENTS.md`.
