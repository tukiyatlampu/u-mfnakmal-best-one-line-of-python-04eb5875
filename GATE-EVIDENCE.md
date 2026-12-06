# Gate evidence

Panel judge: gpt-6.1-sol via SolAPI, Mode MAX (reasoning xhigh,
max_tokens 65536, temperature 0.1, stream), acting as the harshest
make.fun pairwise judge, 2026-12-07.

- Draft pass: 6 candidates. Strongest: stdlib-collision finder,
  duplicate-file finder, thread stack traces, comment stripper.
- Tournament: top 4 (stdlib-collision / stdin dedupe via
  dict.fromkeys / duplicate finder / thread stacks) judged pairwise
  on the kit's five criteria. All four verified running locally
  before the tournament.
- Winner: stdlib-collision finder. **Score 86/100** (honest plateau
  below the 95 target).
- Judge's weakness note: "Useful discovery, imperfect detector:
  builtin names can produce false alarms, and package directories
  escape it." The limits are stated in the README; `test.py`-style
  flags are true positives (a real stdlib package is shadowed).
- Judge's `pathlib` rewrite (128 characters) not adopted: the
  original at 115 characters is tighter (criterion 5) and does the
  same job.

Final entry (115/500 characters):

```python
import os,sys;print(*(p for p in os.listdir() if p.endswith('.py') and p[:-3] in sys.stdlib_module_names),sep='\n')
```

Kit checklist:

- [x] `/output/entry.txt` UTF-8, 1–500 characters, not whitespace-only
- [x] One line of Python; verified running as written (Python
      3.12.3, needs 3.10+ for `sys.stdlib_module_names`)
- [x] Entrypoint `main.ts` at repo root, no dependencies
- [x] OSI `LICENSE` (MIT) at repo root
- [x] `.makefun/owner.json` claim file, 58 bytes
- [x] README with the three live make.fun badges
- [x] Deterministic, atomic, world-readable (0644) output — see
      `TEST_RESULTS.md`
