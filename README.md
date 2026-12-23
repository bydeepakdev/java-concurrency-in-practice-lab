# Java Concurrency in Practice — Learning Lab

![Java 21](https://img.shields.io/badge/Java-21-orange) ![Maven](https://img.shields.io/badge/Build-Maven-blue) ![JUnit 5](https://img.shields.io/badge/Testing-JUnit%205-green) ![Progress](https://img.shields.io/badge/Chapters-0%2F16-lightgrey)

> Read → Understand → Implement → Break → Fix → Publish → Repeat.

A public engineering journal inspired by *Java Concurrency in Practice* by Brian Goetz and coauthors. Study the original concepts, build independent examples, and explore modern Java 21 features separately.

## Chapter tracker

**Progress: 0/16 complete.** Every chapter produces an original experiment, recorded observations and a Git commit.

| Chapter | Study topic | Status |
|---|---|---|
| 01 | Why concurrency matters | ⬜ |
| 02 | Thread safety | ⬜ |
| 03 | Safe publication and sharing | ⬜ |
| 04 | Composing thread-safe classes | ⬜ |
| 05 | Concurrency building blocks | ⬜ |
| 06 | Task execution | ⬜ |
| 07 | Cancellation and shutdown | ⬜ |
| 08 | Thread pool design | ⬜ |
| 09 | GUI concurrency | ⬜ |
| 10 | Liveness and deadlocks | ⬜ |
| 11 | Performance and scalability | ⬜ |
| 12 | Concurrent program testing | ⬜ |
| 13 | Explicit locking | ⬜ |
| 14 | Custom synchronizers | ⬜ |
| 15 | Atomic operations | ⬜ |
| 16 | Java Memory Model | ⬜ |

## Planned repository layout

```text
java-concurrency-in-practice-lab/
├── README.md
├── pom.xml
├── chapters/
│   ├── chapter-01/
│   └── ... chapter-16/
├── src/main/java/
├── src/test/java/
├── experiments/
├── diagrams/
└── docs/
```

## Modern Java extension experiments

- Java 21 virtual threads versus platform threads.
- CompletableFuture for independent API requests.
- Thread pool sizing, saturation and bounded queues.
- Spring Boot request handling and concurrent inventory updates.
- Thread dumps, deadlock analysis and performance measurement.

## Definition of done

- [ ] Read the chapter and explain the problem in my own words.
- [ ] Draw the execution flow or thread interaction.
- [ ] Implement an original example using Java.
- [ ] Reproduce a bug, failure, or trade-off where applicable.
- [ ] Test the corrected behavior and record observations.
- [ ] Commit and update chapter progress.

Never copy book chapters or confidential work code into this public repository.

## Commit convention

```text
docs(ch01): explain benefits and risks of concurrency
feat(ch02): reproduce a shared-counter race
test(ch02): verify a thread-safe implementation
```

**Build small. Ship early. Improve continuously.**
