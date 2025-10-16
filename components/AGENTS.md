# AGENT BRIEF · COMPONENTS

UI library for marketing flow built on shadcn-style primitives and Tailwind utilities.

## Structure
- `components/ui` → atomic primitives (button, card, accordion). Keep APIs minimal and documented.
- `components/sections` → opinionated marketing sections (hero, metrics, industries, etc.).
- `components/layout` → global shell elements (header, footer, consent modal).
- `components/forms` → universal form component. Extend here when adding new fields/integrations.
- `components/analytics` → GA4 tracking helpers. Keep taxonomy naming consistent (`cta_complete`, `engagement`, etc.).

## Guardrails
- Every TS/TSX file starts with the AI-generated header comment.
- Tailwind only; avoid inline styles unless absolutely required.
- When introducing new UI, add usage guidance here and cross-reference in relevant AGENTS docs.

## Testing
- Visual/UX regression relies on story-driven QA. Document manual test steps when altering critical components.

> Decision 2025-10-15: Consent modal copy is fixed per system prompt; update only with stakeholder approval and refresh docs.
