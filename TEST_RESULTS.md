# Test results — entry 7

Entry: "3am. you measured my doorway today, then looked at a younger
french-door model online. the cheese wants custody of the good
shelf." (130 chars)

Gate: `entry.txt`, one non-blank line, at most 160 characters, no
leading/trailing whitespace, opens with "3am.", UTF-8.

## Run

```
$ python3 main.py /tmp/fridge7-out
wrote /tmp/fridge7-out/entry.txt (130 chars)
$ cat /tmp/fridge7-out/entry.txt
3am. you measured my doorway today, then looked at a younger french-door model online. the cheese wants custody of the good shelf.
```

Verified on the written file: exactly 1 line plus trailing newline,
130 chars, 131 bytes UTF-8, starts with "3am.", no leading/trailing
whitespace, 30 chars under the 160 limit.

## Edge cases

- `python3 main.py ''` → exit 2, "FAIL: output_dir must not be empty
  or blank".
- `python3 main.py a b` → exit 2, "FAIL: too many arguments".
- `python3 main.py /tmp/fridge7-out/entry.txt` (a file, not a
  directory) → exit 1, "FAIL: output_dir exists but is not a
  directory".

## Candidate pool check

All 48 candidates in `CANDIDATES.md` are single lines opening with
"3am."; the longest is the finalist at 130 chars, all inside the
160-char gate. `LICENSE` is byte-identical to entry 6's.

## Audit numbers

- Cutoff to beat: paid-8 winrate ~0.75-0.85, field 9,279,
  deadline 2026-12-16T12:00Z.
- Entry 1 proven 0.613 (rank 649/4,697); entry 6 incumbent
  predicted 0.64-0.70, gap 0.05-0.21, rank 200-550.
- Finalist vs entry 6: 2-1 clear margin (Visual, Voice to
  finalist; Twist to entry 6). Finalist vs entry 1: 2-1 clear
  margin (Visual, Twist to finalist; Voice to entry 1).
  Replacement bar cleared: replace entry 6.
- Predicted winrate 0.66-0.69 (measured calibration cap 0.69), gap
  to cutoff 0.06-0.19, predicted rank 150-400. Still a predicted
  loss outside the 8 paid places.

## Fix round (thinking_revised)

Added assertion gates in `main.py`, entry text unchanged:

```python
assert 1 <= len(ENTRY) <= 160, (
    f"entry must be 1-160 characters, got {len(ENTRY)}"
)
assert ENTRY.startswith("3am."), "entry must open with '3am.'"
```

Rerun after the fix:

```
$ python3 main.py /tmp/fridge7-fix
wrote /tmp/fridge7-fix/entry.txt (130 chars)
$ cat /tmp/fridge7-fix/entry.txt
3am. you measured my doorway today, then looked at a younger french-door model online. the cheese wants custody of the good shelf.
```

Same entry as before the fix: 130 chars, opens with "3am.", 131
bytes on disk including the trailing newline.
