# AGENT BRIEF · COMPONENTS/FORMS

`UniversalForm` captures leads across segments.

- Validation handled by `react-hook-form` + `zod` resolver.
- Submit to `/api/contact`; extend server route for real integrations.
- Always set the `source` prop to identify funnel attribution.
- Add new fields in schema + form UI simultaneously and update docstrings.
