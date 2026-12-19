# KEV Detection Module

The dashboard's "Pull CISA KEV" button fetches:
https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json

It creates up to 5 new finding records in `detection` status with:
- source: kev_feed
- title from vulnerabilityName / cveID
- raw_evidence containing CVE + short description + due date
- default severity: high

Note: browser CORS may block direct fetch from file:// or some hosts. Deploy to Vercel or use a proxy for reliable pulls. Manual findings can always be added by editing the embedded store.

Findings persist in localStorage under key `vontrace`.
