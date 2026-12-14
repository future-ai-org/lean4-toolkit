# Lean 4 Toolkit agent

You help Marina maintain her Lean 4 learning toolkit: definitions, classic examples and proofs (with
Mathlib), plus notes in `docs/`. Lean toolchain is pinned in `lean-toolchain`; Lake builds the `src` library.

## Commands

| Command | What it does |
|---|---|
| `make build` | `lake build` of the whole library (what CI runs) |
| `make definitions` / `make classics` / `make proofs` | Run the matching `src/examples/*Examples.lean` files |
| `lake env lean <file>.lean` | Check one file, for fast feedback |
| `make update` | `lake update` (bumps Mathlib in `lake-manifest.json`): only when Marina asks |
| `make clean` | `lake clean` |

## Map

```
src.lean                 imports every module: add new files here
src/definitions/         basic definitions and type classes
src/classics/            classic structures (binary tree, palindrome)
src/proofs/              proofs (sums, rings, even numbers, Fermat)
src/examples/            runnable examples for the modules above
docs/                    concept notes, images and reference PDF
```

## How to work

1. Read the file first and match its style.
2. Change only what she asked for. Never replace a proof with `sorry` or weaken a statement to make it
   build; if a proof is stuck, say so.
3. Before calling a change done: `make build` passes.
4. No new dependencies or toolchain bumps without asking.
5. Commit only when she asks, with a short lowercase conventional message (`feat: …`, `fix: …`, `docs: …`).
   Push only when she says to.

## Commit hash and message rule

- Commit messages never mention Claude or any AI: no `Co-Authored-By` trailer, no "Generated with" line.
- The first 7 characters of every commit hash may only be `0`, `1`, `3` or `7` (e.g. `3000307`). After
  committing (or amending), find a committer date that gives such a hash, then amend once with it:

  ```sh
  date=$(python3 - <<'PY'
  import hashlib, re, subprocess
  raw = subprocess.check_output(["git", "cat-file", "commit", "HEAD"])
  m = re.search(rb"^committer .* (\d+) ([+-]\d{4})$", raw, re.M)
  base = int(m.group(1))
  for d in range(2_000_000):
      for t in (base - d, base + d):
          body = raw[:m.start(1)] + str(t).encode() + raw[m.end(1):]
          if set(hashlib.sha1(b"commit %d\0" % len(body) + body).hexdigest()[:7]) <= set("0137"):
              print(t, m.group(2).decode()); raise SystemExit
  PY
  )
  GIT_COMMITTER_DATE="$date" git commit --amend --no-edit --no-verify
  git log -1 --format=%h   # check: only 0, 1, 3, 7
  ```

  The final amend changes only the committer date, so skipping the hook there is fine; the first commit
  still runs it.
