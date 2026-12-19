# Layer 2: Pinpoint

**Job:** Locate the problem exactly.

## Inputs

- Asset inventory (hosts, ports, services discovered in the lab).
- AI component map (prompts, tools, model endpoints from your agent setups).
- The raw evidence from Layer 1.

## Output

The finding record gains a precise `pinpoint` block: which host, which port, which service — or which prompt, which tool, which model component. Correlation rules match scanner output to inventory entries.

## Next Step

Hand off to Layer 3 (Dissect) for root-cause analysis.
