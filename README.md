# 🧵 Java Multithreading, Concurrency & JMM — Interview Mastery

> Complete preparation guide for SDE / Senior / Staff / Principal / Distinguished Engineer roles
> at Indian product-based companies (Flipkart, Razorpay, PhonePe, Swiggy, Zerodha, Cred, Meesho, Paytm, Ola, etc.)

![Java](https://img.shields.io/badge/Java-17%2B-orange)
![Duration](https://img.shields.io/badge/Duration-16%20Weeks-blue)
![Problems](https://img.shields.io/badge/Problems-84-green)
![Level](https://img.shields.io/badge/Level-Senior%20to%20Distinguished-red)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Time Estimates](#time-estimates)
- [Prerequisites](#prerequisites)
- [Problem Master List](#problem-master-list)
- [16-Week Study Plan](#16-week-study-plan)
- [Daily Study Template](#daily-study-template)
- [Resources](#resources)
- [Interview Day Framework](#interview-day-framework)
- [Progress Tracking](#progress-tracking)
- [Common Mistakes](#common-mistakes)
- [Contributing](#contributing)

---

## 🎯 Overview

This repository contains **84 curated concurrency coding problems** organized into a **16-week study plan** designed to take you from fundamentals to distinguished-engineer-level mastery of Java concurrency.

### What This Covers

| Area | Topics |
|------|--------|
| **Threading Basics** | Thread lifecycle, synchronization, wait/notify |
| **Locks & Conditions** | ReentrantLock, ReadWriteLock, StampedLock, Custom locks |
| **Java Memory Model** | Happens-before, volatile, final semantics, VarHandle |
| **Synchronizers** | CountDownLatch, CyclicBarrier, Semaphore, Phaser, Exchanger |
| **Executors** | ThreadPoolExecutor, ForkJoinPool, CompletableFuture |
| **Lock-Free Programming** | CAS, Treiber Stack, Michael-Scott Queue, ABA problem |
| **Concurrent Data Structures** | LRU Cache, ConcurrentHashMap, Ring Buffer, Skip List |
| **Classic Problems** | Dining Philosophers, Readers-Writers, Producer-Consumer |
| **Real-World Systems** | Rate Limiter, Connection Pool, Web Crawler, Order Matching |
| **Modern Java (19+)** | Virtual Threads, Structured Concurrency, Scoped Values |

---

## ⏱️ Time Estimates

| Scenario | Daily Commitment | Total Duration |
|----------|-----------------|----------------|
| 🔥 **Aggressive** (Full-time prep) | 6–8 hours/day | **8–10 weeks** |
| ⚖️ **Balanced** (Working professional) | 3–4 hours/day | **14–16 weeks** |
| 🐢 **Relaxed** (Weekday + Weekend mix) | 2 hrs weekday + 5 hrs weekend | **20–22 weeks** |

---

## ✅ Prerequisites

Before starting, ensure you're comfortable with:

- [ ] Java basics — Collections, Generics, Lambdas, Streams
- [ ] OS fundamentals — Process vs Thread, Context Switching, CPU Scheduling
- [ ] Basic data structures — LinkedList, HashMap, Queue, Stack, Trees
- [ ] Writing code without IDE auto-complete (interview simulation)
- [ ] Basic understanding of CPU caches and memory hierarchy (helpful, not required)

> ⚠️ If shaky on prerequisites, add 1–2 weeks of warm-up before starting Phase 1.

---

## 📚 Problem Master List

### Category 1: Foundational Synchronization (Problems 1–7)

| # | Problem | Difficulty | Key Concepts | Status |
|---|---------|-----------|--------------|--------|
| 1 | Print numbers in order using N threads | 🟡 Medium | `wait()/notify()`, `Condition`, `Semaphore` | ⬜ |
| 2 | Print Odd-Even using two threads | 🟢 Easy | Inter-thread communication, `synchronized` | ⬜ |
| 3 | FizzBuzz with multiple threads | 🟡 Medium | Thread coordination, `CyclicBarrier` | ⬜ |
| 4 | Print "ABCABC..." using 3 threads | 🟡 Medium | `Lock` + `Condition` variables | ⬜ |
| 5 | Thread-safe Singleton (all variants) | 🟡 Medium | `volatile`, DCL, `enum`, holder pattern | ⬜ |
| 6 | Deadlock creation and detection | 🟡 Medium | Lock ordering, `jstack`, `ThreadMXBean` | ⬜ |
| 7 | Thread-safe Bank Account | 🟢 Easy | `AtomicLong`, `ReentrantLock`, race conditions | ⬜ |

### Category 2: Producer-Consumer & Coordination (Problems 8–15)

| # | Problem | Difficulty | Key Concepts | Status |
|---|---------|-----------|--------------|--------|
| 8 | Bounded BlockingQueue from scratch | 🟡 Medium | `wait()/notifyAll()`, `ReentrantLock` + `Condition` | ⬜ |
| 9 | Multi-producer Multi-consumer queue | 🔴 Hard | Fairness, starvation avoidance | ⬜ |
| 10 | Implement a Pub-Sub / Event Bus | 🟡 Medium | `CopyOnWriteArrayList`, `ExecutorService` | ⬜ |
| 11 | Design an Async Logger | 🔴 Hard | Ring buffer, `BlockingQueue`, back-pressure | ⬜ |
| 12 | Implement `CountDownLatch` from scratch | 🟡 Medium | `synchronized`, `wait/notify`, AQS internals | ⬜ |
| 13 | Implement `CyclicBarrier` from scratch | 🟡 Medium | Reusable sync, generation tracking | ⬜ |
| 14 | Implement `Semaphore` from scratch | 🟡 Medium | Permit management, fairness | ⬜ |
| 15 | Design a Multiplexer / Fan-In Channel | 🔴 Hard | Multiple producers → single consumer | ⬜ |

### Category 3: Resource Management & Scarcity (Problems 16–21)

| # | Problem | Difficulty | Key Concepts | Status |
|---|---------|-----------|--------------|--------|
| 16 | Thread-safe Connection Pool | 🔴 Hard | `Semaphore`, `BlockingQueue`, timeout handling | ⬜ |
| 17 | Token Bucket Rate Limiter | 🟡 Medium | `AtomicInteger`, `ScheduledExecutorService`, CAS | ⬜ |
| 18 | Sliding Window Rate Limiter | 🔴 Hard | `ConcurrentLinkedDeque`, time-bucketing | ⬜ |
| 19 | Fixed Window Rate Limiter | 🟡 Medium | `AtomicInteger`, epoch-based reset | ⬜ |
| 20 | Implement a Resource Pool (generic) | 🟡 Medium | Object reuse, health checks, eviction policy | ⬜ |
| 21 | Concurrent Object Pool with TTL | 🔴 Hard | Expiry, lazy cleanup, `DelayQueue` | ⬜ |

### Category 4: Custom Executor & Scheduling (Problems 22–28)

| # | Problem | Difficulty | Key Concepts | Status |
|---|---------|-----------|--------------|--------|
| 22 | Custom ThreadPool Executor from scratch | 🔴 Hard | Worker threads, task queue, rejection policies | ⬜ |
| 23 | Implement `ScheduledExecutorService` | 🔴 Hard | `DelayQueue`, `PriorityQueue`, time-wheel | ⬜ |
| 24 | Implement a Task Scheduler (cron-like) | 🔴 Hard | Recurring tasks, `ScheduledFuture` | ⬜ |
| 25 | Parallel Task Executor with DAG dependencies | 🔴 Hard | Topological sort + `CompletableFuture` | ⬜ |
| 26 | Implement `Future`/`CompletableFuture` from scratch | 🔴 Hard | Callback chaining, `CAS`, state machine | ⬜ |
| 27 | Work-stealing thread pool | 🔴 Hard | Per-thread deques, task stealing | ⬜ |
| 28 | Implement `invokeAll` and `invokeAny` semantics | 🟡 Medium | Cancellation, first-result-wins | ⬜ |

### Category 5: Lock & Synchronizer Design (Problems 29–35)

| # | Problem | Difficulty | Key Concepts | Status |
|---|---------|-----------|--------------|--------|
| 29 | ReadWriteLock from scratch | 🔴 Hard | Multiple readers OR single writer, starvation | ⬜ |
| 30 | Reentrant Lock from scratch | 🔴 Hard | Owner thread tracking, hold count | ⬜ |
| 31 | StampedLock usage & optimistic reads | 🟡 Medium | Lock-free optimistic strategy, validation | ⬜ |
| 32 | Implement a fair lock (CLH/MCS) | 🔴 Hard | FIFO ordering, queue lock | ⬜ |
| 33 | Implement `Phaser` from scratch | 🔴 Hard | Dynamic party registration, phase advancement | ⬜ |
| 34 | Implement `Exchanger` from scratch | 🔴 Hard | Two-party handoff, spin-then-park | ⬜ |
| 35 | Non-reentrant Mutex | 🟡 Medium | Simpler than reentrant, self-deadlock test | ⬜ |

### Category 6: Lock-Free & CAS-Based (Problems 36–41)

| # | Problem | Difficulty | Key Concepts | Status |
|---|---------|-----------|--------------|--------|
| 36 | Lock-free Stack (Treiber Stack) | 🔴 Hard | `AtomicReference`, CAS loop, ABA problem | ⬜ |
| 37 | Lock-free Queue (Michael-Scott Queue) | 🔴 Hard | Two-pointer CAS, linearizability | ⬜ |
| 38 | Implement `AtomicInteger` from scratch | 🟡 Medium | `compareAndSwap`, memory barriers | ⬜ |
| 39 | Lock-free counter with `LongAdder` semantics | 🔴 Hard | Striped counters, false sharing, `@Contended` | ⬜ |
| 40 | ABA Problem demonstration & solution | 🟡 Medium | `AtomicStampedReference`, version counters | ⬜ |
| 41 | Non-blocking HashMap (conceptual) | 🔴 Hard | CAS on buckets, resize protocol | ⬜ |

### Category 7: Java Memory Model Deep-Dive (Problems 42–49)

| # | Problem | Difficulty | Key Concepts | Status |
|---|---------|-----------|--------------|--------|
| 42 | Broken double-checked locking demo | 🟡 Medium | Instruction reordering, partial construction | ⬜ |
| 43 | Visibility bug: flag not seen by another thread | 🟢 Easy | `volatile`, happens-before | ⬜ |
| 44 | Prove `volatile` doesn't guarantee atomicity | 🟢 Easy | `volatile int count; count++` race | ⬜ |
| 45 | Happens-before with `synchronized` demo | 🟡 Medium | Monitor entry/exit ordering | ⬜ |
| 46 | `final` field semantics in JMM | 🟡 Medium | Safe publication of immutable objects | ⬜ |
| 47 | `Thread.start()` happens-before guarantee | 🟢 Easy | Parent-child visibility | ⬜ |
| 48 | Memory ordering with `VarHandle` | 🔴 Hard | acquire/release/opaque fencing | ⬜ |
| 49 | False sharing demonstration & fix | 🟡 Medium | `@Contended`, padding, cache-line alignment | ⬜ |

### Category 8: Concurrent Data Structure Design (Problems 50–56)

| # | Problem | Difficulty | Key Concepts | Status |
|---|---------|-----------|--------------|--------|
| 50 | Thread-safe LRU Cache | 🔴 Hard | `ConcurrentHashMap` + `ConcurrentLinkedDeque`, lock striping | ⬜ |
| 51 | Thread-safe LFU Cache | 🔴 Hard | Frequency buckets with fine-grained locking | ⬜ |
| 52 | Concurrent HashMap with lock striping | 🔴 Hard | Segment-level locking, CAS on nodes | ⬜ |
| 53 | Thread-Safe Sorted Set / Skip List | 🔴 Hard | `ConcurrentSkipListMap` internals | ⬜ |
| 54 | Concurrent Trie | 🔴 Hard | Node-level CAS, prefix matching | ⬜ |
| 55 | Delay queue / timer wheel | 🔴 Hard | Hierarchical timing, `ScheduledFuture` | ⬜ |
| 56 | Thread-safe Ring Buffer (Disruptor-style) | 🔴 Hard | Sequence barriers, wait strategies | ⬜ |

### Category 9: Real-World System Design Coding (Problems 57–66)

| # | Problem | Difficulty | Key Concepts | Status |
|---|---------|-----------|--------------|--------|
| 57 | Concurrent Web Crawler | 🟡 Medium | `ExecutorService`, `ConcurrentHashSet`, BFS | ⬜ |
| 58 | MapReduce framework | 🔴 Hard | Fork-Join, `RecursiveTask`, result aggregation | ⬜ |
| 59 | Distributed Lock (single-node simulation) | 🟡 Medium | Lease-based, TTL, auto-release | ⬜ |
| 60 | Traffic Signal Controller | 🟡 Medium | State machine with timed transitions | ⬜ |
| 61 | Concurrent File Downloader (multi-segment) | 🟡 Medium | `CountDownLatch`, byte-range merging | ⬜ |
| 62 | In-Memory Message Broker | 🔴 Hard | Topics, subscriptions, async dispatch | ⬜ |
| 63 | Order Matching Engine | 🔴 Hard | Price-time priority, `ConcurrentSkipListMap`, CAS | ⬜ |
| 64 | Read-Through/Write-Behind Cache | 🔴 Hard | Async writer, `CompletableFuture`, batch writes | ⬜ |
| 65 | Circuit Breaker | 🟡 Medium | State transitions, `AtomicReference` | ⬜ |
| 66 | Concurrent Metrics Collector | 🔴 Hard | `LongAdder`, HDR Histogram concepts | ⬜ |

### Category 10: Classic Concurrency Problems (Problems 67–75)

| # | Problem | Difficulty | Key Concepts | Status |
|---|---------|-----------|--------------|--------|
| 67 | Dining Philosophers | 🟡 Medium | Deadlock avoidance, resource ordering | ⬜ |
| 68 | Readers-Writers Problem (all variants) | 🔴 Hard | Starvation-free solutions | ⬜ |
| 69 | Sleeping Barber Problem | 🟡 Medium | `Semaphore`, bounded waiting room | ⬜ |
| 70 | Cigarette Smokers Problem | 🟡 Medium | Agent-based coordination | ⬜ |
| 71 | H₂O Problem (form water molecules) | 🟡 Medium | Barrier-like coordination | ⬜ |
| 72 | Building H₂O with `Semaphore` | 🟡 Medium | Permit counting | ⬜ |
| 73 | Unisex Bathroom Problem | 🟡 Medium | Mutual exclusion with capacity | ⬜ |
| 74 | Santa Claus Problem | 🔴 Hard | Group coordination | ⬜ |
| 75 | Roller Coaster Problem | 🔴 Hard | Batch loading, barrier | ⬜ |

### Category 11: Distinguished-Engineer Level (Problems 76–84)

| # | Problem | Difficulty | Key Concepts | Status |
|---|---------|-----------|--------------|--------|
| 76 | GC concurrent marking phase | 🔴🔴 Expert | Tri-color marking, write barriers, safe points | ⬜ |
| 77 | MVCC store | 🔴🔴 Expert | Snapshot isolation, version chains | ⬜ |
| 78 | Raft log replication (single-node sim) | 🔴🔴 Expert | Consensus, log ordering | ⬜ |
| 79 | Lock-free B+ Tree | 🔴🔴 Expert | CAS on node splits, HTM concepts | ⬜ |
| 80 | Epoch-based memory reclamation | 🔴🔴 Expert | Safe memory deallocation in lock-free DS | ⬜ |
| 81 | Disruptor-style ring buffer | 🔴🔴 Expert | Sequence barriers, wait strategies | ⬜ |
| 82 | Scalable I/O server (Virtual Threads) | 🔴 Hard | Project Loom, structured concurrency | ⬜ |
| 83 | Structured Concurrency (`StructuredTaskScope`) | 🔴 Hard | Scoped values, subtask lifecycle | ⬜ |
| 84 | Transactional memory simulation (STM) | 🔴🔴 Expert | Optimistic concurrency, retry semantics | ⬜ |

---

## 📅 16-Week Study Plan

### Phase 1: Foundations & Core Concepts (Weeks 1–3)

<details>
<summary><b>Week 1 — Thread Basics & Synchronization</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | Thread lifecycle, `Runnable`, `Callable`, `start()` vs `run()` | Write 5 thread programs | ⬜ |
| Tue | `synchronized` keyword — method & block level | Bank Account race condition | ⬜ |
| Wed | `wait()`, `notify()`, `notifyAll()` | Problem #2: Print Odd-Even | ⬜ |
| Thu | `wait/notify` continued | Problem #1: Print numbers in order | ⬜ |
| Fri | `volatile` keyword — visibility vs atomicity | Problem #44: Prove volatile ≠ atomic | ⬜ |
| Sat | Thread coordination practice | Problem #4 + Problem #3 | ⬜ |
| Sun | **REVISION** — Write notes on when to use what | — | ⬜ |

</details>

<details>
<summary><b>Week 2 — Locks, Conditions & Atomic Classes</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | `ReentrantLock` — fairness, tryLock, lockInterruptibly | Rewrite Week 1 with Lock | ⬜ |
| Tue | `Condition` variables — `await()`, `signal()` | Problem #8: Bounded BlockingQueue | ⬜ |
| Wed | `AtomicInteger`, `AtomicLong`, `AtomicReference` | Problem #38: Implement AtomicInteger | ⬜ |
| Thu | CAS (Compare-And-Swap) — concept + loop pattern | Lock-free counter | ⬜ |
| Fri | `ReadWriteLock`, `StampedLock` | Problem #29: ReadWriteLock from scratch | ⬜ |
| Sat | Singleton patterns deep-dive | Problem #5: All 5 variants | ⬜ |
| Sun | **REVISION** — JMM happens-before rules study | — | ⬜ |

</details>

<details>
<summary><b>Week 3 — JMM Deep-Dive & Deadlocks</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | Java Memory Model — happens-before, reordering | Problem #42: Broken DCL | ⬜ |
| Tue | `volatile` deep-dive, `final` field semantics | Problem #43, #46, #47 | ⬜ |
| Wed | `VarHandle` (acquire/release/opaque) — Java 9+ | Problem #48 | ⬜ |
| Thu | Deadlock — creation, detection, prevention | Problem #6: Deadlock demo | ⬜ |
| Fri | Livelock, Starvation, Priority Inversion | Write examples for each | ⬜ |
| Sat | False sharing & performance | Problem #49: `@Contended` | ⬜ |
| Sun | **PHASE 1 COMPLETE REVISION** | Redo 5 problems | ⬜ |

</details>

---

### Phase 2: Synchronizers & Executors (Weeks 4–6)

<details>
<summary><b>Week 4 — Concurrency Utilities (Build From Scratch)</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | `CountDownLatch` — usage + internals | Problem #12: Build from scratch | ⬜ |
| Tue | `CyclicBarrier` — usage + internals | Problem #13: Build from scratch | ⬜ |
| Wed | `Semaphore` — usage + internals | Problem #14: Build from scratch | ⬜ |
| Thu | `Phaser` — dynamic registration | Problem #33: Build from scratch | ⬜ |
| Fri | `Exchanger` — two-party handoff | Problem #34: Build from scratch | ⬜ |
| Sat | Lock implementations | Problem #30 + Problem #35 | ⬜ |
| Sun | **REVISION** — Compare all synchronizers | — | ⬜ |

</details>

<details>
<summary><b>Week 5 — Thread Pools & Executors</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | `ExecutorService`, `ThreadPoolExecutor` internals | Configure for scenarios | ⬜ |
| Tue | Custom ThreadPool implementation (Part 1) | Problem #22 | ⬜ |
| Wed | Custom ThreadPool implementation (Part 2) | Problem #22 continued | ⬜ |
| Thu | `ScheduledExecutorService` | Problem #23: Build from scratch | ⬜ |
| Fri | `Future`, `CompletableFuture` — basics | Chain 5+ async operations | ⬜ |
| Sat | Build Future from scratch | Problem #26 | ⬜ |
| Sun | **REVISION** — Draw architecture diagrams | — | ⬜ |

</details>

<details>
<summary><b>Week 6 — Advanced Executors & CompletableFuture</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | `CompletableFuture` advanced patterns | Problem #28: invokeAll/invokeAny | ⬜ |
| Tue | DAG-based task executor (Part 1) | Problem #25 | ⬜ |
| Wed | DAG-based task executor (Part 2) | Problem #25 continued | ⬜ |
| Thu | `ForkJoinPool`, `RecursiveTask` | Parallel merge sort | ⬜ |
| Fri | Work-stealing pool concept | Problem #27 | ⬜ |
| Sat | Task Scheduler | Problem #24 | ⬜ |
| Sun | **PHASE 2 COMPLETE REVISION** | — | ⬜ |

</details>

---

### Phase 3: Lock-Free & Concurrent Data Structures (Weeks 7–9)

<details>
<summary><b>Week 7 — Lock-Free Data Structures</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | Lock-free concepts, CAS loops, retry | Study Treiber Stack paper | ⬜ |
| Tue | Lock-free Stack | Problem #36: Treiber Stack | ⬜ |
| Wed | Lock-free Queue | Problem #37: Michael-Scott Queue | ⬜ |
| Thu | ABA Problem | Problem #40: AtomicStampedReference | ⬜ |
| Fri | `LongAdder` / `LongAccumulator` internals | Problem #39: Striped counter | ⬜ |
| Sat | Non-blocking HashMap design | Problem #41 | ⬜ |
| Sun | **REVISION** — CAS flow diagrams | — | ⬜ |

</details>

<details>
<summary><b>Week 8 — Concurrent Data Structures</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | `ConcurrentHashMap` internals (Java 8+) | Source code study | ⬜ |
| Tue | Thread-safe LRU Cache (Part 1) | Problem #50 | ⬜ |
| Wed | Thread-safe LRU Cache (Part 2) | Problem #50 with striping | ⬜ |
| Thu | Thread-safe LFU Cache | Problem #51 | ⬜ |
| Fri | HashMap with lock striping | Problem #52 | ⬜ |
| Sat | Delay Queue / Timer Wheel | Problem #55 | ⬜ |
| Sun | **REVISION** — Benchmark implementations | — | ⬜ |

</details>

<details>
<summary><b>Week 9 — Advanced Data Structures</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | `ConcurrentSkipListMap` internals | Problem #53 | ⬜ |
| Tue | Concurrent Trie | Problem #54 | ⬜ |
| Wed | Ring Buffer / Disruptor (Part 1) | Problem #56 | ⬜ |
| Thu | Ring Buffer / Disruptor (Part 2) | Problem #56 continued | ⬜ |
| Fri | Full Disruptor pattern | Problem #81 | ⬜ |
| Sat | LMAX Disruptor paper study | Write notes | ⬜ |
| Sun | **PHASE 3 COMPLETE REVISION** | — | ⬜ |

</details>

---

### Phase 4: Classic Problems & Real-World Systems (Weeks 10–12)

<details>
<summary><b>Week 10 — Classic Concurrency Problems</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | Dining Philosophers (multiple solutions) | Problem #67 | ⬜ |
| Tue | Readers-Writers (all 3 variants) | Problem #68 | ⬜ |
| Wed | Sleeping Barber | Problem #69 | ⬜ |
| Thu | H₂O Problem | Problem #71 + #72 | ⬜ |
| Fri | Unisex Bathroom | Problem #73 | ⬜ |
| Sat | Santa Claus + Roller Coaster | Problem #74 + #75 | ⬜ |
| Sun | **REVISION** — Compare techniques used | — | ⬜ |

</details>

<details>
<summary><b>Week 11 — Real-World Systems (Part 1)</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | Token Bucket Rate Limiter | Problem #17 | ⬜ |
| Tue | Sliding Window Rate Limiter | Problem #18 | ⬜ |
| Wed | Thread-safe Connection Pool | Problem #16 | ⬜ |
| Thu | Circuit Breaker | Problem #65 | ⬜ |
| Fri | Concurrent Web Crawler | Problem #57 | ⬜ |
| Sat | Concurrent File Downloader | Problem #61 | ⬜ |
| Sun | **REVISION** — Trade-off analysis | — | ⬜ |

</details>

<details>
<summary><b>Week 12 — Real-World Systems (Part 2)</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | Order Matching Engine (Part 1) | Problem #63 | ⬜ |
| Tue | Order Matching Engine (Part 2) | Problem #63 edge cases | ⬜ |
| Wed | In-Memory Message Broker | Problem #62 | ⬜ |
| Thu | Read-Through/Write-Behind Cache | Problem #64 | ⬜ |
| Fri | MapReduce Framework | Problem #58 | ⬜ |
| Sat | Traffic Signal + Metrics Collector | Problem #60 + #66 | ⬜ |
| Sun | **PHASE 4 COMPLETE REVISION** | — | ⬜ |

</details>

---

### Phase 5: Distinguished-Level & Modern Java (Weeks 13–14)

<details>
<summary><b>Week 13 — Advanced/Expert Topics</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | MVCC store | Problem #77 | ⬜ |
| Tue | Software Transactional Memory | Problem #84 | ⬜ |
| Wed | Epoch-based memory reclamation | Problem #80 | ⬜ |
| Thu | Concurrent GC marking phase | Problem #76 | ⬜ |
| Fri | Raft log replication simulation | Problem #78 | ⬜ |
| Sat | Lock-free B+ Tree (conceptual) | Problem #79 | ⬜ |
| Sun | **REVISION** — Study papers | — | ⬜ |

</details>

<details>
<summary><b>Week 14 — Virtual Threads & Structured Concurrency</b></summary>

| Day | Topic | Problems | Done |
|-----|-------|----------|------|
| Mon | Virtual Threads — `Thread.ofVirtual()` | Rewrite Week 11 problems | ⬜ |
| Tue | Scalable I/O server | Problem #82 | ⬜ |
| Wed | Structured Concurrency — `StructuredTaskScope` | Problem #83 | ⬜ |
| Thu | Scoped Values — replacing ThreadLocal | Migrate ThreadLocal code | ⬜ |
| Fri | Performance comparison | Benchmark 100K tasks | ⬜ |
| Sat | Multi-producer Multi-consumer revisit | Problem #9 with Virtual Threads | ⬜ |
| Sun | **PHASE 5 COMPLETE REVISION** | — | ⬜ |

</details>

---

### Phase 6: Revision & Mock Interviews (Weeks 15–16)

<details>
<summary><b>Week 15 — Rapid Revision & Weak Areas</b></summary>

| Day | Focus | Done |
|-----|-------|------|
| Mon | Revise Phase 1 — Redo 3 problems (timed: 30 min each) | ⬜ |
| Tue | Revise Phase 2 — Redo 3 problems (timed: 30 min each) | ⬜ |
| Wed | Revise Phase 3 — Redo 3 problems (timed: 30 min each) | ⬜ |
| Thu | Revise Phase 4 — Redo 3 problems (timed: 30 min each) | ⬜ |
| Fri | Revise Phase 5 — Redo 2 problems (timed: 45 min each) | ⬜ |
| Sat | Weak area deep-dive | ⬜ |
| Sun | Create 1-page cheat sheet of patterns & gotchas | ⬜ |

</details>

<details>
<summary><b>Week 16 — Mock Interviews & Final Prep</b></summary>

| Day | Focus | Done |
|-----|-------|------|
| Mon | Mock Interview #1 — 2 random problems, 45 min each | ⬜ |
| Tue | Mock Interview #2 — System design (Rate Limiter + LRU) | ⬜ |
| Wed | Mock Interview #3 — JMM + Lock-free (explain + code) | ⬜ |
| Thu | Mock Interview #4 — Classic problems under pressure | ⬜ |
| Fri | Mock Interview #5 — With peer (verbal explanation) | ⬜ |
| Sat | Final revision of notes, patterns, trade-offs | ⬜ |
| Sun | **REST** — Light reading, confidence building | ⬜ |

</details>

---

## 🕐 Daily Study Template
┌─────────────────────────────────────────────────────────────┐ │ 📖 HOUR 1 (Theory — 60 min) │ │ ├── Read concept / paper / source code │ │ ├── Take notes in your own words │ │ └── Draw diagrams (thread interaction, memory model) │ ├─────────────────────────────────────────────────────────────┤ │ 💻 HOUR 2-3 (Coding — 90-120 min) │ │ ├── Implement the day's problem(s) from scratch │ │ ├── NO copy-paste — type everything │ │ ├── Test with multiple threads, verify correctness │ │ └── Try to break your own solution │ ├─────────────────────────────────────────────────────────────┤ │ 🔄 HOUR 4 (Review — 30-45 min) │ │ ├── Compare with optimal solutions │ │ ├── Write down "what I'd say in an interview" │ │ ├── Note trade-offs and alternative approaches │ │ └── Revise 1 problem from a previous day │ └─────────────────────────────────────────────────────────────┘

Plain Text
---

## 📚 Resources

### Books

| Priority | Book | Author | Best For |
|----------|------|--------|----------|
| 🥇 #1 | Java Concurrency in Practice | Brian Goetz | The bible — read first |
| 🥈 #2 | The Art of Multiprocessor Programming | Herlihy & Shavit | Lock-free algorithms |
| 🥉 #3 | Java Performance | Scott Oaks | JVM-level understanding |
| #4 | Concurrent Programming in Java | Doug Lea | Deep theory |

### Papers & Specs

| Paper | Relevance |
|-------|-----------|
| LMAX Disruptor Technical Paper | Ring buffer, mechanical sympathy |
| Doug Lea — AQS Framework | Foundation of j.u.c |
| JSR-133 (Java Memory Model) | JMM specification |
| JEP 444 — Virtual Threads | Modern concurrency |
| JEP 453 — Structured Concurrency | Modern patterns |
| JEP 446 — Scoped Values | ThreadLocal replacement |

### Online

| Resource | Use For |
|----------|---------|
| JDK Source Code (`java.util.concurrent`) | Real implementations |
| Jenkov Java Concurrency Tutorials | Clear visual explanations |
| LeetCode Concurrency Section (#1115–#1279) | Timed practice |
| JMH (Java Microbenchmark Harness) | Performance validation |

---

## 🎯 Interview Day Framework
┌────────────────────────────────────────────────────────┐ │ STEP 1: CLARIFY │ │ → Thread count? Fairness? Timeout? Throughput goal? │ ├────────────────────────────────────────────────────────┤ │ STEP 2: IDENTIFY CATEGORY │ │ → Correctness / Coordination / Scarcity? │ ├────────────────────────────────────────────────────────┤ │ STEP 3: DEFINE INTERFACE │ │ → Public API first (acquire, release, submit, etc.) │ ├────────────────────────────────────────────────────────┤ │ STEP 4: STATE INVARIANTS │ │ → What must ALWAYS be true? │ ├────────────────────────────────────────────────────────┤ │ STEP 5: CHOOSE MECHANISM │ │ → Pick sync primitive + explain WHY │ ├────────────────────────────────────────────────────────┤ │ STEP 6: IMPLEMENT │ │ → Clean code + error handling + edge cases │ ├────────────────────────────────────────────────────────┤ │ STEP 7: VERIFY │ │ → Walk through 2-3 thread interleaving scenarios │ ├────────────────────────────────────────────────────────┤ │ STEP 8: TRADE-OFFS │ │ → Performance, scalability, alternatives │ └────────────────────────────────────────────────────────┘

Plain Text
---

## 📊 Progress Tracking

### Overall Progress

| Phase | Problems | Completed | Percentage |
|-------|----------|-----------|------------|
| Phase 1 (Weeks 1-3) | ~25 | 0 | 0% |
| Phase 2 (Weeks 4-6) | ~20 | 0 | 0% |
| Phase 3 (Weeks 7-9) | ~18 | 0 | 0% |
| Phase 4 (Weeks 10-12) | ~22 | 0 | 0% |
| Phase 5 (Weeks 13-14) | ~12 | 0 | 0% |
| Phase 6 (Weeks 15-16) | Revision | 0 | 0% |
| **TOTAL** | **84+** | **0** | **0%** |

### Confidence Tracker

| Level | Meaning | Count |
|-------|---------|-------|
| ⭐⭐⭐⭐⭐ | Can explain + code in sleep | 0 |
| ⭐⭐⭐⭐ | Solid understanding, minor hesitation | 0 |
| ⭐⭐⭐ | Can do with some thinking | 0 |
| ⭐⭐ | Need to revisit | 0 |
| ⭐ | Struggled significantly | 0 |

---

## ⚠️ Common Mistakes

| # | Mistake | Fix |
|---|---------|-----|
| 1 | Reading without coding | Code EVERY problem. No exceptions. |
| 2 | Using IDE auto-complete | Practice in plain text editor occasionally |
| 3 | Not testing with actual threads | Always run with 10+ threads and verify |
| 4 | Skipping "why" explanations | Record yourself explaining each solution |
| 5 | Doing problems in isolation | Connect patterns across problems |
| 6 | Ignoring edge cases | Test: interruption, timeout, null, 0/1000 threads |
| 7 | Not timing yourself | Practice with 30-45 min timer |
| 8 | Skipping revision days | Revision is where learning solidifies |

---

## 🏢 Target Companies & Focus Areas

| Company | Heavy Focus Areas |
|---------|-------------------|
| **Flipkart** | Rate Limiter, Connection Pool, LRU Cache, Order Matching |
| **Razorpay** | Token Bucket, Circuit Breaker, Async Logger |
| **PhonePe** | Thread Pool, Rate Limiter, Concurrent DS |
| **Swiggy** | Producer-Consumer, Web Crawler, MapReduce |
| **Zerodha** | Order Matching, Disruptor, Lock-free DS |
| **Cred** | LRU/LFU Cache, Rate Limiter, CompletableFuture |
| **Meesho** | BlockingQueue, Thread Pool, Classic Problems |
| **Paytm** | Connection Pool, Rate Limiter, Deadlock Detection |
| **Ola** | Traffic Controller, Scheduler, Concurrent DS |
| **Dream11** | Real-time systems, Lock-free counters, Event Bus |

---

## 🤝 Contributing

1. Fork this repository
2. Add your solution in the `solutions/problem-XX/` directory
3. Include:
 - `Solution.java` — Your implementation
 - `Test.java` — Multi-threaded test cases
 - `NOTES.md` — Trade-offs and explanation
4. Submit a Pull Request

---

## 📜 License

MIT License — Use freely for your interview preparation.

---

> **Remember:** Consistency > Intensity. One problem a day for 84 days beats cramming 84 problems in a week.
>
> Good luck! 🚀
