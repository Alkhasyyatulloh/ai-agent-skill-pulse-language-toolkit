# Examples — Pulse Language Toolkit

## Example 1: shipped scores

```sh
nadi run main.nadi
```

```text
effects=95
contracts=93
match=90
closures=87
total=365 average=91 grade=excellent
strong metrics=[95, 93, 90, 87]
```

## Example 2: tests

```sh
nadi test main.nadi
```

```text
test "total is exact" ... ok
test "grade matches average" ... ok
2 passed, 0 failed
```

## Example 3: your own scores

Edit `let scores = [...]` in `main.nadi`, update the two `test` blocks with
your expected total/grade, then run `nadi test main.nadi` before trusting
the report. A metric under 50 prints `watch: <score>`.
