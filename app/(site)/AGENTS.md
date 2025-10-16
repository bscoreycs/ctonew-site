# AGENT BRIEF · (site) ROUTE GROUP

Marketing-facing pages segmented by persona (commercial, builders, residential) plus shared resources.

## Page Requirements
- Each page calls `MetaTags` with its route and `StructuredData` with `buildSchema` output.
- Copy tone: warm, quietly authoritative, risk-aligned.
- Include contextually relevant CTAs to the universal form (`source` prop should identify page).
- Use `HeroSection`, `MetricsBar`, and other section components to maintain consistent rhythm.

## SEO & Schema
- Align `buildSchema` options with the page role (`pageType` value matters for JSON-LD).
- Case studies must include review + author details.
- Resource pages require HowTo + FAQ entries.

## When Adding Pages
1. Create/extend content meta JSON in `content/meta/**`.
2. Generate meta registry (`node scripts/generate-meta.js`).
3. If new industries/roof types/case studies are added, update the relevant data maps in this folder.

> Decision 2025-10-15: Keep persona data centralized in object maps for easy reuse across campaigns.
