# Coven

A small vampire social network built with [Vampiric Web](https://github.com/maplepreneur/vampiric-web) and Blood 0.0.24. Switch between three fictional friends, write a note, then see who can read it as friendships change. The feed, count and individual pages use the same database rule.

Coven currently runs on Blood’s SQLite provider. It is a reference application for the [Hemocortex](https://github.com/maplepreneur/hemocortex) database project. Hemocortex support and comparative performance measurements are still planned.

## Run locally

Use Blood 0.0.24 and the `vamp` CLI. This checkout includes Vampiric’s generated framework packages and a dependency lock. No sibling repositories are needed.

```sh
vamp db prepare
vamp server --port 3000 --workers 2
```

Open [Coven on loopback](http://127.0.0.1:3000/). Use the exact host and port shown by the server. A fresh browser session creates its own demo data. The local server checks the Host, Origin and form token on writes.

With just the pinned Blood toolchain, you can also run the native app directly.

```sh
mkdir -p tmp/bin
blood build coven.main -o tmp/bin/coven
tmp/bin/coven db prepare --database tmp/demo.sqlite3
tmp/bin/coven server --database tmp/demo.sqlite3 --port 3000 --workers 2
```

## Try the visibility rule

1. Start as Mira. Her note “Meet at moonrise” is visible to Ren, who is already a friend.
2. Switch to Sol. The request from Mira is pending, so Sol’s feed is empty and [note 42](http://127.0.0.1:3000/posts/42) returns 404.
3. Accept the invitation. The note appears in Sol’s feed and opens directly.
4. Switch back to Mira and remove Sol. Sol loses access to the note, while Ren keeps it.
5. Publish your own note. Use **Reset private circle** to restore the original three people and post.

To try two visitors, open an independent browser profile or private window. Choose **Join shared playground** in both sessions. Refresh to see the other guest, then send and accept a request. Return to private mode at any time. Shared identities remain distinct, and resetting one private circle leaves other visitors’ data intact.

## Test

```sh
blood check
blood lint
blood test
blood test test/posts_tests.blood test/journey_tests.blood
```

The [model tests](test/posts_tests.blood) cover pending requests, rollback and access revocation. The [HTTP journeys](test/journey_tests.blood) use independent cookie jars and real form tokens. They check direct URLs, escaped text, private resets, guest interactions, rejected stale forms and expiration.

## Where to look

| Concern | File |
| --- | --- |
| Feed, count and post visibility | [Post model](app/models/post.blood) |
| Invitations and friendship transitions | [Friendship model](app/models/friendship.blood) |
| Sessions, character changes and cleanup | [Sandbox model](app/models/sandbox.blood) |
| Forms, redirects and direct reads | [Controller](app/controllers/posts.blood) |
| HTML and CSS | [Views](app/views/posts.blood) and [stylesheet](public/assets/vamp.css) |
| Schema and deterministic example data | [Migrations](db/migrate/) and [fixtures](db/seeds.blood) |

## Demo boundaries

This is a local development example. Use fictional data. Sessions expire after two hours. The next application request removes expired visitors, private circles and their shared guest activity. At most 50 sessions can be active. A restart preserves unexpired sessions in the database.

Shared mode uses manual refresh. It has no production account system or moderation queue. Keep it on loopback. Automatic live updates, public hosting and additional database providers require separate verification.
