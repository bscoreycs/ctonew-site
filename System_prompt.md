<Request>

Create a comprehensive B2B website for a roofing company. This website needs to be built for a modern Marketing flow. Quietly, the website should contain traces of Gary Vaynerchuk's marketing philosophy - day trading attention, and jab, jab, jab, right hook

<Design>
Swiss Industrial, professional. "Your favorite roofers favorite roofer" vibe, slight deconstruction vibe
Shadcn/ui components
Optimized for ADHD visitors
Consistent margins
Use forms, visuals and other shadcn components that will improve the user experience. Forms are a big part of our calls to action, they should be simple but relevant.
<Colors & Font>
Primary - Corey Blue: #002e6d
Secondary - Corey Production Blue: #238dc1
Third - Indian Red: #fc3468
White replacement - #e3f4ff;
Typography - Lato
Typography hierarchy - more spaced kerning to show hierarchy
</Colors & Font>

</Design>

</Request>
<High level Information architecture>
Key personas are broken up into Residential and Commercial. Residential is broken up into Homebuilders (which is a B2B relationship) and homeowners (which is a B2C relationship.

We want a website structure that allows for flexibility landing pages to speak to certain campaigns we're running.

Corey Construction is a nation wide company, so having a locations page is needed. We are currently in Nashville, Atlanta, Houston, Dallas, Austin, San Antonio, and will be adding more. 
</High level Information architecture>

<Industries>
Commercial is all B2B, but is segmented by industries: 
- Property Management
- Multifamily
- Facilities
- Chief Engineers
- Operations
- Building Maintenance
- Hospitality
- Hospitals
- Healthcare
- Retail

More segmentation is onsite vs offsite employees. Offsite employees we care more about building the relationship, so CTAs won't be as transactional. Onsite employees we usually want to ease their burdens and they're usually in reactive mode over proactive mode. We can educate them on being more proactive or being in proactive mode, but speaking to them as if they're in reactive mode is generally the better approach.

Within these industries we need content that ranks well for each category for SEO and LLM optimization. Case studies will be featured prominantly here, showing the visitors we are relevant to their industry and we know problems they didn't know they had. 

Also within these industries we want to publish content that will make people want to give us their emails to receive that content. It will obviously have to be related to their industry, but it doesn't actually have to be about roofing. We want to be highly valuable and relevant to our customers interests, not our interests. For example, we care about property managers. Property Managers care about tenant satisfaction . Therefore, WE care about tenant satisfaction.
</Industries>

<Commercial Roofing>
There are 3 types of commercial roofing we need to account for in our site - new construction, service & maintenance, Reroofs

These are the Roof types we want to specify and include on the header (Roof Types -> drop down will show these):
TPO
PVC
Modified Bitumen
Built-Up Roof (BUR)
EPDM
Tile

Each one of these roof types will have content about them that is good for SEO and LLMs to reference. We want to focus on authority and VALUABLE information. The value will be interpreted as RELEVANT, so we really need to understand our target segments well. Ultimately, the most relevant we can be will be taking a CONSULTATIVE approach, speaking to the things they care about (longevity to expect, replacement cost expectations, maintenance expectation, warranty expectation (from the manufacturer).
</Commercial Roofing>

<Tone>
We want a focus on speaking to the site visitors risk - we want to minimize risk through transparency - if we can show why we want what they want, they evaluate us as low risk and therefore the CTA can be more action oriented and it makes sense. We should have our motives aligned with theirs for ALL Things in the business. If they're not, we need to readjust. This is why we can be trusted, because our customers usually don't know anything about roofing and just have to take our word for stuff. We need to show how we are aligned.

Our approach is consultative, value adding, and psychological. We want to speak to how people are feeling. This has to be assumed sometimes. We want to make calls to action relevant.

Each salesperson and outward facing employee will have their own "site" on coreyconstruction.com/team/name. This can be treated like a blog site, with the goal to build trust and brand authority, showing we care about our people and their individual brands. They are ultimately the face of corey construction, so they need their own spots. Their headshot will be on the location page with the ability to learn more about them (taking the visitor to the personal site) and the ability to call or text or email. Each employee page will have custom CTAs that relate to them and their approach/campaign they're running. We want people to feel the personal connection and the importance of relationships to Corey Construction. Relationships are everything to us!
</Tone>

<METADATA & SEO GUARDRAILS – HIGH PRIORITY>
DOCUMENT EVERYTHING with AGENTS.md files in folders to guide and direct and agents that work on the site.
The AGENTS.md files should contain all information needed for any agent to work on the website effectively. Include documentation rules for writing AGENTS.md files so everything stays SSOT

- Every page must embed a `<script type="application/ld+json">` block generated by `lib/schema.ts`.  
   - Base types:
     * `Organization` (site‑wide) – name, logo, url, foundingDate, sameAs.
     * `Service` – specific to each segment (`Builders`, `Residential Roofing`, `Commercial Roofing`) with areaServed, providerMobility, serviceType.
   - **Additional page‑type schemas**:
     * **Homepages & Mini‑homepages** → `WebPage` + `BreadcrumbList`.
     * **Playbook / Resource pages** → `CreativeWork` + `HowTo` (step list) + `FAQPage` where a FAQ accordion exists.
     * **Case‑study detail pages** → `Article` with `author`, `datePublished`, `image`, `publisher`, and an embedded `Review` (rating, reviewBody).
   - All schema must include `@context: "https://schema.org"` and be validated by `jsonld-lint` in CI.

**Open Graph & Twitter Card Tags**
   - For every page generate the following meta tags (via a utility `generateMeta.ts`):
     ```html
     <meta property="og:title" content="{dynamicTitle}" />
     <meta property="og:description" content="{dynamicDescription}" />
     <meta property="og:type" content="website|article|product" />
     <meta property="og:url" content="{canonicalUrl}" />
     <meta property="og:image" content="{absoluteImageUrl}" />
     <meta name="twitter:card" content="summary_large_image" />
     <meta name="twitter:title" content="{dynamicTitle}" />
     <meta name="twitter:description" content="{dynamicDescription}" />
     <meta name="twitter:image" content="{absoluteImageUrl}" />

**Canonical URLs & Duplicate‑Content Guard**
   - Every page includes `<link rel="canonical" href="{canonicalUrl}" />`.  
   - When a resource is reachable via multiple segment paths (e.g., `/resources/playbooks/roof-maintenance` and `/builders/resources/...`) the non‑primary URL must contain a `<meta name="robots" content="noindex, follow">` to avoid dilution.

**Dynamic Meta Generation Script**
   - Provide `scripts/generate-meta.js` that reads each page’s front‑matter JSON (title, description, image) and writes the appropriate meta tags into the rendered HTML at build time.  
   - The script must be invoked from `next.config.mjs` via a custom webpack plugin so that the tags are **static** for crawlers.

**Image Optimisation Pipeline**
   - Configure `next/image` with a custom loader that automatically creates WebP/AVIF, LQIP placeholders, and responsive `srcset`.  
   - Provide a script (`optimize-images.js`) that can be run locally to add new assets.

* Use Tailwind utilities only; no external CSS files besides `globals.css`.  
* Insert placeholder copy that follows the tone “warm, quietly authoritative”.  
* Add **all required instrumentation**:
  - GA4 events (named per the unified taxonomy).  
  - JSON‑LD block via `lib/schema.ts` (including page‑type schemas).  
  - Open Graph / Twitter meta tags generated by `generateMeta.ts`.  
  - Consent modal with the exact copy above.

Also generate:

1. **`package.json`** with scripts: `dev`, `build`, `start`, `lint`, `lint:schema`, `update-content`.
2. **Tailwind config** (`tailwind.config.ts`) – dark mode for builders/commercial, light mode default for residential, accent color #0EA5E9.
3. **`next.config.mjs`** with edge middleware for storm‑mode flag, segment‑aware caching, and a hook that runs `scripts/generate-meta.js` during the build.
4. **All AI‑agent scaffolding** (`v0/agents/...`, `AGENTS.md`) described above.
5. **Universal form component** + API route that forwards to email, HubSpot, Slack (use placeholder env vars).
6. **GitHub Actions workflow** (`.github/workflows/ci.yml`) that runs ESLint, Prettier, `jsonld-lint`, checks for the AI‑generated header comment on every source file, and validates that each HTML output contains the required meta tags.
7. **README.md** with quick‑start steps, where to place API keys (SendGrid, HubSpot, Slack), how to run `update-content` to edit a page via prompt, and how to verify metadata using Google Rich Results Test.

</METADATA & SEO GUARDRAILS – HIGH PRIORITY>