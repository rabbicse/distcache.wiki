# Roadmap

The work is split into seven sub-projects, described in
[the roadmap spec](https://github.com/rabbicse/distcache/blob/master/docs/superpowers/specs/2026-11-04-distcache-roadmap-and-test-harness-design.md):

1. Test harness, baseline and README: done.
2. Single-node throughput: first round done; next, the AOF's global mutex and allocations in the protocol reader.
3. Redis Cluster-compatible cluster mode: done (slots, redirects, replicas, automatic failover, resharding, console Cluster tab). See [guides/07-cluster.md](Cluster-Mode).
4. Hardening: protected mode, protected configs, the DEBUG gate and ACL users done; automatic AOF rewrite and TLS planned.
5. Client examples (written) and the HTTP gateway (done: HTTP/3, HTTP/2 and HTTP/1.1, scoped tokens, Server-Sent Events).
6. Numbered technical guides: 1 to 9 written.
7. Built-in web console (htmx, embedded in the server binary): dashboard, key browser, keyspace, command console, pub/sub, operation explorer, key editing, server pages, Monitor, Cluster tab, Playground, live Settings, Docs menu, console guide and demo recording done; public demo mode next.

## Throughput work

The spec's list for sub-project 2 was: no global propagator lock, sharded
counters, pooling, lock-free reads and a faster sorted set. What was tried,
kept and dropped, with the numbers, is in [benchmarks.md](Benchmarks).

## Planned features

From the [features list](Features): automatic AOF rewrite,
`min-replicas-to-write`, TLS, Prometheus metrics, and the Redis 8 JSON, Query
Engine and time series modules.

---
<sub>Generated from [`docs/roadmap.md`](https://github.com/rabbicse/distcache/blob/master/docs/roadmap.md) by `scripts/wiki.sh`. Edit the file in the repository; changes made on the wiki are overwritten.</sub>
