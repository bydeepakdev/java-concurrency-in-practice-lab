# Java Multithreading and Concurrency — Daily Coding Lab

Java 21 | Core Java | Code-first practice

This is a separate hands-on track alongside the existing book-based roadmap. Write each implementation yourself, run it, predict and explain its output, then commit your observations. Do not advance until the current experiment is understood.

## Chapter tracker

| Chapter | Topic | Status |
| --- | --- | --- |
| 01 | Thread and Runnable | In progress |
| 02 | Thread lifecycle | Pending |
| 03 | Synchronization | Pending |
| 04 | Race conditions and deadlocks | Pending |
| 05 | Locks and atomic variables | Pending |
| 06 | ExecutorService and thread pools | Pending |
| 07 | Callable and Future | Pending |
| 08 | ForkJoinPool | Pending |
| 09 | CompletableFuture | Pending |
| 10 | Virtual Threads | Pending |

## Chapter 01 — Thread and Runnable

**Current experiment: 01. Create your first thread.**

Create your Java files under `daily-practice/chapter-01/`. No external dependencies are needed. Use Java 21 in IntelliJ or run from that directory with `javac ThreadExample.java && java ThreadExample`.

| Done | ID | Java file | Task |
| --- | --- | --- | --- |
| ☐ | 01 | ThreadExample.java | Extend Thread, override run(), call start(), print from main and worker |
| ☐ | 02 | CurrentThreadExample.java | Print Thread.currentThread().getName() from both paths |
| ☐ | 03 | StartVsRunExample.java | Compare a direct run() call with start() on a fresh thread |
| ☐ | 04 | MultipleThreadsExample.java | Start three workers printing numbers; run repeatedly |
| ☐ | 05 | NamedThreadsExample.java | Name each worker and identify its output |
| ☐ | 06 | RunnableExample.java | Implement Runnable, pass task to Thread, start the worker |
| ☐ | 07 | LambdaRunnableExample.java | Replace Runnable implementation with a lambda |
| ☐ | 08 | SharedRunnableExample.java | Run one stateless Runnable with two named threads |
| ☐ | 09 | BackendTaskExample.java | Simulate independent product, customer and order lookups; compare sequential and concurrent elapsed time |

### Experiment 01 — requirements

1. Create a class `MyThread` extending `Thread`.
2. Override `public void run()` to print `Child thread is running`.
3. In `ThreadExample.main()`, instantiate `MyThread` and invoke `start()`.
4. Print `Main thread is running` from main.
5. Execute multiple times and record the output.

Expected: both messages print; their relative order is not guaranteed. Do not mark complete before running your own code.

### Daily notes template

- Date:
- Experiment ID:
- Prediction:
- Actual output:
- Why it happened:
- Production application:
- Interview explanation:
- Commit:

### Revision questions (answer after coding)

- What is the difference between a thread object and a running thread?
- What changes when start() is replaced with run()?
- Why is execution order not guaranteed?
- Why separate Runnable from Thread?
- What resources do threads share, and which are separate?
- How does a Spring MVC server typically manage request threads?

### Definition of done

- [ ] Write the code independently.
- [ ] Run it and observe actual behavior.
- [ ] Explain the output in plain English.
- [ ] Modify it and predict the result.
- [ ] Commit the experiment and update its status.

Future chapters will be expanded one at a time after completion of the current chapter.

Suggested commit: `feat(concurrency): complete experiment 01 - first thread`.
