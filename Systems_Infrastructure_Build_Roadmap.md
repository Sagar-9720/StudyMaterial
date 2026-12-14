# From CRUD APIs to Systems & Infrastructure Engineering (Build-to-Learn Roadmap)

> **The Goal:** Build the software that *other engineers* build on top of — **Redis, Kafka, Storage Engines (RocksDB/LSM), Elasticsearch/Lucene, Docker, and Raft**.  
> **The Rule:** Zero frameworks (`Spring Boot`, `Express`, `net/http` helpers). You start at raw sockets, syscalls, byte buffers, file descriptors, and concurrency primitives — the exact way `ohubs` forced you to learn real multi-tenancy, auth, and rate limiting.

---

## 0. Mentor Grounding First (How This Fits Your Switch Plan)

**Do NOT abandon your [20-Day Tech Lead Switch Plan](file:///Users/sagargupta/Desktop/StudyMaterial/20_Day_TechLead_Switch_Roadmap.md) to chase deep systems reading right now.**
- Even true infrastructure teams (**Confluent, Elastic, Datadog, Cloudflare, Harness, CockroachLabs, Uber/Razorpay Core Infra**) still screen with **DSA + System Design** in Rounds 1–3.
- **Timeline rule:**
  - **Dec 9 – Dec 29, 2026:** Stay 90% locked on the 20-Day Switch Plan so you escape service-based IT in Q1 2027.
  - **Jan – Jun 2027 (After daily 2-problem maintenance):** Execute **Builds 1 → 5** below (1 hour/day + Sundays). By mid-2027, your GitHub + benchmarks + production experience qualify you directly for **Systems / Infrastructure Engineering** roles.

---

## 1. The Core Mental Shift: CRUD Dev vs. Systems Engineer

| What a CRUD Dev Thinks About | What a Systems / Infra Engineer Thinks About |
| :--- | :--- |
| JSON REST controllers, ORM entities, DTOs | Binary framing, byte alignment, zero-copy (`sendfile`, `mmap`) |
| "Just put it in Postgres/Redis" | Page cache vs `O_DIRECT`, WAL `fsync` batching, B-Tree vs LSM-Tree write/read amplification |
| Thread-per-request (`@Async`, goroutine spam) | Event loops (`epoll`/`kqueue`), sharded locks, bounded ring buffers, backpressure |
| "It works on my machine" | Tail latency (`p99`/`p99.9`), memory RSS bounds, crash recovery mid-write, split-brain safety |

**Languages to use:**
- **Go** (closest to Docker, Kubernetes, etcd, Prometheus, CockroachDB/Pebble — builds directly on your Project `Friday` broker)
- **Raw Java NIO** *(no Spring!)* (`SocketChannel`, `Selector`, `FileChannel`, `ByteBuffer`, `MappedByteBuffer`, `sun.misc.Unsafe`/FFM — literally what Kafka & Lucene/Elasticsearch run on!)

---

## 2. The 5 Progressive Infrastructure Builds ("No Toy Tutorials")

Each build produces a **real, benchmarked system** with failure injection tests — ordered from simplest network daemon up to kernel isolation & distributed consensus.

---

### Build 1: **Mini-Redis** — Raw TCP Cache & Protocol Engine *(2–3 Weeks)*
*How you learn: network framing, event loops, lock contention, memory bounds.*
- **What you ban:** HTTP, JSON, REST frameworks.
- **What you build step-by-step:**
  1. **Custom Binary / RESP Wire Protocol:** Length-prefixed TCP framing (`[magic][cmd][keyLen][valLen][payload][CRC32]`) handling partial TCP reads (`io.ReadFull` / framing state machine).
  2. **Sharded Concurrent Store:** Compare a single `sync.RWMutex` map vs **64-shard striped locks** under 64 concurrent client benchmarks.
  3. **Memory Ceiling + Eviction:** Implement a hard `maxMemoryBytes` limit with **O(1) LRU** (doubly-linked list + hash map) and **TTL expiration** (lazy expiry on `GET` + hashed **timing wheel** / background sampler).
  4. **Crash Durability:** Write an **Append-Only File (AOF)** (`fsync` every sec vs every write) + replay on restart.
- **Proof of Mastery:** Write a benchmark client hammering `100k ops/sec` and generate a Go `pprof` CPU + heap flamegraph showing where allocations happen.

---

### Build 2: **Mini-Kafka** — Persistent Segmented Commit Log *(3–4 Weeks)*
*How you learn: disk I/O physics, zero-copy networking, consumer offsets.*
- **Bridge from your past work:** Your `Friday` project was an *in-memory* Go broker. Now build the **disk-backed distributed log** that survives restarts and outgrows RAM.
- **What you build step-by-step:**
  1. **Segmented Append-Only Log:** Split topics/partitions into fixed-size `.log` segment files (`00000000.log`) + a **sparse `.index` file** mapping every `K`-th offset → physical byte offset (`binary search` + scan).
  2. **Zero-Copy Consumer Reads:** Use OS **`sendfile()`** (`io.Copy` on `*os.File → *net.TCPConn` in Go, or `FileChannel.transferTo()` in Java) so kernel page cache streams directly to the NIC without copying into user-space buffers.
  3. **Record Batching + Checksums:** Pack multiple messages into compressed batches (`LZ4` / `Snappy`) with CRC32 integrity verification.
  4. **Consumer Groups & Offset Log:** Track committed offsets per consumer group inside an internal `__consumer_offsets` topic and support crash recovery / replay from offset `0`.
- **Proof of Mastery:** Benchmark sequential disk append + `sendfile()` throughput (MB/s) vs random file reads using [Systems Performance](file:///Users/sagargupta/Desktop/StudyMaterial/Systems.Performance.Enterprise.and.the.Cloud.2nd.Edition.2020.12.pdf) disk/page-cache metrics.

---

### Build 3: **Mini-RocksDB / LSM-Tree Storage Engine** *(3–4 Weeks)*
*How you learn: how real databases store terabytes on disk without slow random writes.*
- **What you build step-by-step:**
  1. **WAL + In-Memory Memtable:** Write every `Put(k, v)` / `Delete(k)` (tombstone marker!) to a sequential **Write-Ahead Log**, then insert into a sorted **SkipList** Memtable.
  2. **Immutable SSTables:** When Memtable hits threshold (e.g., `4 MB`), freeze and flush to a sorted disk SSTable (`data blocks + sparse index block + footer`).
  3. **Read Path + Bloom Filter:** Build your own **Bloom Filter** per SSTable so `Get(k)` skips 99% of non-matching disk files in RAM.
  4. **Background Compaction:** Implement **Size-Tiered or Leveled Compaction** in a background goroutine/thread that merges old SSTables, drops overwritten keys and tombstones, and atomically swaps manifest pointers without blocking live writes.
- **Books paired:** [DDIA](file:///Users/sagargupta/Desktop/StudyMaterial/Martin-Kleppmann---Designing-Data-Intensive-Applications_-O%E2%80%99Reilly-Media-(2017).pdf) Chapter 3 + *Database Internals* (Alex Petrov).

---

### Build 4: **Mini-Elasticsearch / Lucene Hybrid Search Engine** *(3–4 Weeks)*
*How you learn: how full-text + vector search engines actually index and rank millions of docs.*
- **Bridge from your past work:** Connects your Charles Schwab `pgvector` RAG & `Friday` SQLite Hybrid RAG work straight to search-engine internals.
- **What you build step-by-step:**
  1. **Tokenizer & Inverted Index:** Normalize, stem, and map `term → sorted posting list of docIDs + term frequencies`.
  2. **Compression + Fast Intersections:** Compress sorted `docID` lists with **Delta + Varint encoding** (huge RAM savings!), and intersect multi-term queries (`"docker AND kafka"`) with **two-pointer / skip-list galloping**.
  3. **BM25 Ranking + Immutable Segments:** Score relevance with real **BM25** (`TF-IDF` + document length normalization) and write **immutable Lucene-style segments** merged periodically in the background.
  4. **Hybrid Vector Layer:** Add an in-memory **HNSW graph** (Hierarchical Navigable Small World) and fuse keyword BM25 + vector cosine scores with **Reciprocal Rank Fusion (RRF)**.

---

### Build 5: **Mini-Docker + Mini-Raft Consensus** *(4–5 Weeks — Capstone)*
*Split into two killer capstones covering OS virtualization and distributed consensus:*

#### **5A: Mini-Docker in Go (Linux VM / OrbStack / Multipass)**
Understand containers from the kernel up (~300 lines of Go, zero Docker daemon):
1. **Isolation via Namespaces:** Spawn child process with `syscall.SysProcAttr{Cloneflags: syscall.CLONE_NEWUTS | syscall.CLONE_NEWPID | syscall.CLONE_NEWNS | syscall.CLONE_NEWNET}`.
2. **Root Filesystem Jail:** Use `pivot_root` + mount `/proc` inside an extracted Alpine rootfs + **OverlayFS** (`lowerdir`, `upperdir`, `workdir`, `merged`) for copy-on-write layers.
3. **Resource Limits via `cgroups v2`:** Write `memory.max` and `cpu.max` directly into `/sys/fs/cgroup/...` to enforce hard RAM/CPU caps on your container process.

#### **5B: Mini-Raft Consensus Cluster (MIT 6.5840 Lab)**
Build the consensus brain behind **Kubernetes (`etcd`), Kafka (`KRaft`), and CockroachDB**:
1. Follow **[MIT 6.5840 (formerly 6.824) Lab 3: Raft](https://pdos.csail.mit.edu/6.5840/labs/lab-raft.html)** in Go.
2. Implement **Leader Election** (randomized election timeouts, `RequestVote`), **Log Replication** (`AppendEntries`, commitment rules, log backtracking on conflict), **Persistence**, and **Snapshots**.
3. Pass all chaos tests (kill leaders mid-replication, partition networks, drop/reorder packets — zero split-brain!).

---

## 3. Reading & Source-Code Study Stack (Only Read Alongside Building)

### Books Already on Your Machine (`/Users/sagargupta/Desktop/StudyMaterial/`)
- **[Martin Kleppmann — Designing Data-Intensive Applications](file:///Users/sagargupta/Desktop/StudyMaterial/Martin-Kleppmann---Designing-Data-Intensive-Applications_-O%E2%80%99Reilly-Media-(2017).pdf):** Read Ch 3 (Storage), Ch 5 (Replication), Ch 7 (Transactions), Ch 8–9 (Distributed Trouble & Consensus), Ch 11 (Streams).
- **[Brendan Gregg — Systems Performance](file:///Users/sagargupta/Desktop/StudyMaterial/Systems.Performance.Enterprise.and.the.Cloud.2nd.Edition.2020.12.pdf):** CPU Flamegraphs, Memory/Allocator tuning, Disk I/O, TCP networking.
- **[The Art of Multiprocessor Programming](file:///Users/sagargupta/Desktop/StudyMaterial/The%20Art%20of%20Multiprocessor%20Programming.pdf):** Lock-free queues, CAS, false sharing, concurrency bottlenecks.
- **[Understanding the Linux Kernel](file:///Users/sagargupta/Desktop/StudyMaterial/UnderStanding%20The%20Linux%20Kernel%203rd%20Edition%20V413HAV.pdf):** Virtual memory, Page Cache, VFS, process scheduling.

### External Essentials (Read *During* Builds 2–5)
- **Book:** ***Database Internals*** by Alex Petrov *(B-Trees, LSM-Trees, Distributed Consensus — bridges theory to real code).*
- **Course/Labs:** **[MIT 6.5840 Distributed Systems](https://pdos.csail.mit.edu/6.5840/schedule.html)** *(free schedule, papers: MapReduce, Raft, Spanner, Dynamo, Kafka/ZooKeeper).*
- **Production Codebases to Read Like Textbooks:**
  - `etcd-io/bbolt` (clean single-file B+Tree KV store in Go — ~3k lines!)
  - `tidb` / `cockroachdb/pebble` (production Go LSM-tree)
  - `hashicorp/raft` (clean readable Raft state machine in Go)
  - `apache/kafka` (`core/src/main/scala/kafka/log/LogSegment.scala` / Java storage internals)

---

## 4. How We Execute Without Losing Track
1. **Now → Dec 29:** Focus on the [20-Day Tech Lead Switch Plan](file:///Users/sagargupta/Desktop/StudyMaterial/20_Day_TechLead_Switch_Roadmap.md). *Do not start Build 1 today and derail your interviews.*
2. **Jan 2027 (Week 1 post-sprint):** Open a clean folder (`~/Desktop/infra-builds/mini-redis`) and start **Build 1, Step 1 (TCP Binary Framing)**. Come back with your struct/wire format and I’ll review it like a Principal Infra Engineer—checking zero-copy, allocations, race conditions, and `pprof` profiles.
