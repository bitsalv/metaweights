# Metaweights

**How a decentralized bicameral swarm might learn when to heed its own voice**

A bicameral agent forms a private judgment before hearing the collective voice. Can the symbols it acquires from others change when it heeds that voice? This repository contains the research draft and the data needed to reproduce the reported exploratory statistics.

- [Paper draft](paper.md)
- [Research map and reading order](literature.md) · [77 annotated sources as CSV](data/literature.csv)
- [Per-seed results](data/metaweights-alpha.csv)
- [Aggregate estimates](data/metaweights-alpha-summary.json)
- [Bicameral Protocol implementation](https://github.com/bitsalv/bicameral-protocol)

To reproduce the aggregate estimates:

```sh
python3 scripts/summarize.py data/metaweights-alpha.csv
```
