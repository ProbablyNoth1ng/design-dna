# Review the actual interface

Identify at most three high-impact problems per pass, with location, observed
problem and concrete fix. Preserve requested scope. If rendering is unavailable,
label code-based findings and the missing visual checks.

- Is the primary action clear? Does the layout reflect real content priority?
- Was the primary reference chosen by the user or explicitly delegated, with the
  selection recorded before finalizing the design plan or implementing?
- Does the selected primary reference visibly influence the actual composition?
- Is the page coherent and appropriate to its own product, with its own brand?
- Has expression survived the slop review, or could almost any product use the
  page after a name change? Cleanliness alone is insufficient.
- Is typography readable with a coherent scale, line length and language coverage?
- Are the intended fonts actually loaded and used in headings/body/controls?
  Check rendered/computed fonts and loading/fallback evidence; naming a font in
  DESIGN.md or CSS alone is not proof that it is used.
- Do spacing, alignment and density form a consistent rhythm?
- Are palette roles, borders and surfaces consistent and legible?
- Do mobile/desktop layouts avoid overflow and unusable controls?
- Does mobile preserve the intended section rhythm, hierarchy and access to the
  primary action? Check the primary reference's mobile adaptation for full builds.
- Can keyboard users navigate, see focus, dismiss overlays and use forms?
- Are contrast, labels, accessible names and error feedback adequate?
- Are necessary loading, empty, success, error and disabled states present?
- Do motion and effects have purpose and respect reduced motion/performance?
- Are imagery, proof and claims authentic or clearly labeled placeholders?

Remove generic clutter when it weakens the task: redundant cards, ornamental
gradients, indiscriminate glow, oversized pills, competing animations and fabricated
metrics. Do not ban a visual technique that serves a real purpose. Apply supplied
Agentation annotations as feedback; use external polish skills only if available.

Retain the aesthetic constraints in [workflow](workflow.md), including the
new-brand palette exclusions and priority of explicit existing branding.
Decorative strikethroughs and marker strokes through headings require an explicit
user request. Completed tasks use a check mark and a quiet state change. Do not
add a decorative signature merely to satisfy memorability or a literal product
association. Record actual desktop/mobile observations and verification limits;
DESIGN.md is a decision record, not evidence that visual checks were performed.
