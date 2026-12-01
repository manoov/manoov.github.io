
## egos Lab 4 · System calls and protection
### How a program asks the kernel for help, and why it can't wreck the kernel
BACSE106 · EGOS book P3 · branch `main`


---

## 🎯 By the end of this lab you can…
1. **Tell apart** interrupts and exceptions using `mcause`
2. **Trace** a system call: `ecall` → `trap_entry` → `excp_entry` → `proc_try_syscall`
3. **Add** a new request type (`PROC_SLEEP`) and a kernel function (`proc_sleep`)
4. **Protect** kernel memory with PMP, run apps in **user mode**, and **kill** apps that fault

---

## 🧾 `mcause`: why did we enter the kernel?
```c
void kernel() {
    int mcause_val, id;
    asm("csrr %0, mcause" : "=r"(mcause_val));
    id = mcause_val & 0x3FF;
    if (mcause_val & (1 << 31)) { if (id == 7) proc_yield(); }        // interrupt: timer
    else { if (id >= 8 && id <= 11) handle_system_call();             // exception: ecall
           if (id == 1 || id == 5 || id == 7) handle_memory_access_fault(); }
}
```
Bit 31 = interrupt. Interrupts come from devices; exceptions come from an instruction.

---

## 📨 System calls in egos = messages
```c
void sys_send(int receiver, char* msg, uint size) {
    sc->type = SYS_SEND;  sc->receiver = receiver;
    memcpy(sc->content, msg, size);
    asm("ecall");                       // trap into the kernel
}
```
- Only **two** system calls: `SYS_SEND`, `SYS_RECV` (blocking IPC)
- Services are **processes**: `GPID_PROCESS`, `GPID_FILE`, `GPID_TERMINAL`, `GPID_SHELL`
- The kernel copies the request, adds **4 to `mepc`** (skip the `ecall`), and retries until a receiver is ready

---

## 😴 Part 1: `sleep` (book steps 1–7)
```mermaid
sequenceDiagram
  participant A as app "sleep"
  participant P as GPID_PROCESS (sys_proc.c)
  participant K as grass: proc_sleep / proc_yield
  A->>P: PROC_SLEEP, usec (sys_send)
  P->>K: grass->proc_sleep(pid, usec)
  K->>K: wake_time = now + usec × 10
  Note over K: proc_yield skips it until mtime ≥ wake_time
```
Also: when **no** process can run, `proc_yield` must wait instead of `FATAL`.

---

## ⚠️ The 4-core catch (from our test run)
The book says you may assume `GPID_PROCESS` handles the request "before the kernel reschedules" the sleeper.
**On 4 cores that's false:** the app kept running on another core and printed *Woke up* after **58 ms**.

**Fix:** `sleep()` waits for a reply (`sys_recv`), and `GPID_PROCESS` replies **after** calling `proc_sleep`. Then the wake-up comes after 5.0 s.

---

## 🛡️ Part 2: protect the kernel (PMP)
User mode can access **nothing** by default. Grant two regions (NAPOT):

| Region | Range | Rights |
|---|---|---|
| the app's code, data, heap, stack | `[0x80200000, 0x80400000)` (2 MB) | R W X |
| the shell's working directory | `[0x80102000, 0x80103000)` (4 KB) | R W |

```c
pmpaddr = (base | (size/2 − 1)) >> 2;     // NAPOT encoding
pmpcfg  = 0x18 (NAPOT) | X W R bits;
```

---

## 🔐 Switch privilege modes
- `mstatus.MPP` (bits 11–12) = the mode **`mret` will enter**
- In `proc_yield`: kernel processes (`pid < GPID_USER_START`) → `11` (machine); everyone else → `00` (user)
- Trap in: CPU switches to machine mode by itself; `mret` out: mode from `MPP`

Then in `excp_entry`: if a **user** process faults, kill it (and tell `GPID_PROCESS`, so the shell gets its prompt back).

---

## ✅ Expected outcome (what the grader checks)
```text
➜ /home/yunhao sleep
Start to sleep for 5000000 microseconds.
Woke up again after 5000000 microseconds.        ← ≥ 4.5 s later
➜ /home/yunhao crash1
_sbrk: heap grows too large
[INFO] process 7 terminated with exception 7
➜ /home/yunhao crash2
[INFO] process 8 terminated with exception 7
➜ /home/yunhao ls
./     ../     README
```
No `[FATAL]`. Choose `1` (software TLB). (Real output from a test solution.)

---

## 🐞 Debugging tips
- Break on `excp_entry`; `p id`, `p/x $mepc`: which instruction faulted?
- `info registers mstatus`: check MPP before the `mret`
- Everything faults after your PMP change? You took away the kernel processes' access: keep them in machine mode
- `sleep` returns at once? See the 4-core slide

---

## ❓ Explain in your report (and in the viva)
1. Why does the kernel add 4 to `mepc` after an `ecall`?
2. What do the two PMP regions protect, and why is the second one not executable?
3. Why must `mstatus.MPP` be set before `mret`, not after?

---

## 📚 Sources
- EGOS book P3, System Call and Protection: EGOS P3 - System Call and Protection
- Northeastern CS6640 Lab 4, OS protections: NEU 25spring - OSI Lab4 OS Protections—Exception, Privilege levels, and Memory protection
- RISC-V privileged spec: `mcause`, PMP (ch. 3.7), `mstatus`
- The 4-core sleep pitfall: our own test run, 2026-12-01
