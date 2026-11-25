---
id: EK-016
title: Harden CLI error output: surrogates and traceback locals
project: employee-knowledge
depends-on: []
spawned-by: [EK-015]
impact: medium
complexity: low
cost: S
---

# EK-016 — Harden CLI error output: surrogates and traceback locals

## Outcome

After this ships, a command argument or file name holding an undecodable byte shows up as a
visible escape (`\udcff`) instead of crashing the CLI with a traceback. The CLI also never
prints a traceback's local variables, which can hold employee data, whichever typer version
in the allowed range is installed.

## Description

Found in the EK-015 review (finding F1, 2026-11-25). Both parts are pre-existing on
`main` and were re-checked during refinement on `3ffef0c`, with typer 0.29.1 locked.

- **Surrogates (confirmed).** On POSIX, an undecodable byte in argv or a file name becomes
  a lone surrogate (category Cs). `ek.cli._clean` escapes only category Cc (EK-015
  decision 2), so printing such text raises `UnicodeEncodeError`. Reproduced on synthetic
  config: `employee-knowledge ingest x.xlsx --config examples/sources.toml --source-id
  $'\xff'` exits 1 with `UnicodeEncodeError: … '\udcff' … surrogates not allowed`
  instead of printing `Unknown source id '\udcff'. …`. The same crash happens in-process
  under `typer.testing.CliRunner`. `'\udcff'.encode("unicode_escape")` is `b'\\udcff'`,
  so adding `\ud800-\udfff` to `_CONTROL` fixes it at the one boundary. The JSON outputs
  (`report-json`, `query --json`) already escape surrogates through `json.dumps`'s default
  `ensure_ascii`. The owner approved this change to EK-015 decision 2 on 2026-11-25.
- **Traceback locals (latent).** The ticket originally said typer defaults to
  `pretty_exceptions_show_locals=True`. That is not true of the locked typer 0.29.1, which
  defaults to `False`, and an induced error prints no locals. `pyproject.toml` allows
  `typer>=0.12,<1`, though, and older typer versions in that range may default it to
  `True`, which would print frame locals (records, values, paths) in conflict with
  AGENTS.md §4 and architecture §8. typer reads the setting only from the top-level app
  (`Typer.__call__`), so it is set on `app` alone. On `review_app` it would have no effect.

Soft coupling: EK-015 (the `_clean` boundary in `src/ek/cli.py`).

## Implementation Plan

### 0. Feature branch (mandatory)

```
cd /Users/nka/Projects/codcod/employee-knowledge   # child path "." (in-tree layout)
git checkout main && git pull --ff-only
git checkout -b feat/EK-016-harden-cli-error-output
```

Work on this branch with local WIP commits. Publishing is gated: no push and no merge
request without the owner's explicit approval (AGENTS.md, rules §0). This is a root-path
child, so tidy the WIP commits into atomic ones before presenting them, and keep that
history by default. Before pushing, run
`git fetch origin main && git diff --name-only origin/main...HEAD | grep '^tickets/'`; it
must print nothing. Merging is the human's.

### Prerequisite gate (hard)

None: `depends-on: []`. EK-015 is in `6-done/` and merged (`1c64926`). Start from a clean
tree on an up-to-date `main`, and check that `uv run pytest` is green first.

### Confirmed design decisions (do not deviate without asking)

1. **Lone surrogates are escaped like control characters.** This amends EK-015 decision
   2, with owner approval on 2026-11-25. `_CONTROL` in `src/ek/cli.py` becomes
   `[\x00-\x08\x0a-\x1f\x7f-\x9f\ud800-\udfff]`, so `_clean` shows Cc other than tab and
   Cs as their `unicode_escape` form (`\x1b`, `\n`, `\udcff`). Everything else, Cf
   included, stays as written.
2. **The fix stays at the one boundary.** No change to `_say`, the call sites, the
   message wording, the JSON output or any module other than `src/ek/cli.py` (EK-015
   decisions 1, 4 and 5 still hold).
3. **Traceback locals are switched off explicitly.** Pass
   `pretty_exceptions_show_locals=False` to `typer.Typer(...)` for `app` only, because
   typer reads the setting from the top-level app. Do not change the typer version range.
4. **Known limitations, recorded and not fixed:**
   - typer's own usage errors (for example "path … does not exist") are printed by typer,
     outside `_clean`, as in EK-015 decision 6;
   - a literal six-character `\udcff` in source text looks the same as an escaped
     surrogate, as with `\x1b` (EK-015 decision 6);
   - a lone surrogate cannot reach the store: ingest raises `UnicodeEncodeError` in
     `ek.identity` (`quote`) and `ek.ingest` (the sha256 of the assertion URI) before
     TriG is reached. So source values are not covered by this ticket, and ingesting a
     file whose name has an undecodable byte (Linux only; APFS refuses such names) probably
     crashes inside ingest, outside the print boundary. Not checked; recorded only.

### Tasks

#### Task 1 — Escape surrogates and switch off traceback locals

In `src/ek/cli.py`:
- extend `_CONTROL` (line 44) to `r"[\x00-\x08\x0a-\x1f\x7f-\x9f\ud800-\udfff]"` and
  update its comment and the `_clean` docstring to say "control characters other than
  tab, and lone surrogates";
- change line 33 to
  `app = typer.Typer(help="Employee Knowledge Graph", pretty_exceptions_show_locals=False)`
  (wrapped to 88 columns).

#### Task 2 — Regression tests

In `tests/test_cli_output.py`, synthetic data only:
- do **not** add a surrogate to `HOSTILE`: it feeds tests that ingest the value (which
  fails upstream, decision 4) and create a file named after it (which APFS refuses).
  Instead parametrise `test_review_error_echoes_argument_as_written` with one extra case,
  `("bad\udcffid", "bad\\udcffid")`;
- add `test_surrogate_argument_is_escaped`: invoke
  `ingest examples/employees.xlsx --config examples/sources.toml --source-id "\udcff"`
  with `CliRunner`. Assert exit code 1, that `result.exception` is a `SystemExit` (not a
  `UnicodeEncodeError`), and that the output contains `Unknown source id '\udcff'`;
- add `test_clean_escapes_surrogates`: `_clean("a\udcffb") == "a\\udcffb"`, and the
  result encodes as UTF-8;
- add `test_traceback_hides_locals`: `assert app.pretty_exceptions_show_locals is False`.
  This test passes on `main` with the locked typer 0.29.1; it guards against older typer
  versions in `>=0.12,<1`, which may default the setting to `True`.

### Acceptance test

```
uv run pytest tests/test_cli_output.py -q        # new tests pass
git commit -am "wip"                             # commit Task 1/2 first, or the next
                                                 # step's checkout discards the fix
# the surrogate tests fail on main's cli.py:
git show main:src/ek/cli.py > src/ek/cli.py && uv run pytest tests/test_cli_output.py -q
git checkout HEAD -- src/ek/cli.py
uv run pytest                                    # whole suite green
uv run ruff check . && uv run ruff format --check .
```

Manual check, synthetic config only:
`uv run employee-knowledge ingest examples/employees.xlsx --config examples/sources.toml --source-id $'\xff'`
prints `Unknown source id '\udcff'. Configured: […]`, exits 1, and prints no traceback.

### Docs update (mandatory when user-facing)

- `docs/operating.md` (around line 148): say that lone surrogates, which come from
  undecodable bytes in arguments or file names, are shown as escapes such as `\udcff`,
  along with the control characters.
- `development/architecture.md` §8 (line 453–456): add "and lone surrogates" to the CLI
  printing bullet.
- No changelog in this repository.

### Finish (mandatory)

1. Acceptance test green; `uv run pytest`, `uv run ruff check .` and
   `uv run ruff format --check .` clean.
2. Docs updated as above.
3. Write a summary: files touched, decisions honoured, limitations from decision 4.
4. Suggested commit message:

   ```
   fix(cli): escape lone surrogates and hide traceback locals (EK-016)

   An undecodable byte in an argument or file name became a lone surrogate that
   crashed printing with UnicodeEncodeError; _clean now shows it as \udcff. Traceback
   locals are switched off explicitly, so they stay hidden on any typer >=0.12.
   ```

5. Tidy the WIP commits into atomic ones (root-path child, rules §0).
6. Commit locally on the ticket branch; do not push or open a merge request. Move the
   ticket to `4-in-review/` with `pickle ticket move EK-016 in-review --reason "acceptance
   green"`.

## Review

<!-- empty until IN REVIEW -->

## History

- 2026-11-25 — created (TO DO). source: pickle ticket new
- 2026-11-25 — TO DO → READY: plan complete
- 2026-11-25 — plan amended inline: applicability gate F1–F3 (no surrogate in `HOSTILE`, since ingest rejects it upstream; locals test is a guard, not fail-first; WIP commit before the fails-on-main step). F4 (possible ingest crash on an undecodable file name) noted and closed as a limitation in decision 4.
- 2026-11-25 — READY → IN DEVELOPMENT: picked up
- 2026-11-25 — IN DEVELOPMENT → IN REVIEW: acceptance green
