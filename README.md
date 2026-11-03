# Lab 7: Sed Lab

Edit text as it streams past with `sed`. Sections 1 to 4 explain what sed is, the read-edit-print cycle, the parts of a `sed` command, and the two sample files. Sections 5 to 7 introduce the commands one at a time on a four-line file: printing, inserting and deleting, and substitution. Sections 8 to 15 then rewrite a love letter in ten tasks: delete a stanza, rename the girlfriend, change letter case, match whole words, keep every other line, edit in place, and number the lines.

The lab server runs **GNU sed**, and several features used here (`\U`, `\L`, `first~step`, `-z`, `-i` without a suffix, one-line `i text`) are GNU extensions. On macOS, the built-in `sed` is the BSD version and rejects them; install `gnu-sed` and use `gsed`, or work on the lab server. All outputs in this document come from GNU sed 4.9 on the sample files printed in [section 4](#4-getting-the-sample-files). The real `/public/samples/list.txt` may differ by a line or two; check with `cat -n` before trusting a line number.

---

## Table of Contents

- [1. What Is Sed](#1-what-is-sed)
- [2. How Sed Reads a File](#2-how-sed-reads-a-file)
- [3. Anatomy of a `sed` Command](#3-anatomy-of-a-sed-command)
- [4. Getting the Sample Files](#4-getting-the-sample-files)
- [5. Printing: `p` and `=`](#5-printing-p-and-)
- [6. Insert, Append, Change, Delete: `i`, `a`, `c`, `d`](#6-insert-append-change-delete-i-a-c-d)
- [7. Substitution: `s`](#7-substitution-s)
- [8. The Letter](#8-the-letter)
- [9. Task 1: Delete Lines 7 to 10](#9-task-1-delete-lines-7-to-10)
- [10. Tasks 2 and 3: Substitute on One Line Only](#10-tasks-2-and-3-substitute-on-one-line-only)
- [11. Tasks 4 and 5: Change Case with `\U` and `\L`](#11-tasks-4-and-5-change-case-with-u-and-l)
- [12. Task 6: Whole Words with `\<` and `\>`](#12-task-6-whole-words-with--and-)
- [13. Tasks 7 and 8: Every Other Line](#13-tasks-7-and-8-every-other-line)
- [14. Task 9: Edit the File in Place with `-i`](#14-task-9-edit-the-file-in-place-with--i)
- [15. Task 10: Number the Poem](#15-task-10-number-the-poem)
- [16. Common Mistakes](#16-common-mistakes)
- [17. Cheat Sheet](#17-cheat-sheet)
- [18. Sources](#18-sources)

---

## 1. What Is Sed

**sed** is the **s**tream **ed**itor. It reads text one line at a time, applies a short list of editing commands to each line, and prints the result. It never opens an editor window and never waits for you: you give it the edits up front, it runs through the whole input, and it is done. That makes it the tool for the same change applied to hundreds of lines or hundreds of files.

Use `sed` when you want to:

- replace text everywhere in a file,
- delete, insert, or replace specific lines,
- print only a range of lines,
- do all of that from a script, with no hands on the keyboard.

Compared with the tools from the earlier labs:

| Tool | Reads | Writes | Typical job |
|---|---|---|---|
| `grep` | lines | the matching lines, unchanged | Find. |
| `awk` | lines split into fields | anything you `print` | Report and calculate on columns. |
| `sed` | lines | the **same lines, edited** | Find and replace; delete or insert lines. |
| `vim` | a file | the file, after you edit it by hand | Interactive editing. |

`sed` has no fields and no arithmetic. If the job is "sum column 3", use `awk`. If the job is "change every `hello` to `world`", use `sed`.

`man sed` is short. The full manual is `info sed`, which the teacher's session opened six times. Press `q` to leave `info`.

[Back to top](#table-of-contents)

---

## 2. How Sed Reads a File

Like AWK, sed runs a loop that you never write. Every pass through the loop is called a **cycle**:

```text
            for every line of the input:
                          │
                          ▼
       ┌──────────────────────────────────────────────┐
       │  1. read one line into the pattern space      │
       │  2. run every command of the script on it,    │
       │     in order, skipping commands whose address │
       │     does not match this line                  │
       │  3. print the pattern space      (unless -n)  │
       │  4. empty the pattern space                   │
       └──────────────────────────────────────────────┘
```

Three words matter:

- The **pattern space** is the buffer that holds the current line while the commands work on it. `s`, `d`, `p`, and all the others act on the pattern space, not on the file.
- **Auto-print** is step 3: at the end of every cycle, sed prints whatever is in the pattern space. This is why `sed '' file` behaves like `cat`.
- `-n` switches auto-print **off**. Then only the lines you print explicitly, with `p`, come out.

Two consequences follow from the loop:

1. `sed` **never changes the input file**. It writes to standard output. To change the file, redirect the output to a new file or use `-i` ([section 14](#14-task-9-edit-the-file-in-place-with--i)).
2. The commands see **one line at a time**. A newline is not in the pattern space, so `s/\n/ /` finds nothing, until you ask sed to join two lines with `N` ([section 15](#15-task-10-number-the-poem)).

[Back to top](#table-of-contents)

---

## 3. Anatomy of a `sed` Command

```bash
sed [options] 'script' input-file
```

The script is a list of commands separated by `;` or by newlines. Each command is an optional **address** followed by a one-letter **command**:

```text
sed -n '7,16p' list.txt
     │   │  │   └── input file
     │   │  └────── command: p = print
     │   └───────── address: lines 7 to 16
     └───────────── option: no auto-print
```

Like an AWK program, the script goes in **single quotes** so that Bash leaves `$`, `&`, `\`, and `*` alone.

`sed --help` writes the usage line as `sed [OPTION]... {script-only-if-no-other-script} [input-file]...`. The script is **always required**; it is only the *position* that is optional, because the script can also arrive through `-e` or `-f`. sed takes the first argument that is not an option as the script **unless** `-e` or `-f` has already supplied one; only then is the first non-option argument a file name. That is why `sed sedinput.txt` fails ([section 5](#5-printing-p-and-)) while `sed -f mojscript.sed sedinput.txt` reads `sedinput.txt` as input.

### Options

| Option | Meaning |
|---|---|
| `-n` | No auto-print. Only `p` (and `=`, `i`, `a`, `c`) produce output. |
| `-e 'script'` | Add a script. Repeatable: `-e 's/a/b/' -e 's/c/d/'`. Needed only when the script is not the first argument. |
| `-f file` | Read the script from a file, one command per line. |
| `-i` | Edit the file **in place**: write the result back into the file. `-i.bak` keeps a copy with the suffix `.bak` first. |
| `-E` | Use extended regular expressions: `(` `)` `+` `?` `|` work without a backslash, as in `grep -E`. |
| `-z` | Treat the whole input as one record separated by NUL bytes, not by newlines. Rarely what you want; see [section 15](#15-task-10-number-the-poem). |

### Addresses

An address picks the lines a command applies to. No address means **every line**.

| Address | Lines selected |
|---|---|
| `3` | Line 3. |
| `$` | The last line. |
| `7,16` | Lines 7 to 16, inclusive. |
| `7,$` | From line 7 to the end. |
| `/regex/` | Every line matching the regular expression. |
| `/start/,/stop/` | From a line matching `start` to the next line matching `stop`, inclusive. |
| `1~2` | Line 1, then every 2nd line: 1, 3, 5, ... (odd lines). GNU extension. |
| `0~2` | Every 2nd line starting from 0: 2, 4, 6, ... (even lines). GNU extension. |
| `11~1` | Line 11 and every line after it. |
| `ADDR!` | Every line **not** selected by `ADDR`: `3!d` deletes everything except line 3. |

### Commands

| Command | Does | Needs `-n` to be useful |
|---|---|---|
| `p` | Print the pattern space. | yes, otherwise lines appear twice |
| `=` | Print the current line number, on its own line. | usually |
| `d` | Delete the pattern space and start the next cycle. Nothing is printed. | no |
| `i text` | Insert `text` on a line **before** the current line. | no |
| `a text` | Append `text` on a line **after** the current line. | no |
| `c text` | Change: replace the whole line with `text`. | no |
| `s/old/new/flags` | Substitute `old` with `new` in the pattern space. | no |
| `n` | Print the pattern space (unless `-n`), then read the **next** line into it. | |
| `N` | Append the next line to the pattern space, with a `\n` between. | |
| `q` | Quit after this line. | no |
| `l` | Print the line unambiguously: tabs as `\t`, `$` at the end. | |
| `{ cmd; cmd }` | Group: apply several commands to the same address. | |

`i`, `a`, and `c` take **the rest of the line** as their text. Everything after `i `, including a `;` and whatever follows it, becomes the inserted text. To put another command after them, use a second `-e` or a newline.

[Back to top](#table-of-contents)

---

## 4. Getting the Sample Files

```bash
find /public/ -name sedinput.txt
find /public/ -name list.txt
```

```text
/public/samples/sedinput.txt
/public/samples/list.txt
```

```bash
mkdir ~/sed
cd ~/sed
cp /public/samples/sedinput.txt .
cp /public/samples/list.txt .
```

As in Lab 6, `cp /public/samples/list.txt` without the final `.` fails with `cp: missing destination file operand`.

The sample `sedinput.txt`, four lines:

```text
hello world
this is a test
hello again, hello
last line of the test
```

The sample `list.txt`, 18 lines. `cat -n` numbers them, which you will need for every address below:

```text
     1	Draha Zuzka.
     2	
     3	Zuzka, ty si najlepsia zena na svete. Zuzka, ja Ta milujem.
     4	Zuzka je najkrajsie stvorenie na svete. Kazdy by chcel byt ako ty,
     5	Zuzka. Jaj Zuzka, Zuzka, krasna si ako ruzicka.
     6	O Zuzka, Zuzka, Zuzka, preco si len Zuzka.
     7	Mozno mi tvojich ust sa odrieknut,
     8	mozno mi ruku nedostat,
     9	mozno mi v dialky zialne utieknut,
    10	mozno mi nemilym ostat,
    11	mozno mi ustam smadom umierat,
    12	mozno mi zialit v samote,
    13	mozno mi zivot v pustach zavierat,
    14	mozno mi nezit v zivote,
    15	mozno mi seba sameho zhubit:
    16	nemozno mi ta nelubit!
    17	
    18	Tvoja Laska.
```

Lines 7 to 16 are the poem. Lines 3 to 6 mention `Zuzka` ten times; line 3 has exactly two.

[Back to top](#table-of-contents)

---

## 5. Printing: `p` and `=`

**Core idea:** auto-print already prints every line. `-n` turns it off, and `p` turns it back on for the lines you choose. `=` prints the line number.

### The Program Comes First

```bash
sed sedinput.txt
```

```text
sed: -e expression #1, char 12: unterminated `s' command
```

Like `awk`, `sed` takes its **first** argument as the script. Here it tried to run `sedinput.txt` as a program: `s` is the substitute command, the next character `e` becomes its delimiter, so sed read `s e dinput.txt e ...` and ran out of text. The file name was never opened.

### The Empty Script

```bash
sed '' sedinput.txt
```

```text
hello world
this is a test
hello again, hello
last line of the test
```

No commands, so each cycle is: read, do nothing, auto-print. The same as `cat`.

```bash
sed -n '' sedinput.txt
```

Prints **nothing**. `-n` removed the only thing that was producing output.

### `p`

```bash
sed -n 'p' sedinput.txt
```

```text
hello world
this is a test
hello again, hello
last line of the test
```

Back to the four lines: `-n` removes auto-print, `p` prints each line once. Without `-n`, `sed 'p'` prints every line **twice**, once from `p` and once from auto-print. That pairing, `-n` plus `p`, is the standard way to print a selection ([section 9](#9-task-1-delete-lines-7-to-10)).

### `=`

```bash
sed -n '=' sedinput.txt
```

```text
1
2
3
4
```

`=` writes the line number followed by a newline, immediately, not into the pattern space.

```bash
sed -n '=;p' sedinput.txt
```

```text
1
hello world
2
this is a test
3
hello again, hello
4
last line of the test
```

Two commands separated by `;`, run in order on every line: first the number, then the line. They land on **separate** lines because `=` always adds its own newline. [Section 15](#15-task-10-number-the-poem) joins them.

[Back to top](#table-of-contents)

---

## 6. Insert, Append, Change, Delete: `i`, `a`, `c`, `d`

**Core idea:** four commands edit whole lines. With no address they act on every line; with an address, on the chosen lines only.

### `i` Inserts Before

```bash
sed 'i vkladam pred riadok' sedinput.txt
```

```text
vkladam pred riadok
hello world
vkladam pred riadok
this is a test
vkladam pred riadok
hello again, hello
vkladam pred riadok
last line of the test
```

The text is printed **before** each line, every cycle. The pattern space itself is untouched and still auto-printed.

The session first wrote these:

```bash
sed -n ' i vkldam' sedinput.txt        # vkldam, four times: -n hides the lines, i still prints
sed 'i vkladam; p' sedinput.txt        # inserts the text "vkladam; p" before every line
```

The second one is the trap from [section 3](#3-anatomy-of-a-sed-command): `i` swallows the rest of the line, so `; p` became part of the text instead of a second command. Likewise `sed 'a;i vkladam'` appends the literal text `;i vkladam`. To combine `i` with another command, put the other command **first** (`sed 'p;i vkladam'`), or give it its own `-e`.

### `a` Appends After

```bash
sed 'a vkladam za riadok' sedinput.txt
```

```text
hello world
vkladam za riadok
this is a test
vkladam za riadok
hello again, hello
vkladam za riadok
last line of the test
vkladam za riadok
```

```bash
sed '3a vkladam za treti riadok' sedinput.txt
```

```text
hello world
this is a test
hello again, hello
vkladam za treti riadok
last line of the test
```

With the address `3`, only the third cycle runs the command.

### `c` Changes

```bash
sed '3c vkladam na miesto tretieho riadka' sedinput.txt
```

```text
hello world
this is a test
vkladam na miesto tretieho riadka
last line of the test
```

Line 3 is replaced in full. With a range, `7,16c text` replaces the **whole range with one line** of text, not each line.

### `d` Deletes

```bash
sed '3d' sedinput.txt
```

```text
hello world
this is a test
last line of the test
```

`d` empties the pattern space and jumps straight to the next cycle. Auto-print has nothing to print, so the line disappears. Any command written **after** `d` in the script never runs for that line.

### Portable Form

`i text` on one line is a GNU shortcut. The form every sed accepts puts the text on the next line after a backslash:

```bash
sed '3i\
vkladam pred treti riadok' sedinput.txt
```

[Back to top](#table-of-contents)

---

## 7. Substitution: `s`

**Core idea:** `s/old/new/` replaces the **first** match of `old` on each line. The `g` flag replaces **all** matches. This single command is the reason most people use sed.

```bash
sed 's/hello/world/' sedinput.txt
```

```text
world world
this is a test
world again, hello
last line of the test
```

Line 3 still ends with `hello`: without a flag, only the first match on each line is replaced.

```bash
sed 's/hello/world/g' sedinput.txt
```

```text
world world
this is a test
world again, world
last line of the test
```

### Anatomy

```text
s/hello/world/g
│ │     │     └── flags
│ │     └──────── replacement
│ └────────────── regular expression to find
└──────────────── the s command
```

| Part | What it does |
|---|---|
| `s` | Substitute. |
| `/` | The delimiter. Any character works: `s#/usr/bin#/opt/bin#` is easier to read when the text contains slashes. The same character must appear three times. |
| `hello` | A **regular expression**, the same kind `grep` uses: `.` `*` `^` `$` `[ ]` and, with a backslash, `\( \)` for groups. |
| `world` | The replacement. Plain text, plus the special `&` and `\1` to `\9` ([section 11](#11-tasks-4-and-5-change-case-with-u-and-l)). |
| `g` | **G**lobal: every match on the line. |

### Flags

| Flag | Meaning |
|---|---|
| none | Replace the first match on each line. |
| `g` | Replace every match on each line. |
| `2`, `3`, ... | Replace only the 2nd, 3rd, ... match. |
| `2g` | Replace the 2nd match **and every match after it**. |
| `i` or `I` | Match without regard to case. GNU extension. |
| `p` | Print the line if a substitution was made. Pair with `-n` to see only changed lines. |
| `w file` | Write the line to `file` if a substitution was made. |

There is **no** `c` flag and **no** `U` flag. The session tried both:

```bash
sed 's/hello/world/gc' sedinput.txt
sed 's/Zuzka/Lucka/Ug' list.txt
```

```text
sed: -e expression #1, char 16: unknown option to `s'
```

Upper-casing is done in the **replacement**, not with a flag; see [section 11](#11-tasks-4-and-5-change-case-with-u-and-l). Interactive confirmation, as `:s///gc` does in vim, does not exist in sed at all.

### Scripts From a File and `-e`

```bash
echo 's/hello/world/g' > mojscript.sed
cat mojscript.sed
```

```text
s/hello/world/g
```

```bash
sed -f mojscript.sed sedinput.txt
```

Same output as `sed 's/hello/world/g'`. The session also ran `sed -e mojscript.sed`, which failed with `unknown command: 'm'`: `-e` takes the script **text**, `-f` takes a **file name**. They can be mixed, and all the pieces run in order on every line:

```bash
sed -f mojscript.sed -e 's/test/fest/g' sedinput.txt
```

```text
world world
this is a fest
world again, world
last line of the fest
```

The same two substitutions written on one command line, in the two equivalent ways:

```bash
sed -e 's/hello/world/g' -e 's/test/fest/g' sedinput.txt
sed 's/hello/world/g;s/test/fest/g' sedinput.txt
```

Redirecting the input, `sed 's/hello/world/' < sedinput.txt`, gives the same result as naming the file. `sed` reads standard input when no file is given, which is what makes it usable at the end of a pipeline.

[Back to top](#table-of-contents)

---

## 8. The Letter

`list.txt` is a letter that Jozko Mrkvicka once wrote to his girlfriend Zuzka. Jozko and Zuzka broke up, Jozko has a new girlfriend, Lucka, and he has decided that the fastest way to a new love letter is a find-and-replace on the old one. The ten tasks below help him, moral objections notwithstanding.

Work on a **copy** of the file. Keep an untouched one next to it for the in-place task:

```bash
cp /public/samples/list.txt .
cp list.txt list.bkp
```

Every task until [section 14](#14-task-9-edit-the-file-in-place-with--i) prints to the terminal and leaves `list.txt` unchanged, so you can run them in any order and as often as you like.

| Task | Goal | Section |
|---|---|---|
| 1 | Delete lines 7 to 10. | [9](#9-task-1-delete-lines-7-to-10) |
| 2 | Replace `Zuzka` with `Lucka` on line 3 only. | [10](#10-tasks-2-and-3-substitute-on-one-line-only) |
| 3 | Replace only the **second** `Zuzka` on line 3. | [10](#10-tasks-2-and-3-substitute-on-one-line-only) |
| 4 | Replace `Zuzka` with `ZUZKA` everywhere. | [11](#11-tasks-4-and-5-change-case-with-u-and-l) |
| 5 | Replace `Zuzka` with `zUZKA` everywhere. | [11](#11-tasks-4-and-5-change-case-with-u-and-l) |
| 6 | Replace the whole word `mozno` (and `Mozno`) with `nemozno`, without touching `nemozno`. | [12](#12-task-6-whole-words-with--and-) |
| 7 | Print the poem without its odd-numbered lines. | [13](#13-tasks-7-and-8-every-other-line) |
| 8 | Print the poem without its even-numbered lines. | [13](#13-tasks-7-and-8-every-other-line) |
| 9 | Replace `Zuzka` with `Lucka` **inside** the backup file. | [14](#14-task-9-edit-the-file-in-place-with--i) |
| 10 | Print the poem with its line numbers, number and text on one line. | [15](#15-task-10-number-the-poem) |

[Back to top](#table-of-contents)

---

## 9. Task 1: Delete Lines 7 to 10

**Core idea:** a range address and one command.

```bash
sed '7,10d' list.txt
```

```text
Draha Zuzka.

Zuzka, ty si najlepsia zena na svete. Zuzka, ja Ta milujem.
Zuzka je najkrajsie stvorenie na svete. Kazdy by chcel byt ako ty,
Zuzka. Jaj Zuzka, Zuzka, krasna si ako ruzicka.
O Zuzka, Zuzka, Zuzka, preco si len Zuzka.
mozno mi ustam smadom umierat,
mozno mi zialit v samote,
mozno mi zivot v pustach zavierat,
mozno mi nezit v zivote,
mozno mi seba sameho zhubit:
nemozno mi ta nelubit!

Tvoja Laska.
```

The first four lines of the poem are gone; everything else auto-prints.

### Three Ways to Look at the Same Range

The session tried several variants on the way here:

```bash
sed -n '7,10' list.txt
```

```text
sed: -e expression #1, char 4: missing command
```

An address on its own is not a command. Something must follow it.

```bash
sed -n '7,10p' list.txt
```

```text
Mozno mi tvojich ust sa odrieknut,
mozno mi ruku nedostat,
mozno mi v dialky zialne utieknut,
mozno mi nemilym ostat,
```

The **complement** of the task: show exactly the lines that `d` will remove. Checking a range with `-n ...p` before deleting it is a good habit.

```bash
sed '7,10p' list.txt
```

Without `-n`: lines 7 to 10 appear **twice** (once from `p`, once from auto-print), the rest once.

```bash
sed -n '1,6p;11~1p' list.txt
```

The same result as `7,10d`, written the long way: print 1 to 6, then print line 11 and every line after it (`11~1` is "from 11, step 1"). `11,$p` would say the same. Deleting what you do not want is usually shorter than printing what you do.

[Back to top](#table-of-contents)

---

## 10. Tasks 2 and 3: Substitute on One Line Only

**Core idea:** an address in front of `s` limits the substitution to those lines. A number flag limits it to one occurrence within the line.

### Task 2: Line 3 Only

```bash
sed '3s/Zuzka/Lucka/g' list.txt
```

```text
Draha Zuzka.

Lucka, ty si najlepsia zena na svete. Lucka, ja Ta milujem.
Zuzka je najkrajsie stvorenie na svete. Kazdy by chcel byt ako ty,
...
```

| Part | What it does |
|---|---|
| `3` | Only line 3 runs the command. Line 1 keeps its `Zuzka`. |
| `s/Zuzka/Lucka/` | The substitution. |
| `g` | Both `Zuzka` on line 3. Without `g`, only the first one changes and the line ends `... Zuzka, ja Ta milujem.` |

A range works the same way: `sed '3,5s/Zuzka/Lucka/g'` changes lines 3, 4, and 5 and leaves line 6 alone.

Two slips from the session:

```bash
sed '3s/Zuzka/Lucka' list.txt        # unterminated `s' command: the third / is missing
sed -n '3s/Zuzka/Lucka/' list.txt    # prints nothing: -n with no p
```

### Task 3: The Second Occurrence Only

```bash
sed '3s/Zuzka/Lucka/2' list.txt
```

```text
Draha Zuzka.

Zuzka, ty si najlepsia zena na svete. Lucka, ja Ta milujem.
Zuzka je najkrajsie stvorenie na svete. Kazdy by chcel byt ako ty,
...
```

The flag `2` means "only the 2nd match on the line". The first `Zuzka` stays. `2g` would mean "the 2nd match and all later ones", which on line 6 turns `O Zuzka, Zuzka, Zuzka, preco si len Zuzka.` into `O Zuzka, Lucka, Lucka, preco si len Lucka.`

[Back to top](#table-of-contents)

---

## 11. Tasks 4 and 5: Change Case with `\U` and `\L`

**Core idea:** the replacement part of `s` is not only plain text. `&` stands for the whole match, `\1` to `\9` for groups marked with `\( \)`, and `\U`, `\L` switch the case of whatever follows. All three are GNU extensions.

| In the replacement | Meaning |
|---|---|
| `&` | The entire text that the regex matched. |
| `\1` … `\9` | The text matched by the 1st … 9th `\( \)` group in the regex. |
| `\U` | Upper-case everything after this point. |
| `\L` | Lower-case everything after this point. |
| `\u`, `\l` | Upper- or lower-case the **next character** only. |
| `\E` | Stop the effect of `\U` or `\L`. |

### Task 4: `ZUZKA`

The direct way, no extensions needed:

```bash
sed 's/Zuzka/ZUZKA/g' list.txt
```

```text
Draha ZUZKA.

ZUZKA, ty si najlepsia zena na svete. ZUZKA, ja Ta milujem.
ZUZKA je najkrajsie stvorenie na svete. Kazdy by chcel byt ako ty,
ZUZKA. Jaj ZUZKA, ZUZKA, krasna si ako ruzicka.
O ZUZKA, ZUZKA, ZUZKA, preco si len ZUZKA.
...
```

Fine for one word. The general way, which works for any match, is `\U` applied to `&`:

```bash
sed 's/Zuzka/\U&/g' list.txt
```

Same output. `&` is the matched text, `Zuzka`; `\U` turns it into `ZUZKA`.

The session got there in six steps, each one instructive:

| Tried | Result | Why |
|---|---|---|
| `s/Zuzka/Lucka/Ug` | `unknown option to 's'` | `U` is not a flag. |
| `s/Zuzka/U/g` | `Draha U.` | The replacement is the literal letter `U`. |
| `s/Zuzka//g` | `Draha .` | Empty replacement: the match is deleted. |
| `s/Zuzka/\U/g` | `Draha .` | `\U` upper-cases what follows it, and nothing follows. Still a deletion. |
| `s/Zuzka/\UZuzka/g` | `Draha ZUZKA.` | Works, but repeats the word; wrong if the regex ever matches something else. |
| `s/Zuzka/\UZu/g` | `Draha ZU.` | The replacement is only `Zu`. |
| `s/Zuzka/\U&/g` | `Draha ZUZKA.` | `&` repeats the match, whatever it was. |

### Task 5: `zUZKA`

The first letter lower, the rest upper. Split the match into two groups and case each one separately:

```bash
sed 's/\(Z\)\(uzka\)/\L\1\U\2/g' list.txt
```

```text
Draha zUZKA.

zUZKA, ty si najlepsia zena na svete. zUZKA, ja Ta milujem.
zUZKA je najkrajsie stvorenie na svete. Kazdy by chcel byt ako ty,
zUZKA. Jaj zUZKA, zUZKA, krasna si ako ruzicka.
O zUZKA, zUZKA, zUZKA, preco si len zUZKA.
...
```

| Part | What it does |
|---|---|
| `\(Z\)` | Group 1: the letter `Z`. |
| `\(uzka\)` | Group 2: `uzka`. |
| `\L\1` | Group 1 in lower case: `z`. |
| `\U\2` | Group 2 in upper case: `UZKA`. |

Move the boundary between the groups and the case boundary moves with it: `\(Zu\)\(zka\)` gives `zuZKA`, `\(Zuz\)\(ka\)` gives `zuzKA`. With `-E` the backslashes before the parentheses go away: `sed -E 's/(Z)(uzka)/\L\1\U\2/g'`.

The session's `s/\(Z\)\(uzka\)/\U\/g` ended in `unterminated 's' command`: `\/` is an **escaped slash**, so sed never saw the closing delimiter. The shorter `\l&` does the same job as the groups here, since only the first letter has to go down: `sed 's/Zuzka/\U&/g; s/ZUZKA/\l&/g'`.

[Back to top](#table-of-contents)

---

## 12. Task 6: Whole Words with `\<` and `\>`

**Core idea:** a regex matches anywhere in a line, including inside a longer word. `\<` and `\>` anchor it to the start and end of a word.

The naive attempt:

```bash
sed 's/[Mm]ozno/nemozno/g' list.txt
```

```text
...
nemozno mi seba sameho zhubit:
nenemozno mi ta nelubit!
...
```

`[Mm]ozno` matches `Mozno`, `mozno`, and also the `mozno` **inside** `nemozno` on line 16, which becomes `nenemozno`.

```bash
sed 's/\<[Mm]ozno\>/nemozno/g' list.txt
```

```text
...
nemozno mi tvojich ust sa odrieknut,
nemozno mi ruku nedostat,
nemozno mi v dialky zialne utieknut,
nemozno mi nemilym ostat,
nemozno mi ustam smadom umierat,
nemozno mi zialit v samote,
nemozno mi zivot v pustach zavierat,
nemozno mi nezit v zivote,
nemozno mi seba sameho zhubit:
nemozno mi ta nelubit!
...
```

| Part | What it does |
|---|---|
| `[Mm]` | A character class: `M` or `m`. Line 7 starts with a capital. |
| `\<` | Matches the empty position at the **start of a word**: before a letter that follows a space, punctuation, or the line start. |
| `\>` | The **end of a word**. |
| `\<[Mm]ozno\>` | `mozno` only when it is a complete word. Inside `nemozno` there is no word start before the `m`, so it is skipped. |

`\b` is the same as both: a word boundary at either end. `grep -w` is the equivalent for searching.

[Back to top](#table-of-contents)

---

## 13. Tasks 7 and 8: Every Other Line

**Core idea:** two tools skip lines. `n` throws away the current line and reads the next one, so putting it before or after `p` picks even or odd lines. The GNU address `first~step` says the same thing directly.

The poem is lines 7 to 16. Odd-numbered poem lines are 7, 9, 11, 13, 15; even-numbered are 8, 10, 12, 14, 16.

### Task 7: Keep the Even Lines

```bash
sed -n 'n;7,16p' list.txt
```

```text
mozno mi ruku nedostat,
mozno mi nemilym ostat,
mozno mi zialit v samote,
mozno mi nezit v zivote,
nemozno mi ta nelubit!
```

| Step | Line in pattern space | What happens |
|---|---|---|
| cycle 1 | 1 | `n`: discard line 1 (no auto-print under `-n`), read line 2. `7,16p`: 2 is outside the range, no print. |
| cycle 2 | 3 | `n`: read line 4. Not in range. |
| cycle 3 | 5 | `n`: read line 6. Not in range. |
| cycle 4 | 7 | `n`: read line 8. **In range: print.** |
| cycle 5 | 9 | `n`: read line 10. Print. |
| ... | | and so on: `p` only ever sees even lines. |

### Task 8: Keep the Odd Lines

```bash
sed -n '7,16p;n' list.txt
```

```text
Mozno mi tvojich ust sa odrieknut,
mozno mi v dialky zialne utieknut,
mozno mi ustam smadom umierat,
mozno mi zivot v pustach zavierat,
mozno mi seba sameho zhubit:
```

Same two commands, swapped. Now `p` runs on the line sed read at the **start** of the cycle (1, 3, 5, 7, ...), and `n` skips the following even line.

### With `first~step`

```bash
sed -n '1~2d;7,16p' list.txt     # delete odd lines first, then print 7-16: the even lines
sed -n '0~2d;7,16p' list.txt     # delete even lines first, then print 7-16: the odd lines
```

Same outputs as Tasks 7 and 8. `1~2` is lines 1, 3, 5, ...; `0~2` is lines 2, 4, 6, .... `d` ends the cycle, so the deleted lines never reach `p`.

The session reached `1~2d;6,16p` on the way, which also prints line 6, `O Zuzka, ...`, because 6 is even and in the range. Check which end of a range is in or out before you trust the output.

### Why `n` Behaves Differently Without `-n`

```bash
sed 'p;d' list.txt     # every line once: p prints it, d stops auto-print
sed -n 'p;n' list.txt  # odd lines
sed -n 'n;p' list.txt  # even lines
```

Without `-n`, `n` **prints** the current line before fetching the next one, so `sed 'n;d'` prints the odd lines and `sed 'n;p'` prints odd lines once and even lines twice. Always pair `n` with `-n` when you are selecting lines.

[Back to top](#table-of-contents)

---

## 14. Task 9: Edit the File in Place with `-i`

**Core idea:** `-i` makes sed write its output back into the input file instead of to the terminal. The change is permanent, so do it on the copy.

```bash
sed -i 's/Zuzka/Lucka/g' list.bkp
cat list.bkp
```

```text
Draha Lucka.

Lucka, ty si najlepsia zena na svete. Lucka, ja Ta milujem.
...
```

Nothing is printed by the `sed` command itself; the result is in the file. `list.txt` is untouched.

The session ran `sed -i 's/Zuzka/Lucka/g' list.txt` directly, then had to `cp /public/samples/list.txt .` again to get `Zuzka` back for the next task. Two safer habits:

```bash
sed -i.orig 's/Zuzka/Lucka/g' list.bkp     # list.bkp is edited, list.bkp.orig keeps the original
sed 's/Zuzka/Lucka/g' list.txt > list2.txt  # no -i at all: write to a new file
```

Do **not** write `sed 's/a/b/' list.txt > list.txt`: Bash empties `list.txt` for the redirection **before** sed starts reading it, and the file ends up empty.

`-i` is a GNU extension. BSD sed on macOS requires a suffix argument: `sed -i '' 's/a/b/' file` for no backup.

[Back to top](#table-of-contents)

---

## 15. Task 10: Number the Poem

**Core idea:** `=` prints a number on its own line. To put the number and the text on one line, sed has to see both at once: `N` appends the next input line to the pattern space, and then `s/\n/ /` can replace the newline between them.

### Step 1: Numbers and Lines

```bash
sed -n '7,16{=;p}' list.txt
```

```text
7
Mozno mi tvojich ust sa odrieknut,
8
mozno mi ruku nedostat,
9
mozno mi v dialky zialne utieknut,
...
16
nemozno mi ta nelubit!
```

| Part | What it does |
|---|---|
| `7,16{ ... }` | Braces group commands under **one** address. Both `=` and `p` run only for lines 7 to 16. |
| `=;p` | Number, then line. |

The session first wrote `sed -n '=;7,16p'`, where the address is only on `p`. Then `=` runs on **every** line and the output starts with `1` to `6` on their own and ends with `17` and `18`. The braces fix that. (`sed -n '7,16pc'` and `'7,16p;c'` were errors on the way: `pc` is "extra characters after command", and `c` with no text is "expected \ after a, c or i".)

### Step 2: Join Each Pair

The numbers and the lines are still separate output lines. Pipe them into a second `sed`:

```bash
sed -n '7,16{=;p}' list.txt | sed 'N;s/\n/ /'
```

```text
7 Mozno mi tvojich ust sa odrieknut,
8 mozno mi ruku nedostat,
9 mozno mi v dialky zialne utieknut,
10 mozno mi nemilym ostat,
11 mozno mi ustam smadom umierat,
12 mozno mi zialit v samote,
13 mozno mi zivot v pustach zavierat,
14 mozno mi nezit v zivote,
15 mozno mi seba sameho zhubit:
16 nemozno mi ta nelubit!
```

| Part | What it does |
|---|---|
| `N` | Read the **next** line and append it to the pattern space, separated by `\n`. The pattern space now holds `7\nMozno mi ...`. |
| `s/\n/ /` | Replace that newline with a space. |
| auto-print | Print the joined line. The next cycle starts with the next number. |

Replace the space with `\t` for a tab-separated listing, as `cat -n` does.

### Why the Obvious Attempt Does Nothing

```bash
sed -n '=;7,16p' list.txt | sed 's/\n/ /g'
```

Output unchanged. The second sed reads one line per cycle, and the newline that ends a line is **not** part of the pattern space. There is no `\n` to find. `N` is what puts one there.

### The Session's Route

```bash
sed -n '=;7,16p' list.txt | sed 'N;s/\n/ /g' | sed -n '4,13p'
```

Same final output, reached in three stages: number every line and print only 7 to 16, join pairs (so `1`–`6` become `1 2`, `3 4`, `5 6`, and `17`–`18` become `17 18`), then keep output lines 4 to 13. It works, but the `4,13` depends on exactly how many pairs the leading numbers form; `4,12` was tried first and lost the last poem line. The `{=;p}` form needs no third stage.

Two detours worth knowing about:

- `sed -nz '7,16{=;p}'` printed **nothing**. `-z` makes the whole file **one** record (records end at NUL, and there is none), so there is no line 7.
- A range can also be given by content: `sed -n '/Mozno/,/nemozno/{=;p}' list.txt` numbers the poem without knowing it is lines 7 to 16.

[Back to top](#table-of-contents)

---

## 16. Common Mistakes

Every one of these appeared in the recorded session.

| Written | Problem | Fix |
|---|---|---|
| `sed sedinput.txt` | The first argument is the script. `sedinput.txt` is parsed as `s` with delimiter `e`. | `sed '' sedinput.txt` |
| `sed -n 'p'` forgotten, or `sed 'p'` | `-n` without `p` prints nothing; `p` without `-n` prints everything twice. | Use them together. |
| `sed -n '7,10' file` | `missing command`: an address needs a command. | `7,10p` or `7,10d` |
| `sed '3s/Zuzka/Lucka' file` | `unterminated 's' command`: the third delimiter is missing. | `3s/Zuzka/Lucka/` |
| `s/hello/world/gc`, `s/Zuzka/Lucka/Ug` | `unknown option to 's'`: there is no `c` or `U` flag. | Case goes in the replacement: `\U&`. |
| `s/Zuzka/\U/g` | `\U` with nothing after it: the match is deleted. | `\U&` |
| `s/\(Z\)\(uzka\)/\U\/g` | `\/` is an escaped slash; the command never ends. | `\U&` or `\L\1\U\2` |
| `sed 'i vkladam; p'` | `i` takes the rest of the line; `; p` is inserted text. | `sed 'p;i vkladam'`, or two `-e`. |
| `s/[Mm]ozno/nemozno/g` | Also matches inside `nemozno` → `nenemozno`. | `\<[Mm]ozno\>` |
| `sed -e mojscript.sed` | `-e` wants script text, not a file. | `-f mojscript.sed` |
| `sed -i ... list.txt` on the original | The source file is overwritten. | Work on a copy, or use `-i.orig`. |
| `sed -n '=;7,16p'` for numbering | `=` runs on every line. | `7,16{=;p}` |
| `sed 's/\n/ /g'` | No newline inside the pattern space. | `N;s/\n/ /` |
| `sed -nz '7,16{=;p}'` | `-z` makes the file one record. | Drop `-z`. |
| `1~2d;6,16p` | Range includes line 6, which is not part of the poem. | `7,16` |
| `sed -n '7,16pc'` | Two commands need a `;` between them. | `7,16{p;c\ text}`, or drop the `c`. |

[Back to top](#table-of-contents)

---

## 17. Cheat Sheet

```bash
sed '' f                         # every line (like cat)
sed -n '7,16p' f                 # print lines 7-16
sed -n '$p' f                    # last line
sed -n '/regex/p' f              # lines matching (like grep)
sed '/regex/d' f                 # delete matching lines (like grep -v)
sed '/^$/d' f                    # delete empty lines
sed '7,10d' f                    # delete lines 7-10
sed '3d' f                       # delete line 3
sed -n '=' f                     # line numbers only
sed -n '7,16{=;p}' f | sed 'N;s/\n/\t/'   # numbered lines 7-16
sed 'i text' f                   # insert before every line
sed '3a text' f                  # append after line 3
sed '3c text' f                  # replace line 3
sed 's/old/new/' f               # first match per line
sed 's/old/new/g' f              # every match
sed 's/old/new/2' f              # second match only
sed '3s/old/new/g' f             # on line 3 only
sed '3,5s/old/new/g' f           # on lines 3-5
sed 's/old/\U&/g' f              # match in upper case
sed 's/\(a\)\(b\)/\L\1\U\2/g' f  # group 1 lower, group 2 upper
sed -E 's/(a)(b)/\2\1/' f        # swap groups, extended regex
sed 's/\<word\>/new/g' f         # whole words only
sed -n 'n;p' f                   # even lines
sed -n 'p;n' f                   # odd lines
sed -n '0~2p' f                  # even lines (GNU)
sed -n '1~2p' f                  # odd lines (GNU)
sed -e 's/a/b/' -e 's/c/d/' f    # two scripts
sed 's/a/b/;s/c/d/' f            # same, one script
sed -f script.sed f              # script from a file
sed -i.bak 's/a/b/g' f           # edit in place, keep f.bak
sed '2q' f                       # first two lines (like head -2)
```

Remember: `-n` + `p` to select; `d` ends the cycle; `i`/`a`/`c` eat the rest of the line; `&` is the match; `N` is the only way to get a `\n` into the pattern space.

[Back to top](#table-of-contents)

---

## 18. Sources

- [GNU sed manual: Overview](https://www.gnu.org/software/sed/manual/html_node/Overview.html): what a stream editor is.
- [GNU sed manual: Execution Cycle](https://www.gnu.org/software/sed/manual/html_node/Execution-Cycle.html): pattern space, auto-print, and the cycle.
- [GNU sed manual: Command-Line Options](https://www.gnu.org/software/sed/manual/html_node/Command_002dLine-Options.html): `-n`, `-e`, `-f`, `-i`, `-E`, `-z`.
- [GNU sed manual: Addresses](https://www.gnu.org/software/sed/manual/html_node/sed-addresses.html): line numbers, `$`, ranges, `/regex/`, and `first~step`.
- [GNU sed manual: Common Commands](https://www.gnu.org/software/sed/manual/html_node/Common-Commands.html): `p`, `d`, `=`, `q`, `n`, `{ }`.
- [GNU sed manual: Other Commands](https://www.gnu.org/software/sed/manual/html_node/Other-Commands.html): `i`, `a`, `c`, `l`.
- [GNU sed manual: The "s" Command](https://www.gnu.org/software/sed/manual/html_node/The-_0022s_0022-Command.html): flags, `&`, `\1`, `\U`, `\L`, `\u`, `\l`, `\E`.
- [GNU sed manual: Multiline techniques](https://www.gnu.org/software/sed/manual/html_node/Multiline-techniques.html): `N` and joining lines.
- [GNU sed manual: Regexp Extensions](https://www.gnu.org/software/sed/manual/html_node/regexp-extensions.html): `\<`, `\>`, `\b`.
- [GNU sed manual: Reporting Bugs](https://www.gnu.org/software/sed/manual/html_node/Reporting-Bugs.html): the "N on the last line" behaviour and other portability notes.
- [POSIX sed](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sed.html): the standard subset that every sed implements.
- [sed(1), FreeBSD](https://man.freebsd.org/cgi/man.cgi?sed(1)): the BSD sed shipped with macOS, and why `-i` needs an argument there.
- [GNU Bash: Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html): why `cmd file > file` empties the file first.

[Back to top](#table-of-contents)
