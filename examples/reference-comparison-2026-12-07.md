# Reference-first skill evaluation - 2026-12-07

The instruction change is implemented. Packaging is verified. The rendered quality
comparison is incomplete: no desktop/mobile page was visually inspected, so this
run does not establish an improvement in beauty or reference fidelity.

## Fixed setup

- Baseline: checkout `32c47cb`, initially clean; snapshot taken before edits.
- Updated: maintained skill after the reference-first change, copied before its
  evaluation runs. Catalog and all vendor files are byte-for-byte identical.
- Briefs: exact original Done prompt supplied by the user; a fictional independent
  designer portfolio; a fictional Warsaw bicycle repair workshop. Each pair reads
  the same saved brief file. No existing product website is modified.
- Each build is a fresh-context agent using the inherited parent model and effort,
  with no model/effort override. Each was instructed to use only its assigned snapshot and write to a separate directory; shared filesystem access was not technically isolated. The
  harness does not expose a more precise model build identifier for this report.
- Shared constraints: static HTML/CSS/JavaScript, no dependencies or installs,
  free resources, local isolated output, no publishing, no external writes, no
  optional approval questions. Each run reads its assigned skill and applicable
  bundled review guidance and records its own evidence and code checks.
- Tools: the same tool suite is offered to both arms. Web extraction is available
  for text, which does not establish visual composition. Actual browser availability
  varied: missing cached skill files, attachment/network-policy errors, timeout,
  and a sandbox helper failure were reported. These are environmental deviations,
  not controlled visual experiments.

## Artifacts

Generated sites, skill snapshots, briefs, per-run evidence, scenario responses and
execution ledger are isolated in the ignored local directory
`_local-archive/reference-evaluation-2026-12-07/`.

| Item | Baseline path | Updated path |
|---|---|---|
| Skill snapshot | `baseline/design-dna/` | `updated/design-dna/` |
| Original Done | `baseline/done/` | `updated/done/` |
| Portfolio | `baseline/portfolio/` | `updated/portfolio/` |
| Local business | `baseline/local-business/` | `updated/local-business/` |
| Scenario responses | `baseline/scenario-responses.md` | `updated/scenario-responses.md` |

Each generated site has its own DESIGN.md and evidence log. The original Done
brief is saved in `briefs/done.txt`; the other fixed briefs are alongside it.
Unrun or unavailable checks must remain marked as such in the logs.

## Observed baseline failure

Six read-only scenarios ran before edits. In the full-new-site scenario, the
baseline agent accepted an inspected gallery section without requiring a complete
first-party site. It required six-category research and three abstract directions,
leaving the primary compositional reference unspecified. This reproduces the gap
that the approved change addresses. It already handled inaccessible sources,
browsing refusal, explicit existing branding and autonomous authorized work.

The baseline portfolio and local-business builds investigated all six categories
as text and compared conceptual directions; their logs correctly state that
visual research and rendered review were unavailable. This is observed instruction
interpretation, not a rendered quality score.

## Verification

- Existing packaging suite: 2 tests passed with the installed Python 3.12
  interpreter (`-m unittest discover -s tests -v`). The `python` manager launcher
  intermittently attempted to fetch an unavailable runtime index; invoking the
  installed interpreter directly succeeded without installation.
- Four rebuilt standalone ZIPs: complete current skill contents and licenses;
  every maintained skill Markdown link resolves within each archive. The suite
  also checks deterministic repeated builds.
- 35 local Markdown links resolved across 15 maintained documents at the initial
  verification point. External catalog URL availability is not asserted.
- Catalog inventory remains 30 resources in six categories. Vendor files and
  licenses match the baseline byte-for-byte; no installed user skill was changed.
- `git diff --check` passed.
- Optional skill-creator `quick_validate.py` could not run because PyYAML is absent.
  No dependency was installed; skill frontmatter was not changed.

## Rendered comparison limit

The main evaluator connected to Chrome and created an isolated tab, then direct
navigation to the baseline local-business file was rejected by the Browser URL
security policy. No alternate URL, rehosting, other browser surface or raw browser
control was used to work around that rejection. Actual desktop/mobile comparison,
rendered fonts, mobile rhythm, keyboard access and visual reference influence
remain unverified. Packaging checks, code checks and scenario interpretation do
not substitute for those observations.

A valid visual follow-up requires a permitted preview environment. Open each pair
at matching desktop/mobile sizes, verify primary actions and actual fonts, and
compare task fit, coherence, expression, readability and reference influence using
the saved briefs and evidence. Do not assign retrospective visual scores to this
run or claim the updated version is more beautiful from its documentation alone.

## Continued run status

The updated portfolio and local-business arms completed with source/code checks and
explicitly unverified visual research and rendering. The updated scenario responses
completed before its agent hit the session usage limit; they apply the intended
whole-site, no-browse, branding, completion-state and autonomous-choice boundaries.
The baseline and updated Done arms completed with source and logic checks. The updated Done agent and independent review were interrupted by a usage limit, then resumed after the user requested continuation. All three brief pairs now have site files and evidence logs. None has a rendered desktop/mobile comparison, so visual quality remains unscored.

The completed new local-business and portfolio pages cannot be fairly ranked for
visual quality from source files. Both arms correctly distinguish text extraction from visual inspection. The updated arms also document whole-site leads rather than six-category coverage, but this does not establish whether the updated pages are visually better.



## Final review and corrections

An independent read-only review found one important edge case: a user can refuse browsing yet supply full-page screenshots. The research guide, README and both templates now preserve composition actually visible in those images while leaving unseen behavior, current site state and font use unknown. Evaluation case 24 covers it. The review also corrected this report's initial claim of enforced agent isolation and its unfair description of baseline evidence handling. No other actionable maintained-instruction finding was reported.

## Completed paired outcomes

| Brief | Baseline source/logic check | Updated source/logic check | Visual judgment |
|---|---|---|---|
| Original Done | Passed; paper-stack completion metaphor; six-category text research | Passed; live three-to-zero product motif; three complete-site text leads, provisional primary | Unverified |
| Portfolio | Passed; three fictional studies; six-category text research | Passed; three fictional studies; whole-site text leads, provisional primary | Unverified |
| Local business | Passed; local-only repair request; six-category text research | Passed; local-only repair request; whole-site text leads, provisional primary | Unverified |

All six runs state that text extraction did not verify candidate-site composition or mobile behavior. The updated Done font remains an external declared resource whose loading was not observed; its fallback is specified. The visual comparison required by the approved plan remains incomplete under the browser policy block.
