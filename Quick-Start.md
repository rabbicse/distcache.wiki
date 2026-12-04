# Quick Start

From nothing to a running DistCache server in a few minutes. Every Redis client works against it unchanged.

## 1. Get it running

Pick one way.

**From source** (needs Go 1.27, nothing else):

```sh
git clone https://github.com/rabbicse/distcache
cd distcache
make build                                       # writes bin/distcache-server, bin/distcache-cli, bin/distcache-bench
./bin/distcache-server --port 6380 --dir /tmp/distcache
```

**Without building:**

```sh
go run ./src/cmd/distcache-server --port 6380
```

**With Docker:**

```sh
make docker                                      # builds the distcache:dev image (about 7 MB)
docker run --rm -p 127.0.0.1:6379:6379 -v distcache-data:/data distcache:dev
```

**With Docker Compose** (one node, optionally a replica):

```sh
export DISTCACHE_PASSWORD="$(openssl rand -base64 32)"
docker compose -f deploy/docker/docker-compose.yml up -d                      # 127.0.0.1:6379
docker compose -f deploy/docker/docker-compose.yml --profile replica up -d    # plus a read-only replica on :6380
```

## 2. Talk to it

Use `redis-cli` if you have it, or the bundled `distcache-cli`, which takes the same options:

```sh
redis-cli -p 6380 PING                 # PONG
redis-cli -p 6380 SET name mehedi      # OK
redis-cli -p 6380 GET name             # "mehedi"

./bin/distcache-cli -p 6380            # interactive, with help, hints and history
```

From application code, connect exactly as you would to Redis. In Go with go-redis:

```go
rdb := redis.NewClient(&redis.Options{Addr: "localhost:6380"})
rdb.Set(ctx, "greeting", "hello", 0)
val, _ := rdb.Get(ctx, "greeting").Result()
```

Runnable examples for Go, Java, Python and Node are on [Client Examples](Client-Examples).

## 3. Open the web console

The server also starts a web console on port **7380**. On the same machine, open <http://localhost:7380>. It has:

- a live dashboard;
- a key browser with a chart for each type;
- a keyspace overview;
- an operation explorer;
- a command console;
- live pub/sub.

Without a password the console only answers browsers on the same machine. Details are on [Web Console](Web-Console).

## 4. Keep your data

By default DistCache takes automatic snapshots (`save 3600 1 300 100 60 10000`) into `dump.dcs` in `--dir`. To keep every acknowledged write, turn on the append-only file:

```sh
./bin/distcache-server --port 6380 --dir /var/lib/distcache --appendonly yes
```

## 5. Before anyone else connects

Like Redis, DistCache is locked down by default: without `requirepass`, protected mode serves only clients on the same machine. To open it up, set a password:

```sh
./bin/distcache-server --dir /var/lib/distcache --appendonly yes \
  --requirepass "$(openssl rand -base64 32)" --maxmemory 4gb
```

You can also put the same settings in a `redis.conf`-style file and pass its path. [`deploy/distcache.conf`](https://github.com/rabbicse/distcache/blob/master/deploy/distcache.conf) documents each setting, and arguments on the command line win.

```sh
./bin/distcache-server /etc/distcache/distcache.conf --port 6380
```

## Common options

| Option | Default | What it does |
|---|---|---|
| `--port` | `6379` | Redis port |
| `--bind` | `0.0.0.0` | Address to listen on |
| `--dir` | `.` | Where `dump.dcs` and `appendonly.aof` are written |
| `--appendonly` | `no` | Append-only file for durability |
| `--requirepass` | unset | Password; without it, only local clients are served |
| `--maxmemory` / `--maxmemory-policy` | `0` / `noeviction` | Memory cap and eviction policy |
| `--web-port` | `7380` | Web console port; `0` turns it off |
| `--shards` | `256` | Keyspace shards (fixed at startup) |

## Next steps

- [Why DistCache](Why-DistCache): when to choose it over Redis, and when not to
- [Deployment](Deployment): Linux, macOS, Docker, Kubernetes, systemd, and a production checklist
- [distcache-cli](distcache-cli): the redis-cli-compatible client
- [Redis Compatibility](Redis-Compatibility) and [Command Reference](Command-Reference)
- [Benchmarks](Benchmarks): every measured run and its method
