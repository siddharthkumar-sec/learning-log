# Day 02: File Operations & Redirection in Linux

**Date:** December 19, 2026  
**Environment:** Ubuntu (WSL2 on Windows 11)  
**Progress:** `5% → 10%`  
**Topic:** Writing, Reading, Copying, Moving, Renaming & Deleting Files

---

## 1. Commands Learned

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `echo` | Print text to the terminal | `echo "day 2 start ho gya"` |
| `>` | Redirect output into a file (overwrites existing content) | `echo "I am siddharth." > intro.txt` |
| `>>` | Append output to the end of a file (keeps old content) | `echo "I am a programmer." >> intro.txt` |
| `cat` | Display the contents of a file in the terminal | `cat intro.txt` |
| `cp` | Copy a file to a new file or path | `cp intro.txt backup.txt` |
| `mv` | Rename a file or move it into another directory | `mv learning-log practice.txt` |
| `rm` | Permanently delete a file (no Recycle Bin in Linux) | `rm practice.txt` |
| `rm -r` | Permanently delete a directory and its contents recursively | `rm -r archive/` |
| `mkdir -p` | Create nested directories without errors if they already exist | `mkdir -p project/day2` |

---

## 2. Key Lessons & Gotchas

- **Unclosed Quotes (`>` prompt):** Forgetting a closing `"` leaves the terminal waiting for more input. Press `Ctrl + C` to cancel and return to the normal prompt.
- **No Undo on `rm`:** Deleted files do not go to a Recycle Bin. Always verify the filename and current directory before deleting.
- **Relative vs. Target Paths in `cp`:** Running `cp intro.txt learning-log` inside `~/day2-linux` creates a file named `learning-log` locally instead of copying into `~/learning-log/`. Specify the full/relative path (`~/learning-log/`) when targeting another directory.
- **Exiting Before Deleting:** To delete a directory cleanly, step outside it first (`cd ..`) and then run `rm -r <folder>`.

---

## 3. Hands-On Practice Summary

```bash
mkdir day2-linux && cd day2-linux
echo "I am siddharth." > intro.txt
echo "I am a programmer." >> intro.txt
cat intro.txt
cp intro.txt learning-log
mv learning-log practice.txt
mkdir archive
mv practice.txt archive/
cd archive && rm practice.txt
cd .. && rm -r archive/
```

---

## 4. Checklist
- [x] Practiced `echo`, `>` (overwrite), and `>>` (append)
- [x] Read file contents using `cat`
- [x] Copied, renamed, and moved files using `cp` and `mv`
- [x] Safely deleted files and folders with `rm` and `rm -r`
- [x] Documented Day 2 notes on GitHub