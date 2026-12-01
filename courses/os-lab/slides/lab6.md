
## egos Lab 6 · File system
### From numbered disk blocks to files and folders
BACSE106 · EGOS book P6 · branch `main`


---

## 🎯 By the end of this lab you can…
1. **Explain** an inode, and how a directory is just a file of `name number` pairs
2. **Use** the inode-store interface: `getsize`, `setsize`, `read`, `write`
3. **Design** an on-disk layout: superblock, inode blocks, FAT blocks, data blocks
4. **Implement** a linked-list (FAT-like) file system and **test** it with trace files

---

## 💽 What `mkfs` puts on the disk
```text
[INFO] Load ino=5, 349 bytes                 ← /home/yunhao/README
[INFO] Load ino=7, cat.elf: 15600 bytes      ← ceil(15600/512) blocks
[INFO] Load ino=6, ./ 6 ../ 0 cat 7 … echo 16  ← the /bin directory itself
```
| Inode | Directory | Contents |
|---|---|---|
| 0 | `/` | `./ 0 ../ 0 home/ 1 bin/ 6` |
| 2 | `/home/yunhao` | `./ 2 ../ 1 README 5` |

Blocks are 512 bytes. 128 inodes in total.

---

## 🔌 The inode-store interface
```c
struct inode_store {
    int (*getsize)(inode_intf self, uint ino);
    int (*setsize)(inode_intf self, uint ino, uint newsize);
    int (*read)   (inode_intf self, uint ino, uint offset, block_t* block);
    int (*write)  (inode_intf self, uint ino, uint offset, block_t* block);
    void* state;     // e.g. the disk below this layer
};
```
- Like a class with 4 methods: file systems **stack** on top of each other
- `read(fs, 16, 4, &b)` = "block 4 of inode 16" (`echo` has 20 blocks)

---

## 🪜 The starting point: `file0.c`
```c
#define DUMMY_DISK_OFFSET(ino, offset) ino * 128 + offset
int mydisk_read(inode_intf self, uint ino, uint offset, block_t* block) {
    inode_intf below = self->state;
    return below->read(below, 0, DUMMY_DISK_OFFSET(ino, offset), block);
}
```
- Every inode gets a fixed 128 blocks: **wasteful**, and `getsize`/`setsize` just stop
- Set **`FILESYS = 0`** in the `Makefile` so `mkfs` and egos use *your* `file0.c`

---

## 🔗 Your design: linked lists (like FAT)
```c
struct inode { int size, head; } inodes[128];    // on disk, not in memory!
struct entry { int next; } FAT_entry[N];         // next block, or -1
```
Inode 28 = blocks 100 → 202 → 432: `head=100`, `FAT[100]=202`, `FAT[202]=432`, `FAT[432]=-1`

| Blocks | Holds |
|---|---|
| 0 | **superblock**: `I`, `F`, head of the free list |
| 1 … I | **inodes** (8 bytes each, 64 per block) |
| I+1 … I+F | **FAT entries** (4 bytes each, 128 per block) |
| I+F+1 … N | **data** blocks, unused ones on the free list |

---

## 🛠️ What you build
1. `mydisk_create`: format the disk (compute `I`, `F`; all inodes `size 0, head -1`; free list `I+F+1..N`; write the superblock)
2. `mydisk_read`: find the inode, check `offset < size`, walk `offset` links, read the block
3. `mydisk_write`: same, but if `offset ≥ size`, **take `offset − size + 1` blocks from the free list** (the tricky part)
4. `getsize`, `setsize` (start with size 0: give all blocks back)
5. Trace tests in `tests/*.txt`, and `reports/lab6.md`

---

## 🧪 Testing with tiny-test
```text
W:0:0:123456789      write inode 0, block 0, filled with 123456789
W:1:1:333333
R:1:1:333333         read it back and check the content
S:1:0                setsize(inode 1, 0)
G:1:0                getsize(inode 1) must be 0
```
- A tiny disk: 16 blocks of 32 bytes, so you can **see** every block change
- Any `!!ERROR` line = a failed check. The grader runs the course trace **and** your `tests/*.txt`

---

## ✅ Expected outcome (what the grader checks)
- `Makefile` says `FILESYS = 0`
- egos boots on your file system: `ls` → `README`, `cat README` works, `echo Hello` works
- `cd ..`, `cd ..`, `cd bin`, `ls` → lists `echo`, `cat`, `ls`… (directories through 3 inodes)
- Your `file0.c` builds in tiny-test; the course `trace.txt` and **your own traces** give no `!!ERROR`

---

## 🐞 Debugging tips
- Test in **tiny-test first** (seconds, printable disk); boot egos last
- Read-modify-write: read the inode or FAT block, change **one** entry, write the block back
- Off by one: block `b`'s FAT entry is in FAT block `b / 128`, slot `b % 128`
- Corner cases: offset far past the end, `setsize` to 0 then grow again, a full disk

---

## ❓ Explain in your report (and in the viva)
1. Draw your on-disk layout: where are the inode table, the free list and the data blocks?
2. What happens to the free list when a file shrinks (`setsize`)?
3. Which of your trace tests covers a corner case, and which one?

---

## 📚 Sources
- EGOS book P6, File System: EGOS P6 - File System
- tiny-test (Yunhao Zhang): tiny-test README
- Northeastern CS6640 Lab 7, File System: NEU 25spring - OSI Lab7 File System
- Code: `library/file/{file0.c,file1.c,inode.h}`, `tools/mkfs.c`, `apps/system/sys_file.c`
