# ARA 3158 · Kit assembly planner

![ARA 3158](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Compute buildable kits from component stock and identify bottlenecks.

The original `agent.py` from the first version of this repository was **kept unchanged**; this complement adds the web interface, separated trilingual READMEs, changelog, license, banner and interface tests.

## Web interface

Open `index.html` in a browser (or the GitHub Pages site when published). Edit the rows, press **Calculate**, and read the decisions. Rows and language preference stay only in your browser (`localStorage`); no account and nothing is sent anywhere.

## Input fields

| JSON | Input fields | |
|---|---|---|
| `kit` | Kit | nonblank text |
| `component` | Component | nonblank text |
| `stock` | Stock | integer ≥ 0 |
| `per_kit` | Per kit | positive integer |

## Run

```sh
python agent.py --lang en input.json
python agent.py --schema
python agent.py --lang en --jsonl < batches.jsonl
node tests/run.mjs
```

## GitHub Actions

Not yet in this repository: `examples/`, Python tests (`test_agent.py`) and a CI workflow. Note that `python agent.py --example` expects `examples/input.json`, so it will fail until examples are added. A suggested CI workflow was prepared separately for review and is not published yet.

## Honest limits

This is a small deterministic calculator, not a warehouse/inventory system: it does not connect to any ERP, carrier or marketplace, does not validate against real stock, and its decisions are only as good as the rows you type. Money values are integer cents where the field says so.
