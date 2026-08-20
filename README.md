# Russian Intelligence Bitcoin Analysis

Reproducible, forensic-oriented analysis of the public Bitcoin Battle dataset, focused on cautious attribution, evidence integrity, graph analytics, and reproducibility assessment.

## Quick Start (Copy/Paste)

Install all notebook dependencies from [requirements-notebook.txt](requirements-notebook.txt) with one command:

```bash
python3 -m pip install --upgrade pip && python3 -m pip install -r requirements-notebook.txt
```

Then run the notebook:

```bash
jupyter notebook bitcoin_battle_forensic_analysis.ipynb
```

What this does:

- upgrades `pip` to reduce dependency resolution/install issues,
- installs all libraries used by the forensic notebook,
- starts Jupyter with the analysis notebook ready to execute top-to-bottom.

## Project Goal

This project analyzes Bitcoin addresses associated in public reporting with Russian state-linked cyber operations (including labels such as GRU, FSB, SVR) while explicitly separating:

- direct attribution evidence,
- strong public-source attribution,
- heuristic expansion,
- transactional connectivity.

The analysis is implemented as a Jupyter Notebook:

- [bitcoin_battle_forensic_analysis.ipynb](bitcoin_battle_forensic_analysis.ipynb)

## Data Source

- Dataset repository: <https://github.com/ksthk/btc-battle>
- Paper context: <https://arxiv.org/abs/2503.13052>

Local cloned data folder:

- [btc-battle](btc-battle)

## Current Repository Layout

- [README.md](README.md)
- [bitcoin_battle_forensic_analysis.ipynb](bitcoin_battle_forensic_analysis.ipynb)
- [btc-battle/README.md](btc-battle/README.md)
- [btc-battle/btc_battle_addresses.csv](btc-battle/btc_battle_addresses.csv)
- [btc-battle/btc_battle.pdf](btc-battle/btc_battle.pdf)

## Environment

Tested in this workspace with:

- Linux
- Python 3.12

Core notebook libraries used:

- `pandas`, `numpy`, `networkx`, `matplotlib`
- `scipy`, `scikit-learn`
- plus Python standard library modules

## How to Run

1. Open [bitcoin_battle_forensic_analysis.ipynb](bitcoin_battle_forensic_analysis.ipynb) in VS Code.
2. Select a Python kernel.
3. Run all cells top-to-bottom.
4. Review warnings for sections that require transaction-level or OP_RETURN datasets not present in current source files.

## Outputs

On successful execution, the notebook exports results under:

- `results/dataset_hashes.csv`
- `results/address_summary.csv`
- `results/agency_summary.csv`
- `results/cluster_summary.csv`
- `results/top_pagerank.csv`
- `results/top_betweenness.csv`
- `results/attribution_expansion.csv`
- `results/forensic_findings.csv`
- optional graph exports (`.graphml`, `.gexf`) for Gephi

## Forensic Defensibility Notes

- Raw source files are not modified.
- SHA-256 hashes are computed for source evidence files used.
- Missing optional datasets are handled with warnings rather than silent failure.
- The notebook avoids unsupported identity claims and flags inference boundaries.

## Important Limitation (Current Dataset Snapshot)

The currently cloned `btc-battle` repository snapshot contains a labeled address list and documentation, but does not include full transaction-edge datasets required to fully populate flow-heavy analyses (e.g., complete fund tracing, OP_RETURN timelines, or robust transactional community structure).

Accordingly, some notebook sections run in constrained mode and explicitly report what is and is not reproducible from available data.
