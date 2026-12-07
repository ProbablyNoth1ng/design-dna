# Contributing

Keep one canonical skill in skills/design-dna and one catalog in its references
folder. Keep the complete skill portable: instructions, links, templates and agent
metadata must work together without a separate application or background process.
The root plugin.json and .claude-plugin/plugin.json both use that same skills/
directory. Keep their name, version and description in sync; do not generate
separate copies of the skill for each client. Document native installation paths
and actual verification limits in COMPATIBILITY.md.

Preserve stable resource IDs and the 30-entry/six-category inventory unless an
owner-approved catalog change explicitly updates the inventory and documentation.
Unknown access, compatibility and terms stay unknown until verified. The three
vendored skills are pinned snapshots with full provenance and licenses; update them
deliberately and rerun archive tests. Other upstream assets stay linked.

For documentation changes, check local links, catalog JSON, resource counts and
agent metadata. Use examples/evaluation-cases.md for behavior changes; record only
checks actually performed. A conversation simulation does not verify rendered UI,
live sources or client installation.

Keep private briefs, credentials, session logs and _local-archive out of commits.
Keep public release and license decisions with the owner.
