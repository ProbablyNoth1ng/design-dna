# Agent compatibility and installation

Design DNA has one canonical skill: [skills/design-dna](skills/design-dna/).
Version 0.2.0 bundles the pinned Unslop, Pick UI Library and Impeccable instructions
inside that folder. Run `python scripts/build_bundle.py` to produce the four ZIPs
described in README. Every package includes its own skill materials and licenses.
The same instructions, catalog and templates are used by every client. Copy the
whole directory, including references and assets. `agents/openai.yaml` is optional
Codex display metadata; it does not make the skill OpenAI-only.

## Claude Code plugin

The repository root is a skills-only Claude Code plugin, identified by
[.claude-plugin/plugin.json](.claude-plugin/plugin.json). From this directory:

```sh
claude plugin validate .
claude --plugin-dir .
```

In that Claude Code session, invoke:

```text
/design-dna:design-dna
```

`--plugin-dir` loads the plugin for that session. To use it while working in a
different project, launch Claude Code there and pass this repository's absolute
path instead of `.`. For a permanent standalone skill, use the Claude Code copy
destination below and invoke `/design-dna`. Choose one installation route to avoid
duplicate skills. The repository has not been registered in a public marketplace.

## Direct skill installation

Choose a destination supported by your client. Each table entry is the final
`design-dna` directory, not the directory above it. `~` means your home directory;
project paths are relative to the project where the agent will work.

| Agent | Project destination | Personal destination | Invocation |
|---|---|---|---|
| Claude Code | `.claude/skills/design-dna/` | `~/.claude/skills/design-dna/` | `/design-dna` |
| Codex | `.agents/skills/design-dna/` | `~/.agents/skills/design-dna/` | `$design-dna` |
| Cursor / current Agents Window | `.cursor/skills/design-dna/` | `~/.cursor/skills/design-dna/` | Select `design-dna` in the `/` menu |
| GitHub Copilot, including VS Code agent mode | `.github/skills/design-dna/` | `~/.copilot/skills/design-dna/` where supported | Ask to use Design DNA |
| Gemini CLI | `.gemini/skills/design-dna/` | `~/.gemini/skills/design-dna/` | Ask to use Design DNA; inspect `/skills list` |
| OpenCode | `.opencode/skills/design-dna/` | `~/.config/opencode/skills/design-dna/` | Ask to use Design DNA |

Codex, Gemini CLI and OpenCode also document the shared `.agents/skills/` route;
Copilot supports it on the documented surfaces. One shared installation can serve
these clients. Claude Code's native directory is `.claude/skills/`.

For example, install for Codex in a project from PowerShell, while in this repository:

```powershell
$skillParent = 'C:\path\to\your-project\.agents\skills'
if (Test-Path -LiteralPath (Join-Path $skillParent 'design-dna')) {
    throw 'Design DNA already exists at the destination; review it before replacing it.'
}
New-Item -ItemType Directory -Path $skillParent -Force | Out-Null
Copy-Item -LiteralPath .\skills\design-dna -Destination $skillParent -Recurse
```

Replace the parent directory with the one from your client's row. Bash equivalent:

```sh
skill_parent="/path/to/your-project/.agents/skills"
if [ -e "$skill_parent/design-dna" ]; then
  printf '%s\n' 'Design DNA already exists; review it before replacing it.'
else
  mkdir -p "$skill_parent" && cp -R skills/design-dna "$skill_parent/"
fi
```

Restart the client or refresh its skill list if the new skill does not appear.
Personal installations are local; cloud agents need a repository installation or
the client's documented distribution mechanism. Client versions and organization
policies can affect discovery. Other Agent Skills clients can use the same folder
in their documented skill location; clients without skill support can read
SKILL.md and its references explicitly, without automatic discovery claims.

## Portable plugin

The root [plugin.json](plugin.json) is an Agent Plugins manifest. Portable plugin
hosts discover the same root `skills/` directory. OpenAI documents this format for
ChatGPT and Codex distribution; local marketplace availability depends on the
surface. Direct skill installation above is independent of marketplace setup.
The manifest does not install or publish itself.

## 0.2.0 status

| Environment | Status | Evidence / limit |
|---|---|---|
| Local archive builder and extracted relative paths | Verified | Python unittest checks reproducibility, required files and licenses |
| Claude Code plugin manifest | Verified | `claude plugin validate .` locally; plugin execution is a separate check |
| Codex direct skill layout | Documented | Archive layout checked locally; host invocation in another project unverified |
| Browser Claude ZIP use | Documented | Self-contained ZIP checked locally; upload and agent execution unverified |
| Other Agent Skills clients | Documented | Skill layout checked locally; host execution unverified |
| Agentation MCP annotation cycle | Unavailable | Requires a running compatible UI and MCP-connected agent |
| Impeccable scanner | Unavailable in bundle | Reference-based critique is available via its fallback |

## Verification and sources

Installation paths and manifest layouts were checked against documentation on
2026-12-06. Claude Code 2.1.337: `claude plugin validate . --json` passed with no
errors and reported the skill `design-dna:design-dna`. It warned that author
metadata is absent and recommended a listing icon; neither was fabricated.
Other client UIs, installations and model
invocations have not been tested for this revision. Matching a documented format
is not an end-to-end compatibility test.

- [Claude Code plugin layout](https://code.claude.com/docs/en/plugins/manifest-reference)
- [Claude Code skill locations](https://code.claude.com/docs/en/skills)
- [Codex skill locations](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
- [Portable Agent Plugins](https://developers.openai.com/plugins/build/plugins)
- [Cursor skills documentation](https://cursor.com/docs/context/skills) (currently redirects to the current Agents Window documentation)
- [GitHub Copilot skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills)
- [Gemini CLI skills](https://geminicli.com/docs/cli/skills/)
- [OpenCode skills](https://opencode.ai/docs/skills/)
