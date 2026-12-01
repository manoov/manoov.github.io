
## egos Lab 2 · Cooperative threads
### One CPU, many stacks: context switching by hand
BACSE106 · EGOS book P1 · branch `thread`


---

## 🎯 By the end of this lab you can…
1. **Explain** what a thread's *context* is: its registers, `sp`, and its own stack
2. **Use** `ctx_start` and `ctx_switch` to start and resume threads
3. **Design** a thread control block (TCB) and implement `thread_create/yield/exit`
4. **Implement** condition variables and run producer–consumer with 1000 threads

---

## 🧵 One stack per thread
```c
void child(void* arg) { printf("%s is running.\n\r", arg); }
int main() {
    thread_init();
    thread_create(child, "Child thread");
    printf("main thread is running.\n\r");
    thread_exit();
}
```
- `thread_create` `malloc`s a 1 KB stack (`STACK_SIZE`) for the child
- Two stacks in memory, one CPU: **which `sp` is loaded = which thread runs**

---

## ⚙️ The two helpers in `thread.s`
```asm
ctx_start:                 ctx_switch:
  addi sp,sp,-128            addi sp,sp,-128
  SAVE_ALL_REGISTERS         SAVE_ALL_REGISTERS
  sw   sp,0(a0)  # save old  sw   sp,0(a0)    # save old sp
  mv   sp,a1     # new stack mv   sp,a1       # other thread's sp
  call ctx_entry             RESTORE_ALL_REGISTERS
                             addi sp,sp,128
                             ret              # returns into the other thread
```
- 128 = 32 registers × 4 bytes. `a0` = *where* to save my `sp`; `a1` = the `sp` to switch to

---

## 🗂️ Thread control block
```c
struct thread {
    int id;
    void* sp;                     // saved sp while not running
    enum thread_status status;    // RUNNING, READY, WAITING, EXITED…
    /* entry function + argument, stack pointer from malloc, … */
};
struct thread TCB[…];  int current;
```
```c
char* stack = malloc(STACK_SIZE);
ctx_start(&TCB[current].sp, stack + STACK_SIZE);   // top of the new stack
```
`ctx_entry()` calls the entry function, then `thread_exit()`.

---

## 🔁 Yield and exit
```mermaid
flowchart TD
  START((start))
  START -->|thread_create ctx_start| RUNNING
  RUNNING -->|thread_yield| READY
  READY -->|picked by another thread's yield/exit| RUNNING
  RUNNING -->|cv_wait| WAITING
  WAITING -->|cv_signal| READY
  RUNNING -->|thread_exit| EXITED
```
- Last thread to exit calls **`_end()`**
- Free an exited thread's stack **later**: never free the stack you're running on. Never `free` main's stack: it wasn't `malloc`'d

---

## 🚦 Condition variables
```c
while (count == BUF_SIZE) cv_wait(&nonfull);   // buffer full: sleep
/* put an item */  cv_signal(&nonempty);       // wake one consumer
```
- `cv_wait`: put me on the CV's queue, mark me WAITING, switch to someone READY
- `cv_signal`: move one waiter from the queue back to READY
- **`while`, not `if`:** when you wake up, someone else may have taken the slot

---

## 🛠️ What you build
1. `struct thread`, the TCB, statuses (`thread.h`)
2. `thread_init`, `ctx_entry`, `thread_create`, `thread_yield`, `thread_exit`
3. `struct cv`, `cv_init`, `cv_wait`, `cv_signal`
4. Print the producer/consumer ID where the code says so
5. Don't change `main()` or the function interfaces; write `reports/lab2.md`

---

## ✅ Expected outcome (what the grader checks)
The provided `main()` creates **500 consumers and 500 producers**. In 10 s the grader expects:
- `main thread exits`
- 100+ lines of producer **and** consumer output
- 50+ different thread IDs (it's not stuck on one pair)
- no crash or hang

(A test solution printed about 118,000 lines from 990 different IDs in 6 s.)

---

## 🐞 Debugging tips
- F5 → **Debug threads (thread branch)**; break on `ctx_entry`: is `current` the new thread?
- `p TCB[current]` and `p *(struct thread*)&TCB[3]` while stopped
- Hangs right away? You switched to a thread whose `sp` was never saved
- Garbage after `thread_exit`? You freed the stack you were still using

---

## ❓ Explain in your report (and in the viva)
1. What exactly does `ctx_start` save, and where?
2. Why can't `thread_exit` free the stack of the thread that's calling it?
3. Why is `cv_wait` called in a `while` loop, not an `if`?

---

## 📚 Sources
- EGOS book P1, Cooperative Threads: EGOS P1 - Cooperative Threads
- Northeastern CS6640 Lab 2, User-level Threading: NEU 25spring - OSI Lab2 User-level Threading
- Starter `thread` branch: `thread.s`, `thread.h`, `thread.c`
