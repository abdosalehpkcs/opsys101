# Test Prep: Awk-ward Questions

A revision quiz for Labs 1 to 7. It covers the commands and programs from the labs, and only their tricky cases: the flag that looks right but is not, the argument in the wrong place, the quote that changes everything.

- **55 sections, 193 questions.** Each section takes one command or topic: what it does, its structure (what is required and what is optional), then 3 or 4 tricky questions.
- **Every question has four options, and one, two, or three of them are correct.** Judge each option on its own.
- The answer is folded under **Show answer**: the correct letters, why they are correct, and why every wrong option is wrong.

The outputs quoted in the answers come from Ubuntu 24.04 with Bash 5.2, GNU sed 4.9 (the version on the lab server), GNU grep 3.11, GNU find 4.9, GNU coreutils 9.4, and mawk. macOS ships BSD versions of several of these tools, so try the examples on the lab server.

---

## Table of Contents

- [Commands and Programs Covered](#commands-and-programs-covered)
- [Part 1: Navigation, Files, and Permissions (Lab 1)](#part-1-navigation-files-and-permissions-lab-1)
  - [1. `cd` and `pwd`](#1-cd-and-pwd)
  - [2. `ls`](#2-ls)
  - [3. `chmod`](#3-chmod)
  - [4. `chown` and `chgrp`](#4-chown-and-chgrp)
  - [5. `touch` and `echo`](#5-touch-and-echo)
  - [6. `cat`](#6-cat)
  - [7. `head` and `tail`](#7-head-and-tail)
  - [8. `less`](#8-less)
  - [9. `file`](#9-file)
  - [10. `type`, `help`, and `man`](#10-type-help-and-man)
- [Part 2: Shell Tools (Lab 2)](#part-2-shell-tools-lab-2)
  - [11. `ln`, `readlink`, and Removing Links](#11-ln-readlink-and-removing-links)
  - [12. `apt`](#12-apt)
  - [13. `alias`, `unalias`, and `source ~/.bashrc`](#13-alias-unalias-and-source-bashrc)
  - [14. `cp` and `mv`](#14-cp-and-mv)
  - [15. `history`](#15-history)
  - [16. `last`, `who`, `w`, and `lastlog`](#16-last-who-w-and-lastlog)
- [Part 3: Processes, Jobs, Pipes, and Redirection (Lab 3)](#part-3-processes-jobs-pipes-and-redirection-lab-3)
  - [17. `ps` and `top`](#17-ps-and-top)
  - [18. Job Control with `jobs`, `bg`, and `fg`](#18-job-control-with-jobs-bg-and-fg)
  - [19. `kill` and Keyboard Signals](#19-kill-and-keyboard-signals)
  - [20. Pipes and Exit Status](#20-pipes-and-exit-status)
  - [21. Redirection](#21-redirection)
  - [22. Command Substitution](#22-command-substitution)
  - [23. `hexdump`](#23-hexdump)
- [Part 4: `find`, `grep`, and Counting (Lab 4)](#part-4-find-grep-and-counting-lab-4)
  - [24. `find`: Paths, Names, and Depth](#24-find-paths-names-and-depth)
  - [25. `find`: Size, Time, and Logic](#25-find-size-time-and-logic)
  - [26. `find`: Actions and `-exec`](#26-find-actions-and--exec)
  - [27. `grep`: Structure and Input](#27-grep-structure-and-input)
  - [28. `grep`: Options](#28-grep-options)
  - [29. `grep`: Regular Expressions](#29-grep-regular-expressions)
  - [30. `wc`](#30-wc)
  - [31. `sort`](#31-sort)
- [Part 5: Bash Scripts (Lab 5)](#part-5-bash-scripts-lab-5)
  - [32. Running a Script](#32-running-a-script)
  - [33. Variables and Special Parameters](#33-variables-and-special-parameters)
  - [34. Quoting](#34-quoting)
  - [35. Tests and Loops](#35-tests-and-loops)
  - [36. `case`, `shift`, and `exit`](#36-case-shift-and-exit)
  - [37. Arrays](#37-arrays)
  - [38. `dirname` and `basename`](#38-dirname-and-basename)
  - [39. Word Splitting, `IFS`, and `read`](#39-word-splitting-ifs-and-read)
  - [40. `source`, `.`, and `exec`](#40-source--and-exec)
  - [41. `tr`](#41-tr)
- [Part 6: `awk` and the Counting Pipeline (Lab 6)](#part-6-awk-and-the-counting-pipeline-lab-6)
  - [42. Here-Documents and Here-Strings](#42-here-documents-and-here-strings)
  - [43. `awk`: Structure and Printing](#43-awk-structure-and-printing)
  - [44. `awk`: Separators and Quoting](#44-awk-separators-and-quoting)
  - [45. `awk`: Patterns, `BEGIN`, and `END`](#45-awk-patterns-begin-and-end)
  - [46. `awk`: Sums, Averages, and Percentages](#46-awk-sums-averages-and-percentages)
  - [47. `awk`: The Web Server Log](#47-awk-the-web-server-log)
  - [48. `uniq` and the Counting Pipeline](#48-uniq-and-the-counting-pipeline)
  - [49. `cut`](#49-cut)
- [Part 7: `sed` (Lab 7)](#part-7-sed-lab-7)
  - [50. `sed`: Structure, `-n`, and `p`](#50-sed-structure--n-and-p)
  - [51. `sed`: Line Commands `i`, `a`, `c`, `d`, and `=`](#51-sed-line-commands-i-a-c-d-and-)
  - [52. `sed`: Substitution and Flags](#52-sed-substitution-and-flags)
  - [53. `sed`: Replacement, Case, and Whole Words](#53-sed-replacement-case-and-whole-words)
  - [54. `sed`: `n`, `N`, and Grouping](#54-sed-n-n-and-grouping)
  - [55. `sed`: `-i`, `-e`, and `-f`](#55-sed--i--e-and--f)

---

## Commands and Programs Covered

Everything from Labs 1 to 7 that you type at the prompt or in a script, with the section that quizzes it.

| Command or topic | Lab | What it is for | Section |
|---|:---:|---|---|
| `pwd`, `cd` | 1 | Show and change the current directory. | [1](#1-cd-and-pwd) |
| `ls` | 1 | List directory contents and file details. | [2](#2-ls) |
| `chmod` | 1, 5 | Change permissions. | [3](#3-chmod), [32](#32-running-a-script) |
| `chown`, `chgrp` | 1 | Change the owner and the group. | [4](#4-chown-and-chgrp) |
| `touch` | 1 | Create an empty file or update a timestamp. | [5](#5-touch-and-echo) |
| `echo` | 1, 5 | Print text; write text into a file. | [5](#5-touch-and-echo), [34](#34-quoting) |
| `cat` | 1, 3 | Print files or standard input. | [6](#6-cat) |
| `head`, `tail` | 1, 4 | Print the first or the last lines. | [7](#7-head-and-tail) |
| `less` | 1, 2 | Read long output one screen at a time. | [8](#8-less) |
| `file` | 1 | Detect the type of a file from its content. | [9](#9-file) |
| `type`, `help`, `man`, `apropos` | 1 | Find out what a command is and read its documentation. | [10](#10-type-help-and-man) |
| `ln`, `readlink`, `rm`, `unlink` | 1, 2 | Create, inspect, and remove symbolic and hard links. | [11](#11-ln-readlink-and-removing-links) |
| `apt` | 2 | Install, upgrade, and remove packages. | [12](#12-apt) |
| `alias`, `unalias` | 2 | Define short names for commands. | [13](#13-alias-unalias-and-source-bashrc) |
| `cp`, `mv` | 2, 5, 6 | Copy, move, and rename files. | [14](#14-cp-and-mv) |
| `history`, `!!`, `!N` | 2 | List and repeat earlier commands. | [15](#15-history) |
| `last`, `who`, `w`, `lastlog` | 2 | Login records and current users. | [16](#16-last-who-w-and-lastlog) |
| `ps`, `top` | 3 | Inspect processes. | [17](#17-ps-and-top) |
| `&`, `jobs`, `bg`, `fg` | 3 | Foreground, background, and stopped jobs. | [18](#18-job-control-with-jobs-bg-and-fg) |
| `kill`, Ctrl+C, Ctrl+Z | 3 | Send signals to processes and jobs. | [19](#19-kill-and-keyboard-signals) |
| `\|` and `$?` | 3 | Connect commands; check the exit status. | [20](#20-pipes-and-exit-status) |
| `>`, `>>`, `2>`, `2>&1`, `<` | 3 | Connect a command to a file. | [21](#21-redirection) |
| `$( )` and backticks | 3, 5 | Use the output of one command as arguments of another. | [22](#22-command-substitution) |
| `hexdump` | 1, 3 | Show bytes in hexadecimal. | [23](#23-hexdump) |
| `find` | 4 | Locate files by name, type, size, and time; run a command on each. | [24](#24-find-paths-names-and-depth), [25](#25-find-size-time-and-logic), [26](#26-find-actions-and--exec) |
| `grep` | 4 | Select lines that match a pattern. | [27](#27-grep-structure-and-input), [28](#28-grep-options), [29](#29-grep-regular-expressions) |
| `wc` | 4 | Count lines, words, and bytes. | [30](#30-wc) |
| `sort` | 4, 6 | Sort lines as text or as numbers. | [31](#31-sort) |
| `bash`, `sh`, the shebang | 5 | Run a script file. | [32](#32-running-a-script) |
| Variables, `$0`, `$1`, `$#`, `$@`, `$?`, `$$` | 5 | Store text; read the script's arguments. | [33](#33-variables-and-special-parameters) |
| Quotes and `\` | 5 | Control expansion and word splitting. | [34](#34-quoting) |
| `[ ]`, `(( ))`, `while`, `for` | 5 | Tests and loops. | [35](#35-tests-and-loops) |
| `case`, `shift`, `exit`, `unset` | 5 | Handle a script's options. | [36](#36-case-shift-and-exit) |
| Arrays | 5 | Keep a list of values in one variable. | [37](#37-arrays) |
| `dirname`, `basename` | 5 | Split a path. | [38](#38-dirname-and-basename) |
| `IFS`, `read` | 5 | Split output into words or lines. | [39](#39-word-splitting-ifs-and-read) |
| `source`, `.`, `exec` | 2, 5 | Run a script in, or instead of, the current shell. | [13](#13-alias-unalias-and-source-bashrc), [40](#40-source--and-exec) |
| `tr` | 5, 6 | Translate, delete, or squeeze characters. | [41](#41-tr) |
| `<<` and `<<<` | 6 | Here-documents and here-strings. | [42](#42-here-documents-and-here-strings) |
| `awk` | 6 | Process text in columns: print, filter, sum. | [43](#43-awk-structure-and-printing), [44](#44-awk-separators-and-quoting), [45](#45-awk-patterns-begin-and-end), [46](#46-awk-sums-averages-and-percentages), [47](#47-awk-the-web-server-log) |
| `uniq` | 6 | Collapse and count repeated lines. | [48](#48-uniq-and-the-counting-pipeline) |
| `cut` | 6 | Print columns split at one character. | [49](#49-cut) |
| `sed` | 7 | Edit a stream of lines: substitute, delete, insert. | [50](#50-sed-structure--n-and-p), [51](#51-sed-line-commands-i-a-c-d-and-), [52](#52-sed-substitution-and-flags), [53](#53-sed-replacement-case-and-whole-words), [54](#54-sed-n-n-and-grouping), [55](#55-sed--i--e-and--f) |

Mentioned in the labs but not quizzed: `vim` (an interactive editor), and `host` and `nslookup` (reverse DNS lookups that need network access). The labs show no tricky command-line cases for them.

---

## Part 1: Navigation, Files, and Permissions (Lab 1)

### 1. `cd` and `pwd`

**What it does:** `pwd` prints the full path of the directory you are in. `cd` moves you to another directory. Both are shell builtins, so their documentation is `help cd` and `help pwd`.

**Structure:**

```text
pwd
cd [directory]
```

| Part | Required? | Notes |
|---|---|---|
| `cd` | Yes | The command name. |
| `directory` | Optional | Absolute (`/public`) or relative (`ucebnove`, `..`). Without it, `cd` goes to your home directory. |

Special names: `~` is your home directory, `..` is the parent directory, `.` is the current directory, and `-` is the previous directory.

**Tricky questions**

**Q1.** Which commands take you to your home directory, no matter where you are?

- **A.** `cd -`
- **B.** `cd ~`
- **C.** `cd /home`
- **D.** `cd`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ Goes to the **previous** directory and prints its path. That is home only if home is where you just came from.
- **B** ✅ Bash replaces `~` with your home directory (`$HOME`).
- **C** ❌ `/home` is the directory that *contains* the home directories. Yours is `/home/username`.
- **D** ✅ With no argument, `cd` goes to `$HOME`.

</details>

**Q2.** You are in `/public/ucebnove`. You run `cd /tmp`, then `cd`, then `cd -`. Where are you now?

- **A.** `/public/ucebnove`
- **B.** Your home directory
- **C.** `/tmp`
- **D.** Still at home, because `cd -` is an error

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ `cd -` goes back one step only, not two.
- **B** ❌ That is where you were *before* `cd -`.
- **C** ✅ `cd -` returns to the directory you were in just before the last `cd`, and prints it: `/tmp`.
- **D** ❌ `-` is a valid argument. It means "previous directory".

</details>

**Q3.** You are in `/public/ucebnove/historia`. Which commands end in `/public`?

- **A.** `cd public`
- **B.** `cd ../..`
- **C.** `cd /public`
- **D.** `cd ../../..`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ A relative path. It looks for `/public/ucebnove/historia/public`, which does not exist.
- **B** ✅ Two levels up: `historia` to `ucebnove` to `public`.
- **C** ✅ An absolute path works from anywhere.
- **D** ❌ Three levels up ends in `/`.

</details>

[Back to top](#table-of-contents)

---

### 2. `ls`

**What it does:** lists the contents of a directory, or the details of the files you name.

**Structure:**

```text
ls [options] [path ...]
```

| Part | Required? | Notes |
|---|---|---|
| `options` | Optional | `-l` long format, `-a` all, `-A` all except `.` and `..`, `-h` readable sizes, `-t` sort by time, `-S` sort by size, `-r` reverse, `-R` recursive, `-d` the directory itself. |
| `path` | Optional | A file or directory. Without it, `ls` lists the current directory. |

**Tricky questions**

**Q1.** Which command shows the permissions of the directory `ucebnove` itself, on one line, instead of listing what is inside it?

- **A.** `ls -ld ucebnove`
- **B.** `ls -l ucebnove`
- **C.** `ls -lR ucebnove`
- **D.** `ls -lh ucebnove`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ `-d` lists the directory entry itself, not its contents.
- **B** ❌ Lists the **contents** of the directory in long format.
- **C** ❌ `-R` is recursive: the contents, plus the contents of every subdirectory.
- **D** ❌ `-h` only changes how sizes are printed (`4.0K` instead of `4096`).

</details>

**Q2.** A directory contains exactly two entries: `a.txt` and `.hidden`. Which statements are true?

- **A.** `ls -A` prints the same names as `ls -a`
- **B.** `ls` prints `.hidden`
- **C.** `ls -A` prints 2 names
- **D.** `ls -a` prints 4 names

<details>
<summary>Show answer</summary>

**Correct: C, D** (2 correct, 2 incorrect)

- **A** ❌ `-A` leaves out `.` and `..`, so it prints 2 names.
- **B** ❌ Names that start with a dot are hidden unless you add `-a` or `-A`.
- **C** ✅ `.hidden` and `a.txt`.
- **D** ✅ `.`, `..`, `.hidden`, and `a.txt`.

</details>

**Q3.** Which commands print the most recently modified entry on the **last** line?

- **A.** `ls -lt`
- **B.** `ls -ltr`
- **C.** `ls -lr`
- **D.** `ls -latr`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ `-t` sorts by modification time with the newest **first**.
- **B** ✅ `-r` reverses the time order, so the newest is last.
- **C** ❌ There is no `-t`, so this is the name order reversed.
- **D** ✅ The same as `-ltr`, with hidden entries included.

</details>

**Q4.** `ls -l` prints `drwxr-x--- 2 xsaleh users 4096 Sep 24 10:30 projekt`. Which statements are true?

- **A.** `projekt` is a directory
- **B.** Other users can list its contents
- **C.** Members of the group `users` can enter it with `cd`
- **D.** The same permissions written in octal are `750`

<details>
<summary>Show answer</summary>

**Correct: A, C, D** (3 correct, 1 incorrect)

- **A** ✅ The first character is `d`.
- **B** ❌ The last triplet is `---`: no permissions for others.
- **C** ✅ The group triplet is `r-x`. On a directory, `x` means "may enter".
- **D** ✅ `rwx` = 7, `r-x` = 5, `---` = 0.

</details>

[Back to top](#table-of-contents)

---

### 3. `chmod`

**What it does:** changes the permissions of files and directories.

**Structure:**

```text
chmod [-R] MODE file ...
```

| Part | Required? | Notes |
|---|---|---|
| `-R` | Optional | Recursive: the directory and everything inside it. Capital `R`. |
| `MODE` | Yes | Octal (`755`, `644`, `600`) or symbolic: who (`u`, `g`, `o`, `a`), operator (`+`, `-`, `=`), permission (`r`, `w`, `x`). |
| `file` | Yes | One or more files or directories. |

Octal values: `r` = 4, `w` = 2, `x` = 1. Add them per triplet.

**Tricky questions**

**Q1.** A file has `rwxrwxrwx`. Which commands leave it with `rw-r--r--`?

- **A.** `chmod 644 file`
- **B.** `chmod -x file`
- **C.** `chmod u=rw,go=r file`
- **D.** `chmod 755 file`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ 6 = `rw-`, 4 = `r--`, 4 = `r--`.
- **B** ❌ Removes execute from all three triplets: `rw-rw-rw-` (666).
- **C** ✅ `=` sets the triplet exactly: owner `rw-`, group and others `r--`.
- **D** ❌ `rwxr-xr-x`.

</details>

**Q2.** A file has `rw-r--r--`. What are its permissions after `chmod u+x file`?

- **A.** `rwxr--r--`
- **B.** `rwxr-xr-x`
- **C.** `rw-r--r-x`
- **D.** `--xr--r--`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ `u+x` adds execute for the owner (`u` = user) only.
- **B** ❌ That is the result of `chmod +x file`, which adds execute for owner, group, and others.
- **C** ❌ That would be `chmod o+x file`.
- **D** ❌ `+` adds to what is there. `chmod u=x file` would give this.

</details>

**Q3.** Which commands apply `755` to `folder/` **and everything inside it**?

- **A.** `chmod -r 755 folder/`
- **B.** `chmod -R 755 folder/`
- **C.** `chmod 755 folder/*`
- **D.** `chmod --recursive 755 folder/`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ Lower-case `-r` is read as the mode "remove read". `755` is then taken as a file name (`cannot access '755'`), and `folder/` loses its read permission.
- **B** ✅ Capital `-R` is the recursive option.
- **C** ❌ Changes only the visible entries directly inside. Not `folder/` itself, and nothing deeper.
- **D** ✅ The long spelling of `-R`.

</details>

**Q4.** What does `chmod 750 script.sh` produce?

- **A.** `rwxr-xr-x`
- **B.** `rwx-w----`
- **C.** `rwxrw----`
- **D.** `rwxr-x---`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ That is `755`.
- **B** ❌ That is `720`.
- **C** ❌ That is `760`.
- **D** ✅ 7 = `rwx`, 5 = `r-x`, 0 = `---`.

</details>

[Back to top](#table-of-contents)

---

### 4. `chown` and `chgrp`

**What it does:** `chown` changes the user owner of a file, the group owner, or both. `chgrp` changes the group owner only. Giving a file to another user needs administrator rights; on the lab server a student gets `Operation not permitted`.

**Structure:**

```text
chown [-R] [owner][:[group]] file ...
chgrp [-R] group file ...
```

| Form | Changes |
|---|---|
| `chown alice file` | User owner only. |
| `chown alice:developers file` | User owner and group. |
| `chown :developers file` | Group only (leading colon). |
| `chown alice: file` | User owner, and the group becomes the primary group of `alice`. |

At least one of `owner` and `:group` is required, and so is the file.

**Tricky questions**

**Q1.** Which commands change **only the group** of `file.txt` to `developers`?

- **A.** `chown developers file.txt`
- **B.** `chown :developers file.txt`
- **C.** `chgrp developers file.txt`
- **D.** `chown developers: file.txt`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ No colon: this sets the **user** owner to a user called `developers`.
- **B** ✅ The leading colon means "no new user, only a group".
- **C** ✅ `chgrp` only ever changes the group.
- **D** ❌ A trailing colon sets the user to `developers` and the group to that user's primary group.

</details>

**Q2.** What does `chown alice: file.txt` do? Note the colon with nothing after it.

- **A.** Sets the owner to `alice` and leaves the group unchanged
- **B.** Fails with a syntax error
- **C.** Changes the group only
- **D.** Sets the owner to `alice` and the group to the primary group of `alice`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ That is `chown alice file.txt`, without the colon.
- **B** ❌ A trailing colon is valid.
- **C** ❌ That is the leading-colon form, `chown :group file.txt`.
- **D** ✅ A colon with no group name means "use the user's primary group".

</details>

**Q3.** Which command sets the owner `alice` and the group `developers` on `dir/` **and everything inside it**?

- **A.** `chown alice:developers dir/`
- **B.** `chown -r alice:developers dir/`
- **C.** `chgrp -R developers dir/`
- **D.** `chown -R alice:developers dir/`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ Changes `dir/` only. Its contents keep their owners.
- **B** ❌ Fails with `invalid option -- 'r'`. The recursive option is capital `-R`.
- **C** ❌ Recursive, but it changes the group only.
- **D** ✅ `-R` applies both changes to the directory and its whole contents.

</details>

[Back to top](#table-of-contents)

---

### 5. `touch` and `echo`

**What it does:** `touch` creates an empty file, or updates the timestamp of a file that already exists. `echo` prints its arguments; with `>` or `>>` it becomes a quick way to write text into a file.

**Structure:**

```text
touch [-c] file ...
echo [-n] [text ...]
```

| Part | Required? | Notes |
|---|---|---|
| `-c` (touch) | Optional | Do **not** create the file if it is missing. |
| `file` (touch) | Yes | One or more file names. |
| `-n` (echo) | Optional | No newline at the end of the output. |
| `text` (echo) | Optional | Without it, `echo` prints an empty line. |

**Tricky questions**

**Q1.** `notes.txt` has three lines. After which commands does it still contain exactly those three lines?

- **A.** `touch notes.txt`
- **B.** `echo hi > notes.txt`
- **C.** `touch -c notes.txt`
- **D.** `echo hi >> notes.txt`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ On an existing file, `touch` only updates the timestamp.
- **B** ❌ `>` replaces the contents. The file now holds one line: `hi`.
- **C** ✅ Also only a timestamp update.
- **D** ❌ `>>` appends, so the file now has four lines.

</details>

**Q2.** `ghost.txt` does not exist. What does `touch -c ghost.txt` do?

- **A.** Creates an empty `ghost.txt`
- **B.** Prints an error and exits with a non-zero status
- **C.** Creates a directory named `ghost.txt`
- **D.** Nothing: no file is created and no error is shown

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ That is `touch` without `-c`.
- **B** ❌ It is silent, and the exit status is `0`.
- **C** ❌ `touch` never creates directories.
- **D** ✅ `-c` means "do not create".

</details>

**Q3.** You run `echo -n hello > f` and then `echo world >> f`. What does `f` contain?

- **A.** Two lines: `hello` and `world`
- **B.** One line: `hello world`
- **C.** One line: `helloworld`
- **D.** Only `world`

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ `-n` removed the newline after `hello`.
- **B** ❌ Nobody added a space. `echo` puts spaces only between its own arguments.
- **C** ✅ `world` is appended right after `hello`, and `wc -l f` reports `1`.
- **D** ❌ `>>` appends. It does not overwrite.

</details>

[Back to top](#table-of-contents)

---

### 6. `cat`

**What it does:** prints files to the terminal, one after another. It never runs or interprets them.

**Structure:**

```text
cat [options] [file ...]
```

| Part | Required? | Notes |
|---|---|---|
| `options` | Optional | `-n` numbers the lines. `-A` (the same as `-vET`) shows tabs as `^I` and marks line ends with `$`. |
| `file` | Optional | Without a file, or with `-` as a file name, `cat` reads standard input. |

**Tricky questions**

**Q1.** What does `cat` print in `tail -10 zaciatocnik.txt | cat ls`?

- **A.** The contents of a file named `ls` in the current directory, or `No such file or directory`
- **B.** The last ten lines of `zaciatocnik.txt`
- **C.** The output of the `ls` command
- **D.** The ten lines, followed by the directory listing

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ `ls` is just a file name here.
- **B** ❌ `cat` was given a file name, so it ignores the pipe.
- **C** ❌ An argument is never executed.
- **D** ❌ Neither of them is printed.

</details>

**Q2.** Which commands make `cat` print the text `hi` that arrives through the pipe?

- **A.** `echo hi | cat`
- **B.** `echo hi | cat notes.txt`
- **C.** `echo hi | cat -`
- **D.** `echo hi | cat notes.txt -`

<details>
<summary>Show answer</summary>

**Correct: A, C, D** (3 correct, 1 incorrect)

- **A** ✅ With no file name, `cat` reads standard input.
- **B** ❌ Only `notes.txt` is printed. The pipe is ignored.
- **C** ✅ `-` means "standard input".
- **D** ✅ Prints `notes.txt` first, then standard input.

</details>

**Q3.** A script misbehaves and you suspect invisible characters. Which commands show every tab as `^I` and mark every line end with `$`?

- **A.** `cat -n script.sh`
- **B.** `cat -A script.sh`
- **C.** `file script.sh`
- **D.** `cat -vET script.sh`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ Numbers the lines. Tabs stay invisible.
- **B** ✅ Shows all: `^I` for a tab, `$` at each line end.
- **C** ❌ Reports the file type only.
- **D** ✅ The long way to write `-A`.

</details>

[Back to top](#table-of-contents)

---

### 7. `head` and `tail`

**What it does:** `head` prints the beginning of a file and `tail` prints the end. Both print 10 lines by default.

**Structure:**

```text
head [-n N] [file ...]
tail [-n N | -n +N] [-f] [file ...]
```

| Part | Required? | Notes |
|---|---|---|
| `-n N` | Optional | Number of lines. Default 10. `tail -3` is the older spelling of `tail -n 3`. |
| `-n +N` (tail) | Optional | Start **at line N** and print to the end. |
| `-f` (tail) | Optional | Follow: keep waiting and print lines as they are added. |
| `file` | Optional | Without a file, read standard input. |

**Tricky questions**

**Q1.** `data.csv` has a header on line 1. Which commands print everything **except** the header?

- **A.** `tail -n 2 data.csv`
- **B.** `tail -n +2 data.csv`
- **C.** `head -n -1 data.csv`
- **D.** `sed '1d' data.csv`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ The last two lines only.
- **B** ✅ `+2` means "from line 2 to the end".
- **C** ❌ With GNU `head`, a negative number means "all but the last line".
- **D** ✅ Deletes line 1 and prints the rest.

</details>

**Q2.** `f` has 25 lines. Which commands print only its last line?

- **A.** `tail -n 1 f`
- **B.** `tail f`
- **C.** `tail -n +1 f`
- **D.** `tail -1 f`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ One line from the end.
- **B** ❌ The default is the last 10 lines.
- **C** ❌ "From line 1 to the end" is the whole file.
- **D** ✅ The older spelling of `tail -n 1`.

</details>

**Q3.** What does `tail -n 1 kw8.txt kw7.txt` print?

- **A.** The last line of `kw7.txt` only
- **B.** The last line of the two files joined together
- **C.** The last line of each file, each under a header such as `==> kw8.txt <==`
- **D.** An error, because `tail` accepts one file

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ Both files are read.
- **B** ❌ `tail` treats each file separately.
- **C** ✅ With several files, `tail` labels each part.
- **D** ❌ Several files are allowed.

</details>

**Q4.** Which statements about `tail -f app.log` are true?

- **A.** It exits when it reaches the end of the file
- **B.** Press `q` to leave
- **C.** Press Ctrl+C to stop it
- **D.** It prints the last 10 lines, then waits and prints new lines as they are appended

<details>
<summary>Show answer</summary>

**Correct: C, D** (2 correct, 2 incorrect)

- **A** ❌ It keeps running.
- **B** ❌ `q` belongs to `less`.
- **C** ✅ It is a normal foreground program.
- **D** ✅ That is what "follow" means.

</details>

[Back to top](#table-of-contents)

---

### 8. `less`

**What it does:** shows a file or piped output one screen at a time, so long text does not fly past.

**Structure:**

```text
less [options] [file]
```

| Part | Required? | Notes |
|---|---|---|
| `options` | Optional | `-N` shows line numbers. `-i` makes searches ignore case. |
| `file` | Optional | Without a file, `less` reads standard input, as in `history \| less`. |

Keys: Space or `f` next page, `b` previous page, `g` beginning, `G` end, `/text` search forward, `?text` search backward, `n` next match, `N` previous match, `q` quit.

**Tricky questions**

**Q1.** You opened a file in `less`. Which keys do what is described?

- **A.** `/text` searches forward for `text`
- **B.** `N` jumps to the next match
- **C.** `b` jumps to the beginning of the file
- **D.** `G` jumps to the end of the file

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ Then `n` repeats the search.
- **B** ❌ `n` is next. Capital `N` goes to the previous match.
- **C** ❌ `b` goes back one page. `g` jumps to the beginning.
- **D** ✅ Capital `G` is the end, lower-case `g` the beginning.

</details>

**Q2.** Which command lets you scroll through your command history one screen at a time?

- **A.** `history | less`
- **B.** `less history`
- **C.** `history > less`
- **D.** `less < history`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ The pipe sends the output of `history` into `less`.
- **B** ❌ Opens a **file** called `history`.
- **C** ❌ Creates a file named `less` and shows nothing.
- **D** ❌ `<` also needs a file named `history`.

</details>

**Q3.** Which commands show a line number in front of each line?

- **A.** `less -N file`
- **B.** `less -i file`
- **C.** `cat -n file | less`
- **D.** `less -n file`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ Capital `-N` turns line numbers on.
- **B** ❌ `-i` makes searches ignore case.
- **C** ✅ `cat -n` adds the numbers and `less` pages the result.
- **D** ❌ Lower-case `-n` is a different option and shows no numbers.

</details>

[Back to top](#table-of-contents)

---

### 9. `file`

**What it does:** reports what kind of data a file contains. It looks at the content, not at the name or extension.

**Structure:**

```text
file [-b] [-i] file ...
```

| Part | Required? | Notes |
|---|---|---|
| `-b` | Optional | Brief: print the description without the file name. |
| `-i` | Optional | Print the MIME type, for example `text/plain; charset=us-ascii`. |
| `file` | Yes | One or more names. |

**Tricky questions**

**Q1.** `script.sh` is a Bash script. You run `cp script.sh data.jpg` and then `file data.jpg`. What is printed?

- **A.** `data.jpg: Bourne-Again shell script, ASCII text executable`
- **B.** `data.jpg: JPEG image data`
- **C.** An error, because the extension does not match the content
- **D.** `data.jpg: data`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ The content decides, and the content is still a script.
- **B** ❌ `file` does not trust the extension.
- **C** ❌ A mismatch is not an error.
- **D** ❌ `data` is what `file` prints for unknown binary content.

</details>

**Q2.** Which statements about the options of `file` are true?

- **A.** `file -i f` ignores upper and lower case
- **B.** `file -b f` prints the description without the file name
- **C.** `file -i f` prints a MIME type such as `text/plain; charset=us-ascii`
- **D.** `file -b f` treats the file as binary

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ `-i` has nothing to do with case here.
- **B** ✅ `-b` is "brief".
- **C** ✅ That is what `-i` does.
- **D** ❌ `-b` only changes the output format.

</details>

**Q3.** Which commands can tell you that `mylink` is a symbolic link, and where it points?

- **A.** `ls -l mylink`
- **B.** `file mylink`
- **C.** `cat mylink`
- **D.** `readlink mylink`

<details>
<summary>Show answer</summary>

**Correct: A, B, D** (3 correct, 1 incorrect)

- **A** ✅ The line starts with `l` and ends with `mylink -> target`.
- **B** ✅ Prints `mylink: symbolic link to target`.
- **C** ❌ Follows the link and prints the target's contents.
- **D** ✅ Prints the target. For a name that is not a link, it prints nothing.

</details>

[Back to top](#table-of-contents)

---

### 10. `type`, `help`, and `man`

**What it does:** `type` tells you what a command name is: an alias, a shell builtin, or a program on disk. `help` documents builtins. `man` documents programs, configuration files, and system calls.

**Structure:**

```text
type name ...
help [builtin]
man [section] name
man -k keyword
```

| Part | Required? | Notes |
|---|---|---|
| `name` (type) | Yes | One or more command names. |
| `builtin` (help) | Optional | Without it, `help` lists all builtins. |
| `section` (man) | Optional | `1` user commands, `5` file formats. Without it, the first matching section is shown. |
| `-k keyword` | Optional | Search page names and short descriptions. The same as `apropos`. |

**Tricky questions**

**Q1.** Which commands display documentation on the lab server?

- **A.** `help cd`
- **B.** `help ls`
- **C.** `man ls`
- **D.** `man exec`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ `cd` is a builtin, and `help` documents builtins.
- **B** ❌ `ls` is a program, not a builtin: `no help topics match`.
- **C** ✅ Programs have manual pages.
- **D** ❌ `exec` is a builtin, so `man` finds nothing. Use `help exec`.

</details>

**Q2.** Which command shows the format of the file `/etc/passwd`?

- **A.** `man passwd`
- **B.** `man 1 passwd`
- **C.** `man 5 passwd`
- **D.** `help passwd`

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ Opens the first match, section 1: the `passwd` **command**.
- **B** ❌ Section 1 is the command.
- **C** ✅ Section 5 holds file formats.
- **D** ❌ `passwd` is not a builtin.

</details>

**Q3.** `rm` suddenly asks for confirmation before every delete. Which command tells you what `rm` really is in this shell?

- **A.** `file rm`
- **B.** `man rm`
- **C.** `help rm`
- **D.** `type rm`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ Looks for a file named `rm` in the current directory.
- **B** ❌ Documents the program, not your shell setup.
- **C** ❌ `rm` is not a builtin.
- **D** ✅ Prints, for example, ``rm is aliased to `rm -i'``.

</details>

**Q4.** You remember only a keyword, not the command name. Which commands search the manual page names and short descriptions?

- **A.** `man -k password`
- **B.** `man password`
- **C.** `apropos password`
- **D.** `help -k password`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ `-k` is the keyword search.
- **B** ❌ Looks for a page named exactly `password`.
- **C** ✅ The same search as `man -k`.
- **D** ❌ `help` has no keyword search.

</details>

[Back to top](#table-of-contents)

---

## Part 2: Shell Tools (Lab 2)

### 11. `ln`, `readlink`, and Removing Links

**What it does:** `ln` gives a file another name. With `-s` it creates a symbolic link (a shortcut that stores a path). Without `-s` it creates a hard link (a second name for the same data). `readlink` prints where a symbolic link points.

**Structure:**

```text
ln [-s] target [link-name]
readlink [-f] link
rm link        or        unlink link
```

| Part | Required? | Notes |
|---|---|---|
| `-s` | Optional | Decides the **type**: with it a symbolic link, without it a hard link. |
| `target` | Yes | What the link points to. It comes **first**. |
| `link-name` | Optional | Without it, the link gets the target's last name and is created in the current directory. |

**Tricky questions**

**Q1.** Which commands create a symbolic link named `public` in your home directory that points to `/public`?

- **A.** `ln -s /public ~/public`
- **B.** `ln /public ~/public`
- **C.** `ln -s ~/public /public`
- **D.** `cd ~` and then `ln -s /public`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ Target first, link name second.
- **B** ❌ Without `-s` this asks for a hard link, and `ln` refuses: `hard link not allowed for directory`.
- **C** ❌ The arguments are reversed. This tries to create a link inside `/public`.
- **D** ✅ With no link name, the link is called `public` and lands in the current directory.

</details>

**Q2.** You run the four commands below. Which statements are true afterwards?

```bash
echo v1 > report.txt
ln report.txt hard.txt
ln -s report.txt soft.txt
rm report.txt
```

- **A.** `cat hard.txt` prints `v1`
- **B.** `cat soft.txt` prints `v1`
- **C.** `hard.txt` is now empty
- **D.** `ls -l soft.txt` still shows `soft.txt -> report.txt`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ The data stays as long as one hard-link name remains.
- **B** ❌ The symbolic link points to a name that is gone: `No such file or directory`.
- **C** ❌ Removing one name does not touch the data.
- **D** ✅ The link itself still exists. It is just broken.

</details>

**Q3.** `mylink` is a symbolic link to a directory. Which commands remove **only the link**?

- **A.** `rm -r mylink/`
- **B.** `rm mylink`
- **C.** `unlink mylink`
- **D.** `rm mylink/`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ The trailing slash makes `rm` follow the link: it deletes the files **inside the target directory**.
- **B** ✅ Removes the link. The target is untouched.
- **C** ✅ Does the same.
- **D** ❌ Fails with `cannot remove 'mylink/': Is a directory`. Nothing is removed.

</details>

**Q4.** After `ln a.txt b.txt` you run `echo more >> b.txt`. Which statements are true?

- **A.** `cat a.txt` shows the new line too
- **B.** `ls -l b.txt` starts with `l` and shows `b.txt -> a.txt`
- **C.** `ls -li a.txt b.txt` shows the same inode number for both
- **D.** `b.txt` is an independent copy of `a.txt`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ Both names lead to the same data.
- **B** ❌ Only symbolic links look like that. A hard link looks like a normal file.
- **C** ✅ The same inode means the same file.
- **D** ❌ That is what `cp` makes.

</details>

[Back to top](#table-of-contents)

---

### 12. `apt`

**What it does:** the package manager of Debian and Ubuntu. It installs, upgrades, and removes software. All commands that change the system need `sudo`, which students do not have on the lab server.

**Structure:**

```text
sudo apt subcommand [package ...]
```

| Subcommand | Package name? | Effect |
|---|---|---|
| `update` | No | Download the current package **list**. Installs nothing. |
| `upgrade` | No | Install newer versions of installed packages. |
| `install` | Yes | Install the named packages. |
| `remove` | Yes | Remove a package, keep its configuration. |
| `purge` | Yes | Remove a package and its configuration. |

**Tricky questions**

**Q1.** Which command actually installs newer versions of the packages you already have?

- **A.** `sudo apt update`
- **B.** `sudo apt install`
- **C.** `sudo apt purge`
- **D.** `sudo apt upgrade`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ Only refreshes the package list.
- **B** ❌ Without a package name there is nothing to install.
- **C** ❌ Removes packages.
- **D** ✅ Upgrades the installed packages.

</details>

**Q2.** Which statements are true?

- **A.** `apt update` upgrades the installed packages
- **B.** `build-essential` is the name of the C compiler
- **C.** `apt purge` removes the package and its configuration
- **D.** `apt remove` keeps the package's configuration files

<details>
<summary>Show answer</summary>

**Correct: C, D** (2 correct, 2 incorrect)

- **A** ❌ It only downloads package information.
- **B** ❌ It is a meta-package that pulls in `gcc`, `g++`, `make`, and the C headers.
- **C** ✅ That is the difference from `remove`.
- **D** ✅ Only `purge` deletes them.

</details>

**Q3.** A student types `apt install gcc` on the lab server and it fails. Why?

- **A.** `apt upgrade` must be run first
- **B.** Installing packages needs administrator rights (`sudo`), and students do not have them
- **C.** `gcc` is not a package
- **D.** `apt install` works only after a reboot

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ The order is not the problem.
- **B** ✅ The lab image already contains the tools you need.
- **C** ❌ It is.
- **D** ❌ No reboot is involved.

</details>

[Back to top](#table-of-contents)

---

### 13. `alias`, `unalias`, and `source ~/.bashrc`

**What it does:** an alias is a short name that the shell replaces with a longer command. It lives only in the current shell unless you put it in `~/.bashrc`.

**Structure:**

```text
alias [name[='command']]
unalias name
source ~/.bashrc
```

| Form | Effect |
|---|---|
| `alias` | List all aliases. |
| `alias ll` | Show the definition of `ll`. |
| `alias ll='ls -lah'` | Define `ll`. No spaces around `=`. Quotes are needed when the command contains spaces. |
| `unalias ll` | Remove `ll`. |

**Tricky questions**

**Q1.** Which commands define the alias `ll` for `ls -lah`?

- **A.** `alias ll='ls -lah'`
- **B.** `alias ll = 'ls -lah'`
- **C.** `alias ll=ls -lah`
- **D.** `alias ll="ls -lah"`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ One argument: `ll=ls -lah`.
- **B** ❌ The spaces make three separate arguments. Nothing is defined, and `alias` complains `=: not found`.
- **C** ❌ Defines `ll` as just `ls`, then complains `-lah: not found`.
- **D** ✅ Double quotes work as well.

</details>

**Q2.** You added `alias ll='ls -lah'` to `~/.bashrc` in `vim` and saved. In the same terminal, `ll` is still not found. Which actions make it work?

- **A.** `source ~/.bashrc`
- **B.** `bash ~/.bashrc`
- **C.** Open a new terminal
- **D.** `. ~/.bashrc`

<details>
<summary>Show answer</summary>

**Correct: A, C, D** (3 correct, 1 incorrect)

- **A** ✅ Runs the file inside the current shell.
- **B** ❌ Runs the file in a **new** process. The alias disappears when that process ends.
- **C** ✅ A new interactive Bash reads `~/.bashrc` when it starts.
- **D** ✅ `.` is the same command as `source`.

</details>

**Q3.** Which command removes the alias `ll` from the current shell?

- **A.** `alias ll=`
- **B.** `alias -d ll`
- **C.** `unalias ll`
- **D.** `rm ll`

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ Defines an **empty** alias. `ll` is still an alias.
- **B** ❌ `alias` has no `-d` option.
- **C** ✅ This is the command for it.
- **D** ❌ Tries to delete a file named `ll`.

</details>

[Back to top](#table-of-contents)

---

### 14. `cp` and `mv`

**What it does:** `cp` copies files and directories. `mv` renames them or moves them somewhere else.

**Structure:**

```text
cp [-r] [-i] source ... destination
mv [-i | -n] [-v] source ... destination
```

| Part | Required? | Notes |
|---|---|---|
| `source` | Yes | What to copy or move. |
| `destination` | Yes | Where to put it. `.` means "here". There is no default. |
| `-r` (cp) | Needed for directories | Copy a directory with its contents. `-R` means the same. |
| `-i` | Optional | Ask before overwriting an existing file. |
| `-n` (mv) | Optional | Never overwrite. |
| `-v` (mv) | Optional | Print what was done. |

**Tricky questions**

**Q1.** Which commands copy `zamestnanci.txt` into the current directory?

- **A.** `cp /public/samples/zamestnanci.txt`
- **B.** `cp /public/samples/zamestnanci.txt .`
- **C.** `cp . /public/samples/zamestnanci.txt`
- **D.** `cp /public/samples/zamestnanci.txt ./`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ Fails with `missing destination file operand`.
- **B** ✅ `.` is the current directory.
- **C** ❌ Reversed: it tries to copy the current directory and fails with `-r not specified; omitting directory '.'`.
- **D** ✅ `./` is the current directory as well.

</details>

**Q2.** Which commands copy the directory `/public/priklady`, with everything in it, to `~/my-practice`?

- **A.** `cp -r /public/priklady ~/my-practice`
- **B.** `cp -R /public/priklady ~/my-practice`
- **C.** `cp /public/priklady ~/my-practice`
- **D.** `cp -i /public/priklady ~/my-practice`

<details>
<summary>Show answer</summary>

**Correct: A, B** (2 correct, 2 incorrect)

- **A** ✅ `-r` copies directories recursively.
- **B** ✅ For `cp`, `-R` and `-r` mean the same. Compare `chmod`, where only `-R` works.
- **C** ❌ Without `-r`: `omitting directory`.
- **D** ❌ `-i` only asks before overwriting. It does not copy directories.

</details>

**Q3.** A file named `new` already exists. Which commands can never replace it without asking you?

- **A.** `mv old new`
- **B.** `mv -i old new`
- **C.** `mv -v old new`
- **D.** `mv -n old new`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ Overwrites `new` silently.
- **B** ✅ Asks before overwriting.
- **C** ❌ Only reports what it did, after overwriting.
- **D** ✅ Never overwrites an existing file.

</details>

**Q4.** A script contains `f="My File.txt"`. What happens when it runs `mv $f "$(echo "$f" | tr A-Z a-z)"`?

- **A.** The file is renamed to `my file.txt`
- **B.** Only a file named `My` is renamed
- **C.** `tr` fails because of the space
- **D.** `mv` fails: the unquoted `$f` is split into `My` and `File.txt`, so `mv` receives three arguments

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ That needs `"$f"` in quotes.
- **B** ❌ Nothing is renamed.
- **C** ❌ `tr` handles spaces fine. The problem is the unquoted variable.
- **D** ✅ With three arguments, the last one must be a directory, and `my file.txt` is not one.

</details>

[Back to top](#table-of-contents)

---

### 15. `history`

**What it does:** lists the commands you typed earlier, and lets you run them again.

**Structure:**

```text
history [N]
history -d N
history -c
!!      !N      !prefix
```

| Form | Effect |
|---|---|
| `history` | Show the whole list, oldest first. |
| `history 20` | Show the last 20 entries. |
| `history -d 523` | Delete entry 523. |
| `history -c` | Clear the whole list of the current shell. |
| `!!`, `!523`, `!git` | **Run** the previous command, command 523, or the latest command starting with `git`. |

**Tricky questions**

**Q1.** Which of these **run** a command from the history again?

- **A.** `!!`
- **B.** `!523`
- **C.** `history 523`
- **D.** `!git`

<details>
<summary>Show answer</summary>

**Correct: A, B, D** (3 correct, 1 incorrect)

- **A** ✅ Repeats the previous command.
- **B** ✅ Runs command number 523.
- **C** ❌ Only **lists** the last 523 entries.
- **D** ✅ Runs the most recent command that starts with `git`.

</details>

**Q2.** Which commands show the 20 most recent entries?

- **A.** `history | head -n 20`
- **B.** `history 20`
- **C.** `history -20`
- **D.** `history | tail -n 20`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ The list starts with the oldest entry, so this shows the 20 **oldest**.
- **B** ✅ A number limits the list to the last entries.
- **C** ❌ Fails with `invalid option`.
- **D** ✅ The last 20 lines of the list are the newest.

</details>

**Q3.** Which command deletes only entry number 523?

- **A.** `history -c`
- **B.** `!523`
- **C.** `history -c 523`
- **D.** `history -d 523`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ Clears the whole list.
- **B** ❌ Runs entry 523.
- **C** ❌ `-c` still clears the whole list.
- **D** ✅ `-d` deletes one entry.

</details>

[Back to top](#table-of-contents)

---

### 16. `last`, `who`, `w`, and `lastlog`

**What it does:** `last` shows the login history of the system. `who` and `w` show who is logged in right now. `lastlog` shows the last login of every account.

**Structure:**

```text
last [-n N] [-F] [-s time] [name ...]
who
w
lastlog
```

| Part | Required? | Notes |
|---|---|---|
| `-n N` | Optional | Show only N records. |
| `-F` | Optional | Full dates and times. |
| `-s time` | Optional | Records **since** that time, for example `-s -7days`. |
| `name` | Optional | A user name or a terminal name, or `reboot` for reboot records. |

**Tricky questions**

**Q1.** Which commands list only the users who are logged in **right now**?

- **A.** `last`
- **B.** `who`
- **C.** `w`
- **D.** `lastlog`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ The login history, including sessions that ended long ago.
- **B** ✅ The current logins.
- **C** ✅ The current logins, plus what each user is running.
- **D** ❌ The last login of every account, logged in or not.

</details>

**Q2.** Which commands limit the output to the ten most recent login records?

- **A.** `last 10`
- **B.** `last -n 10`
- **C.** `last -F 10`
- **D.** `last | head -n 10`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ A bare word is a **name**, not a count. This looks for a user called `10` or the terminal `tty10`.
- **B** ✅ `-n` sets the number of records.
- **C** ❌ `-F` prints full dates. `10` is again read as a name.
- **D** ✅ `last` prints the newest record first, so the first ten lines are the most recent.

</details>

**Q3.** Each option pairs a command with a description. Which pairs are correct?

- **A.** `last -F`: failed logins only
- **B.** `last -s -7days`: records older than seven days
- **C.** `last "$USER"`: your own login history
- **D.** `last reboot`: system reboot records

<details>
<summary>Show answer</summary>

**Correct: C, D** (2 correct, 2 incorrect)

- **A** ❌ `-F` prints the **full** date and time.
- **B** ❌ `-s` means **since**: the last seven days.
- **C** ✅ A user name filters the records.
- **D** ✅ `reboot` is a special name.

</details>

[Back to top](#table-of-contents)

---

## Part 3: Processes, Jobs, Pipes, and Redirection (Lab 3)

### 17. `ps` and `top`

**What it does:** `ps` prints a snapshot of running processes. `top` shows the same kind of information as a display that keeps updating until you press `q`.

**Structure:**

```text
ps [options]
top
```

Everything after `ps` is optional. The options decide **which processes** appear and **which columns** are shown. Options without a dash (`aux`) and options with a dash (`-elf`) are two different styles with different meanings.

| Command | Processes | Columns |
|---|---|---|
| `ps` | Yours, on this terminal. | `PID TTY TIME CMD` |
| `ps aux` | All. | Owner, `%CPU`, `%MEM`, `VSZ`, `RSS`, `STAT`. |
| `ps -elf` | All. | `PPID`, priority, `WCHAN`, full command. |
| `ps -ef` | All. | Like `-elf` without the long-format fields. |
| `ps -lfa` | Terminal processes, except session leaders. | Same as `-elf`. |
| `ps -lfA` | All. `-A` means the same as `-e`. | Same as `-elf`. |

**Tricky questions**

**Q1.** Which commands list **every** process on the system?

- **A.** `ps -lfa`
- **B.** `ps aux`
- **C.** `ps`
- **D.** `ps -ef`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ Lower-case `-a` shows only processes attached to a terminal, and leaves out session leaders.
- **B** ✅ `a` and `x` together select all processes.
- **C** ❌ Only your processes on the current terminal.
- **D** ✅ `-e` selects all processes.

</details>

**Q2.** `ps aux` shows a process with `T` in the `STAT` column. Which statements are true?

- **A.** It is sleeping and will wake up by itself
- **B.** It is a zombie
- **C.** It continues only when something sends `SIGCONT`, as `fg` and `bg` do
- **D.** It was stopped by a job-control signal, for example Ctrl+Z

<details>
<summary>Show answer</summary>

**Correct: C, D** (2 correct, 2 incorrect)

- **A** ❌ That is `S`.
- **B** ❌ That is `Z`.
- **C** ✅ A stopped process does not wake up on its own.
- **D** ✅ `T` means stopped.

</details>

**Q3.** What does `Ss+` in the `STAT` column tell you?

- **A.** The process is sleeping
- **B.** It is a session leader
- **C.** It uses more CPU, or has a higher priority, than a plain `S` process
- **D.** It is in the foreground process group of its terminal

<details>
<summary>Show answer</summary>

**Correct: A, B, D** (3 correct, 1 incorrect)

- **A** ✅ Capital `S` is the main state.
- **B** ✅ Lower-case `s` is the session-leader marker.
- **C** ❌ `+` says nothing about CPU or priority.
- **D** ✅ That is the meaning of `+`.

</details>

**Q4.** Which statement about `ps` output is true?

- **A.** `TIME` shows how long ago the process started
- **B.** `PPID` `0` means the process runs as root
- **C.** `?` in the `TTY` column means the process has no controlling terminal
- **D.** `ps` keeps refreshing until you press `q`

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ `TIME` is the CPU time used so far. `START` or `STIME` is the start time.
- **B** ❌ Root is **UID** 0. `PPID` 0 means there is no ordinary parent to show.
- **C** ✅ This is normal for services.
- **D** ❌ That is `top`. `ps` prints one snapshot and exits.

</details>

[Back to top](#table-of-contents)

---

### 18. Job Control with `jobs`, `bg`, and `fg`

**What it does:** a job is a command or pipeline started from your shell. Job control moves jobs between the foreground, the background, and the stopped state.

**Structure:**

```text
command &
jobs
bg [%N]
fg [%N]
```

| Part | Required? | Notes |
|---|---|---|
| `&` | Optional | Put at the end of a command to start a **new** job in the background. |
| `%N` | Optional | The job number. Without it, `bg` and `fg` act on the current job, marked `+` in `jobs`. |

Ctrl+Z stops the foreground job. A job number belongs to one shell; it is not a PID.

**Tricky questions**

**Q1.** `hexdump -x /dev/zero` runs in the foreground and you press Ctrl+Z. Which command lets the **same** job continue in the background?

- **A.** `fg`
- **B.** `hexdump -x /dev/zero &`
- **C.** `jobs`
- **D.** `bg`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ Continues it in the **foreground**.
- **B** ❌ Starts a second copy. The stopped one is still there.
- **C** ❌ Only lists the jobs.
- **D** ✅ Resumes the current stopped job in the background.

</details>

**Q2.** Job 1 is running in the background. Which actions end it?

- **A.** Press Ctrl+C at the shell prompt
- **B.** `fg`, then press Ctrl+C
- **C.** `kill %1`
- **D.** `bg`, then press Ctrl+C

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ Ctrl+C goes to the foreground job. A background job does not receive it.
- **B** ✅ Now the job is in the foreground and receives `SIGINT`.
- **C** ✅ Sends `SIGTERM` to job 1 without bringing it forward.
- **D** ❌ The job stays in the background.

</details>

**Q3.** You press Ctrl+Z on `hexdump -x /dev/zero` and then start `sleep 300 &`. `jobs` prints the two lines below. Which statements are true?

```text
[1]+  Stopped                 hexdump -x /dev/zero
[2]-  Running                 sleep 300 &
```

- **A.** `fg` with no argument continues job 1 in the foreground
- **B.** `+` means the job is in the foreground
- **C.** `fg %2` brings job 2 to the foreground
- **D.** `-` means the job has failed

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ `+` marks the current job, the default for `fg` and `bg`. Bash keeps `+` on a stopped job even when another job was started after it.
- **B** ❌ Every job in this list is stopped or in the background.
- **C** ✅ `%2` selects the job explicitly.
- **D** ❌ `-` marks the previous job.

</details>

**Q4.** `jobs` prints nothing. What follows from that?

- **A.** No processes are running on the system
- **B.** This shell has no background or stopped jobs
- **C.** Jobs started in other terminals would have been listed
- **D.** `fg` now fails with `fg: current: no such job`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ `jobs` knows only about this shell's jobs.
- **B** ✅ That is all an empty list says.
- **C** ❌ Each shell has its own job table.
- **D** ✅ There is nothing to bring forward.

</details>

[Back to top](#table-of-contents)

---

### 19. `kill` and Keyboard Signals

**What it does:** `kill` sends a signal to a process or a job. Despite its name, the default signal is a polite request to terminate, not a forced kill.

**Structure:**

```text
kill [-SIGNAL] PID ...
kill [-SIGNAL] %JOB ...
kill -l
```

| Part | Required? | Notes |
|---|---|---|
| `-SIGNAL` | Optional | Which signal to send. Default: `SIGTERM`. |
| `PID` or `%JOB` | Yes | A bare number is a **PID**. A job needs the `%`. |
| `-l` | Optional | List the signal names instead of sending one. |

| Action | Signal | Normal effect |
|---|---|---|
| Ctrl+C | `SIGINT` | Interrupt the foreground job. |
| Ctrl+Z | `SIGTSTP` | Stop (pause) the foreground job. |
| `bg`, `fg` | `SIGCONT` | Continue a stopped job. |
| `kill` | `SIGTERM` | Ask the process to terminate. |

**Tricky questions**

**Q1.** Which statements are true?

- **A.** `kill 1` signals job 1
- **B.** With no signal given, `kill` sends `SIGKILL`, which cannot be ignored
- **C.** `kill -l` lists the signal names
- **D.** `kill %1` signals job 1 of the current shell

<details>
<summary>Show answer</summary>

**Correct: C, D** (2 correct, 2 incorrect)

- **A** ❌ Without `%` the number is a PID. PID 1 is the system's first process.
- **B** ❌ The default is `SIGTERM`, a request the program may handle.
- **C** ✅ It sends nothing.
- **D** ✅ `%` marks a job number.

</details>

**Q2.** Each option pairs an action with a signal. Which pairs are correct?

- **A.** Ctrl+Z sends `SIGTERM`
- **B.** Ctrl+C sends `SIGINT` to the foreground job
- **C.** `bg` resumes a stopped job with `SIGCONT`
- **D.** `kill %1` sends `SIGINT`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ Ctrl+Z sends `SIGTSTP`, which pauses the job.
- **B** ✅ The interrupt signal.
- **C** ✅ So does `fg`.
- **D** ❌ The default signal of `kill` is `SIGTERM`.

</details>

**Q3.** You run `sleep 100`, press Ctrl+C, and then type `echo $?`. What is printed?

- **A.** `0`
- **B.** `1`
- **C.** `130`
- **D.** `2`

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ `0` would mean the command succeeded.
- **B** ❌ Not the status of an interrupted command.
- **C** ✅ A foreground program ended by Ctrl+C normally gives status 130.
- **D** ❌ 2 is the signal number of `SIGINT`, not the exit status.

</details>

[Back to top](#table-of-contents)

---

### 20. Pipes and Exit Status

**What it does:** a pipe connects the standard output of one command to the standard input of the next. `$?` holds the exit status of the last command: `0` means success.

**Structure:**

```text
command1 | command2 [| command3 ...]
echo $?
```

Only standard output travels through the pipe. Error messages (standard error) still go to the terminal. The status of a whole pipeline is the status of its **last** command.

**Tricky questions**

**Q1.** `grep nothing-here /etc/passwd | wc -l` prints `0`. What does `echo $?` print right after it?

- **A.** `0`
- **B.** `1`
- **C.** `2`
- **D.** `130`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ The pipeline's status comes from its last command, `wc`, which succeeded.
- **B** ❌ That is the status of `grep`, which found nothing. It is not the pipeline's status.
- **C** ❌ Nothing failed with an error.
- **D** ❌ Nothing was interrupted.

</details>

**Q2.** What appears on the terminal after `ls /no/such/dir | wc -l`?

- **A.** Only `0`
- **B.** Only the error message of `ls`
- **C.** `1`, because `wc` counts the error line
- **D.** The error message of `ls`, and `0` from `wc`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ The error message is printed as well.
- **B** ❌ `wc` still runs and prints its count.
- **C** ❌ The error goes to standard error, which is not piped.
- **D** ✅ `wc` received nothing through the pipe.

</details>

**Q3.** What does `ls /nope; echo $?; echo $?` print after the error message?

- **A.** `2` and `2`
- **B.** `2` and `0`
- **C.** `0` and `0`
- **D.** `1` and `1`

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ `$?` changes after every command.
- **B** ✅ The second `echo` reports the status of the first `echo`, which succeeded.
- **C** ❌ `ls` failed, so the first value is not `0`.
- **D** ❌ `ls` exits with status `2`, not `1`, when it cannot access a file you named.

</details>

**Q4.** Which statements about the exit status of GNU `grep` are true?

- **A.** `1` means that `grep` hit an error
- **B.** `0` means that at least one line was selected
- **C.** `2` means an error, such as a missing file
- **D.** No output always means "no match"

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ `1` means that no line was selected.
- **B** ✅ Success.
- **C** ✅ Real errors use `2`.
- **D** ❌ It can also be an error whose message was hidden, for example with `2>/dev/null`.

</details>

[Back to top](#table-of-contents)

---

### 21. Redirection

**What it does:** redirection connects a command's input or output to a **file**. Bash sets it up before the command starts.

**Structure:**

```text
command > file
command >> file
command 2> file
command > file 2>&1
command < file
```

| Form | Effect |
|---|---|
| `> file` or `1> file` | Standard output replaces the file. The file is emptied first. |
| `>> file` | Standard output is appended. |
| `2> file` | Standard error replaces the file. |
| `> file 2>&1` or `&> file` | Both streams go to the file. |
| `< file` | The file becomes standard input. |

The word after the operator is always a **file name**, never a command.

**Tricky questions**

**Q1.** Which commands save **both** standard output and standard error in `out.txt`?

- **A.** `cmd > out.txt 2>&1`
- **B.** `cmd 2>&1 > out.txt`
- **C.** `cmd 2> out.txt`
- **D.** `cmd &> out.txt`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ First output goes to the file, then errors are sent to the same place.
- **B** ❌ The order matters. Errors were pointed at the terminal first, so only standard output reaches the file.
- **C** ❌ Only standard error.
- **D** ✅ The short form for both streams.

</details>

**Q2.** What does `grep -w find vojtko.history > wc` do?

- **A.** Creates, or overwrites, a file named `wc` that holds the matching lines
- **B.** Counts the matching lines
- **C.** Fails because `wc` needs input
- **D.** Sends the lines to `wc` and to the terminal

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ After `>`, `wc` is a file name.
- **B** ❌ `wc` is not run.
- **C** ❌ No program named `wc` is started.
- **D** ❌ Counting needs a pipe: `| wc`.

</details>

**Q3.** What is in `list.txt` after `sed 's/Zuzka/Lucka/g' list.txt > list.txt`?

- **A.** The edited letter
- **B.** The original text, unchanged
- **C.** Nothing. The file is empty
- **D.** Two copies of the letter

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ `sed` never gets to read the original text.
- **B** ❌ The file was already emptied.
- **C** ✅ Bash empties `list.txt` for `>` **before** `sed` starts reading it.
- **D** ❌ Nothing is duplicated.

</details>

**Q4.** Which commands add the output of `date` to the end of `log.txt` without erasing it?

- **A.** `date >> log.txt`
- **B.** `date > log.txt`
- **C.** `date >>> log.txt`
- **D.** `date 1>> log.txt`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ `>>` appends.
- **B** ❌ `>` replaces the contents.
- **C** ❌ `>>>` is a syntax error.
- **D** ✅ `1` names standard output explicitly. It is the same as `>>`.

</details>

[Back to top](#table-of-contents)

---

### 22. Command Substitution

**What it does:** `$(command)` runs a command and puts its output into the command line as **arguments**. Backticks are the older spelling.

**Structure:**

```text
$(command)
`command`
```

Put it in double quotes, `"$(command)"`, when the result must stay one argument. Unquoted output is split at spaces and newlines.

**Tricky questions**

**Q1.** Which commands print the current directory inside the sentence?

- **A.** `echo "I am in $(pwd)"`
- **B.** `echo 'I am in $(pwd)'`
- **C.** ``echo "I am in `pwd`"``
- **D.** `echo "I am in (pwd)"`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ Substitution works inside double quotes.
- **B** ❌ Single quotes switch substitution off. The text `$(pwd)` is printed.
- **C** ✅ Backticks are the older form of `$( )`.
- **D** ❌ Without `$`, the parentheses are ordinary text.

</details>

**Q2.** A directory contains `x.txt` and `my notes.txt`. Which command counts the lines of each file correctly?

- **A.** `wc -l $(find . -name '*.txt')`
- **B.** `wc -l "$(find . -name '*.txt')"`
- **C.** `find . -name '*.txt' -exec wc -l {} \;`
- **D.** `wc -l find . -name '*.txt'`

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ The output is split at the space: `wc` looks for `./my` and `notes.txt`.
- **B** ❌ Both paths, with the newline between them, become one argument that names no file.
- **C** ✅ `find` hands every path to `wc` as one intact argument.
- **D** ❌ `find` is not run. Its words become arguments of `wc`: `invalid option -- 'n'`.

</details>

**Q3.** `/etc/hostname` contains the single line `labserver`. What do these two commands print?

```bash
tail -n 1 $(echo /etc/hostname)
echo /etc/hostname | tail -n 1
```

- **A.** Both print `labserver`
- **B.** Both print `/etc/hostname`
- **C.** The first prints `/etc/hostname`, the second prints `labserver`
- **D.** The first prints `labserver`, the second prints `/etc/hostname`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ The second command never opens the file.
- **B** ❌ The first command does open the file.
- **C** ❌ It is the other way round.
- **D** ✅ Substitution turns the text into an **argument**, a file name. A pipe sends the text as **data**.

</details>

[Back to top](#table-of-contents)

---

### 23. `hexdump`

**What it does:** prints the bytes of a file as hexadecimal numbers. Useful for binary data and for devices such as `/dev/zero`.

**Structure:**

```text
hexdump [-x | -C] [file]
```

| Part | Required? | Notes |
|---|---|---|
| `-x` | Optional | Two-byte units in hexadecimal. |
| `-C` | Optional | Canonical: hex bytes with the ASCII text beside them. |
| `file` | Optional | Without a file, read standard input. |

No option limits how much is read. A device such as `/dev/zero` never ends.

**Tricky questions**

**Q1.** `hexdump -x /dev/zero` prints one line of zeros, then a line with `*`, then nothing more. What is happening?

- **A.** The command has finished
- **B.** It is stopped (state `T`) and waits for `fg`
- **C.** It is still running and using CPU. `*` stands for repeated identical lines
- **D.** It is waiting for keyboard input

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ There is no new prompt.
- **B** ❌ Nothing stopped it.
- **C** ✅ Quiet output does not mean stopped.
- **D** ❌ It reads from `/dev/zero`.

</details>

**Q2.** What does `cat hexdump -x /dev/zero` do?

- **A.** `cat` receives `hexdump`, `-x`, and `/dev/zero` as its own arguments and stops with `invalid option -- 'x'`
- **B.** Runs `hexdump` and passes its output through `cat`
- **C.** Prints zeros forever
- **D.** Prints the `hexdump` program in hexadecimal

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ They are arguments, not a command.
- **B** ❌ Nothing after `cat` is executed.
- **C** ❌ `cat` stops at the invalid option first.
- **D** ❌ `cat` does not print in hex.

</details>

**Q3.** Which statements are true?

- **A.** `hexdump -x` stops after the first 16 bytes
- **B.** `hexdump -C` shows hex bytes and ASCII text side by side
- **C.** `hexdump -x` shows two-byte units in hexadecimal
- **D.** `hexdump -x /dev/urandom` ends by itself when the random data runs out

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ No option limits the input length.
- **B** ✅ The canonical format.
- **C** ✅ That is the `-x` format.
- **D** ❌ It never runs out. Press Ctrl+C.

</details>

[Back to top](#table-of-contents)

---

## Part 4: `find`, `grep`, and Counting (Lab 4)

### 24. `find`: Paths, Names, and Depth

**What it does:** walks through a directory tree and selects entries by their properties: name, type, size, time. It looks at file **properties**, never at file contents.

**Structure:**

```text
find [starting-path ...] [tests] [actions]
```

| Part | Required? | If omitted |
|---|---|---|
| `starting-path` | Optional | Search `.`, the current directory. Paths must come **before** the tests. |
| `tests` | Optional | Every entry is selected. Each test needs its argument: `-name PATTERN`, `-type f`. |
| `actions` | Optional | `-print`: print each selected path. |

| Test | Meaning |
|---|---|
| `-name 'kw*'` | The **final name** matches the pattern. Quote the pattern. |
| `-type f`, `-type d`, `-type l` | Regular file, directory, symbolic link. |
| `-maxdepth N` | Go at most N levels down. The starting path is depth 0. |
| `-mindepth N` | Skip entries at a depth less than N. |

**Tricky questions**

**Q1.** The current directory contains `kw1.txt` and `kw2.txt`. Which commands reliably find every name that starts with `kw`, here and in all subdirectories?

- **A.** `find . -name 'kw*'`
- **B.** `find . -name kw*`
- **C.** `find . -name kw\*`
- **D.** `find . -name 'kw'`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ The quotes hand the pattern to `find` untouched.
- **B** ❌ Bash expands the pattern first. `find` receives `-name kw1.txt kw2.txt` and stops with `paths must precede expression`.
- **C** ✅ The backslash protects the asterisk just as quotes do.
- **D** ❌ Matches only the exact name `kw`.

</details>

**Q2.** Which command prints only the immediate children of `ucebnove/`: not `ucebnove/` itself, and nothing deeper?

- **A.** `find ucebnove/ -mindepth 1 -maxdepth 1`
- **B.** `find ucebnove/ -maxdepth 1`
- **C.** `find ucebnove/ -maxdepth 0`
- **D.** `find ucebnove/ -mindepth 1`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ Depth 1 exactly.
- **B** ❌ Also prints `ucebnove/` itself, which is depth 0.
- **C** ❌ Prints only the starting path.
- **D** ❌ Skips the starting path, but sets no maximum depth: everything deeper is printed too.

</details>

**Q3.** Which commands find the regular files whose names end in `.history` under `/public/ucebnove`?

- **A.** `find /public/ucebnove -type f -name '.history'`
- **B.** `find -type f -name '*.history' /public/ucebnove`
- **C.** `find /public/ucebnove -type f -name \*.history`
- **D.** `find /public/ucebnove -type f -name '*.history'`

<details>
<summary>Show answer</summary>

**Correct: C, D** (2 correct, 2 incorrect)

- **A** ❌ Without `*` this matches only a file named exactly `.history`.
- **B** ❌ The path comes after the tests: `paths must precede expression`.
- **C** ✅ An escaped asterisk works like a quoted one.
- **D** ✅ Path first, then the tests.

</details>

**Q4.** Which names does `find /public -name '[0-9]*'` match?

- **A.** A directory named `2024`
- **B.** A file named `7zip.txt`
- **C.** A file named `kw7.txt`
- **D.** A file named `vojtko15102021.history`

<details>
<summary>Show answer</summary>

**Correct: A, B** (2 correct, 2 incorrect)

- **A** ✅ It begins with a digit. `find` matches all entry types.
- **B** ✅ `[0-9]*` means "one digit, then anything", not "digits only".
- **C** ❌ The name must **begin** with a digit.
- **D** ❌ The digits are in the middle. The name begins with `v`.

</details>

[Back to top](#table-of-contents)

---

### 25. `find`: Size, Time, and Logic

**Structure:**

```text
find [path ...] TEST [-and | -or] TEST ...
```

| Test | Meaning |
|---|---|
| `-size 100c` | Exactly 100 bytes. |
| `-size +100c` | More than 100 bytes. |
| `-mtime 7` | Content changed between 7 and 8 full days ago. |
| `-mtime -7` | Content changed less than 7 days ago. |
| `-atime -7` | **Accessed** less than 7 days ago. |
| `TEST TEST` or `TEST -and TEST` | Both must match. |
| `TEST -or TEST` | Either one. `-and` binds tighter than `-or`. |
| `\( ... \)` | Grouping. Each parenthesis must reach `find` as its own argument. |

**Tricky questions**

**Q1.** Which test selects files that are strictly larger than 100 bytes?

- **A.** `-size 100c`
- **B.** `-size >100c`
- **C.** `-size +100c`
- **D.** `-size +100`

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ Exactly 100 bytes.
- **B** ❌ Bash reads `>` as redirection. It creates an empty file named `100c`, and `find` complains about a missing argument to `-size`.
- **C** ✅ `+` means "more than", `c` means bytes.
- **D** ❌ Without a suffix the unit is 512-byte blocks, not bytes.

</details>

**Q2.** Which test selects files whose content was modified **less than 7 days ago**?

- **A.** `-mtime 7`
- **B.** `-atime -7`
- **C.** `-mtime +7`
- **D.** `-mtime -7`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ Between 7 and 8 full days ago. Not "during the last 7 days".
- **B** ❌ That is the access time, a different timestamp.
- **C** ❌ More than 7 days ago.
- **D** ✅ The minus sign means "less than".

</details>

**Q3.** A directory holds the **directory** `kw` and the regular files `kw1.txt` and `notes.txt`. What does `find . -type f -or -name 'kw*'` print?

- **A.** Only `./kw1.txt`
- **B.** `./kw1.txt` and `./notes.txt`
- **C.** `./kw`, `./kw1.txt`, and `./notes.txt`
- **D.** The same three, plus `.`

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ That would be `-and`: a regular file **and** a `kw` name.
- **B** ❌ The directory `kw` matches the name test.
- **C** ✅ Every regular file, **or** anything named `kw*`, including a directory.
- **D** ❌ `.` is neither a regular file nor named `kw*`.

</details>

**Q4.** Which commands group `-name 'kw*' -or -size +100c` correctly?

- **A.** `find . -type f -and \( -name 'kw*' -or -size +100c \)`
- **B.** `find . -type f -and ( -name 'kw*' -or -size +100c )`
- **C.** `find . -type f -and '(' -name 'kw*' -or -size +100c ')'`
- **D.** `find . -type f -and '( -name kw* -or -size +100c )'`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ Escaped parentheses reach `find` as separate arguments.
- **B** ❌ Bare parentheses are shell syntax: Bash reports a syntax error.
- **C** ✅ Quoted parentheses work too.
- **D** ❌ The whole group is one argument, which `find` cannot read as an expression.

</details>

[Back to top](#table-of-contents)

---

### 26. `find`: Actions and `-exec`

**Structure:**

```text
find [path ...] [tests] -exec command {} \;
```

| Part | Required? | Notes |
|---|---|---|
| `-exec` | Starts the action. | Using it switches off the automatic `-print`. |
| `command` | Yes | For example `wc -l`, `head -n 1`, `tail -n 1`. |
| `{}` | Yes | Replaced by the path of the current match. |
| `\;` | Yes | Ends the action. The backslash keeps Bash from eating the semicolon. |

The command runs once **per file**.

**Tricky questions**

**Q1.** Which commands correctly run `wc -l` once for each file that is found?

- **A.** `find . -name '*.history' -exec wc -l {} \;`
- **B.** `find . -name '*.history' -exec wc -l {} ;`
- **C.** `find . -name '*.history' -exec wc -l \;`
- **D.** `find . -name '*.history' -exec wc -l {} ';'`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ The standard form.
- **B** ❌ Bash consumes the bare `;`. `find` reports `missing argument to -exec`.
- **C** ❌ There is no `{}`, so `wc` gets no file name and reads standard input.
- **D** ✅ A quoted semicolon reaches `find` just like an escaped one.

</details>

**Q2.** Three `.txt` files are found, and each has 10 lines. What does `find . -name '*.txt' | wc -l` print?

- **A.** `3`
- **B.** `30`
- **C.** `10`
- **D.** Three lines, each saying `10`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ `wc` counts the lines that `find` prints, and `find` prints one path per file.
- **B** ❌ The contents of the files are never read.
- **C** ❌ `wc` does not see the files.
- **D** ❌ That is `-exec wc -l {} \;`.

</details>

**Q3.** Which command prints each path and then the first line of that file?

- **A.** `find . -name '*.history' -exec head -n 1 {} \;`
- **B.** `find . -name '*.history' -exec head -n 1 {} \; -print`
- **C.** `find . -name '*.history' | head -n 1`
- **D.** `find . -name '*.history' -print -exec head -n 1 {} \;`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ `-exec` switches off the automatic `-print`: only the first lines appear.
- **B** ❌ The order is reversed: the first line, then the path.
- **C** ❌ Prints the first **path** only.
- **D** ✅ Print the path, then run `head` on it.

</details>

[Back to top](#table-of-contents)

---

### 27. `grep`: Structure and Input

**What it does:** reads text line by line and prints the lines that match a pattern. It searches **inside** files; it does not look for file names.

**Structure:**

```text
grep [options] 'pattern' [file ...]
```

| Part | Required? | Notes |
|---|---|---|
| `options` | Optional | See the next section. |
| `'pattern'` | Yes | The **first** non-option argument. Quote it so Bash leaves it alone. |
| `file` | Optional | Without a file, `grep` reads standard input: a pipe, `<`, or the keyboard. |

**Tricky questions**

**Q1.** Which commands search `/public/zaciatocnik.txt` for the text `shell`?

- **A.** `grep shell /public/zaciatocnik.txt`
- **B.** `grep /public/zaciatocnik.txt shell`
- **C.** `grep shell < /public/zaciatocnik.txt`
- **D.** `cat /public/zaciatocnik.txt | grep shell`

<details>
<summary>Show answer</summary>

**Correct: A, C, D** (3 correct, 1 incorrect)

- **A** ✅ Pattern first, file second.
- **B** ❌ Reversed: the path becomes the pattern, and `grep` looks for a file named `shell`.
- **C** ✅ Bash opens the file and `grep` reads it as standard input.
- **D** ✅ The file arrives through the pipe.

</details>

**Q2.** What does `grep -f /public/zaciatocnik.txt` do?

- **A.** Searches the file for an empty pattern
- **B.** Prints the file
- **C.** Reads the **patterns** from that file, one per line, and then waits for text on standard input
- **D.** Stops with a "missing pattern" error

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ The file is not searched at all.
- **B** ❌ Nothing is printed yet.
- **C** ✅ `-f` means "patterns from file".
- **D** ❌ The patterns come from the file.

</details>

**Q3.** Which commands search the file `f` for an ampersand?

- **A.** `grep '&' f`
- **B.** `grep & f`
- **C.** `grep \& f`
- **D.** `grep "&" f`

<details>
<summary>Show answer</summary>

**Correct: A, C, D** (3 correct, 1 incorrect)

- **A** ✅ Single quotes make `&` ordinary text.
- **B** ❌ Unquoted `&` is the background operator: `grep` starts in the background with no pattern, then Bash tries to run `f` as a command.
- **C** ✅ The backslash protects the `&`.
- **D** ✅ Double quotes protect it as well.

</details>

**Q4.** You type `grep '^1'` and press Enter. Nothing seems to happen. Which statements are true?

- **A.** An error about a missing file is about to appear
- **B.** `grep` is reading from the keyboard. Ctrl+D on an empty line ends the input
- **C.** It is searching every file in the current directory
- **D.** Ctrl+C interrupts it

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ A missing file operand is not an error.
- **B** ✅ With no file, `grep` reads standard input.
- **C** ❌ `grep` does that only when you name the files.
- **D** ✅ This gets you back to the prompt.

</details>

[Back to top](#table-of-contents)

---

### 28. `grep`: Options

**Structure:**

```text
grep [-i] [-v] [-w] [-o] [-E] 'pattern' [file ...]
```

| Option | Effect |
|---|---|
| `-i` | Ignore upper and lower case. |
| `-v` | Invert: print the lines that do **not** match. |
| `-w` | Whole words only. Word characters are letters, digits, and `_`. |
| `-o` | Print only the matching parts, each on its own line. |
| `-E` | Extended regular expressions (see the next section). |

All options are optional and can be combined: `-ivE`, `-oEw`. By default `grep` is case-sensitive and prints whole lines.

**Tricky questions**

**Q1.** The file `f` contains four lines: `help me`, `helper`, `hel-lo`, and `shell`. Which line does `grep -w 'hel' f` select?

- **A.** `help me`
- **B.** `helper`
- **C.** `hel-lo`
- **D.** `shell`

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ `hel` is only the beginning of the word `help`.
- **B** ❌ The same: `hel` is part of a longer word.
- **C** ✅ The hyphen is not a word character, so `hel` stands as a whole word.
- **D** ❌ `hel` is in the middle of a word. Without `-w` all four lines would match.

</details>

**Q2.** The file `f` contains four lines: `Alpha`, `beta`, `GAMMA`, and `delta`. Which commands print exactly `GAMMA`?

- **A.** `grep -v 'a$' f`
- **B.** `grep -iv 'a$' f`
- **C.** `grep 'A$' f`
- **D.** `grep -i 'A$' f`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ Prints the lines that do not end in lower-case `a`. Only `GAMMA` is left.
- **B** ❌ With `-i` all four lines end in "a", so `-v` leaves nothing.
- **C** ✅ Only `GAMMA` ends in upper-case `A`.
- **D** ❌ Ignoring case, all four lines match.

</details>

**Q3.** The file `f` contains one line: `find the file, then find it again`. Which commands print `2`?

- **A.** `grep -o find f | wc -l`
- **B.** `grep find f | wc -l`
- **C.** `grep -w find f | wc -l`
- **D.** `grep -ow find f | wc -l`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ `-o` prints every match on its own line: two matches, two lines.
- **B** ❌ One matching **line**, so `1`.
- **C** ❌ Still one line.
- **D** ✅ Two whole-word matches, each on its own line.

</details>

[Back to top](#table-of-contents)

---

### 29. `grep`: Regular Expressions

**What it does:** a regular expression describes text. Plain `grep` uses basic syntax (BRE); `grep -E` uses extended syntax (ERE). The difference is only in which characters need a backslash.

| Meaning | `grep` (BRE) | `grep -E` (ERE) |
|---|---|---|
| Start, end of line | `^`, `$` | `^`, `$` |
| Any one character | `.` | `.` |
| A literal dot | `\.` | `\.` |
| Zero or more | `*` | `*` |
| Zero or one | `\?` | `?` |
| One or more | `\+` | `+` |
| Exactly 10 | `\{10\}` | `{10}` |
| At least 15, 16 to 17 | `\{15,\}`, `\{16,17\}` | `{15,}`, `{16,17}` |
| Group | `\( \)` | `( )` |

Character classes work in both: `[[:alpha:]]` is one letter. Both pairs of brackets are required.

**Tricky questions**

**Q1.** Which commands select the lines that end in a literal dot?

- **A.** `grep '.$' f`
- **B.** `grep '\.$' f`
- **C.** `grep -E '\.$' f`
- **D.** `grep '^\.' f`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ An unescaped `.` matches any character, so this selects every non-empty line.
- **B** ✅ `\.` is a literal dot and `$` is the end of the line.
- **C** ✅ `-E` does not change the meaning of `\.` and `$`.
- **D** ❌ `^` anchors the **start**: lines that begin with a dot.

</details>

**Q2.** Which statements are true?

- **A.** `grep 'I?' f` searches for the two literal characters `I?`
- **B.** `grep -E 'I?' f` selects only the lines that contain `I`
- **C.** `grep -E 'I?' f` selects every line
- **D.** `grep 'I\?' f` searches for the two literal characters `I?`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ In basic syntax a plain `?` is an ordinary character.
- **B** ❌ "Zero or one `I`" also matches the empty string, which every line contains.
- **C** ✅ An optional `I` can match nothing at all.
- **D** ❌ In GNU basic syntax `\?` is the "zero or one" operator, so this also selects every line.

</details>

**Q3.** Which commands select whole words of exactly ten letters?

- **A.** `grep -w '[[:alpha:]]{10}' f`
- **B.** `grep -w '[[:alpha:]]\{10\}' f`
- **C.** `grep -Ew '[[:alpha:]]{10}' f`
- **D.** `grep -E '[[:alpha:]]{10}' f`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ In basic syntax unescaped braces are literal characters.
- **B** ✅ Basic syntax with escaped braces.
- **C** ✅ Extended syntax needs no backslashes.
- **D** ❌ Without `-w` it also matches ten letters inside a longer word.

</details>

**Q4.** Which patterns match exactly one **letter** and nothing else?

- **A.** `[[:alpha:]]`
- **B.** `[A-z]`
- **C.** `\w`
- **D.** `[a-zA-Z]`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ The POSIX letter class.
- **B** ❌ In ASCII the range from `A` to `z` also includes `[`, `\`, `]`, `^`, `_`, and the backtick.
- **C** ❌ A "word character": letters, digits, **and** underscore.
- **D** ✅ Two letter ranges.

</details>

[Back to top](#table-of-contents)

---

### 30. `wc`

**What it does:** counts lines, words, and bytes.

**Structure:**

```text
wc [-l] [-w] [-c] [-m] [file ...]
```

| Part | Required? | Notes |
|---|---|---|
| Options | Optional | `-l` lines (newline characters), `-w` words, `-c` bytes, `-m` characters. Without options: lines, words, bytes, in that order. |
| `file` | Optional | Without a file, `wc` counts standard input and prints no name. With several files it adds a `total` line. |

**Tricky questions**

**Q1.** `wc kw8.txt` prints `7 10 142 kw8.txt`. Which statements are true?

- **A.** The file contains 7 newline characters
- **B.** The file contains 10 words
- **C.** `142` counts letters only, without spaces and newlines
- **D.** `wc -c kw8.txt` would print `142 kw8.txt`

<details>
<summary>Show answer</summary>

**Correct: A, B, D** (3 correct, 1 incorrect)

- **A** ✅ The first number is the line count.
- **B** ✅ The second number.
- **C** ❌ The third number counts **bytes**, and every space and newline is a byte.
- **D** ✅ `-c` selects the byte count.

</details>

**Q2.** What does `printf 'a\nb' | wc -l` print?

- **A.** `2`
- **B.** `0`
- **C.** `3`
- **D.** `1`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ There are two pieces of text, but `wc -l` counts newline characters.
- **B** ❌ There is one newline.
- **C** ❌ Nothing in the input adds up to three.
- **D** ✅ Only one newline is in the input. The last line has none.

</details>

**Q3.** Which commands print only the number, with no file name after it?

- **A.** `wc -l notes.txt`
- **B.** `wc -l < notes.txt`
- **C.** `cat notes.txt | wc -l`
- **D.** `wc -l > notes.txt`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ Prints `3 notes.txt`.
- **B** ✅ `wc` reads standard input and does not know the name.
- **C** ✅ Again standard input.
- **D** ❌ Empties `notes.txt` and then waits for input from the keyboard.

</details>

**Q4.** How many lines of output does `wc -l a.txt b.txt` print?

- **A.** 1
- **B.** 2
- **C.** 4
- **D.** 3

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ Each file gets its own line.
- **B** ❌ There is one more line.
- **C** ❌ There is no header line.
- **D** ✅ One line per file, plus a `total` line.

</details>

[Back to top](#table-of-contents)

---

### 31. `sort`

**What it does:** sorts lines. By default it compares whole lines as **text**, in ascending order.

**Structure:**

```text
sort [-r] [-n] [-i] [file ...]
```

| Part | Required? | Notes |
|---|---|---|
| `-r` | Optional | Reverse the order. |
| `-n` | Optional | Compare the **number at the start** of each line. A line without one counts as 0. |
| `-i` | Optional | Ignore non-printing characters. It does **not** ignore case. |
| `file` | Optional | Without a file, sort standard input. |

**Tricky questions**

**Q1.** The file `f` contains the lines `10`, `9`, `100`, and `2`. Which command puts `100` on the first line?

- **A.** `sort f`
- **B.** `sort -n f`
- **C.** `sort -r f`
- **D.** `sort -rn f`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ Text order compares character by character: `10`, `100`, `2`, `9`.
- **B** ❌ Numeric, ascending: `2`, `9`, `10`, `100`.
- **C** ❌ Text order reversed: `9`, `2`, `100`, `10`.
- **D** ✅ Numeric and reversed: `100`, `10`, `9`, `2`.

</details>

**Q2.** Which statements are true?

- **A.** `-i` ignores upper and lower case
- **B.** `-r` reverses the order
- **C.** `-n` compares the number at the beginning of each line
- **D.** `-n` finds a number anywhere in the line

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ `-i` ignores non-printing characters.
- **B** ✅ With or without `-n`.
- **C** ✅ Leading spaces are allowed.
- **D** ❌ Only a number at the start counts.

</details>

**Q3.** `sort -n` reads four lines: `pear`, `10 apples`, `apple`, and `2 kiwis`. Which line comes out first?

- **A.** `2 kiwis`
- **B.** `apple`
- **C.** `pear`
- **D.** `10 apples`

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ 2 is the smallest number written, but two lines count as 0.
- **B** ✅ Lines with no leading number have the value 0. `apple` and `pear` tie, and the tie is broken by text order.
- **C** ❌ It also counts as 0, but `apple` sorts before it.
- **D** ❌ 10 is the largest value, so it comes last.

</details>

[Back to top](#table-of-contents)

---

## Part 5: Bash Scripts (Lab 5)

### 32. Running a Script

**What it does:** a script is a text file of commands. There are two ways to run it, and they have different requirements.

**Structure:**

```text
./script.sh [arguments]
bash script.sh [arguments]
```

| Way | Needs | Shebang |
|---|---|---|
| `./script.sh` | Execute permission (`chmod +x script.sh`). | Used: it names the program that runs the file. |
| `bash script.sh` | Read permission only. | Ignored: you already chose `bash`. |

The shebang (`#!/bin/bash` or `#!/usr/bin/env bash`) must be the very first line. The `.sh` ending is only a naming convention.

**Tricky questions**

**Q1.** `vars.sh` is in the current directory with the permissions `-rw-r--r--`. Which commands run it?

- **A.** `./vars.sh`
- **B.** `bash vars.sh`
- **C.** `vars.sh`
- **D.** `chmod +x vars.sh` and then `./vars.sh`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ `Permission denied` (exit status 126): the file is not executable.
- **B** ✅ `bash` only needs to read the file.
- **C** ❌ `command not found` (exit status 127): the current directory is not searched for commands.
- **D** ✅ Now the file is executable.

</details>

**Q2.** Which statements are true?

- **A.** `bash script.sh` ignores the shebang line
- **B.** A script must end in `.sh` to be run with `./`
- **C.** `#!/usr/bin/env bash` starts the first `bash` found in `PATH`
- **D.** The shebang may be on any line, as long as it starts with `#!`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ You named the interpreter yourself.
- **B** ❌ Linux does not look at the name.
- **C** ✅ That is the portable form.
- **D** ❌ It must be line 1. Anywhere else it is just a comment.

</details>

**Q3.** A script contains the line `echo "$0"`. What does `bash vars.sh` print?

- **A.** `bash`
- **B.** `vars.sh`
- **C.** `./vars.sh`
- **D.** `/bin/bash`

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ `$0` is the script name, not the interpreter.
- **B** ✅ `$0` is the name exactly as you typed it.
- **C** ❌ That is what you get when you run `./vars.sh`.
- **D** ❌ Not the interpreter's path either.

</details>

**Q4.** `2.sh` contains the loop `for (( i=0 ; i<5 ; i++ ))`. What happens when you run `sh 2.sh`?

- **A.** The same as with `bash 2.sh`
- **B.** It stops with `Syntax error: Bad for loop variable`
- **C.** The loop runs once
- **D.** The shebang `#!/bin/bash` makes `sh` hand the file over to Bash

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ `sh` on the lab server is not Bash.
- **B** ✅ Only Bash supports the `(( ))` loop.
- **C** ❌ It does not run at all.
- **D** ❌ The shebang is ignored when you name the interpreter.

</details>

[Back to top](#table-of-contents)

---

### 33. Variables and Special Parameters

**What it does:** a variable stores text. Bash also fills in some special ones for every script.

**Structure:**

```text
name=value
$name        ${name}
```

There must be **no spaces** around `=`. Quotes are needed when the value contains spaces. Braces are needed when a letter, digit, or `_` follows the name.

| Parameter | Holds |
|---|---|
| `$0` | The script name as typed. |
| `$1`, `$2`, ... `${10}` | The arguments. |
| `$#` | The number of arguments. |
| `$@` | All arguments. |
| `$?` | The exit status of the last command. |
| `$$` | The process ID of the shell. |

**Tricky questions**

**Q1.** Which commands store the text `Alice Smith` in the variable `name`?

- **A.** `name=Alice Smith`
- **B.** `name="Alice Smith"`
- **C.** `name = "Alice Smith"`
- **D.** `name='Alice Smith'`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ Bash sets `name=Alice` only for a command called `Smith`: `Smith: command not found`.
- **B** ✅ The quotes make it one value.
- **C** ❌ With spaces around `=`, Bash runs a command called `name`.
- **D** ✅ Single quotes work too.

</details>

**Q2.** After `name=Alice`, which commands print `Alice_file`?

- **A.** `echo "$name_file"`
- **B.** `echo "${name}_file"`
- **C.** `echo "$name"_file`
- **D.** `echo '${name}_file'`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ Bash reads the variable `name_file`, which does not exist. An empty line is printed.
- **B** ✅ The braces end the name after `name`.
- **C** ✅ The closing quote ends the name too.
- **D** ❌ Single quotes print the text as it is.

</details>

**Q3.** You run `./vars.sh apple "green pear" kiwi`. Which statements are true inside the script?

- **A.** `$#` is `4`
- **B.** `$2` is `green pear`
- **C.** `$0` is `apple`
- **D.** `$3` is `kiwi`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ The quotes make `green pear` one argument, so `$#` is 3.
- **B** ✅ One argument, with the space inside it.
- **C** ❌ `$0` is `./vars.sh`. The first argument is `$1`.
- **D** ✅ The third argument.

</details>

**Q4.** What does this line print?

```bash
ls /no/such/dir 2>/dev/null; echo "status: $?"
```

- **A.** `status: 2`
- **B.** `status: 0`, because the error was hidden
- **C.** Nothing
- **D.** `status: 1`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ `ls` failed, and `$?` holds its exit status.
- **B** ❌ `2>/dev/null` hides the **message**. The command still failed.
- **C** ❌ `echo` always runs.
- **D** ❌ `ls` uses 2 when it cannot access an argument.

</details>

[Back to top](#table-of-contents)

---

### 34. Quoting

**What it does:** quoting decides what a command receives: whether `$name` is replaced, and whether spaces split the text into separate arguments.

| Quoting | Is `$name` replaced? | Are spaces kept? |
|---|---|---|
| None | Yes | No: the text is split into words. |
| `"double"` | Yes | Yes |
| `'single'` | No | Yes |
| `\` before a character | No, for that one character | Protects that one character. |

**Tricky questions**

**Q1.** After `name=Alice`, which commands print exactly `$name`?

- **A.** `echo '$name'`
- **B.** `echo "$name"`
- **C.** `echo \$name`
- **D.** `echo "\$name"`

<details>
<summary>Show answer</summary>

**Correct: A, C, D** (3 correct, 1 incorrect)

- **A** ✅ Single quotes: nothing is replaced.
- **B** ❌ Double quotes still replace variables: `Alice`.
- **C** ✅ The backslash makes this `$` an ordinary character.
- **D** ✅ A backslash works inside double quotes as well.

</details>

**Q2.** `veta="ahoj     svet"` contains five spaces. Which commands keep all five in the output?

- **A.** `echo $veta`
- **B.** `echo "$veta"`
- **C.** `echo '$veta'`
- **D.** `echo "${veta}"`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ Unquoted, the value is split into two words, and `echo` joins them with one space.
- **B** ✅ One argument, spaces kept.
- **C** ❌ Prints the text `$veta`.
- **D** ✅ Braces change nothing here. The quotes matter.

</details>

**Q3.** With `veta="ahoj svet"` and `pocet=3`, how many arguments does `echo` receive in `echo $pocet $veta`?

- **A.** 3
- **B.** 1
- **C.** 2
- **D.** 4

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ `3`, `ahoj`, and `svet`.
- **B** ❌ That would need `echo "$pocet $veta"`.
- **C** ❌ `$veta` is unquoted, so it splits.
- **D** ❌ There are only three words.

</details>

[Back to top](#table-of-contents)

---

### 35. Tests and Loops

**What it does:** `[ ... ]` is a test command that succeeds or fails. `while` repeats as long as a test succeeds; `for` repeats once per word, or with a counter.

**Structure:**

```text
[ EXPRESSION ]
while CONDITION; do COMMANDS; done
for NAME in WORD ...; do COMMANDS; done
for (( INIT ; CONDITION ; UPDATE )); do COMMANDS; done
```

The spaces after `[` and before `]` are required. Numbers are compared with `-eq`, `-ne`, `-gt`, `-ge`, `-lt`, `-le`. Inside `(( ))` you can use `>`, `<`, `++`, and variables need no `$`.

**Tricky questions**

**Q1.** Which lines correctly test whether `pocet` is greater than 0?

- **A.** `[ $pocet > 0 ]`
- **B.** `[$pocet -gt 0]`
- **C.** `(( pocet > 0 ))`
- **D.** `[ $pocet -gt 0 ]`

<details>
<summary>Show answer</summary>

**Correct: C, D** (2 correct, 2 incorrect)

- **A** ❌ `>` is still redirection here. It creates a file named `0`, and the test is always true.
- **B** ❌ Without the spaces, Bash looks for a command named `[3`.
- **C** ✅ Inside `(( ))`, `>` is a real comparison.
- **D** ✅ `-gt` is "greater than" inside `[ ]`.

</details>

**Q2.** How many lines does this loop print?

```bash
pocet=3
while [ $pocet -ge 0 ]; do
	echo $pocet
	((pocet--))
done
```

- **A.** 3
- **B.** 4
- **C.** 0
- **D.** It never stops

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ That would be `-gt 0`.
- **B** ✅ `-ge` is "greater than **or equal**", so the body also runs for 0: `3`, `2`, `1`, `0`.
- **C** ❌ The condition is true at the start.
- **D** ❌ `((pocet--))` lowers the value on every pass.

</details>

**Q3.** `/public/prednasky` contains 3 entries. What does this print?

```bash
for d in /public/prednasky; do
	echo -n $d
	ls $d | wc -l
done
```

- **A.** `/public/prednasky3`
- **B.** `/public/prednasky 3`
- **C.** Two lines: the name, then `3`
- **D.** Only `3`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ `-n` removes the newline, so the count follows the name directly.
- **B** ❌ Nothing prints a space. That needs `echo -n "$d "`.
- **C** ❌ `-n` keeps them on one line.
- **D** ❌ The name is printed too.

</details>

**Q4.** What does `for (( i=1 ; i<=5 ; i+=2 )); do echo -n "$i "; done` print?

- **A.** `1 2 3 4 5`
- **B.** `1 3`
- **C.** A syntax error, because `i` needs a `$` inside `(( ))`
- **D.** `1 3 5`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ The update adds 2, not 1.
- **B** ❌ 5 still satisfies `i<=5`.
- **C** ❌ Variables need no `$` there.
- **D** ✅ Start at 1, add 2 each pass, stop when `i` is greater than 5.

</details>

[Back to top](#table-of-contents)

---

### 36. `case`, `shift`, and `exit`

**What it does:** `case` compares one word with a list of patterns and runs the first branch that matches. `shift` drops `$1`, so the next argument becomes `$1`. `exit` ends the script with a status.

**Structure:**

```text
case WORD in
    PATTERN [| PATTERN]) COMMANDS ;;
    *) COMMANDS ;;
esac
shift
exit [STATUS]
```

The patterns are globs (`-*`, `[A-Z]*`), not regular expressions. Their order matters. `exit` without a status uses the status of the last command.

The questions below use the argument loop of `5.sh`:

```bash
unset debug
while (( "$#" )); do
    case "$1" in
        -d|-D)   debug=''; shift; break ;;
        abc|cba) echo "pokracujem dalej" ;;
        -h)      echo "$help"; exit 0 ;;
        -*)      echo "Neznamy prepinac \"$1\""; exit 1 ;;
        *)       break ;;
    esac
    shift
done
if [[ -v debug ]]; then echo "Dalsie argumenty: $@"; fi
```

**Tricky questions**

**Q1.** What does this print when `$1` is `-h`?

```bash
case "$1" in
    -*) echo "unknown" ;;
    -h) echo "help" ;;
    *)  echo "other" ;;
esac
```

- **A.** `unknown`
- **B.** `help`
- **C.** `unknown` and then `help`
- **D.** `other`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ Patterns are tried from top to bottom, and `-*` already matches `-h`.
- **B** ❌ The `-h` branch is never reached.
- **C** ❌ Only the first matching branch runs.
- **D** ❌ `*` is tried last.

</details>

**Q2.** A script contains `shift` and then `echo "$1 $#"`. What does `./s.sh a b c` print?

- **A.** `a 3`
- **B.** `b 2`
- **C.** `b 3`
- **D.** `c 1`

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ That is the state before `shift`.
- **B** ✅ `shift` removes `a`: `b` becomes `$1` and the count drops to 2.
- **C** ❌ The count goes down as well.
- **D** ❌ That would need two shifts.

</details>

**Q3.** Which runs of `5.sh` print a line that starts with `Dalsie argumenty:`?

- **A.** `./5.sh -d file1 file2`
- **B.** `./5.sh abc -D x y`
- **C.** `./5.sh file1 -d x`
- **D.** `./5.sh -x -d f`

<details>
<summary>Show answer</summary>

**Correct: A, B** (2 correct, 2 incorrect)

- **A** ✅ `-d` sets `debug` and the rest is printed: `file1 file2`.
- **B** ✅ `abc` only prints a message. `-D` then sets `debug`.
- **C** ❌ `file1` matches `*` first, so the loop ends before `-d` is read.
- **D** ❌ `-x` matches `-*`: the script prints an error and exits with status 1.

</details>

**Q4.** Which statement is true?

- **A.** `[[ -v debug ]]` is true after `debug=''`
- **B.** `[[ -n $debug ]]` is true after `debug=''`
- **C.** `case` patterns are regular expressions
- **D.** `exit 1` reports success

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ `-v` asks "is the variable set?", and an empty value still counts.
- **B** ❌ `-n` asks "is the value non-empty?".
- **C** ❌ They are globs, like file name patterns.
- **D** ❌ Only `0` means success.

</details>

[Back to top](#table-of-contents)

---

### 37. Arrays

**What it does:** an array stores a list of values in one variable. Indexes start at 0.

**Structure:**

```text
name=(value1 value2 "value three")
${name[i]}      ${name[@]}      ${#name[@]}      ${name[@]:start:count}
name+=(value)
```

| Syntax | Gives |
|---|---|
| `$name` | Element 0 only. |
| `${name[i]}` | Element `i`. The braces are required. |
| `${name[@]}` | All elements. |
| `"${name[@]}"` | All elements, each kept as exactly one word. |
| `${#name[@]}` | The number of elements. |
| `${#name[i]}` | The length of element `i` in characters. |
| `${name[@]:2:4}` | A slice: 4 elements starting at index 2. |

All four questions use the array from `6.sh`:

```bash
zoznam=(jeden dva tri styri pat "sest cele sedem")
```

**Tricky questions**

**Q1.** Which commands print `tri`?

- **A.** `echo $zoznam[2]`
- **B.** `echo ${zoznam[2]}`
- **C.** `echo ${zoznam[3]}`
- **D.** `echo ${zoznam[@]:2:1}`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ Without braces, Bash expands `$zoznam` (element 0) and then prints `[2]` as text: `jeden[2]`.
- **B** ✅ Index 2 is the third element.
- **C** ❌ Index 3 is `styri`. Counting starts at 0.
- **D** ✅ A slice of one element, starting at index 2.

</details>

**Q2.** Which command prints `6`, the number of elements?

- **A.** `echo ${#zoznam[@]}`
- **B.** `echo ${#zoznam}`
- **C.** `echo ${#zoznam[5]}`
- **D.** `echo ${zoznam[@]} | wc -w`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ `#` with `[@]` counts the elements.
- **B** ❌ Without an index this is the length of element 0: `jeden` has 5 characters.
- **C** ❌ The length of element 5, `sest cele sedem`: 15 characters.
- **D** ❌ Counts words, and the last element has three of them: 8.

</details>

**Q3.** Which commands end with an array of exactly 7 elements?

- **A.** `zoznam2=(${zoznam[@]} osem)`
- **B.** `zoznam2=("${zoznam[@]}" osem)`
- **C.** `zoznam2=("${zoznam[@]} osem")`
- **D.** `zoznam+=(osem)`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ Unquoted, `sest cele sedem` splits into three elements: 9.
- **B** ✅ Quoted, the six elements stay intact, plus `osem`.
- **C** ❌ `osem` is inside the quotes, so it is glued to the last element: still 6.
- **D** ✅ `+=` appends one element to `zoznam` itself.

</details>

**Q4.** How many lines does `for p in ${zoznam[@]}; do echo "$p"; done` print?

- **A.** 6
- **B.** 1
- **C.** 7
- **D.** 8

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ That needs the quoted form `"${zoznam[@]}"`.
- **B** ❌ The loop runs once per word.
- **C** ❌ The last element gives three words, not two.
- **D** ✅ Unquoted, the last element splits into `sest`, `cele`, and `sedem`.

</details>

[Back to top](#table-of-contents)

---

### 38. `dirname` and `basename`

**What it does:** `dirname` prints a path without its last component. `basename` prints only the last component. Both just cut text; the path does not have to exist.

**Structure:**

```text
dirname path
basename path [suffix]
```

| Part | Required? | Notes |
|---|---|---|
| `path` | Yes | Quote it if it can contain spaces. |
| `suffix` | Optional | Text to remove from the end of the result: `basename vim.txt .txt` prints `vim`. |

**Tricky questions**

**Q1.** Which commands print `ucebnove`?

- **A.** `dirname /public/ucebnove/seminar_1`
- **B.** `basename /public/ucebnove/`
- **C.** `basename "$(dirname /public/ucebnove/vim.txt)"`
- **D.** `dirname /public/ucebnove/`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ Prints the whole directory part: `/public/ucebnove`.
- **B** ✅ The last component. A trailing slash is ignored.
- **C** ✅ The inner command gives `/public/ucebnove`, and `basename` keeps its last component.
- **D** ❌ Removes the last component: `/public`.

</details>

**Q2.** With `cesta="/public/ucebnove/seminar _1/vim.txt"`, what does `echo $(basename $cesta)` print?

- **A.** `vim.txt`
- **B.** `seminar`
- **C.** `seminar _1`
- **D.** An error about too many arguments

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ That needs `"$cesta"` in quotes.
- **B** ✅ Unquoted, `$cesta` splits at the space. `basename` gets two arguments and treats the second one as a suffix to remove.
- **C** ❌ That is the name of the directory, not what this command prints.
- **D** ❌ Two arguments are allowed.

</details>

**Q3.** With the same `cesta`, which command prints `seminar _1`, the directory that contains the file?

- **A.** `echo "$(basename $(dirname $cesta))"`
- **B.** `echo "$(basename "$(dirname "$cesta")")"`
- **C.** `echo "$(basename "$(dirname $cesta)")"`
- **D.** `echo "$(basename "$cesta")"`

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ Nothing inside is quoted, so the path splits: `ucebnove`.
- **B** ✅ Quotes at **every** level: the variable and both substitutions.
- **C** ❌ `$cesta` is still unquoted, so `dirname` receives two arguments.
- **D** ❌ Correctly quoted, but it prints the file name: `vim.txt`.

</details>

**Q4.** What does `dirname notes.txt` print?

- **A.** `.`
- **B.** An empty line
- **C.** `/`
- **D.** An error if `notes.txt` does not exist

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ No directory part means "the current directory".
- **B** ❌ There is always some output.
- **C** ❌ `/` is the root directory, not the current one.
- **D** ❌ `dirname` only cuts text.

</details>

[Back to top](#table-of-contents)

---

### 39. Word Splitting, `IFS`, and `read`

**What it does:** Bash splits the result of an unquoted `$( )` or `$variable` into words. `IFS` holds the separator characters: by default a space, a tab, and a newline.

**Structure:**

```text
for NAME in $(command); do ...; done
IFS=$'\n'
command | while IFS= read -r line; do ...; done
```

| Form | Effect |
|---|---|
| Default `IFS` | An unquoted substitution gives one item per **word**. |
| `IFS=$'\n'` | One item per **line**. It stays in effect for the rest of the script. |
| `while IFS= read -r line` | Reads one line per pass and leaves `IFS` unchanged elsewhere. |

**Tricky questions**

**Q1.** `ls -l | head -3` prints the three lines below. With the default `IFS`, how many times does the body of `for f in $(ls -l | head -3); do echo $f; done` run?

```text
total 12
-rwxr-xr-x 1 student student 141 Oct 21 10:00 8.sh
-rw-r--r-- 1 student student   6 Oct 21 10:00 a.txt
```

- **A.** 3
- **B.** 20
- **C.** 1
- **D.** 2

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ That would be once per line.
- **B** ✅ Once per **word**: 2 + 9 + 9.
- **C** ❌ The output is not quoted, so it is split.
- **D** ❌ `total` and `12` are only the first two words.

</details>

**Q2.** Which loops run exactly once per **line** of that output?

- **A.** `IFS=$'\n'` and then `for f in $(ls -l | head -3); do ...`
- **B.** `for f in "$(ls -l | head -3)"; do ...`
- **C.** `ls -l | head -3 | while IFS= read -r line; do ...`
- **D.** `for f in $(ls -l | head -3); do ...` with the default `IFS`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ With `IFS` set to a newline, only newlines split the output.
- **B** ❌ The quotes turn the whole output into one item: the loop runs once in total.
- **C** ✅ `read` takes one line per pass.
- **D** ❌ Splits at spaces too: once per word.

</details>

**Q3.** Which assignments set `IFS` to a newline only?

- **A.** `IFS=$'\n'`
- **B.** `IFS='\n'`
- **C.** `IFS="\n"`
- **D.** `IFS='` followed by Enter and then `'`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ `$'...'` turns `\n` into a real newline.
- **B** ❌ Inside plain single quotes this is two characters: a backslash and the letter `n`.
- **C** ❌ The same two characters. Double quotes do not translate `\n` either.
- **D** ✅ The quotes contain a real line break. This is the form used in `8.sh`.

</details>

[Back to top](#table-of-contents)

---

### 40. `source`, `.`, and `exec`

**What it does:** three ways to run another script that differ in **where** it runs.

**Structure:**

```text
./child.sh
source child.sh        (the same as:  . child.sh)
exec ./child.sh
```

| | `./child.sh` | `source child.sh` or `. child.sh` | `exec ./child.sh` |
|---|---|---|---|
| Runs in | A new process. | The current shell. | The current process, which it takes over. |
| Variables it sets stay | No | Yes | There is no caller left. |
| The caller continues | Yes | Yes | No |

**Tricky questions**

**Q1.** `child.sh` sets `x=1`. After which commands can the **calling script** use `$x` on its next line?

- **A.** `./child.sh`
- **B.** `source child.sh`
- **C.** `exec ./child.sh`
- **D.** `. child.sh`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ A new process. Its variables disappear when it ends.
- **B** ✅ Runs inside the calling shell, so `x` stays.
- **C** ❌ The caller is replaced. There is no next line.
- **D** ✅ `.` is the same command as `source`.

</details>

**Q2.** What does this script print?

```bash
#!/bin/bash
echo one
exec echo two
echo three
```

- **A.** `one`, `two`
- **B.** `one`, `two`, `three`
- **C.** `two`
- **D.** `one`, `three`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ `exec` replaces the script with `echo two`. The last line is never reached.
- **B** ❌ Nothing after `exec` runs.
- **C** ❌ The first `echo` runs before `exec`.
- **D** ❌ `exec` does run its command.

</details>

**Q3.** Which commands run `child.sh` with the **same PID** as the caller?

- **A.** `./child.sh`
- **B.** `source child.sh`
- **C.** `exec ./child.sh`
- **D.** `bash child.sh`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ A new process with a new PID.
- **B** ✅ No new process is started.
- **C** ✅ The process is replaced, but its PID stays.
- **D** ❌ Also a new process.

</details>

**Q4.** `9.sh` contains `exec $0 druhykrat`. Why does `./9.sh` work while `bash 9.sh` fails with `exec: 9.sh: not found`?

- **A.** `exec` needs administrator rights
- **B.** With `bash 9.sh`, `$0` is `9.sh` without `./`, so `exec` searches `PATH`, and the current directory is not in it
- **C.** `source` changed the working directory
- **D.** The shebang is ignored, so `exec` is unavailable

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ It does not.
- **B** ✅ With `./9.sh`, `$0` is `./9.sh`, a path that `exec` can run directly.
- **C** ❌ `source` does not change the directory.
- **D** ❌ `exec` is a builtin. It is always available.

</details>

[Back to top](#table-of-contents)

---

### 41. `tr`

**What it does:** translates, deletes, or squeezes **single characters**. It reads standard input only.

**Structure:**

```text
tr [-d | -s] SET1 [SET2]
```

| Part | Required? | Notes |
|---|---|---|
| `SET1` | Yes | The characters to look for, for example `'A-Z'`. |
| `SET2` | Needed for translating | The replacement characters, position by position. |
| `-d` | Optional | Delete the characters of `SET1`. No `SET2`. |
| `-s` | Optional | Squeeze each run of a repeated character into one. |

There is **no file argument**. Feed `tr` with `<` or a pipe.

**Tricky questions**

**Q1.** Which commands print the contents of `notes.txt` in lower case?

- **A.** `tr A-Z a-z notes.txt`
- **B.** `tr A-Z a-z < notes.txt`
- **C.** `cat notes.txt | tr A-Z a-z`
- **D.** `tr 'A-Z' 'a-z' < notes.txt`

<details>
<summary>Show answer</summary>

**Correct: B, C, D** (3 correct, 1 incorrect)

- **A** ❌ `tr` takes no file name: `extra operand 'notes.txt'`.
- **B** ✅ The file arrives on standard input.
- **C** ✅ A pipe works too.
- **D** ✅ The same, with the sets quoted.

</details>

**Q2.** What does `echo "cat concat" | tr 'cat' 'dog'` print?

- **A.** `dog concat`
- **B.** `dog condog`
- **C.** `dog dog`
- **D.** `dog dondog`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ `tr` does not replace words.
- **B** ❌ The first `c` of `concat` is translated too.
- **C** ❌ The letters `o` and `n` are not in the first set, so they stay.
- **D** ✅ Every `c` becomes `d`, every `a` becomes `o`, every `t` becomes `g`, wherever they are.

</details>

**Q3.** `uniq -c` printed the line `   4 66.249.73.135`, with three leading spaces. What is the line after `tr -s " "`?

- **A.** `4 66.249.73.135`, with no leading space
- **B.** ` 4 66.249.73.135`, with one leading space
- **C.** `466.249.73.135`
- **D.** The same line, unchanged

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ `-s` squeezes a run into **one** character. It does not delete it.
- **B** ✅ Three spaces become one.
- **C** ❌ That is `tr -d " "`.
- **D** ❌ The run of three spaces is squeezed.

</details>

[Back to top](#table-of-contents)

---

## Part 6: `awk` and the Counting Pipeline (Lab 6)

The `awk` questions use `zamestnanci.txt` from the lab: first name, surname, department, salary.

```text
zuzana novakova IT 1450
boris kral uctaren 980
zdenko hruska sklad 1120
anna bielikova IT 1600
bohus tomko vratnica 870
peter zelenak uctaren 1300
zita mala sklad 990
martin baran IT 1750
```

### 42. Here-Documents and Here-Strings

**What it does:** three ways to give a command its standard input without a pipe. They are Bash features and work with any command that reads standard input.

**Structure:**

```text
command < file
command <<WORD
lines ...
WORD
command <<<"text"
```

| Form | Standard input comes from |
|---|---|
| `< file` | The contents of the file. |
| `<<WORD` | The lines that follow, up to a line that contains **only** `WORD`. |
| `<<<"text"` | The one string `text`, plus a newline. |

**Tricky questions**

**Q1.** Which commands give `awk` the single line `jeden dva tri` as input, so that it prints `dva`?

- **A.** `awk '{ print $2 }' <<<"jeden dva tri"`
- **B.** `echo "jeden dva tri" | awk '{ print $2 }'`
- **C.** `awk '{ print $2 }' "jeden dva tri"`
- **D.** `awk '{ print $2 }' < "jeden dva tri"`

<details>
<summary>Show answer</summary>

**Correct: A, B** (2 correct, 2 incorrect)

- **A** ✅ A here-string sends the text as standard input.
- **B** ✅ A pipe does the same.
- **C** ❌ After the program, an argument is a **file name**: `cannot open "jeden dva tri"`.
- **D** ❌ `<` also expects a file with that name.

</details>

**Q2.** What does this print?

```bash
cat <<koniec
prvy
 koniec
koniec
```

- **A.** Only `prvy`
- **B.** `prvy` and ` koniec`
- **C.** A syntax error
- **D.** Nothing, because `cat` has no file

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ The second line is not the end marker.
- **B** ✅ The closing word must be alone on its line, with nothing before it. The indented line is ordinary text.
- **C** ❌ The here-document is closed properly by the last line.
- **D** ❌ The here-document is its input.

</details>

**Q3.** Which statements are true?

- **A.** `cmd << WORD` reads a file named `WORD`
- **B.** `cmd < file` makes the contents of `file` the standard input
- **C.** `cmd <<< "text"` sends the string `text` as standard input
- **D.** `cmd <<< notes.txt` sends the contents of `notes.txt`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ `WORD` is only the end marker for the lines you type.
- **B** ✅ Plain input redirection.
- **C** ✅ A here-string.
- **D** ❌ It sends the word `notes.txt` itself.

</details>

[Back to top](#table-of-contents)

---

### 43. `awk`: Structure and Printing

**What it does:** `awk` reads input line by line, splits every line into fields, and runs your program on it. It is the tool for columns: print some, filter by one, sum one.

**Structure:**

```text
awk [options] 'pattern { action }' [input-file]
```

| Part | Required? | If omitted |
|---|---|---|
| `options` | Optional | `-F` sets the field separator. |
| `'program'` | Yes | The **first** non-option argument is always the program. |
| `pattern` | Optional | The action runs for **every** line. |
| `{ action }` | Optional | The whole line is printed. |
| `input-file` | Optional | `awk` reads standard input. |

A program can be only a pattern or only an action, but an empty program does nothing.

| Name | Meaning |
|---|---|
| `$0` | The whole line. |
| `$1`, `$2`, ... | Field 1, field 2, ... |
| `NF` | The **number** of fields. `$NF` is the **last field**. |
| `NR` | The number of the current line. |

`NR`, `NF`, and your own variables are written without `$`. In `awk`, `$x` means "field number x".

**Tricky questions**

**Q1.** Which commands print every line of `zamestnanci.txt`, like `cat`?

- **A.** `awk '' zamestnanci.txt`
- **B.** `awk '{ print }' zamestnanci.txt`
- **C.** `awk '1' zamestnanci.txt`
- **D.** `awk zamestnanci.txt`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ An empty program is valid. It prints nothing and exits with status 0.
- **B** ✅ No pattern: the action runs on every line, and `print` alone prints `$0`.
- **C** ✅ A pattern that is always true, with the default action: print the line.
- **D** ❌ The file name is taken as the program: a syntax error.

</details>

**Q2.** Which programs print `1 zuzana novakova IT 1450` for the first line?

- **A.** `awk '{ print NR, $0 }' zamestnanci.txt`
- **B.** `awk '{ print NR $0 }' zamestnanci.txt`
- **C.** `awk '{ print NR " " $0 }' zamestnanci.txt`
- **D.** `awk '{ print $NR, $0 }' zamestnanci.txt`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ The comma puts a space between the two values.
- **B** ❌ Without the comma the values are glued together: `1zuzana novakova IT 1450`.
- **C** ✅ Gluing with an explicit space in between.
- **D** ❌ `$NR` is **field number** `NR`. On line 1 that is `$1`: `zuzana zuzana novakova IT 1450`.

</details>

**Q3.** Which programs print the salary, the last column?

- **A.** `awk '{ print NF }' zamestnanci.txt`
- **B.** `awk '{ print $NF }' zamestnanci.txt`
- **C.** `awk '{ print $(NF-1) }' zamestnanci.txt`
- **D.** `awk '{ print $4 }' zamestnanci.txt`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ `NF` is the **number** of fields: `4` on every line.
- **B** ✅ `$NF` is the last field.
- **C** ❌ The field before the last one: the department.
- **D** ✅ Every line has four fields, so the last one is `$4`.

</details>

**Q4.** What does `awk '{ printf "%s", $1 }' zamestnanci.txt` print?

- **A.** The eight first names glued together on one line
- **B.** The eight first names, one per line
- **C.** The eight names separated by spaces
- **D.** Only `zuzana`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ Unlike `print`, `printf` adds no newline. The format needs `\n`.
- **B** ❌ That is `print $1`.
- **C** ❌ The format `%s` contains no space.
- **D** ❌ The action runs on every line.

</details>

[Back to top](#table-of-contents)

---

### 44. `awk`: Separators and Quoting

**Structure:**

```text
awk -F: '...' file
awk 'BEGIN { OFS=";" } { print $1, $NF }' file
```

| Name | Meaning | Default |
|---|---|---|
| `FS`, set with `-F` | **Input** field separator. | Any run of spaces or tabs. |
| `OFS` | **Output** separator: what a comma in `print` turns into. | One space. |

The program goes in **single quotes**, so that Bash leaves `$1` and `"` alone. Strings inside the program use double quotes.

**Tricky questions**

**Q1.** `/etc/passwd` separates its columns with colons. Which commands print the login names, the first column?

- **A.** `awk -F: '{ print $1 }' /etc/passwd`
- **B.** `awk '{ print $1 }' /etc/passwd`
- **C.** `awk -F ':' '{ print $1 }' /etc/passwd`
- **D.** `cut -d: -f1 /etc/passwd`

<details>
<summary>Show answer</summary>

**Correct: A, C, D** (3 correct, 1 incorrect)

- **A** ✅ `-F:` splits at colons.
- **B** ❌ The default separator is white space, so `$1` is the line up to the first space.
- **C** ✅ The separator may be a separate, quoted argument.
- **D** ✅ `cut` handles a one-character separator just as well.

</details>

**Q2.** Which programs print `zuzana;1450` for the first line of `zamestnanci.txt`?

- **A.** `awk 'BEGIN { OFS=";" } { print $1, $NF }' zamestnanci.txt`
- **B.** `awk 'BEGIN { OFS=";" } { print $1 $NF }' zamestnanci.txt`
- **C.** `awk '{ print $1 ";" $NF }' zamestnanci.txt`
- **D.** `awk -F";" '{ print $1, $NF }' zamestnanci.txt`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ The comma in `print` is replaced by `OFS`.
- **B** ❌ No comma, so `OFS` is not used: `zuzana1450`.
- **C** ✅ Gluing the string `";"` between the two fields.
- **D** ❌ `-F` sets the **input** separator. The line has no `;`, so `$1` and `$NF` are both the whole line.

</details>

**Q3.** Which commands print `that's all`?

- **A.** `awk 'END { print "that'\''s all" }' zamestnanci.txt`
- **B.** `awk 'END { print "that's all" }' zamestnanci.txt`
- **C.** `awk "END { print \"that's all\" }" zamestnanci.txt`
- **D.** `awk 'END { print "that\'s all" }' zamestnanci.txt`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ End the single quotes, add an escaped `\'`, and start the single quotes again.
- **B** ❌ The apostrophe ends the single-quoted program. The quotes are now unbalanced and Bash waits for more input.
- **C** ✅ A double-quoted program works here because it contains no `$`. The inner quotes must be escaped.
- **D** ❌ Inside single quotes a backslash is an ordinary character, so the quote still ends there.

</details>

[Back to top](#table-of-contents)

---

### 45. `awk`: Patterns, `BEGIN`, and `END`

**Structure:**

```text
awk 'BEGIN { ... }  pattern { ... }  END { ... }' file
```

| Pattern | The action runs |
|---|---|
| (none) | For every line. |
| `/regex/` | For lines that match the regular expression. `!/regex/` negates it. |
| `$NF > 1000`, `$3 == "IT"` | For lines where the comparison is true. |
| `$3 ~ /^IT$/` | For lines where that **field** matches the regular expression. |
| `A && B`, `A \|\| B` | Both conditions, either condition. |
| `BEGIN` | Once, before the first line. `NR` is 0 there. |
| `END` | Once, after the last line. `NR` is the total number of lines. |

**Tricky questions**

**Q1.** Which commands print the lines of `zamestnanci.txt` that start with `z`?

- **A.** `awk '/^z/' zamestnanci.txt`
- **B.** `awk '/^z/ { print }' zamestnanci.txt`
- **C.** `awk '^z' zamestnanci.txt`
- **D.** `awk '$1 ~ /^z/' zamestnanci.txt`

<details>
<summary>Show answer</summary>

**Correct: A, B, D** (3 correct, 1 incorrect)

- **A** ✅ A pattern with no action prints the matching lines.
- **B** ✅ The same, with the action written out.
- **C** ❌ A regular expression must stand between slashes: a syntax error.
- **D** ✅ Field 1 matches `^z`.

</details>

**Q2.** `awk '$NF > 1000 { print NR, $0 }' zamestnanci.txt` prints five lines. With which number does the **third** output line start?

- **A.** `3`
- **B.** `1`
- **C.** `6`
- **D.** `4`

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ Line 3 of the file is the second match.
- **B** ❌ That is the first output line.
- **C** ❌ That is the fourth output line.
- **D** ✅ The matching lines are 1, 3, 4, 6, and 8. `NR` is the line number in the **input**.

</details>

**Q3.** How many lines does this print?

```bash
awk 'BEGIN { print "hdr" } { print $1 } END { print "ftr" }' zamestnanci.txt
```

- **A.** 8
- **B.** 9
- **C.** 3
- **D.** 10

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ The header and the footer are printed too.
- **B** ❌ Both `BEGIN` and `END` print a line.
- **C** ❌ The middle block runs once per line, not once in total.
- **D** ✅ One header, eight names, one footer.

</details>

**Q4.** Which commands print the employees of the `IT` department who earn more than 1500?

- **A.** `awk '$3 == "IT" && $NF > 1500' zamestnanci.txt`
- **B.** `awk '$3 = "IT" && $NF > 1500' zamestnanci.txt`
- **C.** `awk '$3 == IT && $NF > 1500' zamestnanci.txt`
- **D.** `awk '$3 ~ /^IT$/ && $NF > 1500' zamestnanci.txt`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ Two comparisons joined with `&&`.
- **B** ❌ A single `=` **assigns**. Field 3 is overwritten, and the output reads `anna bielikova 1 1600`.
- **C** ❌ Without quotes, `IT` is an empty variable. Nothing matches.
- **D** ✅ `~` tests field 3 against a regular expression.

</details>

[Back to top](#table-of-contents)

---

### 46. `awk`: Sums, Averages, and Percentages

**Structure:**

```text
awk '{ sum += $NF } END { print sum/NR }' file
awk '/pattern/ { sum += $NF; n++ } END { print sum/n }' file
```

A variable that was never set starts as 0, so `sum += $NF` and `n++` need no setup. `NR` in `END` counts **every** line that was read, not only the lines that matched a pattern.

**Tricky questions**

**Q1.** Which commands print the average salary of the employees whose first name starts with `z` or `b`? The five matching salaries add up to 5410.

- **A.** `awk '/^z|^b/ { sum += $NF } END { print sum/NR }' zamestnanci.txt`
- **B.** `awk '/^z|^b/ { sum += $NF; n++ } END { print sum/n }' zamestnanci.txt`
- **C.** `awk '/^[zb]/ { s += $NF; n++ } END { print s/n }' zamestnanci.txt`
- **D.** `awk '/^z|^b/ { sum += $NF } END { print sum/n }' zamestnanci.txt`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ `NR` is 8, the number of all lines: 5410 / 8 = 676.25.
- **B** ✅ `n` counts only the matching lines: 5410 / 5 = 1082.
- **C** ✅ `^[zb]` is the same condition, and variable names are up to you.
- **D** ❌ `n` is never set, so it is 0. Dividing by it gives a `division by zero` error, or `inf` in some `awk` versions.

</details>

**Q2.** The counters `mobil` and `sum` were filled correctly. What is wrong with `END { print $mobil/$sum*100 }`?

- **A.** Nothing. It prints the percentage
- **B.** `$mobil` means "field number `mobil`", not the value of the variable
- **C.** Variables must be declared in `BEGIN` first
- **D.** `*100` should be `+100`

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ It does not.
- **B** ✅ Variables are written without `$`: `mobil/sum*100`.
- **C** ❌ `awk` variables need no declaration.
- **D** ❌ A percentage is a multiplication.

</details>

**Q3.** The counters are `all` = 12 and `mobil` = 5. Which statements print `41.6667`?

- **A.** `print mobil/all*100`
- **B.** `print mobil/all+100`
- **C.** `print mobil*100/all`
- **D.** `print mobil/(all*100)`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ `/` and `*` go left to right: (5 / 12) * 100.
- **B** ❌ The share plus 100: `100.417`.
- **C** ✅ 500 / 12 is the same value.
- **D** ❌ 5 / 1200: `0.00416667`.

</details>

**Q4.** You type the command below without a file name. Which statements are true?

```bash
awk '{ sum += $10 } END { print "objem dat " sum/2^20 " MB" }'
```

- **A.** `awk` waits for input from the keyboard until you press Ctrl+D
- **B.** `sum/2^20` means `sum / (2^20)`
- **C.** `sum` must be set to 0 in a `BEGIN` block first
- **D.** The number and the unit are printed without a space, as in `1.07288MB`

<details>
<summary>Show answer</summary>

**Correct: A, B** (2 correct, 2 incorrect)

- **A** ✅ With no file, it reads standard input.
- **B** ✅ `^` is "to the power of", and it binds tighter than `/`.
- **C** ❌ An unset variable already counts as 0.
- **D** ❌ The space is inside the string `" MB"`.

</details>

[Back to top](#table-of-contents)

---

### 47. `awk`: The Web Server Log

**What it does:** the same `awk` building blocks, applied to `access.log`. The only new difficulty is knowing which field is which. `awk` splits at spaces, so quotes and brackets stay attached to their fields.

```text
66.249.73.135 - - [21/Oct/2025:08:01:12 +0200] "GET /index.html HTTP/1.1" 200 10240 "-" "Mozilla/5.0 (compatible; Googlebot/2.1)"
```

| Field | Value in this line | Meaning |
|---|---|---|
| `$1` | `66.249.73.135` | Client IP address. |
| `$4` | `[21/Oct/2025:08:01:12` | Date and time, with the opening `[`. |
| `$6` | `"GET` | Method, with the opening `"`. |
| `$7` | `/index.html` | Requested path. |
| `$9` | `200` | Status code. 400 and above is an error. |
| `$10` | `10240` | Response size in bytes. |
| `$11` | `"-"` | Referer. |

**Tricky questions**

**Q1.** Which commands print the requested path of every failed request (status 400 or higher)?

- **A.** `awk '$9 >= 400 { print $7 }' access.log`
- **B.** `awk '$9 >= 400 { print $11 }' access.log`
- **C.** `awk '$9 => 400 { print $7 }' access.log`
- **D.** `awk '{ if ($9 >= 400) print $7 }' access.log`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ `$9` is the status and `$7` the path.
- **B** ❌ `$11` is the referer, usually `"-"`.
- **C** ❌ `=>` is not an operator: a syntax error. It is `>=`.
- **D** ✅ The same test written as an `if` inside the action.

</details>

**Q2.** Which commands select the `GET` requests?

- **A.** `awk '$6 == "GET"' access.log`
- **B.** `awk '$6 == "\"GET"' access.log`
- **C.** `awk '$6 ~ /GET/' access.log`
- **D.** `awk '/"GET /' access.log`

<details>
<summary>Show answer</summary>

**Correct: B, C, D** (3 correct, 1 incorrect)

- **A** ❌ Field 6 is `"GET`, with the quote attached, so nothing is equal to `GET`.
- **B** ✅ `\"` puts the quote character into the string.
- **C** ✅ `~` asks whether the field **contains** a match.
- **D** ✅ A regular expression on the whole line.

</details>

**Q3.** Which commands print the percentage of requests that came from a mobile device (`iPhone` or `Android` in the line)?

- **A.** `awk '{ all++ } /iPhone|Android/ { mobil++ } END { print mobil/all*100 }' access.log`
- **B.** `awk '/iPhone|Android/ { mobil++ } END { print mobil/NR*100 }' access.log`
- **C.** `awk '/iPhone|Android/ { all++; mobil++ } END { print mobil/all*100 }' access.log`
- **D.** `awk '{ all++ } /iPhone|Android/ { mobil++ } END { print all/mobil*100 }' access.log`

<details>
<summary>Show answer</summary>

**Correct: A, B** (2 correct, 2 incorrect)

- **A** ✅ One block counts every line, the other counts the mobile ones.
- **B** ✅ Here the divisor really is "all lines", so `NR` is right.
- **C** ❌ Both counters grow on the same lines: always `100`.
- **D** ❌ The fraction is upside down.

</details>

[Back to top](#table-of-contents)

---

### 48. `uniq` and the Counting Pipeline

**What it does:** `uniq` collapses **neighbouring** identical lines into one. With `-c` it puts the count in front. Together with `sort` it answers "which value appears most often".

**Structure:**

```text
uniq [-c] [file]
command | sort | uniq -c | sort -nr | head
```

| Stage | Required? | Why |
|---|---|---|
| `sort` | Yes | Puts identical lines next to each other. `uniq` only compares neighbours. |
| `uniq -c` | Yes | Collapses each run and adds its count. Without `-c` there is no count. |
| `sort -nr` | For ranking | Numeric, largest first. |
| `head` | Optional | Keeps the first 10 lines. |

**Tricky questions**

**Q1.** How many lines does `printf 'a\nb\na\na\n' | uniq -c` print?

- **A.** 3
- **B.** 2
- **C.** 4
- **D.** 1

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ `1 a`, `1 b`, `2 a`. The first `a` is not next to the other two, so it is counted separately.
- **B** ❌ That would need `sort` first.
- **C** ❌ The last two lines are neighbours and are collapsed.
- **D** ❌ The lines are not all the same.

</details>

**Q2.** Which pipelines list the client IP addresses of `access.log` with their request counts, the busiest client first?

- **A.** `awk '{ print $1 }' access.log | sort | uniq -c | sort -nr | head`
- **B.** `awk '{ print $1 }' access.log | uniq -c | sort -nr | head`
- **C.** `cut -d " " -f 1 access.log | sort | uniq -c | sort -rn | head`
- **D.** `awk '{ print $1 }' access.log | sort | uniq -c | sort -n | head`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ Extract, group, count, rank.
- **B** ❌ Without the first `sort`, the same address is counted in several separate runs.
- **C** ✅ `cut` extracts the same column, and `-rn` is the same as `-nr`.
- **D** ❌ Without `-r` the **smallest** counts come first.

</details>

**Q3.** The input is already one value per line. Which pipelines print the single most frequent value with its count? Assume there is no tie.

- **A.** `sort | uniq -c | sort -nr | head -1`
- **B.** `sort | uniq -c | sort -n | tail -1`
- **C.** `sort | uniq -c | sort -n | head -1`
- **D.** `sort | uniq -c | head -1`

<details>
<summary>Show answer</summary>

**Correct: A, B** (2 correct, 2 incorrect)

- **A** ✅ Largest count first, keep the first line.
- **B** ✅ Smallest count first, keep the last line.
- **C** ❌ The **least** frequent value.
- **D** ❌ The alphabetically first value, whatever its count.

</details>

[Back to top](#table-of-contents)

---

### 49. `cut`

**What it does:** prints selected columns of each line. It splits at **one** character, and every single occurrence of that character is a separator.

**Structure:**

```text
cut -d 'C' -f LIST [file]
```

| Part | Required? | Notes |
|---|---|---|
| `-f LIST` | Yes | Which fields to print, for example `1` or `1,3`. |
| `-d 'C'` | Optional | The delimiter: exactly **one** character. Default: a tab. |
| `file` | Optional | Without a file, read standard input. |

Several spaces in a row give empty fields. When columns are separated by runs of spaces, use `awk`, or squeeze the spaces first with `tr -s " "`.

**Tricky questions**

**Q1.** `uniq -c` printed the line `   4 66.249.73.135`, with three leading spaces. Which commands print the IP address from exactly this line?

- **A.** `cut -d " " -f 2`
- **B.** `cut -d " " -f 5`
- **C.** `tr -s " " | cut -d " " -f 3`
- **D.** `awk '{ print $2 }'`

<details>
<summary>Show answer</summary>

**Correct: B, C, D** (3 correct, 1 incorrect)

- **A** ❌ The three leading spaces make fields 1, 2, and 3 empty. An empty line is printed.
- **B** ✅ Field 4 is the count and field 5 the address. It works here, but the right number depends on how many spaces there are.
- **C** ✅ After squeezing, one leading space is left: field 1 is empty, field 2 the count, field 3 the address.
- **D** ✅ `awk` ignores leading blanks and treats any run of spaces as one separator.

</details>

**Q2.** Which commands does GNU `cut` on Linux accept?

- **A.** `cut -d "^ " -f 1 f`
- **B.** `cut -w -f 1 f`
- **C.** `cut -d: -f 1 /etc/passwd`
- **D.** `cut -d " " -f 1 f`

<details>
<summary>Show answer</summary>

**Correct: C, D** (2 correct, 2 incorrect)

- **A** ❌ `the delimiter must be a single character`.
- **B** ❌ `-w` exists only in BSD `cut` (macOS): `invalid option -- 'w'`.
- **C** ✅ The delimiter may follow `-d` directly.
- **D** ✅ A one-character delimiter and a field list.

</details>

**Q3.** What does `cut -f 1 zamestnanci.txt` print? Note that there is no `-d`.

- **A.** The first names
- **B.** Eight empty lines
- **C.** An error, because `-d` is required
- **D.** Every line, complete

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ That needs `-d " "`.
- **B** ❌ Lines without the delimiter are printed, not dropped.
- **C** ❌ `-d` is optional. `-f` is the required part.
- **D** ✅ The default delimiter is a tab. The lines contain no tab, and `cut` prints such lines whole.

</details>

[Back to top](#table-of-contents)

---

## Part 7: `sed` (Lab 7)

The `sed` questions use the two sample files of the lab. `sedinput.txt` has four lines:

```text
hello world
this is a test
hello again, hello
last line of the test
```

`list.txt` is the 18-line letter. Lines 3 to 6 mention `Zuzka`, and lines 7 to 16 are the poem:

```text
 1  Draha Zuzka.
 2
 3  Zuzka, ty si najlepsia zena na svete. Zuzka, ja Ta milujem.
 4  Zuzka je najkrajsie stvorenie na svete. Kazdy by chcel byt ako ty,
 5  Zuzka. Jaj Zuzka, Zuzka, krasna si ako ruzicka.
 6  O Zuzka, Zuzka, Zuzka, preco si len Zuzka.
 7  Mozno mi tvojich ust sa odrieknut,
 8  mozno mi ruku nedostat,
    ...
15  mozno mi seba sameho zhubit:
16  nemozno mi ta nelubit!
17
18  Tvoja Laska.
```

### 50. `sed`: Structure, `-n`, and `p`

**What it does:** `sed` reads the input line by line, applies your editing commands to each line, and prints the result. It never changes the input file unless you use `-i`.

**Structure:**

```text
sed [options] 'script' [input-file]
```

| Part | Required? | Notes |
|---|---|---|
| `options` | Optional | `-n` no automatic printing, `-e` add a script, `-f` script from a file, `-i` edit in place, `-E` extended regular expressions. |
| `'script'` | Yes | The **first** non-option argument. One or more commands separated by `;`. |
| `input-file` | Optional | Without a file, `sed` reads standard input. |

Each command in the script is `[address]command`:

| Part | Required? | Notes |
|---|---|---|
| `address` | Optional | `3`, `$` (last line), `7,16`, `/regex/`, `1~2` (odd lines), `0~2` (even lines), `7,16!` (all other lines). Without an address the command runs on **every** line. |
| `command` | Yes | `p` print, `d` delete, `s/old/new/` substitute, `i`, `a`, `c`, `=`, `n`, `N`. An address alone is an error. |

At the end of every cycle `sed` prints the current line by itself. `-n` switches that off; then only `p` prints.

**Tricky questions**

**Q1.** Which commands print `sedinput.txt` exactly once, like `cat`?

- **A.** `sed '' sedinput.txt`
- **B.** `sed -n 'p' sedinput.txt`
- **C.** `sed 'p' sedinput.txt`
- **D.** `sed -n '' sedinput.txt`

<details>
<summary>Show answer</summary>

**Correct: A, B** (2 correct, 2 incorrect)

- **A** ✅ An empty script: every line is read and auto-printed.
- **B** ✅ `-n` removes the automatic print and `p` prints each line once.
- **C** ❌ Every line appears **twice**: once from `p`, once from the automatic print.
- **D** ❌ Nothing is printed. `-n` removed the only source of output.

</details>

**Q2.** Which commands print only lines 7 to 10 of `list.txt`?

- **A.** `sed -n '7,10p' list.txt`
- **B.** `sed '7,10p' list.txt`
- **C.** `sed -n '7,10' list.txt`
- **D.** `sed '7,10!d' list.txt`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ `-n` together with `p` is the standard way to print a selection.
- **B** ❌ Without `-n` the whole file is printed, with lines 7 to 10 twice.
- **C** ❌ An address without a command: `missing command`.
- **D** ✅ `!` inverts the address: delete every line that is **not** in 7 to 10.

</details>

**Q3.** Why does `sed sedinput.txt` fail with ``unterminated `s' command``?

- **A.** The file does not exist
- **B.** The first argument is always the script, so `sedinput.txt` is read as a command that starts with `s`
- **C.** `sed` needs `-f` to read any file
- **D.** The script must come after the file name

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ The file is never opened.
- **B** ✅ `s` is "substitute", and the rest does not form a complete one.
- **C** ❌ `-f` is for a **script** file.
- **D** ❌ It is the other way round.

</details>

**Q4.** Which commands print the same output as `sed '7,10d' list.txt`?

- **A.** `sed -n '1,6p;11,$p' list.txt`
- **B.** `sed -n '1,6p;11~1p' list.txt`
- **C.** `sed -n '7,10!p' list.txt`
- **D.** `sed -n '7,10p' list.txt`

<details>
<summary>Show answer</summary>

**Correct: A, B, C** (3 correct, 1 incorrect)

- **A** ✅ Print lines 1 to 6, then from 11 to the last line.
- **B** ✅ `11~1` is "line 11 and every line after it".
- **C** ✅ Print every line that is not in 7 to 10.
- **D** ❌ The opposite: exactly the four lines that `d` removes.

</details>

[Back to top](#table-of-contents)

---

### 51. `sed`: Line Commands `i`, `a`, `c`, `d`, and `=`

**Structure:**

```text
sed '[address]i text' file
sed '[address]a text' file
sed '[address]c text' file
sed '[address]d' file
sed -n '[address]=' file
```

| Command | Effect |
|---|---|
| `i text` | Insert `text` as a new line **before** the line. |
| `a text` | Append `text` as a new line **after** the line. |
| `c text` | Replace the line with `text`. A range is replaced by **one** line. |
| `d` | Delete the line and start the next cycle. |
| `=` | Print the line number on its own line. |

`i`, `a`, and `c` take **the rest of the script line** as their text, including any `;`.

**Tricky questions**

**Q1.** What does `sed 'i vkladam; p' sedinput.txt` print?

- **A.** Every line twice, each time with `vkladam` in front of it
- **B.** The text `vkladam; p` in front of every line: eight lines in total
- **C.** An error, because `i` cannot be combined with `p`
- **D.** The same as `sed 'p;i vkladam' sedinput.txt`

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ `p` is not run as a command.
- **B** ✅ `i` swallows the rest of the line, so `; p` is part of the inserted text.
- **C** ❌ There is no error.
- **D** ❌ There `p` comes first and really runs as a command.

</details>

**Q2.** How many lines does `sed '2,3c X' sedinput.txt` print? The file has four lines.

- **A.** 4
- **B.** 3
- **C.** 2
- **D.** 5

<details>
<summary>Show answer</summary>

**Correct: B** (1 correct, 3 incorrect)

- **A** ❌ That would be the case if each line of the range became an `X`.
- **B** ✅ With a range, `c` replaces the **whole range** with one line: line 1, `X`, line 4.
- **C** ❌ Lines 1 and 4 are kept, and the `X` line makes three.
- **D** ❌ `c` replaces lines. It does not add any.

</details>

**Q3.** Which commands put `NEW` on a line of its own between line 3 and line 4 of `sedinput.txt`?

- **A.** `sed '3a NEW' sedinput.txt`
- **B.** `sed '4i NEW' sedinput.txt`
- **C.** `sed '3i NEW' sedinput.txt`
- **D.** `sed '4c NEW' sedinput.txt`

<details>
<summary>Show answer</summary>

**Correct: A, B** (2 correct, 2 incorrect)

- **A** ✅ Append after line 3.
- **B** ✅ Insert before line 4.
- **C** ❌ Insert **before** line 3: between lines 2 and 3.
- **D** ❌ Replaces line 4, so the last line is lost.

</details>

**Q4.** How many lines does `sed '=' sedinput.txt` print?

- **A.** 8
- **B.** 4
- **C.** 12
- **D.** 0

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ Each cycle prints the line number and then auto-prints the line.
- **B** ❌ That is `sed -n '='`: the numbers only.
- **C** ❌ Each line is printed once, not twice.
- **D** ❌ `=` always prints.

</details>

[Back to top](#table-of-contents)

---

### 52. `sed`: Substitution and Flags

**Structure:**

```text
sed '[address]s/regex/replacement/[flags]' file
```

| Part | Required? | Notes |
|---|---|---|
| `address` | Optional | Limits the substitution to those lines: `3s/.../.../`. |
| `s` | Yes | The substitute command. |
| Delimiter | Yes, three times | Usually `/`. Any character works: `s#old#new#`. |
| `regex` | Yes | What to find. |
| `replacement` | May be empty | An empty replacement deletes the match. |
| `flags` | Optional | None: first match on the line. `g`: every match. `2`: only the 2nd. `2g`: the 2nd and all later ones. `p`: print the line if it changed. `i`: ignore case. |

There is no `c` flag and no `U` flag.

**Tricky questions**

**Q1.** Which commands turn `hello again, hello` into `world again, world`?

- **A.** `sed 's/hello/world/'`
- **B.** `sed 's/hello/world/g'`
- **C.** `sed 's/hello/world/2'`
- **D.** `sed 's#hello#world#g'`

<details>
<summary>Show answer</summary>

**Correct: B, D** (2 correct, 2 incorrect)

- **A** ❌ Without a flag only the **first** match on the line is replaced.
- **B** ✅ `g` replaces every match.
- **C** ❌ Only the second match: `hello again, world`.
- **D** ✅ Another delimiter, the same command.

</details>

**Q2.** Line 6 is `O Zuzka, Zuzka, Zuzka, preco si len Zuzka.` Which names does `s/Zuzka/Lucka/2g` replace on it?

- **A.** All four
- **B.** Only the second one
- **C.** The second one and every one after it
- **D.** The first two

<details>
<summary>Show answer</summary>

**Correct: C** (1 correct, 3 incorrect)

- **A** ❌ That is plain `g`.
- **B** ❌ That is the flag `2`.
- **C** ✅ The result is `O Zuzka, Lucka, Lucka, preco si len Lucka.`
- **D** ❌ The first one is exactly the one that stays.

</details>

**Q3.** Which command replaces **both** `Zuzka` on line 3 of `list.txt` and leaves every other line alone?

- **A.** `sed '3s/Zuzka/Lucka/g' list.txt`
- **B.** `sed 's/Zuzka/Lucka/3' list.txt`
- **C.** `sed '3s/Zuzka/Lucka/' list.txt`
- **D.** `sed -n '3s/Zuzka/Lucka/g' list.txt`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ The address `3` selects the line and `g` takes every match on it.
- **B** ❌ Here `3` is a **flag**: the third match on every line. Line 3 has only two.
- **C** ❌ Only the first `Zuzka` on line 3 changes.
- **D** ❌ `-n` without `p`: nothing is printed.

</details>

**Q4.** How many lines does `sed -n 's/hello/world/p' sedinput.txt` print?

- **A.** 4
- **B.** 6
- **C.** 0
- **D.** 2

<details>
<summary>Show answer</summary>

**Correct: D** (1 correct, 3 incorrect)

- **A** ❌ `-n` switches the automatic print off.
- **B** ❌ That is the count **without** `-n`: four lines, and the two changed ones again.
- **C** ❌ The `p` flag does print.
- **D** ✅ The `p` flag prints only the lines where a substitution was made: lines 1 and 3.

</details>

[Back to top](#table-of-contents)

---

### 53. `sed`: Replacement, Case, and Whole Words

**Structure:**

```text
sed 's/regex/replacement/g' file
```

| In the replacement | Meaning |
|---|---|
| `&` | The whole text that the regex matched. |
| `\1` ... `\9` | The text of the 1st ... 9th group. A group is `\( \)`, or `( )` with `-E`. |
| `\U`, `\L` | Upper-case or lower-case everything that **follows**. |
| `\u`, `\l` | Upper-case or lower-case the next character only. |

| In the regex | Meaning |
|---|---|
| `\<`, `\>` | The start and the end of a word. |
| `\b` | A word boundary at either end. |

Changing case is done in the **replacement**, never with a flag.

**Tricky questions**

**Q1.** Which commands turn every `Zuzka` in `list.txt` into `ZUZKA`?

- **A.** `sed 's/Zuzka/\U&/g' list.txt`
- **B.** `sed 's/Zuzka/ZUZKA/g' list.txt`
- **C.** `sed 's/Zuzka/Zuzka/Ug' list.txt`
- **D.** `sed 's/Zuzka/\U/g' list.txt`

<details>
<summary>Show answer</summary>

**Correct: A, B** (2 correct, 2 incorrect)

- **A** ✅ `&` is the match and `\U` upper-cases it.
- **B** ✅ Typing the new text directly works for a fixed word.
- **C** ❌ `U` is not a flag: ``unknown option to `s'``.
- **D** ❌ `\U` upper-cases what follows it, and nothing follows. The name is deleted: `Draha .`

</details>

**Q2.** Which commands change the whole word `mozno` or `Mozno` to `nemozno` without turning line 16 into `nenemozno mi ta nelubit!`?

- **A.** `sed 's/[Mm]ozno/nemozno/g' list.txt`
- **B.** `sed 's/\<[Mm]ozno\>/nemozno/g' list.txt`
- **C.** `sed 's/\b[Mm]ozno\b/nemozno/g' list.txt`
- **D.** `sed 's/[Mm]ozno/nemozno/' list.txt`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ The regex also matches the `mozno` inside `nemozno`.
- **B** ✅ `\<` and `\>` allow a match only on a complete word.
- **C** ✅ `\b` is a word boundary on either side.
- **D** ❌ Dropping `g` does not help. The first match on line 16 is still inside `nemozno`.

</details>

**Q3.** Which commands turn `Zuzka` into `zUZKA`?

- **A.** `sed 's/\(Z\)\(uzka\)/\L\1\U\2/g' list.txt`
- **B.** `sed -E 's/(Z)(uzka)/\L\1\U\2/g' list.txt`
- **C.** `sed 's/(Z)(uzka)/\L\1\U\2/g' list.txt`
- **D.** `sed 's/Zuzka/\l&/g' list.txt`

<details>
<summary>Show answer</summary>

**Correct: A, B** (2 correct, 2 incorrect)

- **A** ✅ Group 1 in lower case, group 2 in upper case.
- **B** ✅ With `-E` the group parentheses need no backslash.
- **C** ❌ Without `-E`, plain parentheses are literal characters. There are no groups: `invalid reference \2`.
- **D** ❌ `\l` lower-cases the first character only: `zuzka`.

</details>

[Back to top](#table-of-contents)

---

### 54. `sed`: `n`, `N`, and Grouping

**Structure:**

```text
sed -n 'n;p' file
sed 'N;s/\n/ /' file
sed -n '7,16{=;p}' file
```

| Command | Effect |
|---|---|
| `n` | Read the **next** line into the pattern space, replacing the current one. Without `-n` the current line is printed first. |
| `N` | **Append** the next line to the pattern space, with a `\n` between the two. |
| `{ cmd; cmd }` | Group: run several commands under one address. |

`sed` works on one line at a time, and the newline that ends a line is not part of it. `N` is the only way to get a `\n` into the pattern space.

**Tricky questions**

**Q1.** Which commands print the even-numbered lines of a file?

- **A.** `sed -n 'p;n' f`
- **B.** `sed -n 'n;p' f`
- **C.** `sed -n '0~2p' f`
- **D.** `sed 'n;d' f`

<details>
<summary>Show answer</summary>

**Correct: B, C** (2 correct, 2 incorrect)

- **A** ❌ `p` prints the line at the start of each cycle: lines 1, 3, 5.
- **B** ✅ `n` skips to the next line, and `p` prints that one: lines 2, 4, 6.
- **C** ✅ `0~2` is "every second line, starting from 0": 2, 4, 6.
- **D** ❌ Without `-n`, `n` prints the current line before moving on, and `d` deletes the next one: the odd lines.

</details>

**Q2.** Which commands print the poem (lines 7 to 16) with a line number above each line, and no other numbers?

- **A.** `sed -n '7,16{=;p}' list.txt`
- **B.** `sed -n '=;7,16p' list.txt`
- **C.** `sed -n '7,16=;7,16p' list.txt`
- **D.** `sed -n '7,16p=' list.txt`

<details>
<summary>Show answer</summary>

**Correct: A, C** (2 correct, 2 incorrect)

- **A** ✅ The braces put both commands under the one address.
- **B** ❌ The address belongs to `p` only. `=` runs on every line and prints 1 to 18.
- **C** ✅ Repeating the address in front of each command works as well.
- **D** ❌ Two commands need a `;` between them: `extra characters after command`.

</details>

**Q3.** A file holds four lines: `7`, `Mozno`, `8`, `mozno`. Which command prints `7 Mozno` and `8 mozno`, two lines?

- **A.** `sed 'N;s/\n/ /' f`
- **B.** `sed 's/\n/ /g' f`
- **C.** `sed -z 's/\n/ /g' f`
- **D.** `tr '\n' ' ' < f`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ `N` joins each pair in the pattern space, and then the `\n` between them can be replaced.
- **B** ❌ A single line never contains a newline, so nothing is replaced.
- **C** ❌ `-z` makes the whole file one record. **Every** newline is replaced: one long line.
- **D** ❌ Also replaces every newline: one long line.

</details>

[Back to top](#table-of-contents)

---

### 55. `sed`: `-i`, `-e`, and `-f`

**Structure:**

```text
sed -i 'script' file
sed -i.bak 'script' file
sed -e 'script1' -e 'script2' file
sed -f script-file file
```

| Option | Effect |
|---|---|
| `-i` | Write the result back **into the file**. Nothing is printed. |
| `-i.bak` | The same, but first keep the original as `file.bak`. |
| `-e 'script'` | Add script **text**. Repeatable. The scripts run in order on every line. |
| `-f file` | Read the script from a **file**. |

**Tricky questions**

**Q1.** Which commands change the contents of the file `list.bkp` itself?

- **A.** `sed 's/Zuzka/Lucka/g' list.bkp`
- **B.** `sed 's/Zuzka/Lucka/g' list.bkp > list.bkp`
- **C.** `sed -i.orig 's/Zuzka/Lucka/g' list.bkp`
- **D.** `sed -i 's/Zuzka/Lucka/g' list.bkp`

<details>
<summary>Show answer</summary>

**Correct: C, D** (2 correct, 2 incorrect)

- **A** ❌ The result goes to the terminal. The file is untouched.
- **B** ❌ Bash empties the file before `sed` reads it. The file ends up **empty**.
- **C** ✅ Edits in place and keeps the original as `list.bkp.orig`.
- **D** ✅ `-i` edits in place.

</details>

**Q2.** `mojscript.sed` contains the line `s/hello/world/g`. Which commands apply it to `sedinput.txt`?

- **A.** `sed -f mojscript.sed sedinput.txt`
- **B.** `sed -e mojscript.sed sedinput.txt`
- **C.** `sed mojscript.sed sedinput.txt`
- **D.** `sed -f mojscript.sed -e 's/test/fest/g' sedinput.txt`

<details>
<summary>Show answer</summary>

**Correct: A, D** (2 correct, 2 incorrect)

- **A** ✅ `-f` reads the script from the file.
- **B** ❌ `-e` expects script **text**. The file name is parsed as a command: ``unknown command: `m'``.
- **C** ❌ The first argument is the script text, so the same error appears.
- **D** ✅ `-f` and `-e` can be mixed. Both scripts run on every line.

</details>

**Q3.** What does `echo "hello world" | sed 's/hello/world/;s/world/earth/'` print?

- **A.** `earth world`
- **B.** `world earth`
- **C.** `earth earth`
- **D.** `world world`

<details>
<summary>Show answer</summary>

**Correct: A** (1 correct, 3 incorrect)

- **A** ✅ The commands run in order on the same line. After the first one the line is `world world`, and the second one replaces the **first** `world`.
- **B** ❌ The second command does not work on the original line.
- **C** ❌ Without `g` only one match is replaced.
- **D** ❌ The second command still runs.

</details>

[Back to top](#table-of-contents)

---
