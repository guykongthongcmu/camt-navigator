# CAMT Navigator (Budget Quarterly Management prototype)

Clickable UI mockup for the CAMT budget tracker, with the CAMT logo in the header.

## Run on localhost

No install needed. It is plain static files.

```bash
cd /Users/guykongthong/dev/work/camt-navigator
python3 -m http.server 8080
```

Then open:

- http://localhost:8080/ : screen index (every workflow screen)
- http://localhost:8080/Budget%20Quarterly%20Management%20v2.dc.html : main prototype (start here)
- http://localhost:8080/Budget%20Quarterly%20Management.dc.html : v1 prototype

The page loads its runtime (`support.js`) and some Google Fonts, so it needs an internet connection the first time.

## Files

- `Budget Quarterly Management v2.dc.html`: main prototype, roles admin, unit, head, finance and exec.
- `Budget Quarterly Management.dc.html`: v1 prototype (V1 dashboard, tracked items, YoY, alerts).
- `WF-01` to `WF-26`: workflow snapshots of v2. `WF-27` to `WF-42`: snapshots of v1.
- `assets/camt-logo.svg`: CAMT logo, used in both headers.
- `support.js`: the design runtime. It is generated, so do not edit it.
- `uploads/`, `scratch/`: sample files that came with the mockup.
