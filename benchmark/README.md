# Coven fixture runner

This is a local correctness and workload fixture for [Vampiric database protocol v3](https://github.com/VampiricHQ/vampiric.dev/blob/main/benchmarks/database/protocol.json). The normal Coven build excludes the benchmark package. Keep this executable, its private roster and all trial databases off public demo hosts.

From the repository root with Blood 0.0.24, run

```sh
blood run benchmark/build/main.blood -- --check
blood run benchmark/build/main.blood -- --lint
blood run benchmark/build/main.blood -- --test
blood run benchmark/build/main.blood -- --release
```

The Blood builder stages a disposable copy of the application and vendored framework with the same frozen dependencies. It applies the trial changes to that copy and fails if the original source no longer matches. The release build creates `tmp/bench_app`. Run it from the app root so it can load the same assets and development configuration as Coven. It accepts only `db prepare`, `bench-import` and loopback `server`. The staged app removes the editor, character and sandbox controls, shared playground, report and moderator endpoints, guest creation and automatic sandbox resets.

## Disposable local trial

Generate the official quick or scored Coven CSV using the benchmark harness and set `FIXTURE` to its absolute path. Use a new private directory for each trial.

```sh
trial=$(mktemp -d "$PWD/tmp/coven-trial-XXXXXXXX")
target="$trial/data.hcx"
tmp/bench_app db prepare --database "$target"
tmp/bench_app bench-import --database "$target" --fixture "$FIXTURE" --roster "$trial/roster.jsonl"
tmp/bench_app server --database "$target" --port 0 --workers 2
```

Keep the same target throughout. A local `.hcx` path selects embedded Hemocortex. Use `hc://127.0.0.1:PORT` for a separate loopback server on a fresh disposable journal, `$trial/data.sqlite3` for SQLite, or `pg:/absolute/path/to/config.json` for a dedicated empty PostgreSQL database using Coven’s loopback settings. Do not use an existing application database. The staged migrations retain each fixture member’s age, source timestamps and friendship IDs, with distinct checksums from normal Coven. The importer accepts only the two frozen input digests. A rejected or interrupted setup may leave staged rows or an empty or partial roster. Discard the entire trial and start fresh.

## Session contract

All actors share world 1. The importer adds the members, canonical friendships and friends-only posts from the CSV, then issues two independent two-hour sessions for each actor. The new, mode-0600 JSONL roster is ordered by `actor` and `lane` with fields `actor`, `lane` and `cookie`. Treat it as a credential file. Never log, commit or publish it.

Send the cookie value as `coven_session`. GET `/` to read the live publish form or GET `/?target=ID` to select a specific friendship form. Submit the matching `token` and `body` to `/posts` or the matching `token` and `action=invite` to `/friends/ID` as same-origin URL-encoded form data. Follow the 303 to `/`. Direct reads use `/posts/ID`. The benchmark rejects missing or expired sessions. CSRF checks, write transactions, post validation, friendship actions and rendered cards come from Coven.

## Shared SQL workload

Every provider runs the same reader in `readers.blood`. The original join with two edge directions can inspect the entire product of posts and friendships before applying the visibility predicate. The staged reader fetches both sides of the viewer’s canonical friendships using the existing composite indexes. It passes the viewer and accepted peer IDs as bound parameters to the same visibility predicate for the newest 50 notes, the total and the direct URL. A set query supplies member names. Hidden notes and blocked contacts remain excluded. Each read uses one transaction. On PostgreSQL the reader requests repeatable read to keep all statements on one snapshot.

The import stores the last contiguous fixture post ID in `post_heads` with the session records. Only publication inserts posts after import. The existing writer transaction advances this value with a checked update and inserts the post, so rollback undoes both. This avoids a full-relation maximum when allocating an ID. Tests compare the staged reader to Coven’s original SQL joins for both friendship directions, pending requests, hidden posts, blocked contacts, total counts and ordering beyond the first 50 notes.

Worker responses include `X-Bench-Calls` and `X-Bench-Ns` for outer SQL call counts and elapsed time, including waits. Import, readiness and form discovery are outside timed actions. Run the external benchmark harness for resource limits, scheduling, validation and results. A working import or sequential HTTP trace does not establish capacity. The comparison binary supports the four SQL targets above. MySQL and MongoDB require separate work before a full protocol comparison.
