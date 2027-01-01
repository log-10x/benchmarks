# Pattern ID stability and lossless rebuild: log10x and Drain3

Does a log line keep the same pattern ID when lines arrive in a different order? With the 10x engine, every line did. With Drain3, as few as 83.4% did on the worst of 16 public samples.

| Measure | 10x engine | Drain3 |
|---|---:|---:|
| Same ID in both orders (worst) | 100% | 83.4% (Zookeeper) |
| Same ID alone and combined (worst) | 100% | 0.8% (Windows) |
| Lines rebuilt byte for byte (mean) | 99.98% | 66.48% |
| Samples rebuilt byte for byte | 14 of 16 | 5 of 16 |
| Templates, all 16 samples | 4,367 | 1,761 |

Drain compares each new line against the text it already stored for that group, and blanks out every spot where the two differ. The stored text therefore depends on what arrived before.

- For a short template list, Drain3 is the better fit: 1,761 templates against the engine's 4,367.
- Drain3 rebuilt the BGL and Thunderbird samples in full, where the engine rebuilt 99.75% and 99.9%.

[pattern-identity](../pattern-identity/) measures the same question across two machines.

## How it was measured

Both tools read the same 2,000-line [loghub](https://github.com/logpai/loghub) samples, in two orders and in halves. Drain3 ran with default settings, and its ID is its template text. Its lines were joined with single spaces, so every line it missed differs only in spacing.

## Run it

```
cd drain3-vs-log10x
pip install -r requirements.txt
python smoke_test.py      # Drain3 whitespace check, no Docker or data
cd bench                  # full rerun, needs the loghub setup
python bench.py && python stability.py all && python facts.py
```

A full rerun needs Docker, the engine image `log10x/pipeline-10x:1.1.136` and a loghub clone. Reference numbers are in [bench/facts.json](bench/facts.json).

[RECORD.md](RECORD.md) has the setup, the field definitions and the run on the full BGL file.
