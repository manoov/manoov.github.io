
## egos Lab 1 · Hello, World! and `printf`
### What really happens when a C program prints
BACSE106 · EGOS book P0 · branch `hello`


---

## 🎯 By the end of this lab you can…
1. **Read** a function's RISC-V instructions in `hello.lst` and match them to the C code
2. **Name** the 3 instruction types: integer computation, control transfer, memory access
3. **Locate** the 4 memory regions: code, data, heap, stack
4. **Extend** `printf` with `%c %x %u %p %llu`, and give it a `malloc`'d buffer

---

## 🧭 No OS yet: just the CPU and memory
```sh
git checkout hello && make qemu
```
```text
qemu-system-riscv32 -nographic -machine virt -smp 1 -m 4M -bios hello.bin
Hello, World!
```
- Three files: `hello.s` (first instructions), `hello.c`, `hello.lds` (memory layout)
- `ENTRY(_start)` in `hello.lds`: the CPU starts at `_start`, at address `0x80000000`

---

## ⚙️ Before `main()`: two instructions
```asm
_start:
    li   sp, 0x80400000   # integer computation: set the stack pointer
    call main             # control transfer: pc = main, ra = return address
```
- `sp` = where `main`'s **stack** starts (it grows **down**)
- `ra` = where `main` returns to (`call _end` in `hello.s`)

---

## 🔍 Inside `main()` (from `hello.lst`)
```text
80000078:  addi sp,sp,-32      # prologue: a 32-byte stack frame
8000007c:  sw   ra,28(sp)      # memory access: save ra on the stack
80000088:  lui  a5,0x80000
8000008c:  addi a5,a5,184      # a5 = 0x800000b8 = address of "Hello, World!\n\r"
80000094:  li   a1,15          # 2nd argument: length 15
8000009c:  jal  terminal_write # call
800000a8:  lw   ra,28(sp)      # epilogue: restore ra
800000b0:  addi sp,sp,32
800000b4:  ret
```
`a0`/`a1` carry arguments; `a0` also carries the return value.

---

## 🧱 The four memory regions
| Region | Sections | Where (in `hello.lds` / `hello.s`) |
|---|---|---|
| **code** | `.init`, `.text` | from `0x80000000` |
| **data** | `.rodata`, `.data`, `.bss` | right after the code |
| **heap** ↑ | grows with `_sbrk` | `__heap_start` … at most `0x80200000` |
| **stack** ↓ | grows down | from `0x80400000` (`li sp` in `_start`) |
- `terminal_write` writes each character to address `0x10000000`: the **UART**. That's memory-mapped I/O, and it's how the text reaches your screen
- Heap and stack must never meet: `_sbrk` refuses to grow the heap past `__heap_end`

---

## 🧩 `printf` = `format_to_str` + `terminal_write`
```c
void format_to_str(char* out, const char* fmt, va_list args) {
    for (out[0] = 0; *fmt != '\0'; fmt++) {
        if (*fmt != '%') strncat(out, fmt, 1);
        else { fmt++;
            if (*fmt == 's') strcat(out, va_arg(args, char*));
            else if (*fmt == 'd') itoa(va_arg(args, int), out + strlen(out), 10);
        }
    }
}
```
- `va_arg` reads the next argument. Look at its instructions in `hello.lst`: just loads and stores, no call

---

## 🛠️ What you build
1. Uncomment `format_to_str()`, `printf()` and `_sbrk()`
2. Add `%c`, `%x`, `%u` (use `utoa`), `%p`, and `%llu` with **your own `ulltoa`** (8-byte numbers)
3. Write `format_to_str_len()`; then `printf` does `malloc(len + 1)`, formats, prints, `free`s
4. Keep the six test lines from `LABS.md` in `main()`
5. Write `reports/lab1.md`

---

## ✅ Expected outcome (what the grader checks)
```text
Hello, World!
egos-2000 is awesome!
$ is character $
0 is character 0
4d2 is integer 1234 in hexadecimal
4294967295 is the maximum of unsigned int
0x80002764 is the hexadecimal address of the hello-world string
18446744073709551615 is the maximum of unsigned long long
```
The address differs by build. (This is real output from a test solution.)

---

## 🐞 Debugging tips
- F5 → **Debug hello (hello branch)**; break on `format_to_str`; watch `out` grow
- `x/s msg` in the Debug Console prints the string at `msg`
- Wrong `%llu`? Print the two 4-byte halves with `%x` first
- `_sbrk: heap grows too large` means you asked for more than 2 MB of heap

---

## ❓ Explain in your report (and in the viva)
1. Why is `main()`'s stack frame 32 bytes, and where is `ra` saved?
2. Why did the hello-world string move from `0x800000b8` once you added `printf`?
3. Where are the heap's start and end defined, and what stops the heap from running into the stack?

---

## 📚 Sources
- EGOS book P0, Hello, World!: EGOS P0 - Hello, World!
- Northeastern CS6640 Lab 1 (setup, memory and pointer exercises): NEU 25spring - OSI Lab1 Setup and hello world
- Starter `hello` branch: `hello.s`, `hello.c`, `hello.lds`
