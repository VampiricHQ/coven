# Coven

Coven is a vampire social network you run on your own computer. Built with
[Vampiric Web](https://github.com/VampiricHQ/web) and Blood, it lets you
switch between three fictional friends and see how a friendship changes
the feed, note count and direct links.

## Run locally

Install Git and the [Blood](https://blood-lang.org/) **0.0.24** native
toolchain. Start in an empty directory. These commands use Blood directly
and run [Hemocortex](https://github.com/VampiricHQ/hemocortex) inside Coven.
Both HTTP workers share the database in `tmp/embedded.hcx`.

```sh
git clone https://github.com/VampiricHQ/coven.git
cd coven
blood pkg fetch
mkdir -p tmp/bin
blood build coven.main --frozen --release -o tmp/bin/coven
tmp/bin/coven db prepare --database tmp/embedded.hcx
tmp/bin/coven server --database tmp/embedded.hcx --workers 2 --port 13102
```

Open [http://127.0.0.1:13102/](http://127.0.0.1:13102/) in a fresh browser
profile. Keep that exact address throughout the exercise. Coven checks the
host, origin and form token on writes.

1. As **Mira**, find “Meet at moonrise”. Switch to **Sol**. The feed now
   shows **0 notes** and [note 42](http://127.0.0.1:13102/posts/42) returns 404.
2. Return to the feed and choose **Accept** next to Mira. Open **Note #42**.
   Sol can now read it.
3. Stop Coven with Ctrl+C and wait for it to exit. In the same checkout,
   restart just the server with the existing database.

```sh
tmp/bin/coven server --database tmp/embedded.hcx --workers 2 --port 13102
```

Reload the feed in the same browser profile. Sol should still see the note.
Keep the cookie, `tmp/embedded.hcx` and its `tmp/embedded.hcx.head` directory.
Finish before the hourly private circle reset. The session expires after
two hours.

For a local Linux service, follow the [optional systemd guide](ops/systemd/README.md).
See [local operations and recovery](ops/demo.md) for health checks and a
standalone restart exercise.

## Other database options

SQLite remains the default. To try it after the build above, stop Coven
and prepare a separate SQLite file.

```sh
tmp/bin/coven db prepare --database tmp/demo.sqlite3
tmp/bin/coven server --database tmp/demo.sqlite3 --port 3000 --workers 2
```

Open [http://127.0.0.1:3000/](http://127.0.0.1:3000/) in a fresh browser
profile. If you have the optional `vamp` CLI, you can also use the default
SQLite configuration directly from the checkout.

```sh
vamp db prepare
vamp server --port 3000 --workers 2
```

The native app also supports [PostgreSQL 18](POSTGRES.md). Embedded and
standalone Hemocortex are experimental and use the same Blood `sql.Db`
queries. The optional [MySQL 8.4 executable](MYSQL.md) also supports the
existing SQL modes. The [MongoDB 8.0 HTTP build](mongodb/README.md) runs
the private circle with a native driver. See [provider coverage](docs/compatibility.md)
and the [shared playground guide](PLAYGROUND.md) for features and limits.

## Try Hemocortex

This separate tutorial uses port 3000 to compare embedded and standalone
Hemocortex. Accept Mira’s invitation as Sol and check that the friendship
survives a restart in each mode. Start in an empty directory with Git and
the Blood 0.0.24 native toolchain.
The [lockfile](package.lock) pins the adapter and database for both builds.
See the [Hemocortex guide](docs/hemocortex-0.0.1.md) for release history.

```sh
git clone --depth=1 https://github.com/VampiricHQ/coven.git
cd coven
blood pkg fetch
git diff --exit-code -- package.lock
mkdir -p tmp/bin
blood build coven.main --frozen --release -o tmp/bin/coven
blood build demo_db.main --frozen --release -o tmp/bin/demo_db
```

### Embedded

Stop any previous server on port 3000. A local `.hcx` path selects the
embedded engine. Both HTTP workers share the same journal owner.

```sh
tmp/bin/coven db prepare --database tmp/embedded.hcx
tmp/bin/coven server --database tmp/embedded.hcx --workers 2 --port 3000
```

1. Open [Coven](http://127.0.0.1:3000/) in a fresh browser profile. Switch from Mira to **Sol**. The feed shows **0 notes** and [note 42](http://127.0.0.1:3000/posts/42) returns 404.
2. Return to the feed and click **Accept** next to Mira. Open **Meet at moonrise** using the **Note #42** link. Choose **Watch live** to check the read-only view.
3. Leave the browser open. Stop Coven with Ctrl+C, run the same `server` command again, then open the feed. Sol should still see the note in the feed and on its own page. Keep the same host, port and cookies. Finish before the hourly private reset.

### Standalone

Stop Coven. Start the pinned database server with a separate file. Keep it
on trusted loopback because it has no authentication.

```sh
tmp/bin/demo_db tmp/standalone.hcx 22122
```

When it prints `READY`, open another terminal in the same checkout.
The `hc://` URL gives each worker its own database connection.

```sh
tmp/bin/coven db prepare --database hc://127.0.0.1:22122
tmp/bin/coven server --database hc://127.0.0.1:22122 --workers 2 --port 3000
```

Repeat steps 1 and 2 in a fresh browser profile. To restart, stop Coven first,
then stop `demo_db`. Run the same `demo_db` command again with
`tmp/standalone.hcx`. Wait for `READY` before repeating the Coven `server`
command. Reload the feed and note 42 as Sol in the same profile.

Use the same `--database` argument for `db create`, `db status`,
`db migrate` and `db seed`. Jobs and task runners still require SQLite.

### Verify both paths

The [tutorial test](test/tutorial_tests.blood) builds both executables,
prepares fresh files and submits the rendered forms over HTTP. It keeps the
session cookie while restarting each process and rechecks the feed, detail
and live view.

```sh
blood test --frozen --engine native test/tutorial_tests.blood
```

Follow the request from the [action](app/actions/posts.blood)
through the [friendship model](app/data/friendship.blood) and
[network migration](database/changes/002_network.blood). The
[post reader](app/data/post.blood) decides who sees a note. Each private
session expires after two hours. **Reset private circle** restores the
fixture immediately. The optional [shared playground](PLAYGROUND.md) resets
every 30 minutes and keeps separate friendships.

## Try the visibility rule

1. Start as Mira. Her note “Meet at moonrise” is visible to Ren, who is already a friend.
2. Switch to Sol. The request from Mira is pending, so Sol’s feed is empty and `/posts/42` returns 404.
3. Accept the invitation. The note appears in Sol’s feed and opens directly.
4. Switch back to Mira and remove Sol. Sol loses access to the note, while Ren keeps it.
5. Publish your own note. Use **Reset private circle** to restore the original three people and post.

Private mode is the default. In a second browser profile, switch to Sol. Even
after the first visitor accepts Mira’s request, the second Sol still has an
empty feed and cannot open post 42. Each visitor can accept the same request
and write a different post at `/posts/43`. The [sandbox test](test/sandbox_tests.blood)
checks both visitors after reopening SQLite and embedded Hemocortex twice.

### Local shared exercise

Shared access requires an explicit server setting. For a supervised loopback
exercise, prepare the database and follow the [operator guide](PLAYGROUND.md)
to set `COVEN_MODERATOR` privately before starting the compiled binary.

```sh
COVEN_SHARED=1 tmp/bin/coven server --database tmp/demo.sqlite3 --port 3000 --workers 2
```

Choose **Join shared playground** in two browser profiles. Refresh to see the
other guest, then send and accept a request. Omit the setting on restart to
close shared access. A returning guest can only return to their private circle.
Use **Report note** or **Block** for another guest. The local operator can
review reports and pause all sharing without affecting private circles.

### Watch an authorized feed

Choose **Watch live** on the feed or an individual note in the SQL app.
The server sends a Refresh header so the browser checks for changes every
two seconds. **Refresh** checks immediately. **Back to normal** returns
to the forms. The MongoDB comparison and benchmark builds keep manual reads.

To try it with two profiles, accept a friendship in the shared playground
and open the live feed in the second profile. Publish a note in the first.
Only accepted friends and the author see it. The server checks visibility
again before serving the updated page. Dropping the friendship, switching
characters or modes, a reset, or session expiry ends the old watch with a
404 on the next check. Removing a shared friend also invalidates open forms
for both guests. Pausing sharing does the same for all shared guests.
Reload the regular feed to get fresh forms and choose **Watch live** again.
An offline browser can reload the watch URL to catch up with committed
changes while its session and permissions are still valid.

## Reproduce fixture 1

The [A01 test](test/a01_tests.blood) runs seed 1 twice with a UTC clock starting
at Unix second `1735689600`. The fictional adults have stable public IDs.
Mira is 31 (ID 11), Sol is 29 (ID 22) and Ren is 34 (ID 33).

Preparation installs three reserved IDs in world 0. The shared contacts
list excludes those IDs. Each private circle has its own copy of the cast.
Initially Mira’s friends-only note 42 says “Meet at moonrise”, Ren is a friend
and Sol has a pending invitation. Sol submits `Accept` at +3 seconds. At +4
seconds the test rolls back one removal, then Mira submits `Remove` and retries
it. The retry returns 409 with no new changes. After reopening, Mira and Ren
still see the note. Sol’s feed is empty and the direct link returns 404.

```sh
blood test --engine native --slot hc-a01 test/a01_tests.blood
```

Each run prepares a new temporary SQLite file twice. The [Blood client](test/sample_data/requests_tests.blood)
uses the in-process HTTP handler, reads the rendered forms, follows redirects
and keeps two independent cookies. It reopens the file, compares the pages
with SQL reads and submits reset only in that temporary database. The test
compares the ordered results across runs and checks that replacing Ren’s ID
with 34 fails the cast comparison.

## Check visibility from three sessions

Run `blood test --engine native --slot hc-a03 -k A03`. The
[independent-reader test](test/independent_readers_tests.blood) uses three
shared sessions so each participant has a separate cookie. The first three
guests (1001, 1002 and 1003) play Mira, Sol and Ren respectively. The shared
playground rejects invitations to the reserved private IDs.

Mira invites both readers, Ren accepts and Mira publishes note 42. Sol sees
the note only after accepting. While a second SQLite connection stages a
removal, the writer sees the change and the other readers still see their
committed feeds. The test rolls that write back, then removes Sol through
Mira’s form. It compares the model rows, counts, HTML and direct URLs for
every participant after removal, retry and reopen.

Coven sends `Cache-Control: private, no-store` and reads the feed and count in
one transaction. Refreshing starts a new database read. There is no separate
feed cache to invalidate.

## Test

```sh
blood check
blood lint
blood test
blood test test/posts_tests.blood test/journey_tests.blood
```

The [model tests](test/posts_tests.blood) cover pending requests, rollback and access revocation. The [HTTP journeys](test/journey_tests.blood) use independent cookie jars and real form tokens. They check direct URLs, escaped text, private resets, guest interactions, rejected stale forms and expiration.

These checks run against SQLite and embedded Hemocortex. The [recovery test](test/recovery_tests.blood) reopens a journal twice to verify that acceptance and revocation survive a restart. The [standalone journeys](test/standalone_tests.blood) build a fresh server and launch it on ephemeral loopback ports with disposable databases.

```sh
blood test -k standalone
```

## Where to look

| Concern | File |
| --- | --- |
| Feed, count and post visibility | [Post model](app/data/post.blood) |
| Invitations and friendship transitions | [Friendship model](app/data/friendship.blood) |
| Sessions, character changes and cleanup | [Sandbox model](app/data/sandbox.blood) |
| Forms, redirects and direct reads | [Actions](app/actions/posts.blood) |
| HTML and CSS | [Pages](app/pages/posts.blood) and [stylesheet](public/assets/vamp.css) |
| Schema and deterministic example data | [Migrations](database/changes/) and [fixtures](database/starting_data.blood) |

## Package the stylesheet

With Vamp CLI and Web 0.0.19, run `vamp build --release` from this
checkout. The [encoding settings](app/assets/encodings.json) request a
gzip copy of the [stylesheet](public/assets/vamp.css) when it saves space.
Serve the binary from its release directory so it finds the manifest.
Normal and live pages share one fingerprinted CSS URL. The server picks
the representation from `Accept-Encoding`. Personal pages keep their
existing cache policy. A direct Blood build without an asset manifest
still uses `/assets/vamp.css`.

In a local release with two server workers, the stylesheet body was
7,659 bytes with identity encoding and 2,751 bytes with gzip. Both
decoded to the checked-in CSS. These sizes exclude HTTP headers.

Run `vamp test test/asset_encoding_tests.blood` to check both representations,
cache validation and stylesheet links.

## Demo boundaries

This is a local development example. Use fictional data. A [private circle resets](PLAYGROUND.md#reset-schedule) after one hour. Its session expires after two hours. Shared activity has a separate 30-minute schedule. At most 50 sessions can be active. A restart preserves unexpired sessions in the database.

Keep the app and any separate database server on loopback. The optional
shared playground uses one operator key for the local review queue.
