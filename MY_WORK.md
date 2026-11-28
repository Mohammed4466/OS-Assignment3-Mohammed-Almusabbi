# 📝 MY_WORK: Student Information, Development Log, Reflection & Answers

> This is the **only file** your instructor reads to grade Parts 3 and 4 (documentation and video). Everything you write here must be **in your own words**.

---

## 🛑 STOP: Read This Before You Do Anything Else

> ### 1️⃣ Read the whole `README.md` first
> The `README.md` in this repository contains the full instructions: how this assignment continues Assignment 1, the Chapter 5 recap, class descriptions, feature specifications, question prompts and the video script. **If you skip it, you will lose marks.**
>
> ### 2️⃣ Understand the full code before answering any question
> Open `SchedulerSimulationSync.java` and read it **from top to bottom**. You must be able to explain what `SharedStats`, `ReadyQueue`, `CpuWorker`, `RaceWindow.pause()`, `ReentrantLock` and `Semaphore` do **before** you write a single answer in Parts B and C. **Run the original starter first** (it is intentionally broken) and **save its output**: you need it for Question 1 of Part C.
>
> ### 3️⃣ Use only the code of this repository
> Work **only** on `SchedulerSimulationSync.java` from this repository. Do **not** copy or paste code from your previous assignments.
>
> ### 4️⃣ Commit many times, not once
> A single commit, or all commits made in the last hour, costs you **-0.5 mark**. See the [Commit Rules](#-commit-rules-mandatory) below.

**How to use this file:**
1. Fill in your **Student Information** (below) right now.
2. Follow the steps in the **Work Roadmap** in order.
3. Update the **Development Log** *every time* you work on the assignment, not at the end.
4. Do not delete any section header. Replace the `[...]` placeholders with your own text.

---

## 👤 Student Information

> ⚠️ **WARNING:** Fill this in first. Your name and ID must match the student ID you set in `SchedulerSimulationSync.java` (line 304) and the one you say in your video.

| Field | Your Answer |
|-------|-------------|
| **Full Name** | [Mohammed Shaddad Almusabbi] |
| **Student ID** | [446050919] |
| **University Email** | [446050919]@std.psau.edu.sa |
| **GitHub Username** | [Mohammed4466] |
| **Repository Link** | [https://github.com/Mohammed4466/OS-Assignment3-Mohammed-Almusabbi] |
 
---

## 🎥 Video Link

**Video Link**: [https://drive.google.com/file/d/12pyby5M3NCu06svDz9tio1VbyTfI-Syn/view?usp=sharing]

> ⚠️ **WARNING:** The video must be **publicly accessible** ("Anyone with the link can view") on **Google Drive**, **YouTube (Unlisted or Public)** or any other cloud file-sharing system. A private, restricted or broken link counts as a **missing video (-1 mark)**.
>
> 💡 **TIP:** Open the link in a **private/incognito window** before you submit. If it asks you to log in or request access, it is not public.
>
> 📌 **NOTE:** The link goes in **this file only** (`MY_WORK.md`), **not** in `README.md`. Name your video file `StudentID_Assignment3_Demo.mp4`. It must last **2 to 3 minutes**.

---

## 🗺️ Work Roadmap (follow in this order)

| Step | What to do | Where | Marks |
|:----:|------------|-------|:-----:|
| 0 | Read `README.md`, read the full code, **run the original starter and save its output** (it fails on purpose) | Your IDE | – |
| 1 | Fork, rename, keep the repo **PUBLIC**, set your student ID (line 304), **commit** | GitHub + code | Part 1 (1) |
| 2 | Feature 1: Mutex lock on the ready queue, **commit** | Code | Part 2 (0.25) |
| 3 | Feature 2: Mutex lock(s) on the shared statistics, **commit** | Code | Part 2 (0.25) |
| 4 | Feature 3: Counting semaphore instead of busy waiting, **commit** | Code | Part 2 (0.5) |
| 5 | Development Log (5+ entries, different dates) | This file, Part A | Part 3 (0.5) |
| 6 | Reflection (4 questions) | This file, Part B | Part 3 (0.5) |
| 7 | Technical Answers (4 questions) | This file, Part C | Part 3 (0.5) |
| 8 | Record the video, upload it, paste the link above | Video + this file | Part 4 (1.5) |
| 9 | Final check, then submit the repo link on Blackboard | Blackboard | – |

> 💡 **TIP:** Tick each step off as you go. Do not leave the log, the reflection or the video for the last day.

---

## 🔁 Commit Rules (MANDATORY)

> ### ⚠️ MANY COMMITS ARE REQUIRED. A single bulk commit is penalized (-0.5 mark).

**Minimum: 4 meaningful commits. Aim for 7 or more.**

| # | Commit | Example message |
|:-:|--------|-----------------|
| 1 | Student ID set | `Set my student ID: 441234567` |
| 2 | Feature 1: Ready queue lock | `Feature 1: Protected the ready queue with a ReentrantLock` |
| 3 | Feature 2: Statistics locks | `Feature 2: Added locks to the shared statistics counters` |
| 4 | Feature 3: Semaphore | `Feature 3: Replaced busy waiting with a counting semaphore` |
| 5 | Development log entries | `Docs: Added development log entries 1-3` |
| 6 | Reflection and answers | `Docs: Completed reflection and technical answers` |
| 7 | Video link | `Docs: Added demo video link` |

**Rules:**
- ✅ **One commit per feature.** Do not put all three features in one commit.
- ✅ **Commit after each work session**, and after each part of this file.
- ✅ **Spread your commits over different dates.** Not all in one day.
- ❌ **Do not make all commits in the last hour** before the deadline (November 14, 2026).
- ❌ **No vague messages** like `done`, `update` or `final version`.

> 💡 **TIP:** Your commit history is checked and you **show it in your video** (at least 4 commits visible). Your development log dates should match your commit dates.
>
> 💡 **TIP:** **Use VS Code** (see *Recommended Development Environment* in `README.md` for the full setup). Sign in to GitHub in VS Code, then commit from the Source Control panel (Ctrl+Shift+G) → stage → write a message → Commit → Sync/Push. You can edit and commit this file the same way. **Pushing** matters: commits that are not pushed to GitHub are invisible to the instructor.

---

# Part A: Development Log (0.5 mark)

> ⚠️ **WARNING:** Minimum **5 entries**, spread over **different dates**. Five entries written on the same day, or written all at once at the end, will lose marks and look like a copy. Entry dates should be **between the start of the assignment and the deadline (November 14, 2026)**.
>
> 💡 **TIP:** Write an entry at the **end of each work session**, while you still remember what happened. It takes 5 minutes.
>
> 💡 **TIP:** Be specific. "Worked on the code" is a weak entry. "Added a `ReentrantLock queueLock` to `ReadyQueue` and wrapped the body of `poll()` in `lock()` / `try` / `finally { unlock() }`" is a strong one.
>
> 📌 **NOTE:** Each entry needs: date and time, what you did, details, challenges, solution, and time spent. Real challenges are fine (and expected). Do not invent fake ones.

## Example Entry (do not copy it, write your own)

### Entry 1 - [November 2, 2026, 4:30 PM]
**What I did**: Forked the repository, set my student ID, and ran the original starter

**Details**:
- Forked the starter repository and renamed it
- Changed student ID on line 304 to my actual ID (441234567)
- Ran the original program: 4 CPUs started, three of them picked `P1`, then `IllegalThreadStateException` and the watchdog stopped the program
- Saved the output in a text file for Question 1
- Committed and pushed: `Set my student ID: 441234567`

**Challenges**: I did not understand why the same process was picked by three CPUs

**Solution**: Read `ReadyQueue.poll()` again and found the `RaceWindow.pause()` between reading the head and removing it

**Time spent**: 45 minutes

---

## Your Development Log

### Entry 1 - [Nov 27, 2026, 10:35 PM]
**What I did**:I forked the starter repository, renamed it, and opened it in VS Code. I ran the starter code and set my student ID.

**Details**:First I ran the code without any change and saved the output. Then I changed the student ID on line 304 to 446050919 and ran it again. I saved this output too, because I need it for Question 1.


**Challenges**:The code did not work well. In the first run, all CPUs crashed with a NullPointerException. In the second run, CPU-1 and CPU-2 took the same process (P1) at the same time, and CPU-1 crashed.

**Solution**:I understood that this is a race condition, because many CPUs use the ready queue at the same time without a lock. I will fix it in Feature 1 with a ReentrantLock.

**Time spent**:50 minutes

---

### Entry 2 - [Nov 28, 2026, 2:50 AM]
**What I did**:I added Feature 1. I protected the ready queue with a ReentrantLock.

**Details**:I added the import and created one lock called queueLock in ReadyQueue. I used it in add(), poll(), processOf() and snapshot() with lock() and try/finally. I used one lock for both list and map because they always change together.


**Challenges**:At first I did not understand why the return in poll() is inside the try block. I was not sure if the lock is released after return.

**Solution**:I learned that the finally block always runs, even after return, so the lock is always released. I ran the program 5 times: no exceptions and no CPU took the same process. Context switches was still 32 instead of 33, which is Feature 2.

**Time spent**:50 minutes

---

### Entry 3 - [Nov 28, 2026, 3:55 AM]
**What I did**: I added Feature 2 (locks on the shared counters).

**Details**: I added three locks, one for each counter. I protected the three update methods and the three getters with try/finally.

**Challenges**: I had to choose one lock for all counters or one lock for each counter.

**Solution**: I chose one lock for each counter because they are independent. Now context switches is 33/33 in every run.

**Time spent**: 35 minutes

---

### Entry 4 - [Nov 28, 2026, 1:00 PM]
**What I did**: I added Feature 3 (counting semaphore instead of busy waiting).

**Details**: I added a Semaphore called readyCount with initial value 0. I call release() in add() and acquire() in CpuWorker before taking a process. I removed the busy waiting code (Thread.sleep(20) and the null check).

**Challenges**: At the end, the CPUs that wait on acquire() would sleep forever because no new process comes.

**Solution**: The CPU that sees the last process complete calls release(totalCPUs) to wake up all CPUs, and they stop. Now all 4 lines are ✔ and busy-waiting polls is 0.

**Time spent**: 65 minutes

---

### Entry 5 - [Nov 28, 2026, 2:15 PM]
**What I did**: I wrote the answers for the 4 technical questions.

**Details**: I used my starter output and my final output for Question 1, and made a table of my locks for Question 2.

**Challenges**: My starter run showed 0 busy-waiting polls because the CPUs crashed early.

**Solution**: I used the number from my run after Feature 1 and 2 (13 polls).

**Time spent**: 1 hour

---

### Entry 6 - [Nov 29, 2026, 12:10 AM]
**What I did**: I wrote the reflection answers and the summaries.

**Details**: I wrote 4 short answers using what I did in the three features.

**Challenges**: It was hard to explain the semaphore with simple words.

**Solution**: I explained it with my own output: the value starts at 0 and becomes 15.

**Time spent**: 80 minutes

---

## Development Log Summary

> 💡 **TIP:** Fill this in **last**, after all entries are written.

**Total time spent on assignment**: [7 hours]

**Most challenging part**: The semaphore and the shutdown in Feature 3.

**Most interesting learning**: A lock fixes a lost update, and a semaphore lets a CPU sleep instead of busy waiting.

**What I would do differently next time**: Start earlier and commit after each small step.

---

# Part B: Reflection (0.5 mark)

> 🛑 **STOP:** Do **not** start this part until you have read the `README.md`, read the **entire** `SchedulerSimulationSync.java`, run it, and finished the three features.
>
> ⚠️ **WARNING:** Each answer must be **5 to 7 sentences**, in **your own words**. Copied or AI-generated answers without understanding get **0 marks for the whole assignment**. You may be asked to explain them in person.
>
> 💡 **TIP:** Mention concrete things you actually did: a method you wrote, an error you hit, a line of output you saw. Generic answers score low.
>
> 💡 **TIP:** Draft your answer in a few bullet points first, then turn them into sentences.

## Question 1: What did you learn about synchronization?

> 💡 **TIP:** Talk about race conditions (read-modify-write), critical sections, mutual exclusion with `ReentrantLock` and `try/finally`, the role of a counting semaphore, and what surprised you when the starter failed.

**Your Answer:** *(5-7 sentences)*

[I learned that a race condition happens when two CPUs use the same data at the same time. In my starter run, the CPUs crashed because one read the queue while the other removed from it. After Feature 2, context switches changed from 32 to 33. A ReentrantLock lets only one thread enter the critical section. I also learned to put unlock() in finally.]

## Question 2: What was the most challenging part of this assignment?

> 💡 **TIP:** Pick **one** specific challenge (understanding why the starter failed, choosing the lock granularity, the initial value of the semaphore, the shutdown of the CPUs, Git, the video) and say *why* it was hard.

**Your Answer:** *(5-7 sentences)*

[The hardest part was the semaphore in Feature 3. I did not understand why the initial value is 0. Then I understood that the queue is empty at the start. The shutdown was also hard, because blocked CPUs wait forever. The last CPU must call release(totalCPUs) to wake them up.]

## Question 3: How did you overcome the challenges you faced?

> 💡 **TIP:** Describe your method: reading the slides and the documentation, adding `System.out.println` to debug, running the program many times, re-reading the README, testing after each small change, asking for help.

**Your Answer:** *(5-7 sentences)*

[I did one feature at a time. After each change, I ran the program 5 times. I checked the verification block every time. I read my output line by line to see which CPU took which process. When I did not understand something, I asked for an explanation and then tested it.]

## Question 4: Where can synchronization concepts be applied in real-world applications?

> 💡 **TIP:** Use real applications you know (banking and money transfers, ticket or seat booking, a shared counter on a website, a print queue, a database) and connect each one to what you built here (shared data, critical section, lock or semaphore).

**Your Answer:** *(5-7 sentences)*

[In banking, a lock stops a lost update when two people use the same account. In seat booking, it stops two people from booking the same seat. A website visitor counter is like my context switch counter. A print queue is like my ready queue. All of them have shared data and a lock or semaphore.]

### Optional: What would you like to learn more about?

[Any topics related to synchronization or operating systems that you're curious about?]

### Optional: How confident do you feel about synchronization concepts now?

[Beginner / Intermediate / Confident. What do you understand well? What needs more practice?]

### Optional: Feedback on the assignment

[Any comments? Was it helpful? Too easy or hard? Suggestions?]

---

# Part C: Technical Answers (0.5 mark)

> 🛑 **STOP:** You cannot answer these questions without understanding the code. Re-read `SchedulerSimulationSync.java` and **run it** first. Your answers must reference **your own code and your own output** (your student ID makes your output and your expected values unique).
>
> ⚠️ **WARNING:** Each answer must be **3 to 5 sentences**, with specific examples from your code or output. Use correct terms: race condition, critical section, mutual exclusion, mutex lock, semaphore, busy waiting, deadlock, producer, consumer.
>
> 💡 **TIP:** Keep the output of the **original starter** and the output of your **final version** in text files or screenshots, so you can copy real snippets for Question 1.

## Question 1: Race Condition in Your Own Output

**Question**: Run the **original starter** (before any fix) and paste the **verification block** of that run. Which value was wrong (expected vs observed)? Explain **step by step**, with two named threads/CPUs, how **one lost update** happens on one of the shared variables (read, `RaceWindow.pause()`, write). Why can the same bug happen on a real machine even without `RaceWindow`, and why is it hard to detect?

> ⚠️ **WARNING:** The snippet must come from **your own run** (with your student ID), not from a classmate or from this README.
>
> 💡 **TIP:** Use a small timeline: *CPU-1 reads `contextSwitchCount` = 12 → CPU-2 reads 12 → CPU-1 writes 13 → CPU-2 writes 13 → one increment is lost.* If your starter run crashed before printing numbers, run it several times (or paste the exception and the watchdog message and explain it).

**Your Answer:** *(3-5 sentences)*

[In my starter run, all counters were 0 instead of 33, 15 and 122042. Both CPUs crashed with a NullPointerException, because one CPU read the queue while the other CPU removed from it. On a real machine, the OS can stop a thread between the read and the write, even without RaceWindow. It is hard to detect because it happens rarely and randomly.]

Verification block of the **original starter**:
```
[Exception in thread "CPU-2" Exception in thread "CPU-1" java.lang.NullPointerException: Cannot read field "next" because "this.next" is null
        at ReadyQueue.snapshot(SchedulerSimulationSync.java:151)

═══ VERIFICATION (expected values are computed from YOUR seed) ═══
  Context switches (quanta executed)     expected 33       observed 0        ✘ MISMATCH
  Completed processes                    expected 15       observed 0        ✘ MISMATCH
  Total service time (ms)                expected 122042   observed 0        ✘ MISMATCH
  Busy-waiting polls (must be 0)         expected 0        observed 0        ✔
  ✘ At least one check failed (see the ✘ lines above): a race condition or busy waiting is still present.]
```

Verification block of **my final version**:
```
[═══ VERIFICATION (expected values are computed from YOUR seed) ═══
  Context switches (quanta executed)     expected 33       observed 33       ✔
  Completed processes                    expected 15       observed 15       ✔
  Total service time (ms)                expected 122042   observed 122042   ✔
  Busy-waiting polls (must be 0)         expected 0        observed 0        ✔
  ✔ All shared values are consistent.]
```

**Explanation of the timeline:**
[CPU-1 reads contextSwitchCount = 12, then pauses.
CPU-2 also reads 12.
CPU-1 writes 13, and CPU-2 also writes 13.
The result is 13 instead of 14: one update is lost.]

## Question 2: Critical Sections and Lock Granularity

**Question**: List the **critical sections** you protected (variables and methods) and the lock(s) you used. **Lock granularity:** did you use **one lock** for the three statistics or **one lock per variable**? Why, and what is the trade-off? Why is the **ready queue** protected by a **different** lock than the statistics? Explain how your solution provides **mutual exclusion**, and discuss **progress** and **bounded waiting** (a default `ReentrantLock` is not fair: what does that imply?).

> 💡 **TIP:** The three counters are independent: does updating `contextSwitchCount` need to block an update of `totalServiceTime`? Also think about what could go wrong (deadlock, or long waiting) if the queue lock and the statistics lock were the **same** lock and a thread held it while doing something slow.

**Your Answer:** *(3-5 sentences)*

[I used one lock for each counter because they are independent, so CPUs wait less. The ready queue has its own lock because it is different data. Only the thread with the lock can enter, and unlock() is always in finally, so mutual exclusion and progress are guaranteed. A default ReentrantLock is not fair, so a thread could wait longer than others.]

| Critical section (variable / method) | Lock used | Why it needs protection |
|---|---|---|
| [e.g., `ReadyQueue.poll()`] | [lock name] | [reason] |
| `ReadyQueue.add()` | `queueLock` | Many CPUs add to the queue |
| `ReadyQueue.poll()` | `queueLock` | Two CPUs could take the same process |
| `ReadyQueue.processOf()` | `queueLock` | The map can change while reading |
| `ReadyQueue.snapshot()` | `queueLock` | The list can change while reading |
| `incrementContextSwitch()` | `contextSwitchLock` | Lost update |
| `getContextSwitchCount()` | `contextSwitchLock` | Safe read |
| `incrementCompletedProcess()` | `completedLock` | Lost update |
| `getCompletedProcessCount()` | `completedLock` | Safe read |
| `addServiceTime()` | `serviceTimeLock` | Lost update |
| `getTotalServiceTime()` | `serviceTimeLock` | Safe read |

## Question 3: Busy Waiting vs Semaphore

**Question**: Describe the **busy waiting** of the starter and its cost (give the `Busy-waiting polls` number from your **starter** run). What does the **value of your semaphore** represent? What is its **initial value** and why? What is its value right after the `numProcesses` initial `add()` calls? Why does the last CPU call `release(totalCPUs)` at the end, and what would happen if it did not?

> 💡 **TIP:** Think about what a CPU does when the queue is empty in the starter, and what a CPU does in your final version (is it running, ready or blocked?). Also check what happens to a CPU blocked in `acquire()` when no process will ever be added again.

**Your Answer:** *(3-5 sentences)*

[In the starter, a CPU that found the queue empty slept 20 ms and checked again, which wastes CPU time. My starter run showed 0 polls because the CPUs crashed early, but after Feature 1 and 2 it was 13. My semaphore counts the processes in the queue: it starts at 0 (empty queue) and becomes 15 after the initial add() calls. The last CPU calls release(totalCPUs) to wake up the blocked CPUs, otherwise they wait forever.]

## Question 4: Classical Problems and Deadlock

**Question**: The CPUs and the ready queue look like a classical synchronization problem of Chapter 5. **Name it**, and say who plays the **producer** and the **consumer** roles (careful: here the CPUs also re-enqueue processes). If the ready queue were **bounded** (capacity `K`), name the **three semaphores** you would need and their **initial values**. Describe a **deadlock scenario** that appears if a thread acquired the **mutex before** waiting on the semaphore (or if two locks were acquired in different orders), and say **which of the four necessary conditions** you would break to prevent it.

> 💡 **TIP:** Recall the bounded-buffer solution of the slides (`empty`, `full`, `mutex`) and the order of `wait()` calls in the producer and the consumer. For the deadlock, think about a producer that holds the mutex while waiting for a free slot that only a consumer (who needs the mutex) can create.

**Your Answer:** *(3-5 sentences)*
This is the Producer-Consumer problem. A deadlock happens if a thread holds the mutex while waiting on a semaphore. To avoid it, wait on the semaphore first, then take the mutex.
**Classical problem and roles**:
[Producer-Consumer; Producers: main and the CPUs that put a process back. Consumers: the CPUs that take a process.]

**Semaphores for a bounded queue (name and initial value)**:
[mutex = 1, empty = K, full = 0.]

**Deadlock scenario and prevention**:
[A producer holds the mutex and waits for a free place, but the consumer needs the mutex to free a place. Both wait forever. I would break "hold and wait".]

## Summary

**Key concepts I understood through these questions:**
1. A race condition loses an update when two threads read and write together.
2. A ReentrantLock gives mutual exclusion, and unlock() must be in finally.
3. A semaphore replaces busy waiting, and the last CPU must wake up the others.

**Concepts I need to study more:**
1. Deadlock and the four necessary conditions.
2. Fair locks and bounded waiting.

---

# ✅ Final Checklist (complete before submitting)

> ⚠️ **WARNING:** Go through every line. Blackboard does not accept submissions after the deadline, which is **November 14, 2026**.

**Repository**
- [x] Repository is **PUBLIC** (Settings → Danger Zone → Visibility)
- [x] Repository is renamed to `OS-Assignment3-YourFirstName-YourLastName`
- [x] GitHub account uses the university email (`@std.psau.edu.sa`)

**Code**
- [x] Student ID is set in `SchedulerSimulationSync.java` (line 304)
- [x] My code is based **only** on the starter of this repository (nothing copied from previous assignments)
- [x] Code compiles and runs with no errors, and terminates by itself (no `⛔ WATCHDOG`)
- [x] Feature 1 (ready queue lock), Feature 2 (statistics locks) and Feature 3 (semaphore, no busy waiting) all work
- [x] **The four verification lines are ✔ in 5 consecutive runs**
- [x] Every lock is released in a `finally` block
- [x] `RaceWindow`, `Config`, the verification block and the watchdog are **unchanged**
- [x] Each feature has clear comments

**Commits**
- [x] **At least 4 meaningful commits, ideally 7 or more**
- [x] **One commit per feature**
- [x] Commits are spread over **different dates** (not all in the last hour)
- [x] Everything is **pushed** to GitHub

**This file (`MY_WORK.md`)**
- [x] Full name and student ID filled in at the top
- [x] Development log has **5+ entries** on different dates
- [x] Reflection: 4 questions, 5-7 sentences each
- [x] Technical answers: 4 questions, 3-5 sentences each, with examples from **your** output (starter output **and** final output pasted in Question 1)
- [x] No `[...]` placeholders left
- [x] No section headers deleted

**Video**
- [x] 2-3 minutes long, named `StudentID_Assignment3_Demo.mp4`
- [x] Shows your name, ID, repository, 3 features (and your lock granularity choice), IDE execution with the verification block, one synchronization concept, and commit history
- [x] Link is **public** (tested in an incognito window) and pasted in the **Video Link** section above

**Blackboard**
- [x] Submit **only** the link to your public GitHub repository

> 🎯 **Good luck!** Start early, commit regularly, and make sure you can explain every line you submit.
