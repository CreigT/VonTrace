# VonTrace

**Vulnerable Trace** — a defensive vulnerability analysis pipeline that spots, pinpoints, dissects, and solves security findings across AI systems and digital networks.

## The Four Layers

Every finding is **one record** that moves through all four states:

| Layer | Job | Tools |
|---|---|---|
| **1. Detection** | Spot the problem | Nuclei, OpenVAS, PatchPost CISA KEV feed |
| **2. Pinpoint** | Locate it exactly | Asset inventory — host, port, service, or AI prompt/tool/model |
| **3. Dissect** | Understand why | Severity score, attack path, OWASP LLM Top 10 / MITRE ATLAS classification |
| **4. Solution** | Fix it | Local playbook DB — finding type maps to fix, applied/pending status |

## Why This Structure

- **SOC-ready workflow**: mirrors how real analysts triage and close findings.
- **LabelFoundry fuel**: every completed record is a labeled training example for synthetic cyber datasets.
- **WardenAi synergy**: the same admit/review/kill-switch logic can govern which findings auto-escalate.
- **SNHU portfolio piece**: demonstrates reasoning, not just tool output.

## Project Status

- [x] Architecture locked (2026-12-19)
- [x] Repository scaffolded
- [ ] Detection layer spec
- [ ] Pinpoint layer spec
- [ ] Dissect layer spec
- [ ] Solution layer spec
- [ ] Dashboard UI (single HTML page, Vercel-ready)
- [ ] Finding record schema (JSON)

## Build Order

1. **Finding schema** — `schema/finding.json` defines the one record that flows through all layers.
2. **Detection layer** — wire Nuclei + KEV feed into finding creation.
3. **Pinpoint layer** — asset inventory tagging.
4. **Dissect layer** — severity + classification logic.
5. **Solution layer** — playbook DB + applied/pending tracking.
6. **Dashboard** — one HTML page reading the shared finding store.

## Legal Scope

Lab and authorized targets only. No unauthorized scanning or exploitation.

Sponsored by CREIGNIFICENT LLC.
