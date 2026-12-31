# PostgreSQL 18 in local development

Build the native app with `blood build coven.main -o tmp/coven`. Use an existing
disposable database and a private JSON file under `tmp/`. Supply these keys
using the [Vampiric validator](framework/vamp_web/database.blood).

| Key | Value |
| --- | --- |
| `port` | Numeric local PostgreSQL port |
| `database` | Existing database for this app |
| `user` | Role with permission to create tables in the current schema |
| `password` | Password for that test role |
| `web` | Connection pool size, for example 2 |

The host is fixed at 127.0.0.1 and TLS is disabled. Keep this on trusted
loopback. Exclude the config from version control and restrict its file permissions.

```sh
tmp/coven db prepare --database pg:tmp/pg-local.json
tmp/coven db status --database pg:tmp/pg-local.json
tmp/coven server --database pg:tmp/pg-local.json --workers 2 --port 3000
```

Use a single migrator. The app supports status, prepare, migrate and seed.
Create the PostgreSQL database separately. Jobs and task runners still use
SQLite. The PostgreSQL server adapter shares a bounded pool across HTTP
workers. Coven reserves one writer at a time with a transaction-scoped
table lock for session limits, token rotation and post ID assignment.

## Provider test

Set `COVEN_TEST_PG=1`, `COVEN_PG_PORT`, `COVEN_PG_PASSWORD` and a nonempty
`COVEN_PG_PREFIX` for a disposable loopback cluster. Create an isolated
role called `covenprobe` and six empty databases owned by it. Append
`playground`, `private`, `shared`, `expiry`, `visibility` and `publish` to the prefix.
The test writes to these databases and expects a fresh set on each run.

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test --engine native test/postgres_tests.blood
```

The test checks the private and shared journeys, expiration, visibility,
parallel publication, rollback, constraints, Unicode and nullable values,
and reopening after a migration. It checks that fsync, synchronous_commit
and full_page_writes are on. It does not measure throughput or simulate a
host failure.
