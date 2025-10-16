# AGENT BRIEF · SCRIPTS

Automation helpers for metadata, content updates, and asset optimization.

## Scripts
- `generate-meta.js` → Recursively reads `content/meta/**` JSON files and outputs `generated/meta/registry.(json|ts)`. Runs automatically via custom webpack plugin in `next.config.mjs`.
- `optimize-images.js` → Produces WebP, AVIF, and LQIP variants in `public/images/generated`. Requires `sharp`.
- `update-content.js` → Captures prompt-based content requests into `v0/agents/requests`.
- `check-headers.js` → CI guard that enforces the AI-generated header comment on source files.
- `validate-meta-tags.js` → Ensures every `page.tsx` renders `<MetaTags>` and `<StructuredData>` helpers.

## Usage
- Always run `node scripts/generate-meta.js` after editing meta JSON.
- When adding images, place originals in `public/images` then run `node scripts/optimize-images.js`.
- `update-content` is asynchronous documentation; agents should monitor `v0/agents/requests/`.

> Decision 2025-10-15: Keep scripts pure Node (no transpilation). If dependencies change, update `package.json` and this doc.
