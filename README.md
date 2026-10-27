# Lab 6: AWK Lab

Read, filter, and summarise column-oriented text with `awk`. Sections 1 to 5 explain what AWK is, how it reads a file, the parts of an `awk` command, the sample files, and three ways to feed input to a command. The remaining sections work through two files: an employee list, where every AWK building block is introduced one at a time, and a web server log, where those blocks are combined into four real reporting tasks.

The sample outputs come from small sample files whose contents are printed in this document. The real files in `/public/samples/` on the lab server have different people, numbers, and addresses, so your numbers will differ. The shape of every command stays the same.

---

## Table of Contents

- [1. What Is AWK](#1-what-is-awk)
- [2. How AWK Reads a File](#2-how-awk-reads-a-file)
- [3. Anatomy of an `awk` Command](#3-anatomy-of-an-awk-command)
- [4. Getting the Sample Files](#4-getting-the-sample-files)
- [5. Side Trip: `<`, `<<`, and `<<<`](#5-side-trip---and-)
- [6. Employees 1: Printing Fields](#6-employees-1-printing-fields)
- [7. Employees 2: `BEGIN` and `END`](#7-employees-2-begin-and-end)
- [8. Employees 3: Patterns](#8-employees-3-patterns)
- [9. Employees 4: Sums and Averages](#9-employees-4-sums-and-averages)
- [10. The Web Server Log](#10-the-web-server-log)
- [11. Log Task 1: Total Data Transferred](#11-log-task-1-total-data-transferred)
- [12. Log Task 2: Top 10 Clients](#12-log-task-2-top-10-clients)
- [13. Log Task 3: Share of Mobile Devices](#13-log-task-3-share-of-mobile-devices)
- [14. Log Task 4: The Most Common Failing Page](#14-log-task-4-the-most-common-failing-page)
- [15. Common Mistakes](#15-common-mistakes)
- [16. Cheat Sheet](#16-cheat-sheet)
- [17. Sources](#17-sources)

---

## 1. What Is AWK

**AWK** is a small programming language built for one job: processing text that is organised in **lines and columns**. Log files, CSV exports, `ls -l` listings, `/etc/passwd`, and the output of most Unix commands all have this shape. The name comes from its three authors: **A**ho, **W**einberger, and **K**ernighan.

`awk` is the command that runs AWK programs. Use it when you want to:

- pick out some columns of a file,
- keep only the lines that match a condition,
- count, sum, or average a column,
- print a short report with a header and a footer.

Compared with the tools from the earlier labs:

| Tool | Works on | Typical job |
|---|---|---|
| `grep` | whole lines | Keep the lines that match a pattern. |
| `cut` | columns, split at **one** character | Print column 3. |
| `sort`, `uniq`, `wc` | whole lines | Order, deduplicate, count. |
| `awk` | lines **and** columns | Keep lines where column 9 is at least 400, then print column 7. Sum column 10. Add a header. |

Everything `awk` does in this lab fits on one command line. AWK is also a full language with variables, arithmetic, `if`, loops, and functions. Read `man awk` for the full picture.

[Back to top](#table-of-contents)

---

## 2. How AWK Reads a File

AWK works in a loop that you never write yourself:

```text
         ┌──────────────────────────────────────────────┐
         │  BEGIN { ... }   runs once, before any input │
         └──────────────────────────────────────────────┘
                              │
            for every line (record) of the input:
                              ▼
         ┌──────────────────────────────────────────────┐
         │  1. read one line into $0                    │
         │  2. split it into fields $1, $2, ..., $NF    │
         │  3. for every  pattern { action }  pair:     │
         │       if the pattern matches, run the action │
         └──────────────────────────────────────────────┘
                              │
                              ▼
         ┌──────────────────────────────────────────────┐
         │  END { ... }     runs once, after the input  │
         └──────────────────────────────────────────────┘
```

Two words matter:

- A **record** is one unit of input. By default, one line.
- A **field** is one piece of a record. By default, fields are separated by any run of spaces or tabs.

For the line `zuzana novakova IT 1450`:

| Variable | Value | Meaning |
|---|---|---|
| `$0` | `zuzana novakova IT 1450` | The whole record. |
| `$1` | `zuzana` | Field 1. |
| `$2` | `novakova` | Field 2. |
| `$3` | `IT` | Field 3. |
| `$4` | `1450` | Field 4. |
| `NF` | `4` | **N**umber of **F**ields in this record. |
| `$NF` | `1450` | The **last** field: `$` applied to the value of `NF`, which is `$4` here. |
| `NR` | `1` | **N**umber of the current **R**ecord: the line counter, starting at 1. |

`$` in AWK is **not** the same as `$` in Bash. In Bash, `$x` is the value of variable `x`. In AWK, `$x` is **field number `x`**: `$1` is field 1, `$NF` is field number `NF`. A plain AWK variable such as `sum` or `NR` is written **without** `$`. Mixing these up is the most common AWK mistake; see [section 15](#15-common-mistakes).

[Back to top](#table-of-contents)

---

## 3. Anatomy of an `awk` Command

```bash
awk [options] 'pattern { action }' input-file
```

| Part | What it does | Example |
|---|---|---|
| `options` | Change how AWK reads input. The most common one is `-F` to set the field separator. | `-F:` |
| `pattern` | A condition. The action runs only for records where the pattern is true. Omit it to run the action for **every** record. | `/^z/`, `$NF > 1000`, `BEGIN`, `END` |
| `{ action }` | What to do. Omit it to `print` the whole record. | `{ print $1 }` |
| `input-file` | The file to read. Omit it to read standard input, which is how `awk` works at the end of a pipeline. | `zamestnanci.txt` |

A program can hold **several** `pattern { action }` pairs, written one after another. Every pair is tested against every record, in order.

The whole program is wrapped in **single quotes**. This stops Bash from touching `$1`, `$NF`, `*`, and `"` before AWK sees them. Inside the single quotes, AWK strings use double quotes: `"zamestnanec: "`.

### The Built-in Variables

| Variable | Meaning | Default |
|---|---|---|
| `$0` | The current record. | |
| `$1` … `$NF` | The fields of the current record. | |
| `NF` | Number of fields in the current record. | |
| `NR` | Number of records read so far. In `END`, the total number of lines. | |
| `FS` | Input **F**ield **S**eparator: what splits a record into fields. `-F` sets it from the command line. | any run of spaces or tabs |
| `OFS` | Output field separator: what `print a, b` puts between `a` and `b`. | one space |
| `RS` | Input **R**ecord **S**eparator: what splits the input into records. | newline |
| `ORS` | Output record separator: what `print` adds after each record. | newline |

```bash
awk -F: '{ print $1 }' /etc/passwd                  # colon-separated file: print the login names
awk 'BEGIN { OFS=";" } { print $1, $NF }' zamestnanci.txt    # join the output fields with ;
```

The second command prints `zuzana;1450`, `boris;980`, and so on. `OFS` is applied only when the fields are separated by a **comma** in `print`. `print $1 $NF` with no comma glues them together with nothing in between.

[Back to top](#table-of-contents)

---

## 4. Getting the Sample Files

The lab uses three files from `/public/samples/`. `find` locates them; `cp` copies them into a practice directory.

```bash
find /public/ -name "zamestnanci.txt"
find /public/ -name "access.log"
find /public/ -name "*format*"
```

```text
/public/samples/zamestnanci.txt
/public/samples/access.log
/public/samples/logformat.txt
```

```bash
mkdir ~/awk
cd ~/awk
cp /public/samples/zamestnanci.txt .
cp /public/samples/access.log .
cp /public/samples/logformat.txt .
cat zamestnanci.txt
```

`cp /public/samples/zamestnanci.txt` **without** the final `.` fails with `cp: missing destination file operand`. `cp` always needs to know where to put the copy; `.` means "here".

The sample `zamestnanci.txt` used for the outputs in this document, one employee per line, with first name, surname, department, and salary:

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

[Back to top](#table-of-contents)

---

## 5. Side Trip: `<`, `<<`, and `<<<`

Before the AWK work, the teacher's session tried the three forms of **input redirection** on `less` and `cat`. They are a Bash feature, not an AWK one, but `awk` reads standard input in exactly the same way, so they are worth knowing.

| Form | Name | Standard input comes from |
|---|---|---|
| `cmd < file` | Redirection | The contents of `file`. |
| `cmd <<WORD` … `WORD` | Here-document | The lines you type next, up to a line containing only `WORD`. |
| `cmd <<<"text"` | Here-string | The single string `text`, followed by a newline. |

```bash
cat < awk.txt
```

Same output as `cat awk.txt`, but `cat` does not know the file name: Bash opens the file and hands `cat` the open stream.

```bash
cat <<koniec
prvy riadok
druhy riadok
koniec
```

```text
prvy riadok
druhy riadok
```

The word after `<<` can be anything; `koniec`, `EOF`, and `startandend` all work. The lines are sent to `cat` only after the closing word is typed. The closing word must be **alone on its line**, with nothing before or after it.

```bash
cat <<<"toto je nejaky string"
```

```text
toto je nejaky string
```

A here-string is the quickest way to run an `awk` program on one line of test text:

```bash
awk '{ print $2 }' <<<"jeden dva tri"       # dva
```

The session also ran `help exec` and `help source`. Both are Bash **builtins**, so `man exec` finds nothing; `help` is the manual for builtins. Lab 5, Script 9, explains both commands.

[Back to top](#table-of-contents)

---

## 6. Employees 1: Printing Fields

**Core idea:** with no pattern, the action runs on every line. `print` with no argument prints `$0`.

```bash
awk '{ print }' zamestnanci.txt
```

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

The same as `cat`. `{ print }`, `{ print $0 }`, and the one-character program `1` (a pattern that is always true, with the default action) all print every line.

```bash
awk '{ print NR, $0 }' zamestnanci.txt
```

```text
1 zuzana novakova IT 1450
2 boris kral uctaren 980
3 zdenko hruska sklad 1120
4 anna bielikova IT 1600
5 bohus tomko vratnica 870
6 peter zelenak uctaren 1300
7 zita mala sklad 990
8 martin baran IT 1750
```

### Anatomy

| Part | What it does |
|---|---|
| `NR` | The record number. No `$`: it is a variable, not a field. |
| `,` | In `print`, a comma puts `OFS` (a space) between the values. |
| `$0` | The whole line. |

The comma matters. `print NR $0` with **no** comma prints `1zuzana novakova IT 1450`: AWK joins values that are written next to each other with nothing between them. This is called **concatenation**, and section 8 uses it on purpose.

### Other Useful Forms

```bash
awk '{ print $1 }' zamestnanci.txt        # first names only
awk '{ print $1, $NF }' zamestnanci.txt   # first name and salary
awk '{ print NF }' zamestnanci.txt        # 4 on every line: each has four fields
awk '{ printf "%-10s %6d\n", $1, $NF }' zamestnanci.txt   # aligned columns
```

`printf` works as in C: `%-10s` is a string padded to 10 characters, left-aligned; `%6d` is an integer right-aligned in 6 characters. Unlike `print`, `printf` adds **no** newline, so the format ends with `\n`.

```text
zuzana       1450
boris         980
zdenko       1120
```

### Two Things That Print Nothing

The session hit both of these:

```bash
awk zamestnanci.txt
```

```text
awk: syntax error at source line 1
 context is
         >>> zamestnanci. <<< txt
```

The **first** argument to `awk` is always the program. Here the file name was read as AWK code, and `.txt` is not valid AWK.

```bash
awk '' zamestnanci.txt
```

Prints nothing and exits with status `0`. An empty program is valid: it has no `pattern { action }` pair, so nothing happens for any line.

[Back to top](#table-of-contents)

---

## 7. Employees 2: `BEGIN` and `END`

**Core idea:** `BEGIN` and `END` are two special patterns. `BEGIN { }` runs **once before** the first line is read; `END { }` runs **once after** the last line. Together with the main block they make a report: header, body, footer.

```bash
awk 'BEGIN { print "zoznam zamestnancov:" } { print "zamestnanec: " $1 } END { print "koniec" }' zamestnanci.txt
```

```text
zoznam zamestnancov:
zamestnanec: zuzana
zamestnanec: boris
zamestnanec: zdenko
zamestnanec: anna
zamestnanec: bohus
zamestnanec: peter
zamestnanec: zita
zamestnanec: martin
koniec
```

### Anatomy

| Part | Runs | What it does |
|---|---|---|
| `BEGIN { print "zoznam zamestnancov:" }` | Once, first | Prints the header. No line has been read yet, so `$0`, `$1`, and `NR` are empty or `0` here. |
| `{ print "zamestnanec: " $1 }` | Once per line | Prints a label and the first field. The string and `$1` are written next to each other, so they are concatenated. The space inside the quotes is the only space in the output. |
| `END { print "koniec" }` | Once, last | Prints the footer. `NR` here holds the total number of lines, which section 9 uses. |

The session built this command up in three steps: first the `BEGIN` block alone with `{ print }`, then the labelled `$1`, then the `END` block. That is the normal way to write AWK: start with something that prints, then add one piece at a time.

A long program can be split across lines inside the single quotes. Bash waits for the closing quote:

```bash
awk 'BEGIN { print "zoznam zamestnancov:" }
     { print "zamestnanec: " $1 }
     END { print "koniec" }' zamestnanci.txt
```

### A Quote Inside the Program

An apostrophe in the output, as in `that's all`, is a problem because the whole program is already inside single quotes. The fix is to **end** the single-quoted part, add an escaped `\'`, and **restart** the single quotes:

```bash
awk 'END { print "that'\''s all" }' zamestnanci.txt
```

Bash sees three pieces glued together: `'END { print "that'`, then `\'`, then `'s all" }'`. AWK receives `END { print "that's all" }`.

[Back to top](#table-of-contents)

---

## 8. Employees 3: Patterns

**Core idea:** a pattern selects lines. There are three kinds in this lab: a regular expression between slashes, a comparison, and the two special words `BEGIN` and `END`.

### A Regular Expression

```bash
awk '/^z/' zamestnanci.txt
```

```text
zuzana novakova IT 1450
zdenko hruska sklad 1120
zita mala sklad 990
```

`/^z/` is true for every line that matches the regular expression `^z`: starts with `z`. There is no action, so the default action, `print`, prints the whole line. This is `grep '^z' zamestnanci.txt` written in AWK.

```bash
awk '!/^z/' zamestnanci.txt
```

```text
boris kral uctaren 980
anna bielikova IT 1600
bohus tomko vratnica 870
peter zelenak uctaren 1300
martin baran IT 1750
```

`!` negates the pattern: lines that do **not** start with `z`. This is `grep -v`.

### Pattern and Action Together

```bash
awk '/^z/ { print $1 ":" $NF }' zamestnanci.txt
```

```text
zuzana:1450
zdenko:1120
zita:990
```

| Part | What it does |
|---|---|
| `/^z/` | Select lines starting with `z`. |
| `$1 ":" $NF` | Three values written next to each other: field 1, the string `:`, the last field. Concatenation joins them with nothing in between. |

### Two Patterns With `|`

```bash
awk '/^z|^b/ { print $1 ":" $NF }' zamestnanci.txt
```

```text
zuzana:1450
boris:980
zdenko:1120
bohus:870
zita:990
```

`|` inside a regular expression means **or**: `^z|^b` matches lines starting with `z` or with `b`. The same condition can be written as `/^[zb]/`.

### A Comparison

```bash
awk '$NF > 1000 { print NR, $0 }' zamestnanci.txt
```

```text
1 zuzana novakova IT 1450
3 zdenko hruska sklad 1120
4 anna bielikova IT 1600
6 peter zelenak uctaren 1300
8 martin baran IT 1750
```

`$NF > 1000` is true when the last field, as a number, is greater than 1000. AWK converts a field to a number automatically when it is compared with a number. The session also tried `$NF > 10000`, which printed nothing: no salary in the file is that high.

| Operator | Meaning |
|---|---|
| `==`, `!=` | equal, not equal |
| `<`, `<=`, `>`, `>=` | numeric or string comparison |
| `~`, `!~` | matches, does not match a regular expression: `$3 ~ /^IT$/` |
| `&&`, `\|\|`, `!` | and, or, not: `$3 == "IT" && $NF > 1500` |

Comparisons in AWK use the same symbols as C. Inside Bash `[ ]`, by contrast, you had to write `-gt`; here `>` is safe because the whole program is protected by single quotes.

[Back to top](#table-of-contents)

---

## 9. Employees 4: Sums and Averages

**Core idea:** a variable that is never set starts out as `0` (or as the empty string). So `sum += $NF` works on the first line without any setup, and the total is ready in `END`.

```bash
awk '{ sum += $NF } END { print "Priemerny plat = " sum/NR }' zamestnanci.txt
```

```text
Priemerny plat = 1257.5
```

### Anatomy

| Part | What it does |
|---|---|
| `{ sum += $NF }` | On every line, add the last field to `sum`. `+=` is "add to"; `sum = sum + $NF` means the same. |
| `END { ... }` | After the last line. |
| `sum/NR` | Total divided by the number of lines read: the average. |
| `"Priemerny plat = " sum/NR` | A string concatenated with a number. AWK prints the number in a short form, `1257.5`, not `1257.500000`. |

### The `NR` Trap

Now restrict the average to the employees whose names start with `z` or `b`:

```bash
awk '/^z|^b/ { sum += $NF } END { print "Priemerny plat = " sum/NR }' zamestnanci.txt
```

```text
Priemerny plat = 676.25
```

This is **wrong**. The five matching salaries add up to 5410, and 5410 / 5 = 1082, not 676.25. The pattern limits which lines are **added**, but `NR` in `END` still counts **every line read**, all 8 of them. 5410 / 8 = 676.25.

The fix is to count the matching lines yourself:

```bash
awk '/^z|^b/ { sum += $NF; n++ } END { print "Priemerny plat = " sum/n }' zamestnanci.txt
```

```text
Priemerny plat = 1082
```

| Part | What it does |
|---|---|
| `;` | Separates two statements inside one action. |
| `n++` | Add 1 to `n`. Like `sum`, `n` starts at `0` without being declared. |
| `sum/n` | Total of the matching salaries divided by the number of matching lines. |

Rule: `NR` is the right divisor only when the sum covers **every** line. As soon as a pattern filters the lines, keep your own counter.

[Back to top](#table-of-contents)

---

## 10. The Web Server Log

The second file, `access.log`, is an Apache web server log in the **combined log format**. `logformat.txt` describes the columns. One request per line:

```text
66.249.73.135 - - [21/Oct/2025:08:01:12 +0200] "GET /index.html HTTP/1.1" 200 10240 "-" "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)"
192.168.1.10 - - [21/Oct/2025:08:02:45 +0200] "GET /index.html HTTP/1.1" 200 10240 "-" "Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) AppleWebKit/605.1.15 Mobile/15E148 Safari/604.1"
```

Read it with `less access.log`: the lines are long, and `less` lets you scroll sideways with the arrow keys. `cat logformat.txt` prints the column description.

### The Fields as AWK Sees Them

AWK splits at spaces, so the quoted and bracketed parts are broken into several fields. The leading `[` and `"` **stay attached** to their fields.

| Field | Example | Meaning |
|---|---|---|
| `$1` | `66.249.73.135` | Client IP address. |
| `$2` | `-` | Identity (RFC 1413), almost always `-`. |
| `$3` | `-` | Authenticated user, usually `-`. |
| `$4` | `[21/Oct/2025:08:01:12` | Date and time, with the opening `[`. |
| `$5` | `+0200]` | Time zone, with the closing `]`. |
| `$6` | `"GET` | HTTP method, with the opening `"`. |
| `$7` | `/index.html` | **Requested path.** |
| `$8` | `HTTP/1.1"` | Protocol, with the closing `"`. |
| `$9` | `200` | **HTTP status code.** 2xx success, 3xx redirect, 4xx client error, 5xx server error. |
| `$10` | `10240` | **Response size in bytes.** |
| `$11` | `"-"` | Referer: the page the link came from. |
| `$12` … `$NF` | `"Mozilla/5.0 (compatible; Googlebot/2.1; ...)"` | User agent: browser and device. Contains spaces, so it spans many fields. |

The four tasks below use `$1`, `$7`, `$9`, `$10`, and the user agent. Before writing a command, run `awk '{ print $9 }' access.log` or `awk '{ print $7 }' access.log` to confirm the field number is the one you expect. The session did exactly this before each task.

The sample `access.log` used for the outputs has 12 requests from 6 addresses. 5 of them come from an iPhone or Android user agent, 6 have a status of 400 or higher, and 4 of those ask for `/old/page.html`.

[Back to top](#table-of-contents)

---

## 11. Log Task 1: Total Data Transferred

**Task:** how many megabytes did the server send in total?

```bash
awk '{ sum += $10 } END { print "objem dat " sum/2^20 " MB" }' access.log
```

```text
objem dat 1.07288 MB
```

### Anatomy

| Part | What it does |
|---|---|
| `sum += $10` | Add the response size of every request. |
| `2^20` | `^` is **power** in AWK: 2 to the 20th, which is 1 048 576, the number of bytes in a mebibyte. `2^30` gives gibibytes. |
| `sum/2^20` | `^` binds tighter than `/`, so this is `sum / (2^20)`. |
| `" MB"` | The space inside the quotes separates the number from the unit. The session first wrote `"MB"` and got `1.07288MB`. |

The session ran this once with `2^30` by mistake while the text still said `MB`. The number was a thousand times too small. When the unit is in a string, change both together.

A second mistake from the session: running the command **without** the file name. `awk` then waits for standard input and the terminal appears to hang. Press `Ctrl-D` to end the input, or `Ctrl-C` to abort, then add the file name.

[Back to top](#table-of-contents)

---

## 12. Log Task 2: Top 10 Clients

**Task:** which 10 IP addresses made the most requests?

This is the classic Unix counting pipeline. Each stage is one small tool:

```bash
awk '{ print $1 }' access.log | sort | uniq -c | sort -nr | head
```

```text
   4 66.249.73.135
   3 192.168.1.10
   2 10.0.0.7
   1 192.168.1.22
   1 130.237.218.86
   1 100.43.83.137
```

### Anatomy

| Stage | What it does |
|---|---|
| `awk '{ print $1 }' access.log` | One IP address per line. `cut -d " " -f 1 access.log` does the same here. |
| `sort` | Put identical addresses next to each other. **Required** before `uniq`. |
| `uniq -c` | Collapse runs of identical lines into one, and prefix each with its **c**ount. |
| `sort -nr` | Sort **n**umerically (`-n`), largest first (`-r`). Without `-n`, `10` sorts before `4`. |
| `head` | The first 10 lines. |

The session tried `sort` and `uniq` without `-c` first, then `sort -n` without `-r`, then `sort -n | tail | sort -r`, to see what each option adds. Build a pipeline one stage at a time and look at the output after each `|`.

### Keeping Only the Addresses

The report should list the addresses without the counts. Two ways:

```bash
awk '{ print $1 }' access.log | sort | uniq -c | sort -nr | head | awk '{ print $2 }'
```

```text
66.249.73.135
192.168.1.10
10.0.0.7
192.168.1.22
130.237.218.86
100.43.83.137
```

AWK does not care how many spaces come before the count: any run of blanks is one separator, and leading blanks are ignored, so the count is `$1` and the address is `$2`. Simple.

The session spent many attempts doing the same with `cut`:

```bash
... | head | cut -d " " -f 2     # empty lines
... | head | cut -d " " -f 6     # wrong
... | head | cut -d " " -f 9     # wrong
```

`uniq -c` **right-aligns** the count in a fixed-width column, so each line starts with several spaces. `cut -d " "` treats **every single space** as a separator, and every space at the start produces an **empty field**. In the sample output there are three leading spaces, so fields 1 to 3 are empty, field 4 is the count, and field 5 is the address. The width depends on the `uniq` implementation, so the right field number is a guess. The fix is `tr -s`:

```bash
awk '{ print $1 }' access.log | sort | uniq -c | sort -nr | head | tr -s " " | cut -d " " -f 3
```

| Part | What it does |
|---|---|
| `tr -s " "` | **S**queeze: replace every run of spaces with a single space. `   4 66.249.73.135` becomes ` 4 66.249.73.135`, with **one** leading space. |
| `cut -d " " -f 3` | Field 1 is the empty text before the leading space, field 2 is the count, field 3 is the address. |

`cut -w`, which the session also tried, is a BSD extension found on macOS: it splits at any whitespace like AWK. GNU `cut` on Linux rejects it.

When a column is separated by **runs** of spaces, reach for `awk`, not `cut`.

### Who Are They

```bash
host 66.249.73.135
nslookup 130.237.218.86
```

`host` and `nslookup` do a reverse DNS lookup: IP address to host name. The session found a Google crawler and a Swedish university address this way. Both commands need network access from the lab server; the output is not shown here because it depends on the live DNS.

[Back to top](#table-of-contents)

---

## 13. Log Task 3: Share of Mobile Devices

**Task:** what percentage of requests came from a mobile device?

A mobile user agent contains `iPhone` or `Android`. Count every line, count the matching lines, and divide in `END`:

```bash
awk '{ all++ } /iPhone|Android/ { mobil++ } END { print mobil/all*100 " % poziadaviek tvorili mobilne zariadenia" }' access.log
```

```text
41.6667 % poziadaviek tvorili mobilne zariadenia
```

### Anatomy

| Part | What it does |
|---|---|
| `{ all++ }` | No pattern: runs on **every** line. Counts all requests. |
| `/iPhone\|Android/ { mobil++ }` | Runs only on lines containing `iPhone` or `Android`. The regular expression is tested against the **whole line** `$0`, so it finds the user agent wherever it is. |
| `END { print mobil/all*100 ... }` | The share as a percentage. `/` and `*` have the same priority and go left to right: `(mobil/all)*100`. |

Two `pattern { action }` pairs in one program: both are checked for every line, in order. Since `all` counts every line, `NR` would also work as the divisor here, as in section 9: `mobil/NR*100`. The session wrote the same program with `{sum++}` and `{i++}` as the counter names; the names are free.

### Share of the Data Instead of Requests

The same shape, summing `$10` instead of counting:

```bash
awk '{ all += $10 } /iPhone|Android/ { mobil += $10 } END { print mobil/all*100 " % z celkoveho objemu dat" }' access.log
```

```text
5.68893 % z celkoveho objemu dat
```

Mobile clients made 42 % of the requests but received under 6 % of the bytes: the big downloads in the sample came from desktop and crawler clients.

### Three Wrong Versions From the Session

```bash
awk '{sum++} /iPhone|Android/ { mobil++} END { print $mobil/$sum+100}' access.log
```

```text
awk: division by zero
```

In AWK, `$mobil` is **field number `mobil`**, so this is `$5 / $12`. In `END` there is no current record, so both fields are empty, and empty divided by empty is 0 / 0. Variables are written **without** `$`.

```bash
awk '{sum++} /iPhone|Android/ { mobil++} END { print mobil/sum+100}' access.log
```

```text
100.417
```

`+100` instead of `*100`: the share, 0.417, plus 100. A percentage is a **multiplication**.

```bash
awk '/iPhone|Android/ {sum++} {i++} END {print i " % poziadaviek bolo z mob. zariadeni"}' access.log
```

```text
12 % poziadaviek bolo z mob. zariadeni
```

Prints the counter `i`, the total number of lines, instead of the ratio. The text claims a percentage but the number is a count. Always check that the number printed is the one the sentence describes.

[Back to top](#table-of-contents)

---

## 14. Log Task 4: The Most Common Failing Page

**Task:** which requested path produced the most errors?

An error is a status of 400 or more. Select those lines, print the path, then count as in Task 2:

```bash
awk '$9 >= 400 { print $7 }' access.log | sort | uniq -c | sort -nr
```

```text
   4 /old/page.html
   1 /login
   1 /admin/
```

### Anatomy

| Part | What it does |
|---|---|
| `$9 >= 400` | Status code 400 or higher: 4xx client errors and 5xx server errors. |
| `{ print $7 }` | The requested path. |
| `sort \| uniq -c \| sort -nr` | Count each path, most frequent first. |

The session first tried `$9>=400 {print $11}`, then looked at `less access.log` again and switched to `$7`. `$11` is the referer, which is usually `"-"`. Printing the field alone first, and reading a few real lines, is how you find the right number.

Only the top entry is needed:

```bash
awk '$9 >= 400 { print $7 }' access.log | sort | uniq -c | sort -nr | head -1
```

```text
   4 /old/page.html
```

Or, equivalently, ascending order and the **last** line:

```bash
awk '$9 >= 400 { print $7 }' access.log | sort | uniq -c | sort -n | tail -1
```

Finally, just the path, using the `tr -s` trick from Task 2 or a second `awk`:

```bash
awk '$9 >= 400 { print $7 }' access.log | sort | uniq -c | sort -nr | head -1 | tr -s " " | cut -d " " -f 3
awk '$9 >= 400 { print $7 }' access.log | sort | uniq -c | sort -nr | head -1 | awk '{ print $2 }'
```

```text
/old/page.html
```

Of the dozen attempts in the session, `cut -d " " -f 1` printed an empty line, because the leading space makes field 1 empty, and `cut -d "^ "` is not valid: `-d` takes **one** character. The second `awk` form avoids all of that.

### The Whole Picture: Status Codes

```bash
awk '{ print $9 }' access.log | sort | uniq -c
```

```text
   5 200
   1 304
   1 403
   4 404
   1 500
```

Six of the twelve requests failed; the 404s all point at the one old page.

[Back to top](#table-of-contents)

---

## 15. Common Mistakes

Every one of these appeared in the recorded session.

| Written | Problem | Fix |
|---|---|---|
| `awk zamestnanci.txt` | The first argument is the program. The file name is parsed as AWK code: syntax error. | `awk '{ print }' zamestnanci.txt` |
| `awk '' file` | An empty program is valid and prints nothing. | Add a `pattern { action }`. |
| `awk '{ ... }'` with no file | `awk` waits for standard input. | Add the file name, or end input with `Ctrl-D`. |
| `'awk '/^z/' file'` | A stray quote before `awk` turns the whole line into one word. | Start the line with `awk`. |
| `print $mobil/$sum` | `$name` is a **field**. In `END` there is no record, so this is 0 / 0. | `print mobil/sum` |
| `mobil/sum+100` | Adds 100 instead of multiplying. | `mobil/sum*100` |
| `print i " % ..."` | Prints a count labelled as a percentage. | `print mobil/i*100 " % ..."` |
| `/^z\|^b/ { sum += $NF } END { print sum/NR }` | `NR` counts all lines, not the matching ones. | Count matches with `n++` and divide by `n`. |
| `"MB"` right after a number | `1.07288MB`, no space. | `" MB"` |
| `2^30` with the label `MB` | Gibibytes labelled as megabytes. | Change the power and the unit together. |
| `uniq -c \| cut -d " " -f 2` | Leading spaces produce empty fields; the field number depends on the `uniq` implementation. | `tr -s " " \| cut -d " " -f 3`, or `awk '{ print $2 }'`. |
| `cut -w` | BSD only, absent from GNU `cut`. | `awk`, or `tr -s`. |
| `cut -d "^ "` | `-d` takes exactly one character. | `cut -d " "` |
| `cp /public/samples/zamestnanci.txt` | No destination. | Add `.` |

[Back to top](#table-of-contents)

---

## 16. Cheat Sheet

```bash
awk '{ print }' f                    # every line (like cat)
awk '{ print $1, $3 }' f             # fields 1 and 3, space between
awk '{ print NR, $0 }' f             # number the lines
awk '{ print $NF }' f                # last field
awk -F: '{ print $1 }' /etc/passwd   # colon-separated input
awk '/regex/' f                      # lines matching (like grep)
awk '!/regex/' f                     # lines not matching (like grep -v)
awk '/a|b/' f                        # matching a or b
awk '$3 == "IT"' f                   # string equality
awk '$NF > 1000' f                   # numeric comparison
awk '$3 == "IT" && $NF > 1500' f     # two conditions
awk 'BEGIN { print "hdr" } { print } END { print "ftr" }' f
awk '{ s += $NF } END { print s }' f           # sum
awk '{ s += $NF } END { print s/NR }' f        # average of all lines
awk '/p/ { s += $NF; n++ } END { print s/n }' f   # average of matching lines
awk '{ a++ } /p/ { m++ } END { print m/a*100 }' f # percentage
awk '{ printf "%-10s %6d\n", $1, $NF }' f      # formatted columns
cmd | sort | uniq -c | sort -nr | head         # top-10 counting pipeline
cmd | sort | uniq -c | sort -nr | head | awk '{ print $2 }'   # ...names only
```

Remember: `NR`, `NF`, `sum` are **variables**; `$1`, `$NF`, `$0` are **fields**. `print a, b` puts a space between; `print a b` glues them together.

[Back to top](#table-of-contents)

---

## 17. Sources

- [The GNU Awk User's Guide: Getting Started](https://www.gnu.org/software/gawk/manual/html_node/Getting-Started.html): how `awk` programs run, records, fields, and the `pattern { action }` structure.
- [The GNU Awk User's Guide: Fields](https://www.gnu.org/software/gawk/manual/html_node/Fields.html): `$0`, `$1`, `$NF`, and why `$` means "field number".
- [The GNU Awk User's Guide: Built-in Variables](https://www.gnu.org/software/gawk/manual/html_node/Built_002din-Variables.html): `NR`, `NF`, `FS`, `OFS`, `RS`, `ORS`.
- [The GNU Awk User's Guide: Pattern Overview](https://www.gnu.org/software/gawk/manual/html_node/Pattern-Overview.html): regexp patterns, comparison patterns, `BEGIN` and `END`.
- [The GNU Awk User's Guide: Arithmetic Operators](https://www.gnu.org/software/gawk/manual/html_node/Arithmetic-Ops.html): `+`, `/`, `^`, and their precedence.
- [The GNU Awk User's Guide: Concatenation](https://www.gnu.org/software/gawk/manual/html_node/Concatenation.html): joining strings and numbers by writing them next to each other.
- [The GNU Awk User's Guide: printf](https://www.gnu.org/software/gawk/manual/html_node/Printf.html): formatted output.
- [The GNU Awk User's Guide: Quoting](https://www.gnu.org/software/gawk/manual/html_node/Quoting.html): single quotes around the program and the `'\''` trick.
- [POSIX awk](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/awk.html): the standard that every `awk` implementation follows.
- [GNU Bash: Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html): `<`, here-documents `<<`, and here-strings `<<<`.
- [Apache HTTP Server: Log Files](https://httpd.apache.org/docs/2.4/logs.html#combined): the combined log format and the meaning of each column.
- [sort(1)](https://man7.org/linux/man-pages/man1/sort.1.html): `-n` and `-r`.
- [uniq(1)](https://man7.org/linux/man-pages/man1/uniq.1.html): `-c` and why input must be sorted.
- [tr(1)](https://man7.org/linux/man-pages/man1/tr.1.html): `-s` squeezing repeated characters.
- [cut(1)](https://man7.org/linux/man-pages/man1/cut.1.html): `-d` and `-f`, and the single-character delimiter rule.
- [host(1)](https://linux.die.net/man/1/host): reverse DNS lookup of an IP address.

[Back to top](#table-of-contents)
