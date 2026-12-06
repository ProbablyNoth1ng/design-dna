# Design DNA

A portable design skill with adaptive discovery, templates and 30 curated resources
for web design, reference research, visual direction, component selection and UI
review. It preserves the existing stack and works within the host agent's capabilities.

## Install and invoke

For Claude Code, this repository is a ready-to-load plugin. From its root:

```sh
claude --plugin-dir .
```

Then invoke `/design-dna:design-dna` in that session. The root `plugin.json` also
provides a portable Agent Plugins package. Both manifests use the same `skills/`
directory; they do not introduce a separate application or background process.

See [compatibility and installation](COMPATIBILITY.md) for Claude Code, Codex,
Cursor, GitHub Copilot / VS Code, Gemini CLI and OpenCode, including permanent
standalone skill destinations and verification limits.

Copy the complete [skills/design-dna](skills/design-dna/) directory into your host's
skill directory. Keep its references, assets and agent metadata together;
SKILL.md alone is not the complete skill. Installation locations vary by host.

In Codex, invoke `$design-dna` after installing it, or ask your host to use Design DNA.
Automatic selection depends on the host. Installation does not start an interview.

Examples:

- Use Design DNA to build a landing page for a local coffee shop.
- Skip all, choose the visual direction for my portfolio.
- Research references for a dental clinic; don't implement yet.
- Review this dashboard. Keep the existing library; report three issues only.
- Fix spacing in this Django screen; preserve everything else.

**You can skip the discovery questions. Design DNA will choose reasonable defaults,
but the result may be less tailored to your business, audience, or visual preferences.**

Guided mode normally asks one relevant question at a time; quick mode asks at most
three. Complete briefs skip repeated questions. Targeted fixes start with inspection.
Research-only and plan-only requests preserve that scope.

## Skill contents

- [SKILL.md](skills/design-dna/SKILL.md): entry points, workflow and delivery rules.
- [Discovery](skills/design-dna/references/discovery.md): adaptive questions and skip mode.
- [Workflow](skills/design-dna/references/workflow.md): design, implementation and direct entry.
- [Research](skills/design-dna/references/research.md): source inspection and technical documentation.
- [Resource selection](skills/design-dna/references/resource-selection.md): constraints and routing.
- [Catalog](skills/design-dna/references/catalog.json): all 30 resources, links and editorial descriptions.
- [Review checklist](skills/design-dna/references/review-checklist.md): UI quality and accessibility.
- [Design brief](skills/design-dna/assets/design-brief.template.md) and
  [DESIGN.md](skills/design-dna/assets/DESIGN.template.md): editable templates.
- [Agent metadata](skills/design-dna/agents/openai.yaml): optional Codex display name and invocation prompt; other clients use SKILL.md.
- [Evaluation cases](examples/evaluation-cases.md): manual conversation scenarios.

The catalog contains References 7, Color 4, Typography 4, Graphics 3, UI 8 and
Review 4. Only original commentary and links are included. Pricing, access,
compatibility and licenses require verification before adopting upstream material.
See [third-party notices](THIRD_PARTY_NOTICES.md).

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

## Repository scope

The maintained content is the skill, its plugin manifests and supporting documentation. No dependency
installation, application build or background process is needed to read or copy it.
Previous infrastructure and original versions of edited documents are preserved
locally under `_local-archive/`, excluded by `.gitignore` and outside the skill.

The original repository material is available under the [MIT License](LICENSE).
External resources linked above retain their own terms; see
[third-party notices](THIRD_PARTY_NOTICES.md). See also [contributing](CONTRIBUTING.md)
and the [changelog](CHANGELOG.md).
Version 0.1.0 remains a local prerelease; no public release or deployment is claimed.
