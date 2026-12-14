# Metaweights

*Trasmissione dell’autorità simbolica in uno sciame bicamerale decentralizzato.*

I simboli di uno sciame possono trasportare anche il modo in cui chi li adotta attribuisce autorità alla voce collettiva? Questo repository raccoglie la bozza del paper e i materiali per riprodurre le statistiche dell’esperimento esplorativo.

- [Bozza del paper](paper.md)
- [Risultati per seed](data/metaweights-alpha.csv)
- [Stime aggregate](data/metaweights-alpha-summary.json)
- [Bicameral Protocol, il codice](https://github.com/bitsalv/bicameral-protocol)

Per ricalcolare le stime aggregate con Python 3:

```sh
python3 scripts/summarize.py data/metaweights-alpha.csv
```
