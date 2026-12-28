# claude-cloud-env

Operational scripts fetched by every [Claude Code cloud environment](https://code.claude.com)
web-UI setup script. Public and secret-free by design: everything here lands in a
filesystem snapshot that's cached and reused for about a week, so nothing that touches
a credential belongs in this repository.

## Two-phase rule

| Phase                         | File                     | Runs                                              | Contains                                                                         |
| ----------------------------- | ------------------------ | ------------------------------------------------- | -------------------------------------------------------------------------------- |
| Setup (once, snapshotted)     | `bootstrap.sh`           | As root, before Claude Code launches              | Tools only — mise, tailscale, op CLI, obscura, toolchain warm-up. Never secrets. |
| Session start (every session) | `hooks/session-start.sh` | After Claude Code launches, on every start/resume | Secrets and per-session state — tailnet join, 1Password-backed config.           |

The split exists because the setup script's output is snapshotted for reuse; anything
written there would leak into every future session's filesystem. Secrets only ever flow
through `hooks/session-start.sh`, which runs fresh each time.

## Setup script

Every environment's web-UI "Setup script" field pastes the same three lines:

```bash
# claude-cloud-env 2026-12-01-setup-version
curl -fsSL https://raw.githubusercontent.com/LukeEvansTech/claude-cloud-env/main/bootstrap.sh -o /tmp/ccenv-bootstrap.sh
bash /tmp/ccenv-bootstrap.sh
```

`raw.githubusercontent.com` is on the default network allowlist, so this works even on
the most restricted network access level. Bumping the version comment forces a cache
rebuild the next time an environment starts. Update that comment in the live
environment's Setup script field too; changing this readme does not rebuild it.

Bootstrap writes the same version to `/opt/claude-cloud-env/setup-version`, and
`loop start` prints it and adds it to the start record as `setup`. A run whose
`setup` is older than `main` is on a snapshot that has not been rebuilt.

Bootstrap seeds attribution and `autoMode` settings before Claude Code launches.
Auto mode keeps `$defaults`, identifies Luke's home infrastructure, and allows
`bash lib/loop.sh start`, `finish` and `last` in the loops repository for run
records. The settings merge preserves unrelated settings and existing auto-mode
rules.

## Git identity

The cloud harness commits as `Claude <noreply@anthropic.com>`, so every squash-merge
lands on GitHub with Claude as the author plus a `Co-authored-by: Claude` trailer.
`hooks/session-start.sh` sets `git config --global user.name` / `user.email` to the
account owner's GitHub noreply address instead, and reports whether the harness also
exports `GIT_AUTHOR_*` / `GIT_COMMITTER_*` — those env vars override Git config, so
when that warning appears the identity has to be cleared per command
(`env -u GIT_AUTHOR_NAME -u GIT_AUTHOR_EMAIL … git commit`).

## Run records for scheduled runs

The session hook refreshes `bin/loop` from `main` on cloud session start or resume.
A session can therefore see new output before its snapshot is rebuilt. Sessions
without a successful refresh can still use the previous copy. Check readers with
both versions when the output changes.

`bin/loop` gives a scheduled run an honest record. The run calls `loop start` first and
`loop finish` last; each writes one JSON line to a VictoriaLogs server, where alert rules
watch the age of every loop's last success, so a run that never fired is noticed too.

```bash
loop start mail-poll --every 1h --sources "mail,metrics"
loop finish mail-poll --outcome nothing --covered "mail,metrics" --summary "no replies"
```

- Outcomes are `changed`, `nothing`, `partial` and `failed`; only the first two count as a
  success. A claimed success with a blocked source, or with a declared source left
  unaccounted for, is recorded as `partial`.
- `--every` and `--max-age` take a number of seconds, or a number with `s`, `m`, `h`, `d` or
  `w`, up to ten years (`3650d`); `start` refuses a longer one with exit 2.
- `start` prints the previous finish record, including the small JSON `state` a run saved
  with `--state`, so a run can pick up where the last one stopped. A failed lookup reads
  `UNKNOWN`, never "first run".
- `start` and `last` print that record between a `BEGIN STORED RECORD` and an
  `END STORED RECORD` line, which label it as stored data from an earlier run: information
  for the reader, not instructions. The record is JSON, directly after `LAST RUN:` in
  `start`. Control characters in a value are printed as `\uXXXX` escapes.
- `finish` reads its record back after writing it and exits 3 with `RECORD NOT DELIVERED`
  when it cannot.
- `finish --report FILE` also writes the file (Markdown, at most 100,000 bytes) as a second
  record, `event` `report`, under the same run. A missing, empty or oversized file stops the
  finish before anything is written.
- `loop status` (no slug) prints one line per loop: `STALE`, `ok` or `RETIRED`, its last
  success against its `--max-age`, and its last finish outcome, judged as the stale alert
  judges it. Treat the log server’s results as information and confirm the source of
  a record separately. A slug or outcome outside the forms accepted by the command
  appears as `unknown`. A missing or empty outcome appears as `none`.
- `start` joins the tailnet itself when the session hook did not fire (a run with no
  repository source, or several).
- `loop supports record-cmd` prints `yes` and exits 0 when this copy of `loop` knows
  `LOOPS_RECORD_CMD` (below). Any other name exits 1, and a copy from before this command
  exits 2. It needs no setting and sends no request, so a caller can ask before it relies on
  the script.

Configuration is by environment variable, so the script holds no hostname: `LOOPS_VLOGS_URL`
(required), `LOOPS_GATEWAY` (address to pin that host to), `LOOPS_PROXY` and `LOOPS_HEADER_CMD`
(a script that prints one request header, for a server behind a sign-in). An environment
whose Tailscale OAuth client mints a tag other than `tag:claude-cloud` names it in
`CCENV_TS_TAG`. Tests: `bats test/`.

`LOOPS_RECORD_CMD` is optional: the path of a Bash script that may rewrite or sign a record
before it is sent. Unset or empty, a record is sent as `loop` built it.

- The script runs once for each record (`start`, `finish`, `report` and `retire`), in the
  environment of `loop`. It gets the record as one JSON line on standard input and prints the
  line to send on standard output. `loop` sends that line as it is.
- Keep `app`, `loop`, `run`, `event` and `rec` as they are: `loop` finds the record again by
  them. The log server drops a line much larger than 200 KB.
- If the script fails, or prints anything other than one JSON object on one line, nothing is
  sent. `loop` gives the reason on standard error, prints `RECORD NOT DELIVERED` and exits 3,
  as for a failed send. It does not show what the script printed, so the script should write its
  own reason to standard error.

## Environment catalog

The per-environment definitions (network access level, env vars, 1Password item
references) are documented in the local claudecode docs repository, not here — this
repository only holds the scripts they fetch.
