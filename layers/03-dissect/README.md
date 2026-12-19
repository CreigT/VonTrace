# Layer 3: Dissect

**Job:** Understand why the problem exists and how bad it is.

## Inputs

- The pinpointed finding from Layer 2.
- Classification frameworks: OWASP LLM Top 10, MITRE ATLAS, CWE, CVSS.

## Output

The finding record gains a `dissect` block:

- **Severity** scored (critical through info).
- **Attack path** — the step-by-step an attacker would take.
- **Root cause** — the actual weakness, not just the symptom.
- **Classification** against OWASP LLM Top 10 and/or MITRE ATLAS for AI findings.

## Next Step

Hand off to Layer 4 (Solution) for remediation mapping.
