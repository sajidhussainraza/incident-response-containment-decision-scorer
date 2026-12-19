<p align="center">
  <img src="assets/banner.svg" alt="Incident Response Containment Decision Scorer banner" width="1280">
</p>

<h1 align="center">Incident Response Containment Decision Scorer</h1>

<p align="center"><strong>Score declared incident-response containment readiness: decision authority, isolation options, evidence preservation, business-impact trade-offs and rollback. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Contain too late and it spreads. Contain blind and you lose evidence. This tool turns a declared containment program posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: incident response.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 incident_response_containment_decision_scorer.py examples/sample-hardened.json
python3 incident_response_containment_decision_scorer.py examples/sample-exposed.json --format json
python3 incident_response_containment_decision_scorer.py examples/sample-critical.json --format csv --output report.csv
python3 incident_response_containment_decision_scorer.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "containment_programs": [
    {"id": "containment-program-1", "criticality": "critical",
     "decision_authority_named": true, "isolation_options_mapped": false}
  ]
}
```

Each containment program declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `decision_authority_named` | critical | 20 | Containment authority not named |
| `isolation_options_mapped` | critical | 18 | Isolation options not mapped |
| `evidence_preserved_first` | high | 14 | Evidence not preserved before containment |
| `business_impact_weighed` | high | 12 | Business impact not weighed |
| `identity_containment_ready` | high | 12 | Identity containment not ready |
| `rollback_planned` | medium | 10 | Rollback not planned |
| `communications_linked` | medium | 8 | Containment comms not linked |
| `decisions_drilled` | low | 6 | Containment decisions never drilled |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
