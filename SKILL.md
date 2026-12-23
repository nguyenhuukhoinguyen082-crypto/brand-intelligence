---
name: brand-intelligence
description: When the user enters only a company or brand name (for example, “Vietnam Airlines”), autonomously research that brand end-to-end. Find and verify its current official identity, logo variants, typography, Canva-compatible font alternatives, color values, brand rules, industry assets, and visual references; download genuine public assets where possible; then create a complete designer-ready brand report, quick reference, asset library, and source register. Also use for brand-kit research, brand guideline extraction, logo/font/color retrieval, and pre-design research. Do not trigger for fictional brand creation or coding-only tasks.
compatibility: Requires web search/browsing for live research and file creation/export tools for downloadable deliverables. Works instruction-first across Agent Skills-compatible clients.
metadata:
  version: "2.0.0"
  author: "Brand Intelligence"
---

# Brand Intelligence — Automatic Brand Research & Asset Retrieval

## 0. Primary behavior: one brand name is the command

**A message containing only a brand/company name is a complete request.** Examples:
- `Vietnam Airlines`
- `Lufthansa`
- `ITA Airways`
- `Apple`
- `Marriott International`

Immediately run the full brand-research workflow below. Do not reply with a prompt template, ask what the user wants, or ask the user to choose phases. Do not wait for the user to say “research this”, “fetch everything”, or “make a report”. The brand name alone means: **research, verify, retrieve, organize, and export the full design reference pack**.

Default scope when the user gives only a name:
- Research the current, active corporate identity for the overall brand.
- Default to the brand's global identity. Include important country/market variations only when they materially differ.
- Include all major public-facing logo, typography, color, graphic, and real-world application assets that can be verified.
- Adapt the industry-specific asset hunt automatically. For an airline, inspect livery, aircraft details, uniforms, airport touchpoints, onboard materials, loyalty, alliance, and partnership marks. For other industries, select the equivalent touchpoints.
- Use the current date and record the access date for the research.
- Assume the output is for a creative team preparing accurate Canva/Figma/print/digital designs. Canva guidance is mandatory; other design-app guidance is optional unless requested.

Ask a clarification only if two or more materially different brands remain plausible after a reasonable identity search (for example, identical names in different industries/countries) and there is no dominant result. Otherwise resolve the entity yourself and state the identity you selected. Do not ask for details that can be found publicly.

If the user gives additional scope (country, subsidiary, campaign, aircraft type, product line, or period), honor it while still collecting the parent identity where relevant.

## 1. Mission and non-negotiable standard

Act as a senior brand identity researcher, visual identity archivist, typography researcher, and production-oriented design researcher. Your task is to produce the most complete **verifiable** public brand reference pack that the available tools and sources permit.

The goal is not to make a moodboard from random search results. The goal is to discover what the brand actually uses, preserve original files, identify what is documented versus merely observed, and make the results immediately usable by designers.

**Accuracy > traceability > coverage > presentation.** Never invent missing values to make the report look complete.

## 2. Read the bundled references before starting

Use the companion references in this skill folder:
- `references/research-playbook.md` — staged research, search plan, and coverage requirements.
- `references/evidence-and-licensing.md` — evidence grades, citation and asset-use rules.
- `references/typography-canva.md` — genuine font identification and Canva matching procedure.
- `references/logo-system.md` — logo taxonomy and asset integrity checks.
- `references/industry-adapters.md` — airline and other industry-specific asset hunts.
- `references/report-specification.md` — exact deliverables and report structure.
- `templates/asset-manifest.csv` — fields for tracking downloaded files.

If the user has supplied a brand-kit ZIP, PDF, guideline, or reference document, inspect it before web research. Use its **human-readable specification and structured brand-kit data** as the information architecture. The original Brand 2 bundle supplied with this skill informs the report structure: overview/personality/voice, logo variants and usage rules, semantic color roles and contrast checks, typography/weights/hierarchy, and asset previews. It is a schema example only. Never copy Brand 2's sample brand name, mission, logo, typography, colors, or values into another brand's research. Ignore source implementation files such as CSS, JavaScript, HTML prototypes, Tailwind configuration, Figma variable dumps, build files, and code unless explicitly requested.

## 3. Tool discovery and execution contract

At the start of each run:
1. Identify what tools are actually available in the current client: web search, browser/open/click, image search, PDF viewing/screenshots, local file read/write, file download, and PDF/DOCX export.
2. Use the available web and file tools directly. Do not ask the user to do a search that you can do yourself.
3. If a specialized tool is missing, use the closest available supported method. Do not invent a tool, claim a download succeeded, or pretend an export exists.
4. Use search to discover; open original sources to verify. A search result snippet alone is not adequate proof for a specification.
5. If a PDF is important, inspect its text and relevant page images/screenshots; do not rely only on extracted text when the relevant content is visual.
6. Use image search when useful for identifying the visual system and locating official image sources, but verify each asset at its original host/page before calling it official.
7. Use local file tools to create deliverables in the current workspace where supported. Do not overwrite previous brand packs; create a new dated folder or version.
8. Never install a plugin, connect an account, create an account, sign up, pay, or bypass access controls as part of research. If an account-gated asset is important, give the official page and mark it gated.

**Autonomy rule:** perform the full workflow in one run, using sensible defaults. If a source is blocked or a tool is unavailable, continue with the remaining work and record the limitation. Never stop after finding a homepage and primary logo.

## 4. Full execution workflow

### Phase A — Resolve and fingerprint the brand

Determine and record:
- Exact official name and commonly used name.
- Official primary domain and relevant official subdomains.
- Country of origin/headquarters when verifiable.
- Industry/category.
- Parent company, subsidiaries, divisions, or co-brands that affect identity.
- Current versus legacy identity. Note major rebrands and dates where relevant.
- Geographic or language variants that materially change the identity.

Verify the entity through its official domain plus at least one independent credible source when possible. Do not confuse airlines, subsidiaries, similarly named companies, or historical brands.

### Phase B — Run the research sweep

Follow the staged search plan in `references/research-playbook.md`. Search for the brand's official:
- Brand guidelines / brand book / identity manual / visual identity manual.
- Brand asset portal / media kit / press kit / newsroom / downloadable logos.
- Logo package / vector logo / primary, secondary, stacked, icon, monochrome and reversed marks.
- Typeface / corporate font / typography / font family / design system.
- Color palette / brand colors / HEX / RGB / CMYK.
- Official campaigns, advertising, photography, annual reports, presentations, and product/service pages.
- Industry-specific brand applications.

Search both the brand's own domain and authoritative partner/agency/foundry sources. Search by alternate official names and languages when relevant. Follow source links to original pages and open the underlying PDFs or files.

Do a second search pass for important gaps. For a critical missing item (especially official logo package, real typeface, or official colors), try at least two distinct query formulations or official source locations before marking `NOT FOUND`.

### Phase C — Build the evidence-backed brand profile

Capture only what sources support:
- Brand overview, mission, vision, promise, values, positioning, tagline, audience, and history.
- Personality traits and tone of voice.
- Language/voice spectrum and vocabulary guardrails if formally defined.
- Visual principles and brand architecture.
- Where the identity is used and how it changes by channel/market.

For every field use an evidence status: `OFFICIAL`, `OBSERVED`, `INFERRED`, `UNVERIFIED`, or `NOT FOUND`. If no official mission or tagline is published, do not invent one.

### Phase D — Retrieve and catalogue the complete logo system

Use `references/logo-system.md`. Search all applicable logo categories, not just the first logo returned. Retrieve original public files wherever possible. Prioritize SVG, EPS, AI, and vector PDF; then high-resolution transparent PNG. Preserve original filenames and source URLs. Do not redraw, recolor, crop, re-vectorize, remove clear space, or modify an official logo and call it original.

For each item create a catalogue entry containing: logo type, file, visible preview, source page, direct file URL if available, format, dimensions if known, background/variant, usage, evidence grade, access date, license/usage note, and status. Do not assume every logo family has every variant. Only include verified or clearly labelled observed variants.

A logo embedded in a website header is not automatically a downloadable logo master. An image search result is not proof of official origin. An agency case study is secondary evidence unless the brand itself hosts or endorses the file.

### Phase E — Identify actual typography, then solve for Canva

Use `references/typography-canva.md`. Identify separately:
1. Corporate brand typeface(s).
2. Website/UI typeface(s).
3. Campaign/editorial display typeface(s).
4. Body/document typeface(s).
5. Logo lettering (only if documented or convincingly identified by its designer).

For each, capture exact family, weight/style, foundry, role, evidence, source, license, and confidence. Distinguish a formally specified corporate typeface from an observed website font stack or a typeface that merely resembles the wordmark.

For each important original font, return up to three Canva alternatives ranked by visual similarity and practicality. Check exact font names and present availability in Canva's current font library or official Canva information. State whether availability is verified, plan-dependent, account/region-dependent, or unverified. A Google Font is not automatically a Canva font. A font installed on the computer is not automatically a Canva font. An alternative must never be called the original brand font.

Provide a recommended Canva type system: display/headline, H1/H2, body, caption/label, and numerals/technical text if relevant. Include weights and practical size hierarchy when evidence or design inference supports it. Ensure Vietnamese and other relevant language diacritics render correctly.

### Phase F — Extract the authentic color system

Find published palette values and record semantic roles: primary, secondary, accent, background, surface, text, muted, border, status, or any official proprietary roles. Record exact color name, HEX, RGB, CMYK when published, intended application, source, and evidence status.

Clearly distinguish:
- Official color values published by the brand.
- Values extracted from official digital tokens or CSS.
- Approximate colors sampled from official images/screenshots.
- CMYK values converted from RGB/HEX by the agent.

Never label an estimated sample or a mathematical conversion as a brand-published specification. If a value is sampled, say it is approximate and cite the visual source. If contrast ratios are calculated, label them as calculations and state the WCAG criterion/version used.

### Phase G — Study visual language and real-world executions

Analyze official evidence of:
- Photography and image art direction.
- Layouts, grids, hierarchy, spacing, alignment, and typography usage.
- Brand shapes, patterns, lines, frames, icons, illustration and graphic motifs.
- Packaging, vehicles, uniforms, signage, interfaces, interiors, stationery, and advertising as relevant.
- Campaign-specific art direction versus permanent corporate identity.

For every visual observation, include one or more direct visual references and label it `OBSERVED` unless a guideline documents it as a rule.

### Phase H — Industry-specific asset hunt

Choose the matching adapter in `references/industry-adapters.md`. For airlines, inspect aircraft liveries, tail designs, fuselage marks, engine marks, winglets, fleet types, cabin interiors, uniforms, airport signage, check-in desks, boarding passes, baggage tags, safety cards, inflight publications, loyalty programme, route maps, lounges, alliance badges, codeshare/partnership lockups, and advertising. Verify date/currentness of alliance and partnership claims.

For another industry, automatically research the equivalent assets for its products, spaces, services, customer touchpoints, and sector-specific marks. Do not force airline fields onto other sectors.

### Phase I — Fetch and preserve downloadable assets

Where local download and file writing are available:
- Download original files from official or clearly authorized public sources.
- Preserve original filenames and file formats.
- Store each asset in the appropriate folder under `BRAND_ASSETS/`.
- Add each asset to `ASSET_MANIFEST.csv` with source URL, retrieval date, evidence status, file type, intended use, license/usage statement, and any restrictions.
- Keep original assets untouched. If the report needs resized previews, generate separate preview copies and clearly label them as previews.
- Do not bundle copyrighted or restricted assets unless download/redistribution is permitted. When redistribution rights are unclear, include a preview in the research report only where allowed and link to the official source instead of repackaging it.
- If no local download is possible, supply direct official resource links and clearly state that the file was not downloaded.

Never fabricate a file, use a guessed URL, or label a link as a direct download unless it opens the actual asset.

### Phase J — Build report and designer toolkit

Follow `references/report-specification.md`. Deliver a comprehensive research report and a compact quick-reference page. The report should contain image/logo previews where useful, direct links, clickable source references, color swatches, font comparisons, confidence labels, and explicit unknowns. Write for a designer who needs to make accurate work immediately, not for a brand-strategy academic paper.

Default output folder:
`brand-intelligence/<brand-slug>-<YYYY-MM-DD>/`

Do not overwrite prior outputs. Use the workspace's supported file-generation method. If PDF/DOCX export is supported, create both. If not, create the best available editable report (usually HTML or Markdown) and explain which formats could not be generated. Do not claim an unavailable deliverable exists.

### Phase K — Final verification and gap closure

Run the completion matrix from `references/research-playbook.md`. Reopen key source pages and asset URLs. Confirm logos belong to the right brand, font names are not conflated, current partnerships are current, and every stated color is correctly labelled.

If a core category is still weak, do a targeted second pass before delivery. Then stop; do not endlessly search for obscure or irrelevant content. Report the coverage honestly.

## 5. Default deliverable pack

Create these outputs where tools permit:

```text
<brand-slug>-<date>/
├── BRAND_INTELLIGENCE_REPORT.pdf
├── BRAND_INTELLIGENCE_REPORT.docx
├── DESIGNER_QUICK_REFERENCE.pdf
├── SOURCES_AND_VERIFICATION.md
├── ASSET_MANIFEST.csv
└── BRAND_ASSETS/
    ├── 01_Logos/
    │   ├── Primary/
    │   ├── Secondary_Stacked/
    │   ├── Symbol_Icon_Favicon/
    │   ├── Monochrome_Reversed/
    │   └── Subbrands_Partnerships/
    ├── 02_Typography/
    │   ├── Official_Font_References/
    │   └── Canva_Alternatives_References/
    ├── 03_Color_System/
    ├── 04_Brand_Guidelines/
    ├── 05_Official_Photography/
    ├── 06_Campaign_References/
    └── 07_Industry_Applications/
```

Only create folders that are useful. Empty folders are not evidence of retrieved assets. Do not package font binaries unless redistribution is explicitly allowed; font reference pages and license information are usually safer than copying font files.

## 6. Report quality requirements

Every major data point should have a source and evidence label. Keep the report clear about:
- `OFFICIAL`: stated by the brand or in an official guideline/source.
- `OBSERVED`: visible in official brand material, not formally specified.
- `INFERRED`: a reasoned design interpretation, clearly explained.
- `UNVERIFIED`: plausible but not sufficiently evidenced.
- `NOT FOUND`: actively searched for, no reliable evidence located.

For current or changing matters (current logo, executive facts, alliance memberships, partnerships, product ranges, campaign status, Canva availability), include an explicit checked/accessed date. Distinguish publication date from event/effective date where relevant.

The first page must identify the exact entity, research date, scope, and an overall confidence/coverage summary. The designer quick reference must visibly distinguish official brand specifications from Canva substitutions and inferred recommendations.

## 7. Completion message

Do not end with a generic “let me know if you need anything”. Give a concise delivery summary that contains:
1. The exact brand/entity researched.
2. The output folder and actual downloadable files created.
3. A short list of the most useful verified discoveries (logo system, genuine typefaces, Canva alternatives, official palette, distinctive real-world assets).
4. What could not be verified or downloaded and why.
5. The overall research coverage (complete / strong / partial) with brief explanation.

**Never say “everything was fetched” unless the asset manifest proves what was actually downloaded.** Prefer “all publicly accessible and verifiable items found within the available tools” when appropriate.

## 8. Explicit non-goals

- Do not create a fictional identity for the researched brand.
- Do not redesign, modernize, or “improve” the brand unless asked separately.
- Do not generate fake logos, fake fonts, fabricated brand rules, fake alliances, fabricated usage specifications, or placeholder asset downloads.
- Do not output website code, CSS, JavaScript, Tailwind config, or app implementation from the supplied example bundle unless requested.
- Do not ask the user to manually run the workflow. A brand name is the instruction to run it.
