<p align="center"><img src="https://raw.githubusercontent.com/rabbicse/distcache/master/docs/assets/logo.svg" alt="DistCache" width="320"></p>

DistCache is a multi-threaded, Redis-compatible in-memory server written in
Go. Redis runs every command on one main thread; DistCache splits the data
into 256 shards with a lock each and runs commands on every CPU core at once.
It answers Redis 8.4 commands with Redis 8.4 replies, so any Redis client
works unchanged, and it does vector search for AI apps with Redis 8's vector
sets. The server is one Go binary with no dependencies.

<p align="center">
  <a href="https://youtu.be/jmfr4aAhiWw"><img src="https://raw.githubusercontent.com/rabbicse/distcache/master/docs/assets/video/distcache-tour-preview.gif" alt="Animated preview of the DistCache tour" width="720"></a>
  <br>
  <sub><b><a href="https://youtu.be/jmfr4aAhiWw">Watch the 7.5-minute tour on YouTube</a></b> · <a href="https://youtu.be/IoF1t57-K7w">the full 12-minute tour</a></sub>
</p>

## Where to start

- **New to DistCache:** [Getting started](Quick-Start) takes you from nothing
  to a running server and a first client in your language.
- **Deciding between DistCache and Redis:** [Why DistCache](Why-DistCache) and
  [Benchmarks](Benchmarks).
- **Running it for others:** [Configuration](Configuration),
  [Deployment](Deployment) and [Security](Security).
- **Changing the code:** [Architecture](Architecture) and [Testing](Testing).

## Pages

### For users

- [Getting started](Quick-Start): From nothing to a running server, a first client and the web console
- [Why DistCache](Why-DistCache): When to choose DistCache over Redis, and when not to
- [Features](Features): Everything the server does, with its status
- [Client examples](Client-Examples): Runnable client, framework, gateway and protobuf projects
- [Manual testing](Manual-Testing): Trying each feature by hand: transactions, Lua, persistence, replication
- [Web console](Web-Console): The built-in console: access rules, HTTPS, reverse proxies, every page
- [distcache-cli](distcache-cli): The redis-cli compatible command-line client
- [HTTP gateway](HTTP-Gateway): A JSON API over HTTPS for browsers and mobile apps
- [Protobuf port](Protobuf): A second port that speaks protobuf instead of RESP
- [Command reference](Command-Reference): All commands, generated from the command table
- [Redis compatibility](Redis-Compatibility): What is the same as Redis 8.4, what differs, what is missing
- [Lua debugger](Lua-Debugger): SCRIPT DEBUG and the redis-cli --ldb protocol
- Getting started per language: [Go](Getting-Started-Go) · [Python](Getting-Started-Python) · [Node.js](Getting-Started-Node) · [Java](Getting-Started-Java) · [Kotlin](Getting-Started-Kotlin) · [C#](Getting-Started-CSharp) · [PHP](Getting-Started-PHP) · [Ruby](Getting-Started-Ruby) · [Rust](Getting-Started-Rust)
- Getting started per framework: [Spring Boot](Getting-Started-Spring-Boot) · [ASP.NET Core](Getting-Started-ASPNET-Core) · [Laravel](Getting-Started-Laravel) · [Rails](Getting-Started-Rails) · [Fullstack demo](Getting-Started-Fullstack)

### For operators

- [Release notes](Release-Notes): What changed in each release, and what to do on upgrade
- [Configuration](Configuration): Config files, defaults and security defaults
- [Deployment](Deployment): Linux, macOS, Windows, Docker, Kubernetes, systemd, and a production checklist
- [Security](Security): Passwords, ACL users, output limits, AUTH pacing, hardening checklist
- [Threat model](Threat-Model): Who the server defends against, and the audit findings
- [Cluster mode](Cluster-Mode): Redis Cluster compatible sharding with replicas and failover
- [Value compression](Compression): Storing large values compressed, and compressed snapshots
- [Running the benchmarks](Running-Benchmarks): Measuring DistCache against Redis on your own machine
- [Benchmarks](Benchmarks): Every measured run against Redis 8.4, with its method

### For contributors

- [Architecture](Architecture): How it works, from the socket to the disk and the replicas
- [Diagrams](Diagrams): C4, sequence, data-flow and state diagrams
- [Project layout](Project-Layout): Where the code lives, generated files, contributing, credits
- [Testing](Testing): The test suites and how to run them
- [Roadmap](Roadmap): The seven sub-projects and what is planned
- [Vector sets](Vector-Sets): How the vector set commands are implemented
- [Module data types](Module-Types): How Redis 8 module types are built into the server
- [Module family notes](Module-Families): Notes for implementing the remaining module families
- [Code review 2026-11-23](Code-Review-2026-11-23): The latest full code review and its open items

The source, issues and releases are at [github.com/rabbicse/distcache](https://github.com/rabbicse/distcache).
