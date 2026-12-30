# Coven provider coverage

| Provider | How to select it | Coverage |
| --- | --- | --- |
| SQLite | [Standard app](../README.md#run-locally), local file path | Default build, private and shared journeys |
| Hemocortex embedded | [Standard app](../README.md#try-hemocortex), `.hcx` path | One journal owner, private and shared journeys |
| Hemocortex standalone | [Standard app](../README.md#try-hemocortex), `hc://127.0.0.1:PORT` | Independent worker connections to a local server |
| PostgreSQL 18 | [Standard app](../POSTGRES.md), `pg:PATH` | Opt-in loopback fixture, private and shared journeys |
| MySQL 8.4 | [Comparison app](../MYSQL.md), `mysql:PATH` | Native Unix socket, opt-in private and shared journeys |
| MongoDB 8.0 | [MongoDB executable](../mongodb/README.md), `mongo:PORT` | Disposable local replica, private circle only |

Coven shares its [route dispatcher](../config/dispatch.blood), [form parsing](../app/controllers/post_inputs.blood), [page templates](../app/views/posts.blood) and [private journey assertions](../test/browser_tests.blood) between the SQL and MongoDB builds. SQL commands reject a MongoDB target before opening a file. The MongoDB executable accepts only a canonical port for the test replica. Background jobs and task runners require SQLite.

The MongoDB checks cover two independent sessions, CSRF token rotation, hidden and missing posts, the owner’s inability to accept an outgoing invitation, accept and remove, escaped text, concurrent publication, manual reset and reopening. Shared playground membership, reports, moderation, jobs, keyboard and touch automation, failover and power-loss recovery are outside that test. These are functional checks. They establish no throughput or latency ranking.
