# Design DNA 0.2.0

Design DNA is a portable skill for researching, choosing, building and refining
web interfaces. Its single entry point is [the main skill](skills/design-dna/SKILL.md).
The skill includes pinned Unslop instructions for targeted visual fixes, Pick UI
Library for component selection, and Impeccable for critique. Agentation is an
optional external annotation integration. The [30-resource catalog](skills/design-dna/references/catalog.json)
links to external resources selected for each project.

## Install

Copy `skills/design-dna/` into your agent's skill directory.

Preserve independently installed user skills. See [compatibility](COMPATIBILITY.md),
[pinned revisions](skills/design-dna/vendor/PROVENANCE.md) and
[third-party notices](THIRD_PARTY_NOTICES.md).

## How the agent makes design decisions

```mermaid
flowchart TD
    A[Read the request] --> B[Inspect the project and available tools]
    B --> C[Capture the brief and constraints]
    C --> D{Decision mode}
    D -->|Autonomous| E[Choose and document decisions]
    D -->|Collaborative| F[Discuss unresolved choices with the user]
    E --> G[Filter resources by relevance and constraints]
    F --> G
    G --> X[Ask how many references: 3, 5 or 7]
    X --> H[Inspect the requested number of complete candidate websites]
    H --> I[Compare fit and composition; check aesthetic constraints]
    I --> Y[Present direct links and wait for the user to choose]
    Y --> J[Record the chosen primary site and inspect its mobile composition]
    J --> K[Test typography and palette with real content]
    K --> L[Choose compatible UI libraries and components]
    L --> M[Select graphics and purposeful interactions]
    M --> N[Map reference observations to implementation in DESIGN.md]
    N --> O[Implement the website]
    O --> P[Inspect desktop and mobile layouts]
    P --> Q[Apply Unslop and fix findings]
    Q --> R[Run Impeccable critique and fix findings]
    R --> S[Recheck reference influence, coherence, expression and access]
    S --> T[Deliver results and verification limits]
    T --> U{Agentation feedback available?}
    U -->|Yes| V[Read annotations and make scoped fixes]
    V --> S
    U -->|No| W[Finish]
```

A complete brief or “you decide” allows autonomous work within the requested
scope. Collaborative work discusses unresolved choices in sequence. Research,
planning, creation, redesign and small edits enter at different stages.
The full new-site planning/build path (also a redesign needing a new direction)
asks how many references to show: 3, 5 or 7, unless already specified. It compares
actual pages from first screen to ending and presents numbered direct links with
short descriptions, product fit and limitations. The user can visit the sites;
the agent waits for their primary-reference choice before finalizing the design
plan or implementing. If none fits, it refines the search. An already explicitly
chosen reference skips this selection round. Up to two supporting references can
fill specific gaps.
A gallery category or isolated section does not replace a site. SaaSFrame has no
special priority; fonts, palettes, graphics and components are researched as needed,
without a mandatory tour of the six resource categories. Small existing-site fixes
preserve the current brand and do not restart full-site research.
Installation does not prove execution. Reference research must affect the result;
reuse design principles without reproducing another brand. Review must lead to
fixes when edits are authorized. The agent discloses tool and verification limits.
Generic “you decide”, skipped discovery and a complete brief do not waive reference
selection. Only an explicit instruction to choose the reference for the user
delegates that choice.
Unavailable sources are replaced. With browsing refused, supplied screenshots can
verify what they show; without visual evidence, the direction is an explicitly
unverified proposal. If research cannot be performed, the agent asks for a reference
choice or explicit authorization to proceed without one.

The existing aesthetic restrictions remain. Decorative strikethroughs and marker
strokes across headings require an explicit user request; task completion uses a
check mark and a quiet state change. Composition, typography, product demonstration
or interaction can supply memorability without a separate decorative gimmick.
Review checks both cleanliness and expression, including reference influence,
product coherence, actual fonts, mobile rhythm and access to the primary action.

The [DESIGN.md template](skills/design-dna/assets/DESIGN.template.md) records
candidate comparisons, the primary reference, direct site/gallery provenance,
observation-to-implementation mapping, supporting resources and review evidence.
[Evaluation cases](examples/evaluation-cases.md) cover behavior. This is a local
prerelease; no publication is claimed.

## Curated resources

These are links to external sites, tools and libraries in the
[catalog](skills/design-dna/references/catalog.json), not bundled dependencies.

| Category | Resources |
|---|---|
| Website references (7) | [Lapa Ninja](https://www.lapa.ninja/), [Landbook](https://land-book.com/), [Landingfolio](https://www.landingfolio.com/), [Navbar Gallery](https://www.navbar.gallery/), [Footer.design](https://www.footer.design/), [Mobbin](https://mobbin.com/), [SaaSFrame](https://www.saasframe.io/) |
| Color (4) | [uiGradients](https://uigradients.com/), [Realtime Colors](https://www.realtimecolors.com/), [Radix Colors](https://www.radix-ui.com/colors), [OKLCH Color Picker](https://oklch.com/) |
| Typography (4) | [Fontshare](https://www.fontshare.com/), [Fontpair](https://fontpair.co/), [Typescale](https://typescale.com/), [Fontsource](https://fontsource.org/) |
| Graphics (3) | [Lucide](https://lucide.dev/), [Tabler Icons](https://tabler.io/icons), [Hero Patterns](https://heropatterns.com/) |
| UI libraries and components (8) | [HeroUI](https://heroui.com/en/docs/react/getting-started), [shadcn/ui](https://ui.shadcn.com/), [Shadcnblocks](https://www.shadcnblocks.com/), [Kibo UI](https://www.kibo-ui.com/docs), [React Bits](https://reactbits.dev/), [Sonner](https://sonner.emilkowal.ski/), [cmdk](https://github.com/dip/cmdk), [Kokonut UI](https://kokonutui.com/) |
| Review and feedback (4) | [Unslop](https://github.com/heydamir/unslop), [Impeccable](https://impeccable.style/), [Pick UI Library (Emil Kowalski)](https://github.com/emilkowalski/skills/blob/main/skills/pick-ui-library/SKILL.md), [Agentation](https://www.agentation.com/) |

The host supplies conversation, browser and coding tools. Technical integrations
use the host's available documentation tools or official documentation. Outputs
follow the requested scope: research, a brief, a specification, code changes or a
review. Preview, filesystem access and deployment depend on the host's capabilities.
