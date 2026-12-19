# Layer 1: Detection

**Job:** Spot the problem before it becomes an incident.

## Inputs

- **Nuclei** — template-based scanner for known CVEs and misconfigurations (lab targets only).
- **OpenVAS / Greenbone** — broader network vulnerability scanning.
- **PatchPost CISA KEV feed** — what's actively exploited in the wild right now.
- **AI monitors** — prompt injection detectors, agent behavior logs, anomalous tool-call traces.

## Output

A new finding record in `detection` status. Raw evidence attached. No analysis yet — just: something is wrong, here's where it fired.

## Next Step

Hand off to Layer 2 (Pinpoint) to tag the exact asset.
