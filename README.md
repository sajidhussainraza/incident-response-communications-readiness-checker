<p align="center">
  <img src="assets/banner.svg" alt="Incident Response Communications Readiness Checker banner" width="1280">
</p>

<h1 align="center">Incident Response Communications Readiness Checker</h1>

<p align="center"><strong>Score declared incident communications readiness: out-of-band channels, contact trees, status-page control, regulator clocks and spokesperson readiness. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

When email is down and trust is thin, comms is the incident. This tool turns a declared incident team posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: incident response.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 incident_response_communications_readiness_checker.py examples/sample-hardened.json
python3 incident_response_communications_readiness_checker.py examples/sample-exposed.json --format json
python3 incident_response_communications_readiness_checker.py examples/sample-critical.json --format csv --output report.csv
python3 incident_response_communications_readiness_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "incident_teams": [
    {"id": "incident-team-1", "criticality": "critical",
     "out_of_band_channel_ready": true, "contact_tree_current": false}
  ]
}
```

Each incident team declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `out_of_band_channel_ready` | critical | 20 | No out-of-band channel |
| `contact_tree_current` | critical | 16 | Contact tree not current |
| `status_page_control` | high | 12 | Status page control unclear |
| `regulator_clocks_mapped` | high | 14 | Regulator notification clocks not mapped |
| `spokesperson_trained` | high | 12 | Spokesperson not trained |
| `templates_preapproved` | medium | 10 | Message templates not pre-approved |
| `internal_update_cadence` | medium | 10 | Internal update cadence undefined |
| `comms_log_maintained` | low | 6 | Communications log not maintained |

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
