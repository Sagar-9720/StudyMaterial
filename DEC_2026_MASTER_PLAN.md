# Master Battle Plan: Nov 26 – Dec 31, 2026

**Mission:** Switch from **Mphasis** to a Tier-1 Product / FinTech / FAANG / High-Pay Remote SDE-2 role, while executing **Qlair (DSM-Firmenich MDM)** Discovery cleanly from December.
**Parked Until Qlair/Switch Cashflow Arrives:** OHubs startup (stay parked on Oracle boot volume until ready for AWS Lightsail), Mercor, Alignerr, Friday/Jarvis, FavShoes, UndercoverGame.

---

## Daily Operating Rhythm
* **Office / Daytime:** System Design reading/recall + Data Engineering concepts + LinkedIn referral outreach (15 mins).
* **Protected Block (8:00–10:00 PM):** Family & dinner — zero study.
* **Night Deep Focus (10:00 PM+):** Timed DSA coding (2+ problems/day from Nov 30 onward, 35-min cap each) + Blank-Page System Design / LLD + Hands-on Data Engineering labs.

---

## Phase 0: The 4-Day Full-Coverage Sprint (Nov 26 – Nov 29)
*Goal: Cover all core DSA patterns, recall core System Design, and finish the 4-phase Data Engineering ramp before December & Monday applications start.*

| Date (Day) | DSA (All Topics — Rapid Pattern Blitz) | System Design / LLD (Recall & Drills) | Data Engineering / Qlair-DSM (45–60m) | Job Switch / Company Prep |
| :--- | :--- | :--- | :--- | :--- |
| **Nov 26 (Thu)** | **Arrays, Hashing, Two Pointers, Sliding Window, Binary Search:** *Group Anagrams, Top K Frequent, 3Sum, Longest Substring Without Repeating Characters, Search in Rotated Sorted Array* | **Scaling Fundamentals + Caching:** CDN, Redis eviction, Write-Through/Back, **Consistent Hashing** (Alex Xu Vol 1 Ch 5–6) | **Phase 1 (TODAY):** Spark Driver/Executor/Shuffles, Delta Lake (`_delta_log`, ACID, Time Travel), Medallion, Unity Catalog, Delta Sharing | Freeze all side hustles (`Mercor/Alignerr/OHubs`); audit [Sagar_Gupta_Resume_v2.tex](file:///Users/sagargupta/Desktop/StudyMaterial/Sagar_Gupta_Resume_v2.tex) |
| **Nov 27 (Fri)** *(Call @ 4:30 PM)* | **Linked List, Stack, Monotonic Stack, Trees, Tries:** *Reverse Nodes in k-Group, LRU Cache, Daily Temperatures, LCA of Binary Tree, Implement Trie* | **Queues & Rate Limiting:** Kafka internals + **Design a Rate Limiter** (Token Bucket / Sliding Window Log — 35m blank-page redraw) | **Phase 2:** SAP (`KNA1`, `KNVV`, `KNB1`, `ADRC`, `KUNNR`), Theobald CDC vs. BAPI write-back, Coexistence, `id_registry`/`xref`/`id_alias` + **4:30 PM Call** | Compile resume PDF; draft 2-line LinkedIn referral DM (highlighting Charles Schwab + Go + 800+ CP) |
| **Nov 28 (Sat)** | **Graphs, Heaps, Intervals, Backtracking:** *Number of Islands, Course Schedule, Network Delay Time (Dijkstra), Merge Intervals, Find Median from Data Stream* | **DDIA Core + FinTech Design:** Replication, Partitioning, Saga/2PC + **Payment System & Digital Wallet** (ties directly to Schwab/Razorpay) | **Phase 3:** Blocking keys, Exact SQL vs Fuzzy matching, **Splink** (Fellegi-Sunter weights), Survivorship + **Lab: Run local Splink on messy customer CSV** | Update Naukri, Instahyre, Wellfound, LinkedIn headline (`SDE-2 \| Java, Go, Distributed Systems, GenAI`) |
| **Nov 29 (Sun)** | **DP (1D, 2D, Knapsack, Subsequences), Greedy, Bits:** *House Robber, Coin Change, Longest Increasing Subsequence, Edit Distance, Partition Equal Subset Sum* | **Storage & Observability:** **S3 Object Storage** + **Metrics Monitoring (Prometheus/Grafana)** + 6 STAR behavioral stories | **Phase 4:** Count/Key (`HAVING COUNT <> 1`) & SHA-256 Hash Reconciliation, Shadow Diff, Idempotent Write-Back, 4R Register + **Lab: Local Reconciliation script** | Build tracker in `daily_progress_tracker.md`; queue first 10 referrals/apps for Monday |

---

## Week 1: Nov 30 – Dec 06 (Warm-Up Wave & Daily 2-DSA Rhythm Begins)

| Date (Day) | DSA (2+ Timed Problems/Day) | System Design / LLD | Data Engineering / Qlair-DSM (45m) | Companies to Apply / Outreach |
| :--- | :--- | :--- | :--- | :--- |
| **Nov 30 (Mon)** | **Arrays & Hashing:** *Subarray Sum Equals K* (M), *Longest Consecutive Sequence* (M) | **URL Shortener + Unique ID Generator (Snowflake)** — 30m blank-page drill | **Setup Local Lakehouse Lab:** Create `mdm-de-lab` venv (`duckdb`, `deltalake`), write & inspect `_delta_log/*.json` | **Razorpay, Cashfree** (FinTech Java/Spring) + **5 Wellfound Remote Startups** |
| **Dec 01 (Tue)** | **Two Pointers:** *Container With Most Water* (M), *Trapping Rain Water* (H) | **LLD Coding (Java/Go):** Design Thread-Safe **Token Bucket Rate Limiter** from scratch | **DSM Discovery Prep:** Practice Python XML/JSON metadata parser structure for 837 Informatica objects | **Postman, BrowserStack** (SaaS / API / Go / Java) |
| **Dec 02 (Wed)** | **Sliding Window:** *Minimum Window Substring* (H), *Sliding Window Maximum* (H) | **Stock Exchange** (Alex Xu Vol 2 Ch 13) — matching engine, sequencer, low latency *(Charles Schwab match!)* | **Bronze Layer Practice:** Simulate `bronze.sap_kna1` ingestion + CDC `_ingest_ts` & `_op` metadata columns | **Groww, Zerodha / Dhan** (Capital Markets — direct domain hit!) |
| **Dec 03 (Thu)** | **Binary Search:** *Median of Two Sorted Arrays* (H), *Koko Eating Bananas* (M) | **DDIA Recall:** Storage Engines (LSM-Trees vs B-Trees, WAL, SSTables, Compaction) | **Silver Layer & DQ:** Implement Lakeflow-style DQ Expectations (`WARN`, `DROP`, `QUARANTINE`) in Python/SQL | **Meesho, Swiggy** (High-Scale Java/Go Backend) |
| **Dec 04 (Fri)** | **Stack / Monotonic:** *Largest Rectangle in Histogram* (H), *Basic Calculator II* (M) | **Design Notification System** + **LLD: Pub/Sub Message Broker** (maps to your Friday Go project) | **SAP Write-Back Pattern:** Model `mdm.requests`, `mdm.request_events`, and idempotency key state machine | **CRED, Jupiter** (FinTech + Spring Boot/Redis) |
| **Dec 05 (Sat)** | **Linked List:** *Copy List with Random Pointer* (M), *Merge k Sorted Lists* (H) | **Mock #1 (Self-Timed 45m):** Design **Distributed Cache (Redis Cluster)** + Review DDIA Ch 5 | **Hands-On Lab:** Build `mdm.id_registry`, `mdm.xref`, `mdm.id_alias` + implement Merge & 1-Click Unmerge | **Zomato, Zepto** (Real-time logistics/orders) + Follow up Mon–Wed referrals |
| **Dec 06 (Sun)** | **Mistake Log Re-solve:** Re-solve 2 hardest problems missed this week (no peeking) | **Design Proximity Service / Yelp** (Quadtree, Geohash) + **2 STAR Behavioral Stories** | **Weekly DE Consolidation:** Review SAP tables (`KNA1`, `KNVV`, `KNB1`, `ADRC`, `KNBK`, `KNVI`) & Theobald RFC flow | **10 YC / Remote Startups** (Work at a Startup / Wellfound USD/EUR) |

---

## Week 2: Dec 07 – Dec 13 (Tier-1 Product & FinTech Push — Referral-First)

| Date (Day) | DSA (2+ Timed Problems/Day) | System Design / LLD | Data Engineering / Qlair-DSM (45m) | Companies to Apply / Outreach |
| :--- | :--- | :--- | :--- | :--- |
| **Dec 07 (Mon)** | **Trees (DFS/BFS):** *Binary Tree Maximum Path Sum* (H), *Serialize and Deserialize Binary Tree* (H) | **Design Chat System (WhatsApp)** — WebSockets, presence, message sync, fan-out | **PySpark & Joins:** Practice `broadcast` join vs `shuffle hash` join & explain Catalyst Optimizer | **PhonePe, Paytm Money** (High-concurrency Java/Payments) |
| **Dec 08 (Tue)** | **BST & Tries:** *Validate BST* (M), *Word Search II* (H) | **Design Search Autocomplete** (Trie + Top-K caching + data collection) | **Exact Match Rules:** Translate sample Informatica deterministic rules (`tax_id`, normalized postal) into SQL/Spark | **Flipkart, Myntra** (Distributed systems / E-commerce scale) |
| **Dec 09 (Wed)** | **Heaps / Priority Queue:** *Task Scheduler* (M), *Reorganize String* (M) | **LLD Coding:** Design **Splitwise** or **Parking Lot** (clean OOP, Strategy/Factory, concurrency) | **Fuzzy Match & Blocking:** Practice blocking keys (`country + left(name,3)`) + Levenshtein / Jaro-Winkler in SQL/Python | **Atlassian, Freshworks** (Java/Spring + Clean LLD) |
| **Dec 10 (Thu)** | **Graphs (Traversal):** *Clone Graph* (M), *Pacific Atlantic Water Flow* (M) | **DDIA Recall:** Replication (Leader/Follower, Multi-Leader, Leaderless Quorums $W+R>N$, Sloppy Quorums) | **Splink Deep Dive:** Tune $m$ and $u$ probabilities, term-frequency adjustments, and match weights on edge cases | **Intuit, PayPal** (Java + FinTech + AWS + RAG) |
| **Dec 11 (Fri)** | **Graphs (Topo & Union-Find):** *Alien Dictionary* (H), *Accounts Merge* (M — *literally MDM clustering!*) | **Design Uber / Ride-Hailing** (Location tracking, matching, surge, Redis Geo) | **Connected Components Clustering:** Build cluster resolution from matched pairs (Union-Find in Python/PySpark!) | **Uber, Ola Electric / Krutrim** (Go/Java + Geospatial) |
| **Dec 12 (Sat)** | **Graphs (Shortest Path):** *Word Ladder* (H), *Cheapest Flights Within K Stops* (M) | **Mock #2 (Self-Timed 45m):** Design **S3-like Distributed Object Storage** | **Survivorship Engine:** Code attribute-level survivorship (source priority `P24 > P36` + recency + completeness) | **Goldman Sachs, Morgan Stanley** (*Charles Schwab* brokerage match!) |
| **Dec 13 (Sun)** | **Mistake Log Re-solve:** Re-solve 2 hardest Graph/Tree problems missed this week | **DDIA Recall:** Partitioning (Consistent Hashing, Hot Keys, Secondary Indexes) + **2 STAR Stories** | **4R Register Drill:** Practice classifying sample Informatica jobs/taskflows into Retire/Repoint/Rebuild/Retain | **Confluent, Snowflake** (Data/Streaming infra — matches Go broker + Databricks) |

---

## Week 3: Dec 14 – Dec 20 (FAANG / Big Tech & Deep-Tech Wave)

| Date (Day) | DSA (2+ Timed Problems/Day) | System Design / LLD | Data Engineering / Qlair-DSM (45m) | Companies to Apply / Outreach |
| :--- | :--- | :--- | :--- | :--- |
| **Dec 14 (Mon)** | **Backtracking:** *N-Queens* (H), *Word Break II* (H) | **Design Distributed Task Scheduler** (leases, heartbeats, dead-letter, idempotency) | **Shadow Run Architecture:** Active-Writer vs Shadow-Reader routing switch (`mdm.capability_routing`) | **Amazon (SDE-2)** (Java/AWS + prep 4 Amazon LP STAR stories) |
| **Dec 15 (Tue)** | **1D Dynamic Programming:** *Decode Ways* (M), *Word Break* (M) | **Design News Feed / Twitter** (Fan-out on write vs read, celebrity hot-key problem) | **Equivalence Testing:** Code automated Decision Replay comparison (`Informatica decision vs Splink decision`) | **Google (L4 SWE)** (Referral via MNIT/LinkedIn alumni!) |
| **Dec 16 (Wed)** | **2D / Grid DP:** *Unique Paths II* (M), *Longest Increasing Path in a Matrix* (H) | **Design RAG / AI Streaming Gateway** (pgvector, HNSW, SSE streaming, MCP — *your resume differentiator!*) | **Pre-Create Search API:** Design sub-2s lookup API architecture (indexed tokens + FastAPI/Spring + Delta/Serving) | **Microsoft (SDE-2 / L61-62)** (Distributed + GenAI) |
| **Dec 17 (Thu)** | **Knapsack & Subset DP:** *Target Sum* (M), *Coin Change II* (M) | **LLD Coding:** Design **LFU Cache** ($O(1)$ get/put) or **In-Memory File System** | **Reconciliation Part 1:** Write automated 100% Key Reconciliation & orphan/duplicate SQL checks | **Adobe, Oracle (OCI)** (Cloud / Enterprise Java / DB) |
| **Dec 18 (Fri)** | **String / Sequence DP:** *Regular Expression Matching* (H), *Distinct Subsequences* (H) | **DDIA Recall:** Distributed Transactions (2PC, Saga Choreography vs Orchestration, Transactional Outbox) | **Reconciliation Part 2:** Build SHA-256 attribute-level hash reconciliation across simulated SAP & Gold tables | **Salesforce, ServiceNow** (Enterprise Cloud + MDM synergy) |
| **Dec 19 (Sat)** | **Intervals & Greedy:** *Non-overlapping Intervals* (M), *Jump Game II* (M) | **Mock #3 (Self-Timed 45m):** Design **Ad Click Aggregator** (Kafka + Flink/Spark + ClickHouse) | **Delta Sharing & API Facade:** Create open Delta Sharing protocol simulation + REST OAuth2 contract tests | **Visa, Mastercard, Amex** (Payments + FinTech synergy) |
| **Dec 20 (Sun)** | **Mistake Log Re-solve:** Re-solve 2 hardest DP problems from Week 3 | **DDIA Recall:** Consensus (Linearizability, Lamport Clocks, Raft, ZooKeeper/etcd) + **2 STAR Stories** | **Cutover & 60s Rollback:** Walk through Mock 1/2/3 dress rehearsal + replay from `mdm.request_events` | **Deel, Remote, GitLab + 10 Wellfound Batch #2** (Remote USD/EUR) |

---

## Week 4: Dec 21 – Dec 27 (High-Comp AI/Data Targets + Live Interview Loops)

| Date (Day) | DSA (2+ Timed Problems/Day) | System Design / LLD | Data Engineering / Qlair-DSM (45m) | Companies to Apply / Outreach |
| :--- | :--- | :--- | :--- | :--- |
| **Dec 21 (Mon)** | **Design Data Structures:** *Design Twitter* (M), *Time Based Key-Value Store* (M) | **Design Distributed Message Queue (Kafka)** (Partitions, ISR, Consumer Groups, Zero-Copy) | **Lakeflow AUTO CDC & SCD2:** Model `valid_from` / `valid_to` Type-2 Slowly Changing Dimensions in Delta | **Databricks, Rippling** (Data + High-Comp Product) |
| **Dec 22 (Tue)** | **Sliding Window / Deque:** *Shortest Subarray with Sum at Least K* (H), *Max Consecutive Ones III* (M) | **Design Payment Gateway with Idempotency** (Double-entry ledger, idempotency keys, webhooks) | **Unity Catalog Governance:** Row-level security, column masking (`customer_bank`), lineage graphs | **Stripe, Wise** (Global FinTech — Ledgers & Idempotency) |
| **Dec 23 (Wed)** | **Hard Graph / Matrix Mix:** *Swim in Rising Water* (H), *Bus Routes* (H) | **LLD Coding:** Design **Elevator System** or **Multi-threaded Web Crawler** (Java/Go concurrency) | **Automation Ladder (L1–L4):** Map touchless rate (`>75%`) & false-merge rate (`<0.1%`) monitoring queries | **Walmart Global Tech, Target** (High-pay Java/Spring) |
| **Dec 24 (Thu)** | **Tree + Recursion Mix:** *Binary Tree Cameras* (H), *Recover Binary Search Tree* (M) | **Design Google Drive / Dropbox** (Chunking, deduplication, block sync, metadata DB) | **SAP Integration Deep Check:** Contrast BAPI synchronous calls vs asynchronous IDocs (`KNA1`/`KNVV` error queues) | **Rubrik, Cohesity, Nutanix** (Systems / Go / Storage) |
| **Dec 25 (Fri)** *(Light Consolidation)* | **Bit Manipulation & Math:** *Single Number III* (M), *Reverse Integer / Pow(x,n)* (M) | **Light Review:** Flashcards on DB Indexing (Covering, GIN, B-Tree — matches your resume!) | **Rest / Buffer:** Review your `mdm-de-lab` notes & scripts | **Follow-up Day:** Send polite referral/recruiter bumps for Dec 1–15 apps |
| **Dec 26 (Sat)** | **Full Timed DSA Mock #1 (75m):** 2 unseen Medium/Hard problems back-to-back | **Mock #4 (Self-Timed 45m):** Design **Ticketmaster / Flash Sale Inventory** (pessimistic vs Redis lock) | **End-to-End Dry Run:** Execute Lab 1 $\rightarrow$ Lab 4 locally cleanly from scratch | **Dream11, MPL / Games24x7** (High-concurrency Go/Java/Redis) |
| **Dec 27 (Sun)** | **Mistake Log Audit:** Re-solve top 3 weakest problems across all patterns | **Full Behavioral Mock:** Speak all 6 STAR stories aloud + Mphasis/Schwab deep-dive grill | **DSM Readiness Check:** Compile clean architectural Q&A notes for Jan Discovery kickoff | **LinkedIn, Booking.com + Follow-ups** (Check pending recruiter screens) |

---

## Week 5: Dec 28 – Dec 31 (Year-End Peak & 2027 Offer Pipeline Lock)

| Date (Day) | DSA (2+ Timed Problems/Day) | System Design / LLD | Data Engineering / Qlair-DSM (45m) | Companies to Apply / Outreach |
| :--- | :--- | :--- | :--- | :--- |
| **Dec 28 (Mon)** | **Hard Mixed Set (Arrays + Heap):** *Minimum Cost to Hire K Workers* (H), *IPO* (H) | **Design Distributed Web Crawler** (Politeness, DNS cache, bloom filter deduplication) | **Performance Tuning:** Delta Lake Z-Ordering / Liquid Clustering, Small File Compaction (`OPTIMIZE`, `VACUUM`) | **JP Morgan Chase, D.E. Shaw / Arcesium** (*Charles Schwab* trading match!) |
| **Dec 29 (Tue)** | **Hard Mixed Set (DP + Graph):** *Burst Balloons* (H), *Minimum Cost to Make at Least One Valid Path* (H) | **LLD Coding:** Design **Concurrent Order Matching Engine** or **Connection Pool** | **Incident & Runbook Prep:** Draft failure recovery playbook for failed BAPI write-back or skewed Spark shuffle | **Cisco, Broadcom, Arista** (Systems / Java / Go) |
| **Dec 30 (Wed)** | **Full Timed DSA Mock #2 (75m):** 2 unseen Medium/Hard problems back-to-back | **Mock #5 (Self-Timed 45m):** Design **Real-time Leaderboard + Fraud Detection Pipeline** | **Qlair Discovery Checklist:** Finalize questions & parser scripts ready for January Discovery | **10 Direct Founder Emails (Fresh YC Startups)** + Clean CRM tracker |
| **Dec 31 (Thu)** *(New Year's Eve)* | **Year-End Consolidation:** 2 confidence-booster Mediums + clear Mistake Log | **Final Review:** Re-read your 1-page SD Cheat Sheet & Star Stories | **DE Lock-in:** Tag & freeze `mdm-de-lab` repo for Qlair execution | **2027 Launch Audit:** Review active interview loops; check cashflow readiness for OHubs AWS Lightsail |

---

## Rules of Engagement (Non-Negotiable)
1. **35-Minute DSA Cap:** Never stare at a problem for 2 hours. After 35 minutes, study the optimal solution, code it cleanly from memory, and log the trigger pattern in your mistake log.
2. **Referrals > Cold Applying (Tier-1):** For Google, Amazon, Microsoft, Uber, Atlassian, Goldman, Stripe, Databricks, **never cold-apply without messaging 2–3 engineers on LinkedIn first** with a 2-line pitch citing: *MNIT Jaipur + CodeChef Top 0.24% + Charles Schwab / thinkorswim Java/Spring/GenAI latency optimization*.
3. **Zero Scope Creep:** Do NOT touch OHubs, Friday/Jarvis, Mercor, or Alignerr until this sprint + Qlair kickoff + interview pipeline are rolling smoothly.
