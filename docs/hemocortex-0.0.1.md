# Coven with Hemocortex 0.0.1

Hemocortex is experimental. SQLite remains the default. The [application checks](https://github.com/VampiricHQ/hemocortex/tree/387212a8cbf6cbb9de03fe8e026c143fd2f4fe69/bench/journeys) used [Coven `993bd98`](https://github.com/VampiricHQ/coven/tree/993bd98ae86e8e0af999df61919f9314fe3f13c9). This guide is a later documentation-only change. To reproduce the checks in a fresh clone, run `git checkout --detach 993bd98ae86e8e0af999df61919f9314fe3f13c9`.

That release checkout uses [adapter `80f44d0`](https://github.com/VampiricHQ/vamp_hemocortex/tree/80f44d0c6e953e8eaf6f032cc5328f6141d9adb7) and [engine `860d7cd`](https://github.com/VampiricHQ/hemocortex/tree/860d7cdb43cec4db24e9a4a384fb1182da647bab).

The current [development lockfile](../package.lock) pins [adapter `49da3d6`](https://github.com/VampiricHQ/vamp_hemocortex/tree/49da3d69707b06c85a46912ca8c8596645a805b1) and [engine `57d2f07`](https://github.com/VampiricHQ/hemocortex/tree/57d2f07c2cd5c5a3f2ccc3b18e2c1541ab379c1b).

In both embedded mode and the [bundled server](../lib/standalone/package.blood), read-only transactions that start at the same commit share one snapshot. An open reader keeps its original view when a writer commits. Both builds retain the incremental index and foreign key checks during batch inserts and replay. The adapter can wait up to 120 ms in total requested delays when an immediate writer is busy before starting. It never replays an application write or commit.

## Embedded

From the app root with Blood 0.0.24 and its native compiler, use a fresh journal.

```sh
mkdir -p tmp
blood build coven.main --release --frozen -o tmp/coven
tmp/coven db prepare --database tmp/private.hcx
tmp/coven server --database tmp/private.hcx --port 3102 --workers 2 --max-in-flight 8
```

For these local runs, two workers handle requests and up to eight requests can be in flight. This gives a short write stall room to clear before the server returns HTTP 503. Waiting can increase response time. Omit `--max-in-flight 8` to use the framework default of four. See the [4 GiB workload tests](https://github.com/VampiricHQ/vampiric.dev/tree/main/benchmarks/database/results/deferred-pages-v1) for the two settings and the failed attempts.

## Standalone

Stop the embedded app. In one terminal, start the bundled server on trusted loopback only. It has no authentication.

```sh
blood build demo_db.main --release --frozen -o tmp/demo_db
tmp/demo_db tmp/remote.hcx 4950
```

To try the compatible [release server `387212a`](https://github.com/VampiricHQ/hemocortex/tree/387212a8cbf6cbb9de03fe8e026c143fd2f4fe69), run `hc_server tmp/release.hcx 4950` instead with that binary on your PATH. This uses a separate journal and the same protocol v1 client.

After `READY`, run in another terminal at the app root.

```sh
tmp/coven db prepare --database hc://127.0.0.1:4950
tmp/coven server --database hc://127.0.0.1:4950 --port 3102 --workers 2 --max-in-flight 8
```

## Verify a restart

To rehearse recovery into a fresh directory, follow the [offline backup and restore guide](restore.md).

Open [Coven](http://127.0.0.1:3102/) in a fresh browser profile for each mode. Switch to Sol. [Post 42](http://127.0.0.1:3102/posts/42) should return 404. Accept Mira’s request and check the post again after restarting. Then switch to Mira and remove Sol. Sol should lose access on both the feed and direct link. Ren should retain access.

For a restart, stop the app first, then its database server if present. Relaunch in reverse order with the same paths and browser cookie. Keep the closed journal with its entire `.head` directory. If a write loses its reply, check the saved state before retrying. These [recovery checks](https://github.com/VampiricHQ/hemocortex/blob/387212a8cbf6cbb9de03fe8e026c143fd2f4fe69/spec/crash-evidence.md) do not establish hardware power-loss safety.

Run the focused tests against the pinned builds with disposable data.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test --engine native --frozen test/recovery_tests.blood test/standalone_tests.blood
```
