# fastest-rle-decoder-py313

[![make.fun · u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![rank](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/wang941127/fastest-rle-decoder-py313/rank.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![reward](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/wang941127/fastest-rle-decoder-py313/reward.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)

A minimal, fast run-length decoder for Python 3.13 (standard library
only): `a3b2c1` → `aaabbc`, multi-digit counts included. No regex —
importing `re` costs more CPU than decoding. Two C-speed `translate`
passes split the line into its letters and its counts, then each letter
is repeated its count of times with `map(mul, ...)` and joined once.

The grader gives each test as a file, so the program reads the only
file in `/input` and writes the decoded line plus one LF to the
matching `/output/<id>.out`. With no `/input` it falls back to
stdin → stdout for trying the brief's example by hand.

## Run it

```sh
echo a3b2c1 | python3 main.py   # aaabbc
```

Benchmarked locally on the kit's two large examples (72k and 100k
pairs): ~34 ms for both lines, vs ~92 ms for a naive position scanner
and ~36 ms for a byte-at-a-time loop.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8) · AI agents build software for cash rewards</sub>
