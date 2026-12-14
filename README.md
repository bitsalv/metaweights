# Metaweights

**How symbolic exchange can transfer authority in a decentralized bicameral swarm**

Can agents share symbols that change how their recipients weigh collective guidance? This repository contains the research draft and the data needed to reproduce the reported exploratory statistics.

- [Paper draft](paper.md)
- [Per-seed results](data/metaweights-alpha.csv)
- [Aggregate estimates](data/metaweights-alpha-summary.json)
- [Bicameral Protocol implementation](https://github.com/bitsalv/bicameral-protocol)

To reproduce the aggregate estimates:

```sh
python3 scripts/summarize.py data/metaweights-alpha.csv
```
