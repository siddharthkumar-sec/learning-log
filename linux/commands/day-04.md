# Day 04: Hidden Files, Linux Root Hierarchy, Wildcards & Pipes

**Date:** December 25, 2026  
**Environment:** Ubuntu (WSL2 on Windows 11)  
**Progress:** `15% → 18%` (Phase 1 Practical Complete; Homework 2 next)  
**Topic:** `ls -la`/`-lah`, Root (`/`) directories, Wildcards (`*`), and Pipes (`|`)

---

## 1. Commands & Concepts Learned

| Command / Concept | Purpose | Example |
| :--- | :--- | :--- |
| `ls -la` | Show all files (including hidden `.` files) in long format | `ls -la` |
| `ls -lah` | Same as `-la` with human-readable sizes (KB/MB) | `ls -lh /etc/wsl.conf` |
| `/` (Root) | Top-level directory of the entire Linux filesystem | `ls /` |
| `*` (Wildcard) | Match any number of characters for bulk file operations | `mv *.log ~/linux-homework-1/logs/` |
| `|` (Pipe) | Send stdout of one command directly as stdin to the next | `grep -i "error" app.log \| wc -l` |

---

## 2. Key Linux Root Directories

- `/home` — Personal directories for normal users (`/home/siddharth`)
- `/etc` — System and application configuration files (e.g., `/etc/wsl.conf`, owned by `root`)
- `/var/log` — Real system and server log files
- `/usr` — Installed programs, binaries, and shared files
- `/tmp` — Temporary files cleared on reboot
- `/mnt` — Mounted drives (in WSL, Windows `C:` is at `/mnt/c`)

---

## 3. Key Lessons & Mistakes Fixed

- **Username fix (WSL):** Renamed Linux user, home directory, and group cleanly from `siddhath` to `siddharth` via `wsl -u root` (`usermod -l`, `usermod -d -m`, `groupmod -n`) and `/etc/wsl.conf`.
- **Leading `/` matters:** `/log` targets root; `log/` targets the current directory.
- **Source location matters:** `mv *.log` looks only inside the current working directory. Use a full source path (`~/day4-linux/log/*.log`) or `cd` into the source folder first.
- **Pipes avoid temp files:** Chaining `grep | wc -l` or `ls /etc | wc -l` gives instant results without cluttering disk with intermediate files.

---

## 4. Hands-On Practice Summary

```bash
mkdir -p ~/day4-linux && cd ~/day4-linux
touch normal.txt .hidden.txt
ls -la
ls /
ls -lh /etc/wsl.conf
touch a.log bs.log game.log && mkdir log
mv *.log log/
cd log && mv *.log ~/linux-homework-1/logs/
cd ~/linux-homework-1/logs/server
grep -i "error" app.log | wc -l
grep -i "error" app.log | head -n 2
ls /etc | wc -l
```