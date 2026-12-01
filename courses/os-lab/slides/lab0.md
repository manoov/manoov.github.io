
## egos-2000 labs · Orientation
### A whole operating system in 2000 lines, and you will rebuild it
BACSE106 Operating Systems · Lab orientation


---

## 🎯 By the end of this session you can…
1. **Name** the three layers of egos-2000 (earth, grass, apps) and say what lives in each
2. **Build** egos-2000 and **run** it in QEMU on your machine
3. **Debug** it with GDB from VS Code: breakpoint, backtrace, variables
4. **Submit** a lab: push, then paste the repo link and the commit ID on Moodle

---

## 🧭 Why egos-2000?
- Real OSes are millions of lines. egos-2000 is **2000 lines of C** you can read **in full**
- It runs on **RISC-V**, in the **QEMU** emulator (or on a real board)
- The labs follow the **EGOS book** (egos.fun), used at **Cornell** (CS4411/5411) and **Northeastern** (CS6640)
- Each lab adds one piece of hardware support **at a time**: no page tables until Lab 5

> "What I cannot create, I do not understand." (Richard Feynman, quoted at the start of the EGOS book)

<!-- EGOS book: Overview -->

---

## 🏗️ Earth, grass and apps (the "egos" name)

```mermaid
flowchart TB
  A["apps: shell, ls, cat, echo, loop… · sys_proc · sys_file · sys_terminal"] --> G
  G["grass: hardware-independent · process control block · scheduler · system calls"] --> E
  E["earth: hardware-specific · tty · disk · timer · memory (MMU)"] --> H["RISC-V CPU (QEMU)"]
```

- `struct earth` and `struct grass` in `library/egos.h` are the **interfaces** between the layers

<!-- egos-2000 README: Earth and Grass Operating System -->

---

## 🗺️ The six labs

| Lab | Topic | Book | Branch |
|---|---|---|---|
| 1 | Hello, World! and `printf` | P0 | `hello` |
| 2 | Cooperative threads | P1 | `thread` |
| 3 | Preemptive scheduling, MLFQ | P2 | `main` |
| 4 | System calls, protection | P3 | `main` |
| 5 | Virtual memory | P4 | `main` |
| 6 | File system | P6 | `main` |

Labs 3 to 6 build on each other in `main`: keep your earlier work.

---

## 🛠️ Tools (one-time setup)
```sh
sudo apt install qemu-system-misc build-essential git curl
git clone https://github.com/<owner>/egos-<team>.git && cd egos-<team>
sh setup.sh     # RISC-V compiler into ~/.local (no sudo), then build + boot
code .
```
- **Compiler:** xPack `riscv-none-elf-gcc` 14.2 (32-bit RISC-V, `-march=rv32ima_zicsr`)
- **Emulator:** `qemu-system-riscv32` (Ubuntu's 8.2.2 works)
- Windows: do all of this inside **WSL2** with Ubuntu 24.04

---

## ▶️ Run it
```text
$ git checkout main && make qemu
[CRITICAL] --- Booting on QEMU with core #0 ---
[SUCCESS] Finished initializing the tty and disk devices
[CRITICAL] Choose a memory translation mechanism:
Enter 0: page tables.
Enter 1: software TLB.          ← press 1
...
[CRITICAL] Welcome to the egos-2000 shell!
➜ /home/yunhao ls
./     ../     README
```
Quit QEMU with **Ctrl+a**, then **x**.

---

## 🐞 Debug it in VS Code
1. Set a breakpoint: click left of a line number (e.g. `terminal_write` in `hello.c`)
2. **F5** → pick the configuration for your branch
3. VS Code runs `make qemu QEMU='qemu-system-riscv32 -s -S'`: QEMU **waits** for GDB on port 1234
4. GDB attaches; you get the **call stack**, **variables**, and **step** buttons

```text
Breakpoint 1, terminal_write (str=0x800000b8 "Hello, World!\n\r", len=15) at hello.c:9
#1  0x800000a0 in main () at hello.c:67
```
(This output is from a real run of the starter.)

---

## 🔁 The lab loop
```mermaid
flowchart LR
  R[Read the book chapter] --> C[Code in VS Code]
  C --> B[make qemu]
  B --> D{Works?}
  D -- no --> G[GDB / print] --> C
  D -- yes --> P[commit + push] --> M[Moodle: link + commit ID]
```
**Reading is part of the lab.** Most "weird" bugs are typos, a forgotten rebuild, or a misread manual. Write down what you expect *before* you debug.

<!-- adapted from Northeastern CS6640 lab policies -->

---

## 📤 Submitting a lab
```text
Repo: https://github.com/<owner>/egos-<team>
Commit: 3f9cb41
```
- Only **that commit** is graded, even if you push later
- Each lab also has a short **report**: `reports/labN.md`
- **Every member commits their own code.** The teacher sees who wrote each line
- In the **viva**, anyone may be asked about any line, and asked to show it running

---

## 📏 How labs are marked (100)
| Part | Points |
|---|---|
| Automatic checks (the exact outputs in `LABS.md`) | 40 |
| Report (`reports/labN.md`: what, why, *explain* answers) | 20 |
| Code quality and correctness (reviewed) | 20 |
| Git history: every member, small clear commits | 10 |
| Viva in the lab | 10 |

---

## ✅ Before the next lab
- [ ] `sh setup.sh` passes on your machine (or lab PC)
- [ ] `make qemu` boots `main` to the shell
- [ ] You hit one breakpoint with F5
- [ ] `TEAM.md` filled in, committed and pushed
- [ ] Read **EGOS book P0: Hello, World!**

---

## 📚 Sources
- EGOS book, Overview and Learning outcomes: egos.fun/book · EGOS 00 - Overview
- egos-2000 README and USAGES (Yunhao Zhang, MIT licence): egos-2000 README · egos-2000 USAGES
- Northeastern CS6640 lab policies: NEU 23fall - CS6640 Labs
- Starter repo: `START-HERE.md`, `LABS.md`
