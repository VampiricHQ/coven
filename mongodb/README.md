# Coven on MongoDB

This opt-in Blood 0.0.24 build runs Coven’s private circle on a disposable MongoDB 8.0 replica set. It serves the same Vampiric forms, assets and HTML as the SQL application. Normal builds have no MongoDB dependency. [Provider coverage](../docs/compatibility.md) lists the available modes.

## Run the tests

Install the 64-bit MongoDB C Driver 2.x development and runtime libraries for `mongoc2` and `bson2`. Local validation used 2.5.5 on Linux. For a private library directory set `LIBRARY_PATH`, `LD_LIBRARY_PATH` and `LD_RUN_PATH` to the directory. Run these commands from the app root.

```sh
(cd mongodb && blood check --frozen && blood lint --frozen && blood test --frozen)
blood run mongodb/http/build/main.blood -- --check
blood run mongodb/http/build/main.blood -- --lint
blood run mongodb/http/build/main.blood -- --test
```

With `VAMP_TEST_MONGO_PORT` unset the model and HTTP suites each skip their live test. For the complete fixture, make the `mongo:8.0` image available to Docker and run the [Blood launcher](replica/main.blood).

```sh
(cd mongodb/replica && blood run replica.main --frozen)
```

The launcher creates one replica member on an ephemeral IPv4 loopback port with private tmpfs directories and no host mounts. It passes the port to the two native test suites and removes the container when they finish. Expect three passing model tests and two passing HTTP tests with no skips. Never point the fixtures at an existing database.

The [model test](test/mongo_store_tests.blood) has Sol accept Mira’s invitation, stages a removal, sees the post disappear inside the transaction, rolls back and confirms Sol can still see it. After a committed removal, Mira and Ren retain access and Sol receives the same result as for a missing post. A fresh pool checks the stored events and receipts. The [HTTP test](http/provider_tests.blood) also exercises cookie isolation, stale tokens, invalid actions, escaped content, private reset and two concurrent POSTs through Vampiric.

## Build and run the HTTP executable

The [builder](http/build/main.blood) stages a private workspace under `tmp/` from checked-in Blood sources and frozen locks. Build it from the root.

```sh
blood run mongodb/http/build/main.blood -- --release
```

Use a **fresh disposable** MongoDB 8.0 singleton replica named `vamp_preflight` with its only member advertised as `127.0.0.1:27017` and Docker publishing that port on IPv4 loopback. The test launcher above disposes of its own instance. For an independently running test replica, set `PORT` to its published port and run these commands from Coven’s root.

```sh
tmp/mongo_demo db prepare --database "mongo:$PORT"
tmp/mongo_demo db prepare --database "mongo:$PORT"
tmp/mongo_demo server --database "mongo:$PORT" --port 0 --workers 2
```

Preparation validates topology and durability settings, installs indexes and records the schema version in `coven_http`. It reports the actual server version from `buildInfo` and `applied` values of 1 then 0. Open the announced HTTP port on `127.0.0.1`. The app checks `/ready` against MongoDB and drains on SIGTERM.

For the single-session restart check, start with a new database. Open the feed as Mira, switch to Sol, accept Mira’s invitation, switch to Mira, remove Sol, then switch to Sol. Check that post 42 is hidden. Switch to Ren and check that it remains visible, then return to Sol. Restart the HTTP process and repeat the final Sol, Ren and Sol checks with the original cookie. Before opening another session, run the following.

```sh
tmp/mongo_demo db verify --database "mongo:$PORT"
```

Verification reads the visitor, friendship, receipts, events and all three feed and direct-read scopes from one MongoDB transaction. It prints `{"provider":"mongodb","verified":true}` on success. Missing state, other sessions or additional mutations can fail this fixture-specific check.

## Runtime limits

The [session model](app/models/visits.blood) admits up to 50 private sessions. An hour after creation, the next request restores the fixture and rotates the form token. Cookies expire after two hours. Creating a new session removes expired worlds. The optional shared playground and moderation are unavailable.

Workers share a bounded native pool. Each request checks out one client and uses a snapshot transaction. The [model](app/models/mongo_store.blood) keys friendships by the unordered member pair, records the requester, and reads current friendships before loading posts. A successful mutation also writes the visitor revision, so a conflicting character change forces another authorization check. Only pre-commit write failures can restart the transaction. The driver uses journaled majority writes, majority reads and disabled automatic write retries. Reconcile an unknown commit before resubmitting an action. A single-member replica on tmpfs cannot demonstrate power-loss durability or failover.

The [local connector](vendor/vamp_mongodb/) is an MIT-licensed development snapshot based on [vamp_mongodb c801b33](https://github.com/maplepreneur/vamp_mongodb/tree/c801b33f83976750aae8f481f3aa3d0230aac064). Its [license](vendor/vamp_mongodb/LICENSE) accompanies the source. All queries and updates are application-owned. The separate [version diagnostic](http/version.blood) sends a fixed command during preparation.
