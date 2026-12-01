
## egos Lab 3 · Preemptive scheduling and MLFQ
### The timer takes the CPU away, and the scheduler decides who gets it next
BACSE106 · EGOS book P2 · branch `main`


---

## 🎯 By the end of this lab you can…
1. **Explain** how a timer interrupt reaches the kernel: `mtvec`, `mtime`/`mtimecmp`, `mie.MTIE`, `mstatus.MIE`, `mepc`, `mret`
2. **Trace** `trap_entry` → `kernel_entry` → `proc_yield`
3. **Describe** a process's life cycle with `enum proc_status`
4. **Measure** turnaround, response and CPU time, and **implement** a 5-level MLFQ

---

## ⏰ A timer in 4 lines
```c
asm("csrw mtvec, %0" ::"r"(handler));      // 1. where to jump on an interrupt
mtimecmp_set(mtime_get() + QUANTUM);       // 2. ring after QUANTUM ticks (1 tick = 10^-7 s)
asm("csrs mie, %0" ::"r"(0x80));           // 3. mie.MTIE: timer interrupts on
asm("csrs mstatus, %0" ::"r"(0x8));        // 4. mstatus.MIE: interrupts on
```
- On the interrupt the CPU saves `pc` in **`mepc`**, turns interrupts off, jumps to `mtvec`
- `mret` jumps back to `mepc`
- `mtime` counts up by itself; when `mtime ≥ mtimecmp`, the timer fires

---

## 🔀 From interrupt to the next process
```mermaid
sequenceDiagram
  participant P as Process A
  participant T as trap_entry (grass/kernel.s)
  participant K as kernel_entry / proc_yield (kernel.c)
  P->>T: timer interrupt (mepc = A's pc)
  T->>T: save 32 registers below 0x80200000
  T->>K: call kernel_entry
  K->>K: copy mepc + registers into A's PCB, pick B, load B's
  K->>T: return
  T->>P: mret: now running process B
```
`mscratch` holds A's `sp` while `trap_entry` borrows the kernel stack.

---

## 🗂️ Process control block and life cycle
```c
struct process { int pid; struct syscall syscall;
                 enum proc_status status; uint mepc, saved_registers[32]; };
```
```mermaid
flowchart TD
  START((start))
  START -->|proc_alloc| LOADING
  LOADING -->|elf_load done| READY
  READY -->|proc_yield picks it| RUNNING
  RUNNING -->|timer → proc_yield picks another| RUNNABLE
  RUNNABLE --> RUNNING
  RUNNING -->|proc_free| UNUSED
```

---

## 📊 Part 1: life-cycle statistics
Add fields to `struct process`, set them in `proc_alloc`, `proc_yield`, `intr_entry`, print in `proc_free`:
- **turnaround** = termination − creation
- **response** = first scheduled − creation
- **CPU time** = sum of the time actually running
- **timer interrupts** taken while it was running

`mtime_get()` returns ticks of 10^-7 s, so ms = ticks / 10000.

---

## 🪜 Part 2: MLFQ (5 levels)
1. Every process starts at **level 0**
2. At level *i* a process may run **(i+1) × 100 ms**, then drops to level *i+1* (4 is the bottom)
3. `proc_yield` picks a runnable process with the **lowest level**
4. Every **~10 s**, everyone goes back to level 0; keyboard input moves the **shell** to level 0

```c
void mlfq_update_level(struct process* p, ulonglong runtime);
void mlfq_reset_level();
```
Keep calling `proc_try_syscall()` for `PROC_PENDING_SYSCALL` processes.

---

## ✅ Expected outcome (what the grader checks)
```text
➜ /home/yunhao echo Hello
Hello
[INFO] process 6 terminated after 10 timer interrupts, turnaround time: 190ms, response time: 80ms, CPU time: 104ms
```
- One statistics line after each of `echo Hello`, `ls`, `loop 300 silent`, `loop 300`
- With `loop &` twice in the background, `ls` still answers within a few seconds
- No `[FATAL]`. (The numbers vary by machine.)

---

## ⚠️ A trap we fell into: 4 cores
`main` runs egos-2000 on **4 cores** (`-smp 4`). While writing a test solution:
- `proc_yield` scanned pending system calls **once**, in table order
- A send completed on that pass, but the receiver was earlier in the table, so its receive only finished on the *next* pass
- Result: "no process to run", and `[FATAL]`

**Fix:** process pending system calls twice (or loop until nothing changes). Order matters in a kernel.

---

## 🐞 Debugging tips
- F5 → **Debug egos-2000 (main branch)**, type `1` in the QEMU terminal; break on `proc_yield`
- `p proc_set[curr_proc_idx]` · `p/x $mepc` · `info registers mstatus`
- Statistics all 0 ms? You're subtracting `mtime_get()` values in the wrong place
- Shell sluggish with loops running? Check rule 4

---

## ❓ Explain in your report (and in the viva)
1. Why does `loop 500` get almost no timer interrupts while `loop 500 silent` gets many, at a similar CPU time?
2. Which MLFQ rule keeps the shell responsive, and which one prevents starvation?
3. What does `trap_entry` do with `mscratch`, and why?

---

## 📚 Sources
- EGOS book P2, Preemptive Scheduling: EGOS P2 - Preemptive Scheduling
- Northeastern CS6640 Lab 3, Kernel scheduler and MLFQ: NEU 25spring - OSI Lab3 Kernel scheduler and MLFQ
- Code: `earth/cpu_intr.c`, `grass/kernel.s`, `grass/kernel.c`, `grass/process.{h,c}`
- The 4-core pitfall: our own test run, 2026-12-01
