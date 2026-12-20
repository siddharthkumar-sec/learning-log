# 🐧 LINUX | DAY 02

\<div align="center">

\<img width="100%" src="[https://capsule-render.vercel.app/api?type=venom&height=190&color=0:090E1A,45:142B4D,100:5427A8&text=DAY%2002&fontColor=FFFFFF&fontSize=55&fontAlignY=40&desc=FILE%20OPERATIONS%20%7C%20REDIRECTION&descSize=14&descAlignY=63&animation=fadeIn](https://capsule-render.vercel.app/api?type=venom\&height=190\&color=0:090E1A,45:142B4D,100:5427A8\&text=DAY%2002\&fontColor=FFFFFF\&fontSize=55\&fontAlignY=40\&desc=FILE%20OPERATIONS%20%7C%20REDIRECTION\&descSize=14\&descAlignY=63\&animation=fadeIn)" />

### FILE OPERATIONS & REDIRECTION IN LINUX

\<img src="[https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=14&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=650&lines=Writing+And+Reading+Files;Understanding+Output+Redirection;Copying+And+Moving+Files;Managing+Files+And+Directories](https://readme-typing-svg.demolab.com?font=JetBrains+Mono\&weight=500\&size=14\&duration=2800\&pause=900\&color=38BDF8\&center=true\&vCenter=true\&width=650\&lines=Writing+And+Reading+Files;Understanding+Output+Redirection;Copying+And+Moving+Files;Managing+Files+And+Directories)" />

\<br/>

\<img src="[https://img.shields.io/badge/DATE-DECEMBER%2019%2C%202026-0EA5E9?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/DATE-DECEMBER%2019%2C%202026-0EA5E9?style=for-the-badge\&labelColor=0D1117)" /> \<img src="[https://img.shields.io/badge/ENVIRONMENT-UBUNTU%20%7C%20WSL2-6366F1?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/ENVIRONMENT-UBUNTU%20%7C%20WSL2-6366F1?style=for-the-badge\&labelColor=0D1117)" /> \<img src="[https://img.shields.io/badge/PROGRESS-5%25%20%E2%86%92%2010%25-8B5CF6?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/PROGRESS-5%25%20%E2%86%92%2010%25-8B5CF6?style=for-the-badge\&labelColor=0D1117)" />

\</div>

---

## \<img src="[https://img.shields.io/badge/01-COMMANDS%20LEARNED-0EA5E9?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/01-COMMANDS%20LEARNED-0EA5E9?style=for-the-badge\&labelColor=0D1117)" />

This session focuses on Linux file operations, output redirection, and basic file management.

| COMMAND    | PURPOSE                                                                | EXAMPLE                                  |
| :--------- | :--------------------------------------------------------------------- | :--------------------------------------- |
| `echo`     | Prints text to the terminal.                                           | `echo "day 2 start ho gya"`              |
| `>`        | Redirects output into a file, overwriting existing content.            | `echo "I am siddharth." > intro.txt`     |
| `>>`       | Appends output to the end of a file without removing existing content. | `echo "I am a programmer." >> intro.txt` |
| `cat`      | Displays the contents of a file in the terminal.                       | `cat intro.txt`                          |
| `cp`       | Copies a file to a new file or destination path.                       | `cp intro.txt backup.txt`                |
| `mv`       | Renames a file or moves it into another directory.                     | `mv learning-log practice.txt`           |
| `rm`       | Permanently deletes a file (there is no Recycle Bin in Linux).         | `rm practice.txt`                        |
| `rm -r`    | Permanently deletes a directory and its contents recursively.          | `rm -r archive/`                         |
| `mkdir -p` | Creates nested directories without errors if they already exist.       | `mkdir -p project/day2`                  |

---

## \<img src="[https://img.shields.io/badge/02-KEY%20LESSONS%20%26%20GOTCHAS-6366F1?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/02-KEY%20LESSONS%20%26%20GOTCHAS-6366F1?style=for-the-badge\&labelColor=0D1117)" />

Important observations and practical lessons from this session.

**01. Unclosed Quotes (`>` Prompt)**

Forgetting a closing `"` leaves the terminal waiting for additional input. Press `Ctrl + C` to cancel the unfinished command and return to the normal prompt.

**02. No Undo on `rm`**

Deleted files do not go to a Recycle Bin. Always verify the filename and current working directory before deleting anything.

**03. Relative vs. Target Paths in `cp`**

Running `cp intro.txt learning-log` inside `~/day2-linux` creates a file named `learning-log` locally instead of copying it into `~/learning-log/`.

Specify the full or relative destination path (`~/learning-log/`) when targeting another directory.

**04. Exiting Before Deleting**

To delete a directory cleanly, navigate outside it first using `cd ..`, then execute `rm -r <folder>`.

---

## \<img src="[https://img.shields.io/badge/03-HANDS%20ON%20PRACTICE%20SUMMARY-8B5CF6?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/03-HANDS%20ON%20PRACTICE%20SUMMARY-8B5CF6?style=for-the-badge\&labelColor=0D1117)" />

The following commands represent the practical workflow performed during this session.

```bash
# Create and enter the working directory
mkdir day2-linux && cd day2-linux

# Write content into a file
echo "I am siddharth." > intro.txt

# Append additional content
echo "I am a programmer." >> intro.txt

# Read file contents
cat intro.txt

# Copy and rename a file
cp intro.txt learning-log
mv learning-log practice.txt

# Create an archive directory
mkdir archive

# Move the file into the archive
mv practice.txt archive/

# Enter the archive and delete the file
cd archive && rm practice.txt

# Return and remove the archive directory
cd .. && rm -r archive/
```

---

## \<img src="[https://img.shields.io/badge/04-LEARNING%20CHECKLIST-A78BFA?style=for-the-badge&labelColor=0D1117](https://img.shields.io/badge/04-LEARNING%20CHECKLIST-A78BFA?style=for-the-badge\&labelColor=0D1117)" />

\<sub>Day 02 — Practical Learning Progress\</sub>

- [x] Practiced `echo`, `>` (overwrite), and `>>` (append).
- [x] Read file contents using `cat`.
- [x] Copied, renamed, and moved files using `cp` and `mv`.
- [x] Safely deleted files and folders with `rm` and `rm -r`.
- [x] Documented Day 2 notes on GitHub.

---

\<div align="center">

\<img src="[https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=2500&pause=1000&color=38BDF8&center=true&vCenter=true&width=600&lines=UNDERSTAND+FILE+OPERATIONS;PRACTICE+COMMAND+LINE+SKILLS;BUILD+STRONG+LINUX+FOUNDATIONS](https://readme-typing-svg.demolab.com?font=JetBrains+Mono\&weight=600\&size=17\&duration=2500\&pause=1000\&color=38BDF8\&center=true\&vCenter=true\&width=600\&lines=UNDERSTAND+FILE+OPERATIONS;PRACTICE+COMMAND+LINE+SKILLS;BUILD+STRONG+LINUX+FOUNDATIONS)" />

\<br/>

**DAY 02 — LINUX LEARNING JOURNEY**

*Learn with Purpose · Practice with Consistency · Build with Intent*

\<img width="100%" src="[https://capsule-render.vercel.app/api?type=waving&color=0:5427A8,50:142B4D,100:090E1A&height=100&section=footer](https://capsule-render.vercel.app/api?type=waving\&color=0:5427A8,50:142B4D,100:090E1A\&height=100\&section=footer)" />

\</div>
