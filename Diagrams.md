# Diagrams

Each SVG here is generated from a JSON source in [src/](https://github.com/rabbicse/distcache/tree/master/docs/diagrams/src) by
[archify](https://github.com/tt-a1i/archify). Every source names the files
it describes, so a diagram can be checked against the code. The SVGs follow
the viewer's light or dark theme.

| Diagram | Kind | Shows |
|---|---|---|
| [c4-context.svg](https://raw.githubusercontent.com/rabbicse/distcache/master/docs/diagrams/c4-context.svg) | C4 level 1 | DistCache with the applications, operators, replicas and disk around it |
| [c4-container.svg](https://raw.githubusercontent.com/rabbicse/distcache/master/docs/diagrams/c4-container.svg) | C4 level 2 | The server binary, its config, snapshot and AOF files, replicas and the bench tool |
| [c4-component.svg](https://raw.githubusercontent.com/rabbicse/distcache/master/docs/diagrams/c4-component.svg) | C4 level 3 | Packages inside the server: dispatcher, keyspace, propagation, persistence, replication, scripting |
| [deployment.svg](https://raw.githubusercontent.com/rabbicse/distcache/master/docs/diagrams/deployment.svg) | Deployment | The Kubernetes StatefulSet with replicas, from deploy/kubernetes |
| [request-path.svg](https://raw.githubusercontent.com/rabbicse/distcache/master/docs/diagrams/request-path.svg) | Sequence | One command from socket to reply: parse, checks, shard locks, handler, propagation |
| [replication.svg](https://raw.githubusercontent.com/rabbicse/distcache/master/docs/diagrams/replication.svg) | Sequence | Replica handshake, full resync from a snapshot cut, then streaming |
| [write-path.svg](https://raw.githubusercontent.com/rabbicse/distcache/master/docs/diagrams/write-path.svg) | Data flow | Where a write goes: keyspace, AOF, backlog, replicas |
| [bgsave.svg](https://raw.githubusercontent.com/rabbicse/distcache/master/docs/diagrams/bgsave.svg) | Workflow | Copy-on-write BGSAVE while other clients keep writing |
| [key-lifecycle.svg](https://raw.githubusercontent.com/rabbicse/distcache/master/docs/diagrams/key-lifecycle.svg) | State machine | A key from creation through TTL, expiry, eviction and deletion |
| [core-types.svg](https://raw.githubusercontent.com/rabbicse/distcache/master/docs/diagrams/core-types.svg) | Class | Server, Client, Ctx, Command, Keyspace, Shard, DB and Entry |
| [repository.svg](https://raw.githubusercontent.com/rabbicse/distcache/master/docs/diagrams/repository.svg) | Tree | The repository layout |

## Regenerating

archify is not a dependency of the project. To change a diagram, edit its
JSON source, then run, with `ARCHIFY` pointing at an archify checkout:

```sh
ARCHIFY=/path/to/archify scripts/diagrams.sh               # every diagram
ARCHIFY=/path/to/archify scripts/diagrams.sh write-path    # one diagram
```

The script validates each source, renders it, runs archify's checks and
exports the SVG. The HTML pages and check receipts it also writes are not
committed.

---
<sub>Generated from [`docs/diagrams/README.md`](https://github.com/rabbicse/distcache/blob/master/docs/diagrams/README.md) by `scripts/wiki.sh`. Edit the file in the repository; changes made on the wiki are overwritten.</sub>
