# AGENT BRIEF · LIB

Shared utilities for metadata, schema generation, analytics, and Tailwind helpers.

## Key Files
- `schema.ts` → Builds JSON-LD arrays. Update service areas or organization info here.
- `generateMeta.ts` → Converts registry entries to Next metadata + tag fragments.
- `analytics.ts` → GA4 wrappers; event names follow unified taxonomy.
- `imageLoader.ts` → Custom loader using pre-generated WebP/AVIF assets.
- `utils.ts` → `cn` helper (Tailwind merge).

## Workflow
1. Any new route must have an entry in `content/meta/**`.
2. Run `node scripts/generate-meta.js` to regenerate the meta registry.
3. Keep schema objects deterministic; avoid runtime data fetching inside helpers.

## Guardrails
- Do not hardcode secrets; rely on environment variables.
- Ensure JSON-LD matches schema.org requirements—CI runs `jsonld-lint` against generated JSON files.

> Decision 2025-10-15: `buildSchema` returns an array; pages must filter falsey values before embedding.
