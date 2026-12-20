# Day 03: Editing, Inspecting, Searching & Counting Files in Linux

**Date:** December 20, 2026  
**Environment:** Ubuntu (WSL2 on Windows 11)  
**Progress:** `10% → 15%`  
**Topic:** `nano`, `head`, `tail`, `grep`, and `wc`

---

## 1. Commands Learned

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `nano` | Edit files inside the terminal (`Ctrl+O` save, `Ctrl+X` exit) | `nano notes.txt` |
| `head -n N` | Show the first `N` lines of a file (default: 10) | `head -n 3 notes.txt` |
| `tail -n N` | Show the last `N` lines of a file (default: 10) | `tail -n 2 notes.txt` |
| `grep` | Search for lines matching text (case-sensitive) | `grep "bgmi" notes.txt` |
| `grep -i` | Search case-insensitively | `grep -i "siddharth" notes.txt` |
| `grep -n` | Show line numbers with matching lines | `grep -n "linux" notes.txt` |
| `grep -in` | Combine ignore-case and line numbers | `grep -in "siddharth" notes.txt` |
| `wc` | Print line, word, and byte counts | `wc notes.txt` |
| `wc -l` | Print only line count (`-w` words, `-c` bytes) | `wc -l notes.txt` |

---

## 2. Key Lessons

- **Why `wc` outputs 3 numbers:** Default order is always **Lines → Words → Bytes → Filename**.
- **Invisible characters count:** Spaces and newline characters (`\n` at the end of every line) count as bytes in `wc`. Using `cat -A <file>` reveals trailing spaces and line endings (`$`).
- **Combining flags:** Flags can be chained together, such as `grep -in` instead of writing `grep -i -n`.
- **Log inspection habit:** On large files, prefer `head`, `tail`, and `grep` over `cat` so the terminal is not flooded.

---

## 3. Hands-On Practice Summary

```bash
mkdir day3-linux && cd day3-linux
nano notes.txt
head -n 3 notes.txt
tail -n 2 notes.txt
grep "bgmi" notes.txt
grep -i "siddharth" notes.txt
grep -n "linux" notes.txt
grep -in "siddharth" notes.txt
wc notes.txt
wc -l notes.txt
```

---

## 4. Checklist
- [x] Created and edited a multi-line file with `nano`
- [x] Viewed top and bottom lines using `head` and `tail`
- [x] Searched text with `grep`, `-i`, `-n`, and combined `-in`
- [x] Counted lines, words, and bytes using `wc` and `wc -l`
- [x] Documented Day 3 notes on GitHub