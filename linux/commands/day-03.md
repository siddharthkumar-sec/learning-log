# 🐧 LINUX | DAY 03

\<div align="center">

\<img width="100%" src="[https://capsule-render.vercel.app/api?type=venom&height=190&color=0:090E1A,45:142B4D,100:5427A8&text=DAY%2003&fontColor=FFFFFF&fontSize=55&fontAlignY=40&desc=EDITING%20%7C%20INSPECTING%20%7C%20SEARCHING&descSize=13&descAlignY=63&animation=fadeIn](https://capsule-render.vercel.app/api?type=venom\&height=190\&color=0:090E1A,45:142B4D,100:5427A8\&text=DAY%2003\&fontColor=FFFFFF\&fontSize=55\&fontAlignY=40\&desc=EDITING%20%7C%20INSPECTING%20%7C%20SEARCHING\&descSize=13\&descAlignY=63\&animation=fadeIn)" />

### EDITING, INSPECTING, SEARCHING & COUNTING FILES IN LINUX

\<img src="[https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=14&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=650&lines=Editing+Files+With+Nano;Inspecting+File+Contents;Searching+Text+With+Grep;Counting+Lines+Words+And+Bytes](https://readme-typing-svg.demolab.com?font=JetBrains+Mono\&weight=500\&size=14\&duration=2800\&pause=900\&color=38BDF8\&center=true\&vCenter=true\&width=650\&lines=Editing+Files+With+Nano;Inspecting+File+Contents;Searching+Text+With+Grep;Counting+Lines+Words+And+Bytes)" />

\<br/>

\<img src="[https://img.shields.io/badge/DATE-DECEMBER%2020%2C%202026-0EA5E9?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/DATE-DECEMBER%2020%2C%202026-0EA5E9?style=for-the-badge\&labelColor=0D1117)" /> \<img src="[https://img.shields.io/badge/ENVIRONMENT-UBUNTU%20%7C%20WSL2-6366F1?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/ENVIRONMENT-UBUNTU%20%7C%20WSL2-6366F1?style=for-the-badge\&labelColor=0D1117)" /> \<img src="[https://img.shields.io/badge/PROGRESS-10%25%20%E2%86%92%2015%25-8B5CF6?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/PROGRESS-10%25%20%E2%86%92%2015%25-8B5CF6?style=for-the-badge\&labelColor=0D1117)" />

\</div>

---

## \<img src="[https://img.shields.io/badge/01-COMMANDS%20LEARNED-0EA5E9?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/01-COMMANDS%20LEARNED-0EA5E9?style=for-the-badge\&labelColor=0D1117)" />

This session focuses on editing, inspecting, searching, and counting file contents using essential Linux command-line utilities.

| COMMAND     | PURPOSE                                                                        | EXAMPLE                          |
| :---------- | :----------------------------------------------------------------------------- | :------------------------------- |
| `nano`      | Edits files directly inside the terminal (`Ctrl+O` to save, `Ctrl+X` to exit). | `nano notes.txt`                 |
| `head -n N` | Displays the first `N` lines of a file (default: 10).                          | `head -n 3 notes.txt`            |
| `tail -n N` | Displays the last `N` lines of a file (default: 10).                           | `tail -n 2 notes.txt`            |
| `grep`      | Searches for lines matching specified text (case-sensitive).                   | `grep "bgmi" notes.txt`          |
| `grep -i`   | Performs a case-insensitive text search.                                       | `grep -i "siddharth" notes.txt`  |
| `grep -n`   | Displays line numbers alongside matching lines.                                | `grep -n "linux" notes.txt`      |
| `grep -in`  | Combines case-insensitive searching with line numbers.                         | `grep -in "siddharth" notes.txt` |
| `wc`        | Displays line, word, and byte counts.                                          | `wc notes.txt`                   |
| `wc -l`     | Displays only the line count (`-w` for words, `-c` for bytes).                 | `wc -l notes.txt`                |

---

## \<img src="[https://img.shields.io/badge/02-KEY%20LESSONS-6366F1?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/02-KEY%20LESSONS-6366F1?style=for-the-badge\&labelColor=0D1117)" />

Important concepts and observations from this learning session.

**01. Understanding `wc` Output**

The default output order is always:

**Lines → Words → Bytes → Filename**

This explains why `wc` displays three numerical values by default.

**02. Invisible Characters Count**

Spaces and newline characters (`\n` at the end of every line) are also counted as bytes by `wc`.

Using `cat -A <file>` reveals trailing spaces and line endings (`$`).

**03. Combining Command Flags**

Multiple flags can be combined into a single command.

For example, `grep -in` combines the functionality of `grep -i` and `grep -n` instead of writing them separately as `grep -i -n`.

**04. Log Inspection Habit**

When working with large files, prefer `head`, `tail`, and `grep` over `cat` to avoid flooding the terminal with unnecessary output.

---

## \<img src="[https://img.shields.io/badge/03-HANDS%20ON%20PRACTICE%20SUMMARY-8B5CF6?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/03-HANDS%20ON%20PRACTICE%20SUMMARY-8B5CF6?style=for-the-badge\&labelColor=0D1117)" />

The following commands represent the practical workflow performed during this session.

```bash
# Create and enter the working directory
mkdir day3-linux && cd day3-linux

# Create and edit a text file
nano notes.txt

# Display the first 3 lines
head -n 3 notes.txt

# Display the last 2 lines
tail -n 2 notes.txt

# Search for specific text
grep "bgmi" notes.txt

# Perform a case-insensitive search
grep -i "siddharth" notes.txt

# Display matching lines with line numbers
grep -n "linux" notes.txt

# Combine case-insensitive search and line numbers
grep -in "siddharth" notes.txt

# Display line, word, and byte counts
wc notes.txt

# Display only the line count
wc -l notes.txt
```

---

## \<img src="[https://img.shields.io/badge/04-LEARNING%20CHECKLIST-A78BFA?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/04-LEARNING%20CHECKLIST-A78BFA?style=for-the-badge\&labelColor=0D1117)" />

\<sub>Day 03 — Practical Learning Progress\</sub>

- [x] Created and edited a multi-line file with `nano`.
- [x] Viewed top and bottom lines using `head` and `tail`.
- [x] Searched text with `grep`, `-i`, `-n`, and combined `-in`.
- [x] Counted lines, words, and bytes using `wc` and `wc -l`.
- [x] Documented Day 3 notes on GitHub.

---

\<div align="center">

\<img src="[https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=2500&pause=1000&color=38BDF8&center=true&vCenter=true&width=600&lines=EDIT+AND+INSPECT+FILES;SEARCH+AND+ANALYZE+TEXT;BUILD+STRONG+LINUX+FOUNDATIONS](https://readme-typing-svg.demolab.com?font=JetBrains+Mono\&weight=600\&size=17\&duration=2500\&pause=1000\&color=38BDF8\&center=true\&vCenter=true\&width=600\&lines=EDIT+AND+INSPECT+FILES;SEARCH+AND+ANALYZE+TEXT;BUILD+STRONG+LINUX+FOUNDATIONS)" />

\<br/>

**DAY 03 — LINUX LEARNING JOURNEY**

*Learn with Purpose · Practice with Consistency · Build with Intent*

\<img width="100%" src="[https://capsule-render.vercel.app/api?type=waving&color=0:5427A8,50:142B4D,100:090E1A&height=100&section=footer](https://capsule-render.vercel.app/api?type=waving\&color=0:5427A8,50:142B4D,100:090E1A\&height=100\&section=footer)" />

\</div>
