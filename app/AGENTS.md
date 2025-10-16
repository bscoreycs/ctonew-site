# AGENT BRIEF · APP DIRECTORY

Purpose: Next.js App Router entry. Houses layouts, routes, API handlers, and global styles.

## Required Hooks
- Import `buildPageMetadata` + `MetaTags` in each page to satisfy meta policy.
- Embed JSON-LD using `buildSchema` + `<StructuredData />`.
- Universal form lives in `components/forms/universal-form.tsx`; reuse rather than duplicating forms.
- Keep Tailwind classes consistent with Swiss Industrial aesthetic (ample tracking, precise spacing).

## Layout Notes
- `app/layout.tsx` loads fonts, consent modal, GA4 scripts.
- Do not add additional global providers without updating this doc and `next.config.mjs`.

## API
- `app/api/contact/route.ts` proxies submissions to email/HubSpot/Slack (placeholders). Extend here when wiring real integrations.

## Build Checklist
1. Update or add content meta JSON first.
2. Run `node scripts/generate-meta.js` so imports resolve.
3. Verify schema output validates via `npm run lint:schema`.

> Decision 2025-10-15: Route groups use `(site)` for marketing pages; keep structure consistent to isolate marketing UI.
