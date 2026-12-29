# RFID Inventory Simulator

A dependency-free Python simulator of a UHF RFID inventory session: tag
population, read probability by RSSI/distance, duplicate reads, zone sweeps
and reconciliation against an expected stock list. Built for training, demos
and for prototyping inventory logic **without** reader hardware.

By [Ivan Munaò](https://www.ivanmunao.com) — Industrial Auto-ID & Enterprise
Mobility Engineer, Torino, Italy (Piemonte, Liguria, Valle d'Aosta).

## Why simulate RFID?

Real UHF inventory is probabilistic: a tag in range is not read on every
round, the same EPC is reported many times, and neighbouring zones bleed into
each other. This simulator models exactly that, so counting/reconciliation
code can be developed and tested before touching a reader.

## Features

- EPC generation (SGTIN-96-style hex) and a synthetic warehouse population
  across zones (e.g. `A01`, `A02`, `B01`) with per-tag distance/RSSI.
- Inventory rounds with per-tag read probability derived from RSSI;
  duplicate reads collapsed with first/last-seen timestamps and read counts.
- Reconciliation report: found, missing, unexpected and wrong-zone tags.
- Deterministic runs with `--seed` (same seed = same session, ideal for tests).
- CSV/JSON export of reads and reconciliation; import of an expected-stock CSV.

## Quick start

```bash
python3 -m rfid_simulator --tags 500 --zones A01,A02,B01 --rounds 8 --seed 42
python3 -m rfid_simulator --tags 500 --rounds 8 --seed 42 --export reads.csv
python3 -m rfid_simulator --expected examples/expected.csv --rounds 8 --seed 7
```

Example output:

```
Inventory session: 500 tags, 8 rounds, seed 42
Unique EPCs read : 480 (96.0%)
Total reads      : 2342 (duplicates collapsed)
Missing          : 20
Unexpected       : 0
Wrong zone       : 2
```

## Tests

```bash
python3 -m unittest discover -s tests -v
```

## Project structure

```
rfid_simulator/
  __init__.py
  __main__.py     CLI entry point
  model.py        Tag / Read / Session dataclasses, EPC generation
  engine.py       inventory rounds + reconciliation
  export.py       CSV/JSON writers, expected-stock import
examples/expected.csv
tests/test_engine.py
```

## Notes

- Pure standard library, Python 3.10+. No customer data, no credentials.
- Read-probability curve is illustrative, not a substitute for site survey
  and antenna/power tuning on real hardware.

## License

MIT — see [LICENSE](LICENSE). RFID guides and tools at
[ivanmunao.com](https://www.ivanmunao.com).
