
## egos Lab 5 · Virtual memory
### Same address, different memory: the illusion every process lives in
BACSE106 · EGOS book P4 · branch `main`


---

## 🎯 By the end of this lab you can…
1. **Explain** why two processes can both use address `0x803FFFFC` and see different data
2. **Compare** the software TLB (PMP + copying) with **Sv32 page tables**
3. **Translate** a virtual address by hand: `satp` → root table → leaf table → page
4. **Build** one page table per process, switch `satp`, and report the memory overhead

---

## 🪞 The illusion
- Every egos process uses `0x80400000` as the top of its stack (`APPS_STACK_TOP`)
- Two processes run `lw a0, 0(0x803FFFFC)`: **same instruction, different bytes**
- The CPU must **translate** each virtual address to a different physical one

**Threads vs processes:** threads share memory (P1); processes don't. Virtual memory is what keeps them apart.

---

## 📦 Version 1: software TLB (already in egos)
- PMP (Lab 4) only lets user code touch `[0x80200000, 0x80400000)`
- On a context switch, the kernel **copies** the next process's pages *into* that region, and the old ones out
- About 20 lines of code, no extra CPU support, but **copying memory is slow**

`mmu_map(pid, vpage, ppage)` records a mapping · `mmu_switch(pid)` makes `pid`'s pages current

---

## 🌳 Version 2: Sv32 page tables
| Step | Uses | Gives |
|---|---|---|
| 1 | CSR **`satp`** (MODE = 1) | PPN of the **root table** (1024 PTEs, one 4 KB page) |
| 2 | **VPN[1]** = address bits 31..22 | root entry → PPN of a **leaf table** |
| 3 | **VPN[0]** = bits 21..12 | leaf entry → PPN of the **4 KB page** |
| 4 | **offset** = bits 11..0 | the byte inside that page |

A page-table entry is `(PPN << 10)` OR its flags; flags `0x1F` = **V**alid **R**ead **W**rite e**X**ecute **U**ser.

---

## ✍️ Worked example (from the book)
Translate **`0x803F_EXXX`**:
| Step | Value |
|---|---|
| `satp` | `0x800805F1`: MODE=1, root table at PPN `0x805F1` (`0x805F_1000`) |
| VPN[1] = top 10 bits | `0x200` → **root[512]** = `0x2014541F` → leaf at `0x8051_5000` |
| VPN[0] = next 10 bits | `0x3FE` → **leaf[1022]** = `0x2012B41F` → page `0x804A_D000` |
| result | `0x804A_DXXX` |

---

## 🛠️ What you build (`earth/cpu_mmu.c`)
1. Read `setup_identity_region` and `pagetable_identity_map` (an identity map: virtual = physical)
2. `page_table_map(pid, …)`: on first use, create a **root and leaf tables for `pid`**; system pages identity-mapped, app pages mapped to their physical pages
3. `page_table_switch(pid)`: write `pid`'s root table into **`satp`**
4. `page_table_translate(pid, vaddr)`: walk the tables, return the physical address
5. Kill faulting processes (exception 15) and print the overhead in `mmu_free()`

---

## ✅ Expected outcome (what the grader checks)
```text
Enter 1: software TLB.          ← press 0 this time: page tables
[INFO] Page table translation is chosen
➜ /home/yunhao echo Hello, World!
Hello, World!
[INFO] mmu_free() released 11 pages (2 are page tables) for process 6
➜ /home/yunhao crash1
_sbrk: heap grows too large
[INFO] process 7 terminated with exception 15
```
Then `cat README`, `crash2` and `ls` work, with no `[FATAL]`.

---

## 🧠 What the grader cannot see
The automatic checks pass even with **one shared identity map**: `echo` still works!
- The **review** reads your `page_table_map`: is there **one root table per process**?
- In the **viva** you'll translate an address by hand, and explain your `mmu_free` numbers

---

## 🐞 Debugging tips
- Faults right after boot? Translation starts at the `mret` in `grass/init.c`: your identity map is wrong
- `p/x $satp` while stopped · print a PTE: `p/x ((uint*)root)[512]`
- Exception 12/13/15 = instruction/load/store **page fault**: check V, R, W, X, U
- Remember that the kernel (machine mode) always uses **physical** addresses

---

## ❓ Explain in your report (and in the viva)
1. Translate `0x803FE123` by hand: which root entry, which leaf entry, which offset?
2. Explain your `mmu_free()` numbers: how many pages, and why that many page tables?
3. In your design, what would make two processes "threads" of one process?

---

## 📚 Sources
- EGOS book P4, Virtual Memory: EGOS P4 - Virtual Memory
- Northeastern CS6640 Lab 5, Virtual Memory: NEU 25spring - OSI Lab5 Virtual Memory
- RISC-V privileged spec, Sv32 (ch. 12.1.11 and 12.3 in the book's reference)
