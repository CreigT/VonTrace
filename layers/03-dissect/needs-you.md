# Needs You Banner

The dashboard shows a banner whenever any finding is in `dissect` or `solution` status and is missing:
- dissect.root_cause, or
- solution.recommended_fix

This is the human judgment handoff. The record stays in place until those fields are filled (via future inline edit or direct JSON edit). No silent waiting.
