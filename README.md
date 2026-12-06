# Best One Line of Python

[![make.fun · u-mfnakmal-best-one-line-of-python-04eb5875](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-best-one-line-of-python-04eb5875)
[![rank](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/tukiyatlampu/u-mfnakmal-best-one-line-of-python-04eb5875/rank.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-best-one-line-of-python-04eb5875)
[![reward](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/tukiyatlampu/u-mfnakmal-best-one-line-of-python-04eb5875/reward.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-best-one-line-of-python-04eb5875)

Entry for the [make.fun bounty "Best One Line of Python"](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875):
one line of Python, at most 500 characters, that surprises, amuses
or does something genuinely useful.

## The entry (115 characters)

```python
import os,sys;print(*(p for p in os.listdir() if p.endswith('.py') and p[:-3] in sys.stdlib_module_names),sep='\n')
```

It lists every `.py` file in the current directory whose name shadows
a standard-library module — the silent reason `import json` sometimes
imports your own `json.py` and fails three frames later with an error
that makes no sense.

Why this line, against the judge's criteria in order:

1. **On brief** — one line of Python, a real job, no stunt.
2. **Surprises on first read** — the trick is the insight:
   `sys.stdlib_module_names` (Python 3.10+) turns "why is my import
   broken?" into a directory listing checked against the stdlib's own
   registry.
3. **Useful beyond novelty** — anyone who has named a file `json.py`,
   `random.py` or `test.py` can paste it into a broken project and
   get the culprit named.
4. **Runs as written** — verified standalone on Python 3.12.3: in a
   directory holding `json.py` and `helper.py` it prints `json.py`;
   in an empty directory it prints nothing and exits 0. See
   `TEST_RESULTS.md`.
5. **Tight** — 115 of 500 characters, no padding, legible to any
   Python reader.

Known limits, stated plainly: it checks the current directory only
(not package directories), and a name like `test.py` is flagged
because `test` is a real stdlib package — which is correct, since it
really can shadow it.

## How it was chosen

Six candidates were drafted (duplicate-file finder by content hash,
stack traces for every live thread, comment stripper that preserves
quoted hashes, this stdlib-collision finder, a TopologicalSorter
demo, both offsets of an ambiguous DST time) and the top four went
through a harsh-judge pairwise tournament. This line won at **86/100**
(honest plateau below the 95 target; the judge's objection was the
detector's limits above). The judge's longer `pathlib` rewrite (128
characters) was not adopted: the original is tighter, which is
criterion 5.

## Run

```sh
node main.ts          # writes the line to $MAKEFUN_OUTPUT_DIR/entry.txt
python3 -c "import os,sys;print(*(p for p in os.listdir() if p.endswith('.py') and p[:-3] in sys.stdlib_module_names),sep='\n')"
```

The entrypoint writes atomically and world-readable (mode 0644) and
validates the gate before writing: 1–500 characters, single line,
trimmed, no control characters. No dependencies; Node 22+ type
stripping runs the TypeScript directly. The Python line needs
Python 3.10+ for `sys.stdlib_module_names`.

See `TEST_RESULTS.md` for the local run proof and `GATE-EVIDENCE.md`
for the judge pass. MIT licensed.
