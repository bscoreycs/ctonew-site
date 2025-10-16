# AGENT BRIEF · CONTENT/META

Static JSON descriptors used for Open Graph, Twitter cards, and canonical metadata.

## Rules
- One JSON file per route. Include `route`, `title`, `description`, `image`, `canonicalUrl`, `ogType`, optional `robots`.
- Use absolute URLs for `image` and `canonicalUrl`.
- After editing, run `node scripts/generate-meta.js` to refresh `generated/meta`.
- Keep descriptions under 160 characters where possible.

> Decision 2025-10-15: When creating alternate paths for shared resources, set `robots: "noindex, follow"` in the non-primary meta file.
