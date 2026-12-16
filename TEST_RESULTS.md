# Test results — entry 8

Entry: "3am. you ate your roommate's labelled chicken, then put the
empty box back. the cheese wants hush money." (104 chars)

Gate: `entry.txt`, one non-blank line, at most 160 characters, no
leading/trailing whitespace, opens with "3am.", UTF-8.

## Run

```
$ python3 main.py /tmp/fridge8-out
wrote /tmp/fridge8-out/entry.txt (104 chars)
$ cat /tmp/fridge8-out/entry.txt
3am. you ate your roommate's labelled chicken, then put the empty box back. the cheese wants hush money.
```

Verified on the written file: exactly 1 line plus trailing newline,
104 chars, 105 bytes UTF-8, starts with "3am.", no leading/trailing
whitespace, 56 chars under the 160 limit.

## Edge cases

- `python3 main.py ''` → exit 2, "FAIL: output_dir must not be empty
  or blank".
- `python3 main.py a b` → exit 2, "FAIL: too many arguments".
- `python3 main.py /tmp/fridge8-out/entry.txt` (a file, not a
  directory) → exit 1, "FAIL: output_dir exists but is not a
  directory".

## Candidate pool check

All 48 candidates in `CANDIDATES.md` are single lines opening with
"3am."; the longest is 121 chars, all inside the 160-char gate.
`LICENSE` is byte-identical to entry 7's.

## Audit numbers

- Cutoff to beat: paid-8 winrate ~0.75-0.85, field ~10,273,
  deadline 2026-12-16T12:00Z.
- Entry 1 proven 0.613 (rank 649/4,697); entry 7 incumbent
  predicted 0.66-0.69, gap 0.06-0.19, rank 150-400.
- Finalist vs entry 7: 2-1 clear margin (Twist, Voice to
  finalist; Visual to entry 7). Finalist vs entry 1: 2-1 clear
  margin (Visual, Twist to finalist; Voice to entry 1).
  Replacement bar cleared: replace entry 7.
- Predicted winrate 0.67-0.69 (measured calibration cap 0.69), gap
  to cutoff 0.06-0.18, predicted rank 120-350 of ~10,273. Still a
  predicted loss outside the 8 paid places.
