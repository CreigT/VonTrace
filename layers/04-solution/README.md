# Layer 4: Solution

**Job:** Fix the problem and prove it's fixed.

## Inputs

- The dissected finding from Layer 3.
- Local playbook database (`playbooks/`) mapping finding types to fixes.

## Output

The finding record gains a `solution` block:

- **Recommended fix** pulled from the playbook.
- **Status**: pending → applied → verified (or false_positive).
- Timestamps for each transition.

## Playbook Format

Each playbook entry maps a finding signature (CWE, OWASP category, or scanner template ID) to concrete remediation steps. Start as markdown files in `playbooks/`, graduate to a small database later.

## Closed Loop

A finding that reaches `verified` is a completed, labeled record — ready for LabelFoundry export.
