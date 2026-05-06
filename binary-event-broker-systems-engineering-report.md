# Becoming a Top 1% Systems Engineer via a Binary Event Broker Project

## Overview

This report expands the 7‑week Binary Event Broker project into a deep technical roadmap covering networking, binary protocol design, concurrency, memory management, GC tuning, performance measurement, and multi‑language implementation in Java, Go, and Rust.[^1][^2]
It connects each concept to real‑world low‑latency trading systems and highlights tools, pitfalls, interview angles, and career positioning for systems engineering roles at trading and big‑tech firms.[^3][^4]

## TCP/IP Fundamentals for Low Latency

TCP’s 3‑way handshake (SYN → SYN‑ACK → ACK) establishes a reliable, ordered byte stream and negotiates parameters like MSS and window scaling before any application data flows.[^5][^6]
For low‑latency systems, the handshake round trip and TCP slow start are part of the fixed connection‑setup cost, so long‑lived connections, connection pooling, or kernel‑bypass stacks are preferred over per‑request connects.[^7][^1]

TCP flow and congestion control regulate throughput via the congestion window (cwnd) and receive window (rwnd), which collectively bound the amount of in‑flight, unacknowledged data.[^8][^1]
If the window is too small relative to RTT and bandwidth, the sender must pause to wait for ACKs, causing under‑utilization and throughput collapse even if CPU is idle.[^1]

Blocking sockets suspend the calling thread on accept, read, and write until progress can be made, which simplifies code but can waste threads at high connection counts.[^9]
Non‑blocking and async I/O avoid parking threads on I/O by returning immediately with partial results and relying on readiness notifications or async/await, enabling a smaller number of threads to handle many connections concurrently.[^10][^11]

Disabling Nagle’s algorithm via TCP_NODELAY trades packet aggregation for reduced latency by sending small messages immediately instead of waiting to coalesce them, which is usually preferred in trading and event‑driven systems that value latency over bandwidth efficiency.[^3][^1]

## Latency Percentiles and Why p99 Matters

Latency in production systems is a distribution, not a single number, and profits in high‑frequency trading are determined by the slow tail (p99, p99.9), not the median.[^12][^13]
Average latency can look excellent while p99.9 is an order of magnitude worse, meaning a small fraction of requests experience pathological slowdowns that miss arbitrage windows or get adversely selected in markets.[^14][^12]

Tail latency is measured with percentiles: p50 (median), p95, p99, p99.9, etc., where p99 is the value under which 99% of requests complete.[^12]
HFT systems often track and optimize at least p99 and p99.9 in microseconds, because a few outliers can dominate P&L even if the average is low.[^15][^16]

Practical measurement uses histograms in code (HdrHistogram‑style), latency‑aware load generators, and profiling tools that can correlate slow requests with code paths and GC pauses.[^17][^18]
A useful rule of thumb when analyzing changes to the broker is to treat improvements that only affect the median as cosmetic, and prioritize changes that tighten p99 and p99.9 under peak load.

## Java Concurrency Primitives and Models

Java exposes several concurrency primitives: intrinsic monitors via synchronized, explicit locks via ReentrantLock, and lock‑free atomics such as AtomicInteger and AtomicLong.[^19][^20]
Synchronized is simple and integrates deeply with the JVM, allowing the JIT to optimize monitor usage, but it can suffer under high contention and may pin virtual threads when guarding blocking I/O.[^21][^22]

ReentrantLock is implemented in java.util.concurrent.locks and provides richer features such as tryLock, timed lock attempts, interruptible lock acquisition, and explicit fairness policies, at the cost of more verbose code and manual unlock responsibility.[^20][^19]
Benchmarks show that under many‑thread contention, ReentrantLock can outperform synchronized and provide more predictable behavior, while atomics can be significantly faster than both for simple counters and ring‑buffer indices.[^19][^21]

Atomics like AtomicInteger provide lock‑free read‑modify‑write semantics using CAS instructions, making them ideal for implementing lock‑free queues and ring buffers where contention is expected to be high and critical sections are small.[^23][^24]
However, lock‑free algorithms are difficult to reason about; they can suffer from the ABA problem and subtle memory‑ordering bugs if not carefully designed.[^25][^24]

Modern Java also introduces virtual threads, which behave similarly to Go goroutines in being user‑space scheduled and cheaper than traditional OS threads, but the binary broker project can be completed effectively with classic threads while focusing on correctness and profiling first.[^26][^27]

## Binary Protocol and Serialization Design

Binary protocols treat the TCP stream as an unstructured sequence of bytes and define their own framing and field encoding on top, which is much more efficient than text protocols like JSON because it avoids parsing overhead and string allocations.[^28][^29]
The dominant framing strategy in modern binary protocols is length‑prefixing: prefix each message with a fixed‑size integer (often 4 bytes, big‑endian) describing payload length, then read exactly that many bytes for the message.[^29][^28]

For network transport, big‑endian (“network byte order”) is conventional, so multi‑byte fields (lengths, prices, timestamps) should be encoded consistently using big‑endian operations.[^28][^29]
Alternatives like delimiter‑based framing or fixed‑size records can work in niche cases but are fragile or inflexible once message schemas evolve.[^29]

In the broker’s EventSerializer, practical design choices include: using primitive types instead of boxed types, avoiding per‑message object allocation by reusing buffers, and ensuring that deserialization never trusts unvalidated lengths, to prevent buffer overflows or memory exhaustion.[^28][^3]
This mirrors how exchange market‑data feeds (e.g., ITCH) use compact fixed‑width binary fields for orders, trades, and quotes to minimize bandwidth and parsing overhead.[^30][^3]

## Java Profiling, Flame Graphs, and Bottlenecks

Async‑profiler is a low‑overhead sampling profiler for Java that can capture CPU time, heap allocations, lock contention, and even native frames, producing interactive flame graphs for offline analysis.[^17]
It avoids safepoint bias, making it suitable for production‑like low‑latency workloads where traditional profilers distort timing by stopping the world too often.[^18][^17]

A typical workflow is to run the broker under a benchmark load and invoke async‑profiler for a fixed duration, then open the generated flamegraph.html to see where time is actually spent (e.g., ReentrantLock hotspots, allocation churn, serialization).[^18][^17]
For GC analysis, GC log parsers like GCeasy complement async‑profiler by visualizing pause distributions, allocation pressure, and concurrent cycle behavior.[^31][^32]

Java Flight Recorder (JFR) can also be used to capture low‑level JVM events, including allocation sites, thread scheduling, and I/O, but async‑profiler’s focused flame graphs are generally more actionable during iterative micro‑optimization.[^17][^18]
Across all tools, the guiding principle is to let measurements reveal bottlenecks instead of guessing—every optimization in the project should be justified by profiler evidence before and after the change.[^31][^18]

## Ring Buffers and Zero‑Allocation Data Structures

Ring buffers (circular buffers) store elements in a fixed‑size array with head and tail indices that wrap around modulo the capacity, providing O(1) enqueue/dequeue without allocation once initialized.[^2][^33]
They are fundamental to low‑latency systems because they allow pre‑allocation of all storage, avoid cache‑unfriendly linked structures, and map naturally to producer‑consumer workloads.[^34][^24]

LMAX Disruptor popularized the use of single‑producer or multi‑producer ring buffers with sequence numbers to avoid locks and bounds checks, enabling extremely high throughput in financial exchanges.[^33][^2]
The Disruptor pre‑allocates event objects, uses a power‑of‑two buffer size for efficient masking instead of modulo, and coordinates producers/consumers via atomic sequences rather than locks.[^33][^34]

Lock‑free ring buffers use CAS on head/tail indices or per‑slot metadata to avoid global locks, but multi‑producer‑multi‑consumer (MPMC) variants require careful handling of ABA and false sharing.[^35][^25]
For the project’s LockFreeRingBuffer, starting with a single‑producer/single‑consumer or single‑writer design reduces complexity while still demonstrating the performance benefits of atomics over ReentrantLock.[^24][^35]

## Garbage Collection Tuning and Memory Management

Classic Java GCs like Parallel and G1 introduce stop‑the‑world pauses that can reach tens of milliseconds on large heaps, which is unacceptable for HFT‑style workloads targeting sub‑millisecond p99 latency.[^36][^31]
Modern concurrent GCs such as ZGC and Shenandoah perform most work concurrently with application threads, reducing pause times into the sub‑10ms or even sub‑millisecond range, at the cost of some CPU overhead.[^32][^36]

ZGC uses colored pointers and load barriers to relocate objects concurrently while keeping pause times largely independent of heap size, making it suitable for ultra‑low‑latency trading systems that still need large heaps.[^36][^32]
Shenandoah uses Brooks pointers and concurrent evacuation, offering low pauses and a slightly different balance of throughput versus latency, often attractive for mixed workloads.[^36][^31]

Even with advanced GC, the best way to control latency is to minimize allocation and promotion in the hot path: pre‑allocate rings and event objects, reuse buffers, and avoid per‑message boxed objects or collections.[^34][^33]
This is why the project’s Week 3 introduces EventPool and zero‑allocation ring buffers—to keep GC activity off the critical path and make latency distribution dominated by real work instead of runtime housekeeping.[^24][^3]

## Persistence and Sequential Disk Writes

Persistence in a high‑throughput broker is usually implemented via append‑only logging: sequentially writing events to a file or log segment before acknowledging them, enabling crash recovery without random I/O.[^37][^38]
Write‑ahead logging (WAL) records changes in a sequential log before they are applied to on‑disk data structures, drastically reducing the cost of each commit compared to scattered random writes.[^39][^37]

Because modern storage, especially spinning disks, performs sequential writes orders of magnitude faster than random ones, batching events into append‑only segments maximizes throughput and keeps latency more predictable.[^37]
Databases and messaging systems often treat the log as a circular buffer with checkpointing: once data up to a certain position is flushed to its final form, older log segments can be truncated or reused.[^39][^37]

In the broker’s PersistenceLayer, this translates to: a single dedicated I/O thread performing fsync‑aware append, optional batching of multiple events per disk write, and clear crash‑recovery logic that replays the log into memory on startup.[^37]
The key design trade‑off is between durability latency (fsync on every message vs batched fsync) and throughput; trading systems often rely on replication and redundancy to avoid per‑message fsync in the absolute hot path.[^38][^3]

## Go Concurrency Model and Broker Port

Go’s concurrency model centers on goroutines and channels: goroutines are lightweight user‑space threads managed by an M:N scheduler that multiplexes them over OS threads.[^27][^26]
A goroutine typically starts with a small stack (on the order of kilobytes) that grows dynamically, allowing millions of concurrent goroutines where the equivalent number of OS threads would be infeasible.[^26][^27]

Channels provide typed, synchronized communication between goroutines and encourage “share memory by communicating” rather than manual locking, which avoids many traditional race conditions and visibility issues.[^26]
In a TCP server, the idiomatic pattern is to accept connections in a loop and spawn a goroutine per connection, using channels or worker pools if back‑pressure or bounded concurrency is required.[^40][^41]

Go’s net package provides a straightforward TCP API, and well‑tuned Go TCP servers have been shown to handle 100K+ requests per second on modern hardware for simple protocols, making it a strong candidate for the broker port.[^41][^40]
For the project, the Go broker re‑implements the same binary framing and ring‑buffer logic, but uses goroutines and channels instead of explicit locks, illustrating the trade‑offs in simplicity and performance compared to Java threads.[^41][^26]

## Rust Ownership, Concurrency, and Broker Port

Rust enforces memory safety and prevents data races at compile time via its ownership and borrowing rules: at most one mutable reference or multiple immutable references can exist at a time.[^42][^43]
Code that attempts to mutate a value while a mutable borrow or conflicting reference is live fails to compile, eliminating an entire class of concurrency bugs that are only detectable at runtime in Java or Go.[^43][^42]

For networking, Rust’s async ecosystem (Tokio, async‑std, etc.) provides async/await‑based runtimes that can handle tens of thousands of connections with low resource usage and high throughput.[^11][^10]
Benchmarks show that Tokio‑based servers can manage 10,000+ concurrent connections with low p95 latency using a single async runtime, taking advantage of Rust’s zero‑cost abstractions.[^11]

Rust’s lack of GC and ability to use stack allocation and arena allocators in hot paths enables highly predictable latency, especially when combined with zero‑copy patterns like operating directly on byte slices without intermediate allocations.[^42][^11]
Where necessary, unsafe blocks allow bypassing some safety checks for extreme performance, but idiomatic designs keep unsafe localized and well‑reviewed.[^42]

## Real‑World Trading System Applications

Modern high‑frequency trading architectures use custom binary protocols over multicast and TCP, kernel‑bypass NICs, and aggressively optimized software stacks to achieve microsecond‑level latencies.[^7][^3]
Market‑data feed handlers parse raw binary streams into normalized events, which are then fed through in‑memory order books and strategy engines built around ring buffers and lock‑free queues.[^24][^3]

Low‑latency trading systems often co‑locate servers in exchange data centers, minimize network hops, and use direct cross‑connects to exchanges to reduce propagation delay.[^3][^7]
Within the process, they use pre‑allocated structures, pinned threads, NUMA‑aware memory placement, and careful GC or non‑GC languages to control tail latency.[^32][^3]

The broker project approximates a key building block of such systems: a high‑throughput, low‑latency event bus that moves orders and quotes between components with predictable latency and strong back‑pressure behavior.[^2][^33]
Understanding and implementing it across Java, Go, and Rust creates a strong mental model that transfers directly to HFT architectures and low‑latency product systems.

## Tools and Libraries Used in Production

In the Java ecosystem, the LMAX Disruptor is the canonical high‑performance inter‑thread messaging library, built around a pre‑allocated ring buffer and sequence‑based coordination.[^2][^33]
It is widely used in trading and exchange systems to move events between threads at extremely low latency, replacing BlockingQueue in critical paths.[^33][^34]

Beyond Disruptor, Java low‑latency stacks commonly rely on:
- Netty for high‑throughput networking and custom protocols.
- Agrona and Chronicle Queue for off‑heap, low‑GC data structures and logging.
- Async‑profiler and JFR for profiling and GC analysis.
These libraries align closely with the project’s focus on binary protocols, pre‑allocation, and profiling.[^18][^17]

In Go, high‑performance services are built using the standard net package, plus libraries like fasthttp or custom protocol handlers optimized for low allocations and efficient buffer reuse.[^40][^41]
In Rust, Tokio, Hyper, and Rustls form the core of many production‑grade services that demand both safety and high throughput, especially when paired with careful benchmarking and profiling.[^10][^11]

## Common Pitfalls and How to Avoid Them

Many low‑latency systems suffer from hidden allocations in hot paths, such as per‑message String creation, boxing of primitives, or use of general‑purpose collections instead of arrays.[^34][^36]
These allocations lead to GC pressure, promotion into old generations, and tail‑latency spikes when GC cycles trigger under load.[^32][^36]

Another common pitfall is lock contention on a single shared queue or mutex, which causes threads to serialize and waste CPU cycles, especially when the critical section performs I/O or blocking operations.[^19][^24]
Lock‑free does not automatically mean faster; poorly designed lock‑free structures can spin aggressively, increasing CPU usage and cache contention without improving throughput.[^25][^24]

On the networking side, not handling partial reads/writes correctly in TCP code leads to protocol desynchronization, message corruption, or deadlocks when endpoints disagree on framing.[^29][^28]
Improper back‑pressure (e.g., unbounded queues, no flow control) can cause producer threads to overwhelm consumers and blow up memory, or cause kernel send buffers to fill, introducing unpredictable queuing delays.[^1][^11]

GC tuning pitfalls include assuming that switching to ZGC or Shenandoah alone fixes latency without changing allocation behavior, or misinterpreting GC logs that show concurrent work as pauses.[^31][^36]
In all cases, careful measurement, load testing, and flame‑graph analysis are essential to validate that each change improves p99 behavior.

## Interview Questions and How to Answer

Interviews for systems and low‑latency roles often probe understanding of TCP internals, concurrency primitives, GC trade‑offs, and performance measurement.[^44][^3]
Typical questions include:
- Explain the TCP 3‑way handshake and how flow control works.
- Why is p99 more important than average latency in trading systems?
- Compare synchronized, ReentrantLock, and AtomicInteger.
- How would you design a binary protocol over TCP?
- What causes GC pauses and how can you reduce them in Java?

Strong answers combine conceptual explanations with concrete examples: e.g., describing how the broker initially used a ReentrantLock‑protected queue, how profiling exposed lock contention, and how introducing a lock‑free ring buffer and pre‑allocation improved throughput and p99 latency.[^19][^33]
For multi‑language questions, emphasize the differences between Java threads, Go goroutines, and Rust ownership in terms of scheduling, memory usage, and data‑race prevention.[^43][^26]

Behavioral and systems‑design rounds may ask you to sketch an event bus or market‑data pipeline; tying your design back to ring buffers, binary framing, and tail‑latency metrics shows depth beyond typical CRUD experience.[^2][^3]

## Discussing the Project with Recruiters and Interviewers

When presenting this project, frame it as a production‑oriented systems engineering effort rather than a toy side project.[^4][^3]
Highlight the progression: baseline Java broker → lock‑free, GC‑tuned Java broker → Go port using goroutines/channels → Rust port using ownership/async, with benchmarks at each stage.

Quantify outcomes on your resume, for example: “Designed and implemented a binary TCP event broker handling 150K+ messages/sec with sub‑millisecond p99 latency via lock‑free ring buffers, object pooling, and GC tuning in Java; ported to Go and Rust for comparative analysis.”[^41][^36]
Explain how you used async‑profiler, flame graphs, and GC log analysis to identify and remove bottlenecks instead of guessing, and how this mirrors practices in HFT and infrastructure teams.[^17][^31]

Tailor your pitch to the company: for a trading firm, emphasize low‑latency metrics, binary protocols, and understanding of market‑data style workloads; for big tech, focus on scalability, correctness, and robust monitoring and persistence.[^4][^3]

## Next Steps After Mastering the Broker

After completing the broker, natural extensions include: implementing back‑pressure and flow control (e.g., bounded subscriber queues, credit‑based protocols), adding multi‑topic routing, or exploring multicast/UDP for market‑data‑like fan‑out.[^30][^3]
You could also integrate hardware‑timestamped messages or experiment with kernel‑bypass frameworks to reduce network stack overhead.[^7]

On the language side, deeper dives into Rust’s async ecosystem (Tokio, Hyper) and Go’s profiling tools (pprof, trace) will solidify performance‑engineering skills beyond the initial implementations.[^10][^11]
Studying production message buses and logs (Kafka internals, Chronicle Queue, Aeron) will provide more patterns around binary protocol evolution, log‑structured storage, and replication.[^33][^37]

Finally, expanding into observability (high‑cardinality metrics, tracing, structured logging) and reliability (replayable logs, failover, chaos testing) rounds out the picture of a systems engineer who can build and operate critical infrastructure.[^37][^31]

## Companies Hiring for These Skills

Quant firms and market‑makers such as Citadel, Jane Street, and Optiver recruit engineers with expertise in low‑latency networking, C++/Rust/Java performance, and systems design.[^44][^3]
Their roles span low‑latency execution systems, market‑data engineering, and core infrastructure, all of which rely on the same principles practiced in the broker project.[^4][^44]

Large tech companies (Google, Meta, etc.) also hire performance and infrastructure engineers to work on storage engines, RPC stacks, schedulers, and large‑scale services where tail latency and efficiency matter.[^36][^31]
Job descriptions for these roles frequently call out deep understanding of OS internals, networking, concurrency, and profiling, aligning well with the knowledge gained from the 7‑week project.[^44][^4]

---

## References

1. [Building Blocks of TCP - High Performance Browser Networking](https://hpbn.co/building-blocks-of-tcp/) - TCP flow and congestion control regulate throughput of all connections. TCP throughput is regulated ...

2. [Advanced Techniques](https://lmax-exchange.github.io/disruptor/user-guide/index.html)

3. [The Architecture of High-Frequency Trading Systems - Onepagecode](https://onepagecode.substack.com/p/unpacking-the-lightning-speed-the) - This article dives deep into the actual architecture behind these lightning-fast systems, exploring ...

4. [Systems Engineer - Optiver](https://optiver.com/working-at-optiver/career-opportunities/8309222002/) - Architecting, building, and maintaining systems that drive efficiency and support Optiver's evolving...

5. [TCP 3-Way Handshake Process - GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/tcp-3-way-handshake-process/) - The TCP 3-Way Handshake is a process used by the Transmission Control Protocol (TCP) to establish a ...

6. [TCP 3-Way Handshake: SYN, SYN-ACK, ACK Explained](https://blog.cloudmylab.com/tcp-ip-3-way-handshake) - Step-by-step breakdown of the TCP 3-way handshake. We cover SYN, SYN-ACK, ACK sequence, connection t...

7. [Inside a Real High-Frequency Trading System | HFT Architecture](https://www.youtube.com/watch?v=iwRaNYa8yTw) - ... event-driven pipelines ✓ Nanosecond-precision timestamping ✓ FPGA ... Inside a Real High-Frequen...

8. [[PDF] TCP connection establishment (3-way handshake): • X, Y are ...](https://www.cs.purdue.edu/homes/park/cs422-internet-3-11s.pdf) - How to let sender know of change in receiver window size after AdvertisedWindow becomes 0? • trigger...

9. [Blocking Sockets - Concurrency Deep Dives](https://concurrencydeepdives.com/blocking-sockets/) - Blocking sockets will block the calling thread when 1) accepting connections, and 2) reading data fr...

10. [Tutorial | Tokio - An asynchronous Rust runtime](https://tokio.rs/tokio/tutorial) - Tokio is a runtime for writing reliable asynchronous applications with Rust. It provides async I/O, ...

11. [Network Programming in Rust with Tokio - Dasroot!](https://dasroot.net/posts/2026/02/network-programming-rust-tokio/) - Learn network programming in Rust with practical examples for TCP servers, async networking using To...

12. [Average vs Tail Latency (P99) in Trading Systems](https://www.linkedin.com/pulse/average-vs-tail-latency-p99-trading-systems-kushagra-vardhan-lk8cc) - While building HyperTradeX a C++ backtesting engine for Binance market data, I ran into a performanc...

13. [P99 and P99.9 Latency in HFT: Why Tail Behavior, Not Average ...](https://www.linkedin.com/pulse/p99-p999-latency-hft-why-tail-behavior-average-speed-omid-ardestani-oejpc) - In high-frequency trading, latency is not a single number. It is a distribution, and profits live or...

14. [Why P99.9 matters more than average in HFT | Jesús Flores](https://www.linkedin.com/posts/jesusfloressanjose_tail-latency-why-p999-matters-more-than-activity-7366738803237072896-pDiK) - Just published a deep dive into tail latency optimization for high-frequency trading systems. Why th...

15. [Use Cases Where P99 Latency...](https://aerospike.com/blog/what-is-p99-latency/) - Learn what p99 latency means, why the 99th percentile matters for system performance, and how to red...

16. [What Is P99 Latency? Understanding the 99th ... - Aerospike](https://aerospike.com/blog/what-is-p99-latency) - Learn what p99 latency means, why the 99th percentile matters for system performance, and how to red...

17. [async-profiler/async-profiler: Sampling CPU and HEAP ...](https://github.com/async-profiler/async-profiler) - Sampling CPU and HEAP profiler for Java featuring AsyncGetCallTrace + perf_events - async-profiler/a...

18. [Generate Java flame graphs using async-profiler - Arm Learning Paths](https://learn.arm.com/learning-paths/servers-and-cloud-computing/java-perf-flamegraph/2_async-profiler/) - This is an introductory topic for developers who want to analyze the performance of Java application...

19. [Synchronized vs Lock performance - Vanilla Java](http://blog.vanillajava.blog/2011/07/synchronized-vs-lock-performance.html) - Synchronized is best for a small number of threads accessing a lock (<4) and Lock may be best for a ...

20. [Java Locking Mechanisms Synchronized Vs Reentrantlock Compared](https://ecweb.ecer.com/topic/en/detail-271342-java_locking_mechanisms_synchronized_vs_reentrantlock_compared.html) - This article provides an in-depth comparison of Synchronized and ReentrantLock, two major locking me...

21. [Comparison of Synchronized and ReentrantLock performance in Java](https://www.reddit.com/r/java/comments/1gmeeny/comparison_of_synchronized_and_reentrantlock/) - When contention is low, synchronized is much better than any other lock. When contention rises, use ...

22. [Why use a ReentrantLock if one can use synchronized(this)?](https://stackoverflow.com/questions/11821801/why-use-a-reentrantlock-if-one-can-use-synchronizedthis) - I'm trying to understand what makes the lock in concurrency so important if one can use synchronized...

23. [In Java what is the performance of AtomicInteger compareAndSet() versus synchronized keyword?](https://stackoverflow.com/questions/3556283/in-java-what-is-the-performance-of-atomicinteger-compareandset-versus-synchron) - I was implementing a FIFO queue of requests instances (preallocated request objects for speed) and s...

24. [Inter-Thread Communication using Lock-Free Algorithms](https://hpcquantlib.wordpress.com/2012/05/18/inter-thread-communication-using-lock-free-algorithms/) - The supporting pre- and post-processing is running as a multi threaded application using lock-free r...

25. [Designing a Lock-Free Circular-Queue with CAS [Attempt: 2]](https://stackoverflow.com/questions/79551314/designing-a-lock-free-circular-queue-with-cas-attempt-2) - I have been trying to write a lock-free circular queue (ring buffer) for a multi-producer, multi-con...

26. [Go and Java concurrency model - Marlon Siesa](https://imars.blog/post/java-and-go-concurrency-model/) - Computation: Virtual thread and Goroutines Both Java virtual threads and Go goroutines are what we c...

27. [Go Goroutines vs. Java Threads: A Deep Dive](https://www.linkedin.com/posts/douglasmunizsp_go-goroutines-vs-java-threads-a-deep-dive-activity-7315472627907624960-5zsi) - Go Goroutines vs. Java Threads: A Deep Dive into Concurrency Models Java Threads are OS-managed and ...

28. [How to Handle Binary Protocols Over TCP in Python](https://oneuptime.com/blog/post/2026-01-21-binary-protocols-tcp-python/view) - Learn how to implement binary protocol handlers over TCP in Python.

29. [Low Level Design: Binary Protocol Design](https://www.techinterview.org/post/3233473226/lld-binary-protocol-design/)

30. [Trading system dynamics](https://www.meff.es/docs/ing/Tecnologia/v10_00_00/Trading%20System%20Dynamics.pdf)

31. [ZGC vs Shenandoah Java GC: Architecture, Performance & Tuning ...](https://blog.gceasy.io/zgc-vs-shenandoah-java-gc/) - “Low pause means high throughput loss.” That is not true. Low latency does not necessarily mean you ...

32. [Let's Take a Look at... Lower Java Tail Latencies With ZGC](https://www.morling.dev/blog/lower-java-tail-latencies-with-zgc/) - ZGC pushes down GC times in application threads down to the sub millisecond range, making GC pauses ...

33. [Using the Disruptor](https://lmax-exchange.github.io/disruptor/user-guide/)

34. [Disruptor Pattern - Joe Wood Notes](https://www.joewood.me/posts/disruptor-pattern)

35. [GitHub - jianhong-li/LockFreeRingBuffer: A Lock Free RingBuffer implementation using Java](https://github.com/jianhong-li/LockFreeRingBuffer) - A Lock Free RingBuffer implementation using Java. Contribute to jianhong-li/LockFreeRingBuffer devel...

36. [ZGC vs Shenandoah: Ultra-Low Latency GC for Java](https://www.javacodegeeks.com/2025/04/zgc-vs-shenandoah-ultra-low-latency-gc-for-java.html) - ZGC and Shenandoah solve these problems by performing almost all GC work concurrently, drastically r...

37. [Write-Ahead Logging: How Databases Achieve Fast, Reliable Writes](https://www.synlabs.io/post/write-ahead-logging-how-databases-achieve-fast-reliable-writes) - Because the log is written sequentially, appending entries is much faster than performing multiple r...

38. [Write-Ahead Logs. The secret to fast database queries. - YouTube](https://www.youtube.com/watch?v=s3hKYMOpp3E) - Write-ahead logs boost database performance by turning expensive random disk writes into fast sequen...

39. [Journaling or write-ahead logging - GeeksforGeeks](https://www.geeksforgeeks.org/operating-systems/journaling-or-write-ahead-logging/) - Your All-in-One Learning Portal: GeeksforGeeks is a comprehensive educational platform that empowers...

40. [Build a Blazing-Fast TCP Server in Go: A Practical Guide](https://dev.to/jones_charles_ad50858dbc0/build-a-blazing-fast-tcp-server-in-go-a-practical-guide-29d) - Building a high-performance TCP server in Go is like crafting a well-tuned sports car: it takes the ...

41. [How to Build High-Performance Network Services in Go - OneUptime](https://oneuptime.com/blog/post/2026-02-01-go-high-performance-network-services/view) - A well-tuned Go TCP server on modern hardware should handle 100K+ requests per second for simple pro...

42. [Races - The Rustonomicon](https://doc.rust-lang.org/nomicon/races.html) - Data races are prevented mostly through Rust's ownership system alone: it's impossible to alias a mu...

43. [How does Rust prevent data races when the owner of a value can ...](https://stackoverflow.com/questions/55688018/how-does-rust-prevent-data-races-when-the-owner-of-a-value-can-read-it-while-ano) - The owner of the value is still constrained by whichever kind of borrow was made. If the value was i...

44. [Low Latency Execution Systems Engineer (C++) - Optiver](https://optiver.com/working-at-optiver/career-opportunities/8373619002/) - As a senior engineer you will be responsible for working with internal stakeholders across the compa...

