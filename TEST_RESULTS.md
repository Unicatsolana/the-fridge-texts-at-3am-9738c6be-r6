# Test results — entry 6

Entry: "3am. there's a tupperware in me with her name on the lid. in
marker. when were you going to introduce us?" (105 chars)

Gate (from entry 5's `main.py`): one non-blank line, at most 160
characters, no leading/trailing whitespace, opens with "3am.", UTF-8.

## Run

```
$ python3 main.py /tmp/fridge6-out
wrote /tmp/fridge6-out/entry.txt (105 chars)
$ cat /tmp/fridge6-out/entry.txt
3am. there's a tupperware in me with her name on the lid. in marker. when were you going to introduce us?
```

Verified on the written file: exactly 1 line plus trailing newline,
105 chars, 106 bytes UTF-8, starts with "3am.", no leading/trailing
whitespace, 55 chars under the 160 limit.

## Edge cases

- `python3 main.py ''` → exit 2, "FAIL: output_dir must not be empty
  or blank".
- `python3 main.py a b` → exit 2, "FAIL: too many arguments".
- `python3 main.py /tmp/fridge6-out/entry.txt` (a file, not a
  directory) → exit 1, "FAIL: output_dir exists but is not a
  directory".

## Candidate pool check

All 48 candidates in `CANDIDATES.md` are single lines opening with
"3am."; the longest is 116 chars, all inside the 160-char gate.

## Audit numbers

- Cutoff to beat: paid-8 winrate ~0.75-0.85, field ~9,279.
- Entry 1 proven 0.613 (rank 649/4,697); entry 5 incumbent predicted
  0.63-0.68, rank 250-600.
- Finalist vs entry 5: 2-1 (Visual, Twist to finalist; Voice to
  entry 5). Finalist vs entry 1: 2-1 (Visual, Twist to finalist;
  Voice to entry 1). Replacement bar cleared: replace entry 5.
- Predicted winrate 0.64-0.70, gap to cutoff 0.05-0.21, predicted
  rank 200-550. Still a predicted loss outside the 8 paid places.
