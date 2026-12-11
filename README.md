<div align="center">

# Tsukina ✦

**Backend engineering · Databases · Discord bots**  
星明かりの開発室 · *A little workshop under the stars*

</div>

I’m a developer based in Germany. I build small storage engines, Discord bots, and tools that make them easier to run. I’m particularly interested in what happens when writes overlap, a process stops halfway through a job, or a backup actually has to be restored.

## What I’m building

- **[SeaWorld DB](https://github.com/tsukinahoshino/seaworld.db)** · An embedded document database in Rust. It stores nested documents in a local file, with transactions, snapshots, and recovery after a process crash.
- **[NekoDB](https://github.com/tsukinahoshino/NekoDB)** · A Go database that combines encrypted storage with vector search. I work on persistence, checkpoints, and how the store behaves under concurrent load.
- **[Neko‑Tori](https://github.com/tsukinahoshino/Neko-Tori)** · A Discord bot in Go. I use it to put backend ideas into practice, from integrations to keeping services predictable when something fails.
- **[Tyvera](https://github.com/tsukinahoshino/Tyvera)** · An experimental programming language and runtime. It’s my place to explore static types, actors, and supervision.

## How I work

- **Storage:** write-ahead logs, crash recovery, concurrency, and backup and restore.
- **Tools:** Rust, Go, Linux, Docker, and Git. I also work with TypeScript and C++ on bot projects.
- **Release habits:** Write a test for the case that broke. Measure before calling anything faster. Document what still isn’t verified.

I like quiet interfaces, Japanese-inspired design, and technical docs that get you to the first working example quickly.
