# 20-Day Tech Lead Elevation & Switch Plan (`Dec 9, 2026 – Jan 3, 2027`)

> **Baseline:** 2 yrs 5 mos experience (FavShoes + Mphasis / Charles Schwab), MNIT Jaipur ECE, CodeChef Top 0.24%, Java/Spring Boot + AWS Bedrock/GenAI/MCP + Go (`Friday`).  
> **Mandate:** Stop operating below your ceiling inside a service-based comfort zone. Use the next **20 days** to rebuild top-tier DSA + System Design + Backend/LLD depth so **January 2027** is purely about random-pattern retention and closing Tier-1 product offers.

---

## 1. Strategic Placement of Your Leaves (Updated: Full Year-End Block!)

Instead of splitting leaves mid-month, you took **all 4 leaves in the last week of December**, giving you an **uninterrupted 10-day war block (`Fri Dec 25 – Sun Jan 3`)** while keeping **Dec 14–24** at a sustainable office-day pace.

| Block | Exact Dates | Mode | What You Conquer Here |
| :--- | :--- | :--- | :--- |
| **Catch-Up & Alex Xu Start** | **Fri Dec 11 (Tonight)** | Ahead of schedule | Finish **Day 4 DSA (Intervals)** + **Alex Xu Ch 1–3** (pp. 5–50) |
| **Weekend 1 (`ohubs` + Core)** | **Sat Dec 12 – Sun Dec 13** | Weekend sprint | `ohubs` credentials & stabilization (3–4 hrs) + **Days 5–6 DSA** + **Alex Xu Ch 4–6** |
| **Office Week 1 & 2** | **Mon Dec 14 – Thu Dec 24** | Sustainable 4–5 DSA + 1 SD/day | **Heaps, DS Design, Trees, Tries, Full Graphs, Backtracking, Greedy, Strings/Bits** + **Alex Xu Ch 7–15** |
| **Year-End Full Leave Block** | **Fri Dec 25 – Sun Jan 3 (10 FULL DAYS)** | All-out conquest | **Full DP Suite (Days 17–20) + DDIA Ch 3, 5, 7, 8–9 + LLD Machine Coding + Full Timed Mocks + Jan Application Launch + `Mini-Redis` Kickoff** |

*(Note: Keep **Sat Dec 12–Sun Dec 13** as your clean weekend window for `ohubs` credentials & stabilization so weekdays never leak into `ohubs`. On **Dec 26–27**—a mild restless lunar weekend—stick strictly to mechanical DP reps & LLD coding without overthinking big life decisions, and fire off your main applications on **Dec 31 – Jan 2**.)*

---

## 2. How to Think & Operate Like a Tech Lead (Not a Ticket-Taker)

1. **No Easy-Problem Comfort:** Start every pattern with **Mediums** and hit **1–2 Hards per block**. Easy problems only inflate problem counts without building interview armor.
2. **Timed Struggle (`25 min` cap):** Fight hard for 25 minutes. If stuck, extract the exact invariant, **close the solution**, and implement cleanly from scratch.
3. **Always Justify Constraints & Data Structures:** Know *why* `boolean[128][128]` beats `HashMap<Character, Set<Character>>`, *why* `long` prevents $10^{10}$ overflow, and *why* bottom-up beats top-down when stack depth hits $10^5$.
4. **System Design = Tradeoffs, Not Diagrams:** For every chapter of [Alex Xu](file:///Users/sagargupta/Desktop/StudyMaterial/System%20Design%20Interview%20An%20Insider%E2%80%99s%20Guide%20by%20Alex%20Xu%20(z-lib.org).pdf), drill: *Why this DB? What breaks at 10x QPS? How do you handle hotkeys, idempotency, retries, and backpressure?*
5. **Own Your War Stories:** Prepare crisp 3-minute Tech-Lead deep dives on:
   - Your **3.8s → 85ms p95** Redis + covering index optimization
   - Your **AWS Bedrock GenAI / RAG / `pgvector` / MCP** architecture & SOC-2 mTLS hardening
   - Your **Go `Friday` in-memory event broker (`<2ms`)** and concurrency design

---

## 3. Realigned Schedule (`Dec 9, 2026 – Jan 3, 2027`)

### **Block A: Days 1–4 (`Dec 9 – Fri Dec 11 Tonight`) — Linear Arrays, Stacks, Intervals + Alex Xu Kickoff**
- **Wed Dec 9 – Fri Dec 11 (Done today):** Days 1–3 DSA (`#560, #525, #238, #1074`, `#1004, #424, #76, #42`, `#739, #503, #84, #239`)
- **Fri Dec 11 (Tonight):** **Day 4 DSA** (`#56, #57, #435, #2406, #1094`) + **Alex Xu Ch 1–3** (pp. 5–50: Scaling, Back-of-the-Envelope Latency/Availability Tables, 4-Step Interview Framework)

### **Block B: Weekend 1 (`Sat Dec 12 – Sun Dec 13`) — Search, Linked Lists + `ohubs` + Core Storage**
- **Sat Dec 12:** **Day 5 DSA** (`#33, #162, #875, #1011, #410`) + **Weekend `ohubs` Credentials Block (max 3–4 hrs)** + **Alex Xu Ch 4 (Rate Limiter, pp. 51–70)**
- **Sun Dec 13:** **Day 6 DSA** (`#142, #143, #138, #25, #23`) + **`ohubs` wrap-up** + **Alex Xu Ch 5 (Consistent Hashing, pp. 71–86)** + **Ch 6 Part 1 (KV Store: CAP, Quorum, Vector Clocks, pp. 87–98)**

### **Block C: Office Week 1 (`Mon Dec 14 – Fri Dec 18`) — Heaps, Caching, Trees & Tries** *(Sustainable 4–5 DSA/day)*
- **Mon Dec 14:** **Day 7 DSA** (`#347, #621, #767, #295, #502`) + **Alex Xu Ch 6 Part 2 (Gossip, Merkle Trees, LSM/SSTable/Bloom Filter, pp. 98–109)**
- **Tue Dec 15:** **Day 8 DSA** (`#146, #380, #355, #981, #460`) + **Alex Xu Ch 7 (Unique ID Generator, pp. 110–118)** + **Java Deep Dive** (`ConcurrentHashMap`, `CompletableFuture`, `ReentrantLock`, GC)
- **Wed Dec 16:** **Day 9A DSA — Trees** (`#236, #199, #105, #230`) + **Alex Xu Ch 8 (URL Shortener, pp. 119–131)**
- **Thu Dec 17:** **Day 9B + Day 10A — Tree Hards & Tries** (`#124, #297, #208, #421`) + **Alex Xu Ch 9 (Web Crawler, pp. 132–150)**
- **Fri Dec 18:** **Day 10B — Multi-Source & Word BFS** (`#994, #542, #127, #212`) + **Alex Xu Ch 10 (Notification System, pp. 151–165)**

### **Block D: Weekend 2 & Office Week 2 (`Sat Dec 19 – Thu Dec 24`) — Full Graphs, Backtracking, Greedy, Strings & Gauntlet**
- **Sat Dec 19:** **Day 11 DSA — Topo Sort & Union-Find** (`#210, #802, #684, #721, #399, #827`) + **Alex Xu Ch 11 (News Feed, pp. 166–177)**
- **Sun Dec 20:** **Day 12 DSA — Shortest Paths & MST** (`#743, #787, #1631, #1584, #778`) + **Alex Xu Ch 12 (Chat System, pp. 178–199)** + **DDIA Ch 5 (Replication)**
- **Mon Dec 21:** **Day 13 DSA — Backtracking** (`#78, #40, #46, #79, #131, #51`) + **Alex Xu Ch 13 (Search Autocomplete, pp. 200–219)**
- **Tue Dec 22:** **Day 14 DSA — Greedy + Cyclic Sort** (`#45, #134, #135, #763, #41`) + **Alex Xu Ch 14 (YouTube, pp. 220–243)**
- **Wed Dec 23:** **Day 15 DSA — String Matching & Bits** (`#1392, #686, #137, #260, #371, #338`) + **Alex Xu Ch 15 (Google Drive, pp. 244–263)**
- **Thu Dec 24:** **Day 16 DSA — Mixed Revision Gauntlet #1** (`#128, #394, #862, #1368, #4`) + **Spring Boot / Kafka Deep Dive** (Outbox, Idempotency, DLQs)

### **Block E: Year-End Full Leave War Block (`Fri Dec 25 – Sun Jan 3`: 10 FULL DAYS) — DP Conquest, DDIA, Mocks & Launch**
- **Fri Dec 25:** **Day 17 DSA — 1D & Linear DP** (`#213, #91, #139, #300, #152, #871`) + **DDIA Ch 3 (Storage Engines)**
- **Sat Dec 26:** **Day 18 DSA — Knapsack DP** (`#416, #322, #518, #494, #1049, #279`) + **LLD Machine Coding Drill #1** (`Rate Limiter` clean SOLID Java)
- **Sun Dec 27:** **Day 19 DSA — 2D, String & State/Interval DP** (`#1143, #72, #115, #309, #312, #10`) + **DDIA Ch 7 (Transactions)**
- **Mon Dec 28:** **Day 20 DSA — Bitmask DP** (`#847, #698`) + **Mock Interview #1** (2 timed 45-min random DSA + 1 full 45-min System Design Mock) + **DDIA Ch 8–9 (Distributed Trouble & Consensus)**
- **Tue Dec 29:** **Mock Interview #2** (2 timed random DSA + 1 System Design Mock) + **Resume & War-Story Polishing** (Schwab `3.8s → 85ms`, AWS Bedrock/MCP, Go `Friday`)
- **Wed Dec 30:** **Weak-Pattern Patching** (redo any missed Hards) + **LLD Machine Coding Drill #2** (`Parking Lot` / `Splitwise` concurrency-safe Java)
- **Thu Dec 31 – Fri Jan 1:** **Target Company Shortlist + First Batch of Warm Referrals & Applications** (NCR/Bengaluru/Remote product roles + Mercor) + **1 Mixed Blind DSA + 1 SD Drill/day**
- **Sat Jan 2 – Sun Jan 3:** **Kick Off Systems Build Stage 1 (`Mini-Redis` RESP + Event Loop)** from [Systems_Infrastructure_Build_Roadmap.md](file:///Users/sagargupta/Desktop/StudyMaterial/Systems_Infrastructure_Build_Roadmap.md) + **Jan Interview Prep Check**

---

## 4. From Jan 4 Onwards (Maintenance Mode — Zero Burnout)

Once **Jan 3** closes:
- **Daily DSA (45–60 min):** **2 completely random problems** (blind topic, mixed Medium/Hard) — keeps every pattern sharp without frying your brain.
- **Every 2 Days (45 min):** **1 System Design / Concurrency / LLD mock or DDIA review** + **active interviews**.
- **Weekends (`Sat/Sun`):** **Systems Build Roadmap** (`Mini-Redis` → `Mini-Kafka` → `Mini-RocksDB`) + `ohubs`.
