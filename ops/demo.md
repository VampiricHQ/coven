# Coven local operations and recovery

Run Coven on your own computer with fictional visitors. Follow
[Run locally](../README.md#run-locally) for the current embedded Hemocortex
build on [http://127.0.0.1:13102/](http://127.0.0.1:13102/). Linux users
can also run the [optional local systemd service](systemd/README.md).
Keep both the app and any standalone database on trusted loopback.
Coven uses plain HTTP and the standalone database has no authentication.

With the README server running, check it from a second terminal.

```sh
curl -fsS -o /dev/null -w '/up %{http_code}\n' http://127.0.0.1:13102/up
curl -fsS -o /dev/null -w '/ready %{http_code}\n' http://127.0.0.1:13102/ready
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:13102/
```

Expect HTTP 200 from each request. The home page creates a private circle
for a new visitor. Use the same browser profile to check Sol’s friendship
after restarting. The rest of this guide rehearses recovery with two
pinned local release bundles and a separate Hemocortex server.

## Tested Linux x64 versions

| Component | Pin |
| --- | --- |
| Coven 0.0.1 | [D05](https://github.com/VampiricHQ/coven/tree/8388b21acce67c0015d8699b1111b36be6ccc1f8) |
| Previous compatible bundle | [D04](https://github.com/VampiricHQ/coven/tree/169894855ca0687d55656cf4acbecb59fd07cd78) |
| Build and framework | Blood 0.0.24, vamp 0.0.1, vendored Vampiric Web and server 0.0.1 at the Coven revision |
| Live reader | [vamp_live 0.0.1](https://github.com/VampiricHQ/web/tree/025a6d850575a88abae239790e97b05513556815/framework/live) |
| Adapter | [vamp_hemocortex 0.0.1](https://github.com/VampiricHQ/vamp_hemocortex/tree/140121bbd1ef667fa0e21f6da6fe627b0b3d103d) |
| Engine and server | [Hemocortex 0.0.1](https://github.com/VampiricHQ/hemocortex/tree/e68344cb275d5faeff741c2b19ef74a5cbe32e75) |
| Storage | [Schema 4](../database/changes/004_cycles.blood), migrations 001–004 |

D04 and D05 differ only in tests and documentation. Both builds produced
identical `release.json` files and an executable with SHA-256
`ff521e3317dd055c042c8b3aee32aa52006e63bf3a1bb60a6708325f2379f1c9`.
Retain separate copies of the manifests and bundles under their source
revisions. A rollback between these versions exercises process replacement
on an unchanged schema.

## Prepare once

Use a clean checkout at the D05 revision. From its root, run the following
with the native toolchain. Check the emitted bundle path and manifest before
proceeding. The package selects the release profile and refuses `--editor`.
The image recipe defaults to SQLite, so specify Hemocortex on every command.

```sh
umask 077
blood pkg fetch
git diff --exit-code -- package.lock
vamp build --release --json
blood build demo_db.main --frozen --release -o tmp/demo_db
data=$(mktemp -d "$HOME/coven-stage.XXXXXXXX")
printf '%s\n' "$data"
tmp/demo_db "$data/coven.hcx" 22122
```

Use persistent storage outside the checkout and record the printed directory.
Create it only once. Keep `coven.hcx` and `coven.hcx.head` together. On a
restart, point `demo_db` at the original file. Only one process may own it.

When the database announces `READY 127.0.0.1:22122`, open a second terminal
at the checkout root. Use the actual bundle directory from the build.
Run one migrator with Coven stopped. On fresh storage, expect four
applied migrations. Verify that all four rows in the status report say
`applied`. Use only the status and server commands on an ordinary restart.

```sh
cd tmp/releases/0.0.1-3f9529d62119e10a50050376068ee50b5066221f2f64d11acc75cd33c48de861
target=hc://127.0.0.1:22122
bin/coven db prepare --database "$target"
bin/coven db status --database "$target"
bin/coven server --database "$target" --workers 2 --port 0
```

Run from the bundle directory so the app finds its fingerprinted assets.
For an embedded rehearsal, stop the standalone database first and use an
independent new absolute `.hcx` path instead of the URL. Prepare that
database once as well. Leave the journal outside the bundle in both cases.

## Check admission and visibility

Read the assigned HTTP port from the startup JSON. The tested settings
are two workers, four in-flight requests, a 5,000 ms drain and SSE off.
These are configuration limits. The live view uses browser refresh.
Use the printed loopback address for the checks below. The bundle command
chooses an available port, which can differ from the README’s port 13102.

| Probe | Expected result |
| --- | --- |
| `GET /up` | 200 while the HTTP process is alive |
| `GET /ready` | 200 only with a reachable, migrated database and required tables |
| `GET /editor/posts/new` | 404 without registering a visitor |
| `GET /` in a fresh profile | 200, Mira’s private circle and “Meet at moonrise” |

1. Switch to Sol. Confirm the feed is empty and note 42 returns 404.
   Accept Mira’s invitation and open note 42. A second private Sol must
   still get 404. Reset only the first circle and check the other session.
2. Keep sharing off unless an operator is present. For a supervised run,
   follow the [moderation guide](../PLAYGROUND.md). Inject a per-app
   `COVEN_MODERATOR` through the operator’s secret manager and set
   `COVEN_SHARED=1`. Keep the credential out of bundles, logs and commands.
   Restrict `/moderator` to the private operator interface. Test the queue,
   hide, pause and resume. A pause survives restart and leaves private
   circles usable.
3. Join from two profiles, accept a friendship, then **Watch live**.
   Publish and reconnect. Only an accepted friend should see the note.
   Remove the friendship and confirm the old watch and direct link close.
   Return to private mode and check the original progress.
4. Check the displayed UTC deadlines. A private reset restores the initial
   circle after one hour. The session ends after two hours. The shared
   room resets every 30 minutes. Manual private reset leaves both deadlines
   in place. The next ordinary request processes due cleanup. Reload forms
   after a reset, shared removal or pause.

Allow at most 50 active sessions. The shared room accepts six notes or
invitations combined per guest per 60-second window, 500 bytes per note
and 200 notes in total. Monitor storage separately.

## Drain and recover

From the checkout containing the [release test](../test/release_demo_tests.blood),
run the following against disposable local files. The test selects the
release profile explicitly for the source build.

```sh
blood test --frozen --engine native test/release_demo_tests.blood
```

Stopping the standalone database while the app was serving changed
`/ready` from 200 to 503. The protected note also returned 503 without its
contents. `/up` stayed at 200. The process drained on SIGTERM. A separate
rehearsal with the D05 and D04 packages reopened the same journal and
confirmed that Sol retained access to the note with the original cookie.

1. On failed readiness, isolation failure or a failed upgrade, stop using
   the app and pause sharing if storage is available.
   Send SIGTERM to Coven and wait for a clean exit before stopping the
   database. Preserve the data and diagnostics.
2. Compare both manifests, [dependency pins](../package.lock), schema and
   migration checksums. For this compatible pair, restart the pinned
   database on the original journal, then run `db status` from the D04
   bundle. Stop if any migration differs. Start the previous app only
   after the status check. Keep sharing disabled during recovery.
3. For damaged or incompatible storage, stop the owner and preserve the
   original journal and head directory. Follow the [R02 restore drill](../docs/restore.md)
   to verify a backup and restore into a new directory. Validate the copy
   before changing the database target. Never migrate the only copy.
4. Recheck readiness, the editor refusal, the saved friendship and an
   independent visitor. Repeat the private, shared, reconnect and reset
   checks before resuming the local exercise. If a check fails, stop Coven
   and keep the original data for diagnosis.
