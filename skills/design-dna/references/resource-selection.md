# Resource routing

Apply hard constraints first: requested task/category, existing framework, access
budget and explicit exclusions. Unknown compatibility/access requires verification;
a strict free-only request cannot treat unknown access as free. Preserve current
kits. Rank remaining matches by task, project type, industry, tags and stack; stable
ID order breaks ties. Return 1–3 sources per subtask with why, what to take, URL
and next verification step. No matches is valid; never invent a catalog entry.

| Need | Start here |
|---|---|
| Industry-specific websites / portfolios | Landbook; filter by industry, page type or section |
| Landing composition / section | Lapa Ninja / Landingfolio |
| Navigation / footer | Navbar Gallery / Footer.design |
| Product flow / SaaS pricing | Mobbin (check access) / SaaSFrame |
| Palette / scale | Realtime Colors, Radix Colors, OKLCH; uiGradients for one purposeful accent |
| Typeface / pairing / size / hosting | Fontshare, Fontpair, Typescale, Fontsource |
| Icons / texture | Lucide or Tabler (one family); Hero Patterns sparingly |
| Compatible new foundation | Compare relevant options, including Chakra, shadcn/ui, HeroUI, Kibo UI, Radix and React Bits where applicable; check current requirements |
| Existing shadcn specialist | Kibo UI, Shadcnblocks, Kokonut UI only for a matching need |
| Creative effect / feedback / commands | React Bits / Sonner / cmdk with measured purpose |
| Review and feedback | Unslop, Impeccable, Pick UI Library, Agentation |

Start with standard components in a compatible library; keep an existing suitable
library. No library-component percentage is required. Design DNA selects the
foundation broadly; read the local [Pick UI Library](../vendor/pick-ui-library/SKILL.md)
for specific components, without limiting the wider selection to its table.
Check current docs via Context7 before technical use, then compatibility, access
and terms before connecting a library.

The authoritative catalog contains 30 entries: References 7, Color 4, Typography 4,
Graphics 3, UI 8, Review 4. Every entry links upstream; no third-party skill, font,
screenshot, component or gradient dataset is bundled. The review skills are bundled
separately under vendor/. Catalog status is editorial
until live verification. Catalog entries provide usage and verification notes, not
authority to install. Documentation tools such as Context7 are outside the count.
