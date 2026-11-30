# Lab 8: Mixed Signals

We send signals to running scripts and watch how each script reacts. Then we build eight small C programs and see how processes and threads are created, what they share, and how semaphores keep them in order.

- Sections 1 to 5 use three Bash scripts: `nekoncim.sh`, `losovac.sh`, and `vyberac.sh`.
- Section 6 has three practice tasks on those scripts.
- Sections 7 to 17 use eight C programs, `1.c` to `8.c`, a `Makefile`, and the helper files `os_base.h` and `os_base.c`.
- Process IDs, random numbers, and the order of some lines will be different on every run. We explain why each time it happens.
- The sample outputs come from a test user named `student`.

---

## Table of Contents

- [1. Signals in One Page](#1-signals-in-one-page)
- [2. Getting the Sample Files](#2-getting-the-sample-files)
- [3. Script 1: A Script That Refuses to Stop (`nekoncim.sh`)](#3-script-1-a-script-that-refuses-to-stop-nekoncimsh)
- [4. Script 2: A Number on Request (`losovac.sh`)](#4-script-2-a-number-on-request-losovacsh)
- [5. Script 3: One Script Signals Another (`vyberac.sh`)](#5-script-3-one-script-signals-another-vyberacsh)
- [6. Practice Tasks: A PID File and Cleanup](#6-practice-tasks-a-pid-file-and-cleanup)
- [7. Building the Programs with `make`](#7-building-the-programs-with-make)
- [8. Seeing Processes and Threads with `ps`](#8-seeing-processes-and-threads-with-ps)
- [9. Program 1: One Process Becomes Two (`1.c`)](#9-program-1-one-process-becomes-two-1c)
- [10. Program 2: One Process, Two Threads (`2.c`)](#10-program-2-one-process-two-threads-2c)
- [11. Program 3: Many Child Processes (`3.c`)](#11-program-3-many-child-processes-3c)
- [12. Program 4: Many Threads, One Shared Variable (`4.c`)](#12-program-4-many-threads-one-shared-variable-4c)
- [13. Semaphores and the Helper Library (`os_base.h`, `os_base.c`)](#13-semaphores-and-the-helper-library-os_baseh-os_basec)
- [14. Program 5: A Semaphore as a Guard (`5.c`)](#14-program-5-a-semaphore-as-a-guard-5c)
- [15. Program 6: Threads in a Fixed Order (`6.c`)](#15-program-6-threads-in-a-fixed-order-6c)
- [16. Program 7: A Semaphore Between Two Processes (`7.c`)](#16-program-7-a-semaphore-between-two-processes-7c)
- [17. Program 8: Our Own `printf` (`8.c`)](#17-program-8-our-own-printf-8c)
- [18. Common Mistakes](#18-common-mistakes)
- [19. Cheat Sheet](#19-cheat-sheet)
- [20. Sources](#20-sources)

---

<!--
STRUCTURE DRAFT. Every "Planned" block below is a placeholder and will be replaced by the real text.

Every script and program section will have the same parts, in this order:
  1. Core idea       one sentence: why this example exists
  2. The code        the complete file
  3. Run it          the commands we type and the output we get
  4. Anatomy         a table: each part of the code and what it does
  5. Experiments     we change one thing, run again, and explain the difference
  6. What we learned two or three short points
-->

## 1. Signals in One Page

A **signal** is a short message that Linux delivers to a running process. The message has no text. It is only a number, and every number has a name: for example, number `2` is called `SIGINT`.

A signal can come from three places:

- **From the keyboard.** When we press Ctrl+C, the terminal sends `SIGINT` to the program that is running in the foreground.
- **From another process.** The command `kill` sends a signal to the process we choose. We can send signals only to our own processes.
- **From Linux itself.** For example, Linux sends `SIGSEGV` to a program that tries to use memory it does not own. We meet this signal in [section 11](#11-program-3-many-child-processes-3c).

The name `kill` is a little misleading. The command can send **any** signal, and many signals do not end a process at all.

### What a Process Can Do with a Signal

When a signal arrives, one of three things happens:

| Reaction | What it means |
|---|---|
| **Default action** | The process has no plan for this signal, so Linux does the standard thing. For most signals, the standard thing is to end the process. |
| **Catch** | The process has prepared its own code for this signal. The signal arrives, that code runs, and then the process continues. In Bash we prepare such code with `trap`. |
| **Ignore** | The process has asked Linux to throw this signal away. Nothing happens. |

Two signals are an exception: `SIGKILL` and `SIGSTOP` **cannot be caught and cannot be ignored**. This is on purpose. There must always be a way to end or to pause a process, even when the process does not cooperate.

### The Signals We Use

| Name | Number | Default action | How we send it |
|---|---|---|---|
| `SIGINT` | 2 | End the process. | Ctrl+C |
| `SIGQUIT` | 3 | End the process. Linux may also save a copy of its memory, called a *core dump*. | Ctrl+\ |
| `SIGKILL` | 9 | End the process. Cannot be caught or ignored. | `kill -9` |
| `SIGUSR1` | 10 | End the process. | Only with `kill`. This signal has no fixed meaning, so every program can decide what to do with it. |
| `SIGTERM` | 15 | End the process. | `kill` with no signal name |
| `SIGCONT` | 18 | Continue a stopped process. | `bg`, `fg`, or `kill -CONT` |
| `SIGSTOP` | 19 | Stop the process. Cannot be caught or ignored. | `kill -STOP` |
| `SIGTSTP` | 20 | Stop the process. | Ctrl+Z |

Two words in this table need care:

- **Stop** means **pause**. A stopped process still exists and keeps its memory. It only gets no CPU time until `SIGCONT` arrives.
- **End** means that the process is gone.

The numbers are correct for Linux on our server. On other systems some numbers are different: `SIGUSR1` is 30 on macOS. The names are the same everywhere, so we prefer names.

### Where to Look Things Up

```bash
trap -l            # every signal name with its number
help trap          # how Bash catches signals
help kill          # how Bash sends signals
man 7 signal       # the full description; press q to leave
```

The first lines of `trap -l`:

```text
 1) SIGHUP	 2) SIGINT	 3) SIGQUIT	 4) SIGILL	 5) SIGTRAP
 6) SIGABRT	 7) SIGBUS	 8) SIGFPE	 9) SIGKILL	10) SIGUSR1
11) SIGSEGV	12) SIGUSR2	13) SIGPIPE	14) SIGALRM	15) SIGTERM
16) SIGSTKFLT	17) SIGCHLD	18) SIGCONT	19) SIGSTOP	20) SIGTSTP
...
```

One sentence from `man 7 signal` is worth remembering:

```text
The signals SIGKILL and SIGSTOP cannot be caught, blocked, or ignored.
```

### Sending a Signal with `kill`

```text
kill -USR1 2693
     │     └── who gets the signal: a PID, or a job number such as %1
     └──────── which signal; without this part, kill sends SIGTERM
```

We can write the signal in four ways. These four lines do exactly the same thing:

```bash
kill -USR1 2693        # short name
kill -SIGUSR1 2693     # full name
kill -s USR1 2693      # name after -s
kill -10 2693          # number
```

`kill -l` translates between names and numbers: `kill -l 10` prints `USR1`, and `kill -l USR1` prints `10`.

### Two Variables We Need: `$$` and `$!`

To send a signal, we must know the PID of the process. Bash keeps the two most useful PIDs in variables:

| Variable | Holds |
|---|---|
| `$$` | The PID of the shell we are typing in. Inside a script, it is the PID of that script. |
| `$!` | The PID of the last command that we started in the background with `&`. |

### Try It: Default Actions

The command `sleep 300` waits for 300 seconds and does not catch any signal. So it shows us the default action of every signal we send to it.

```bash
echo $$
sleep 300 &
echo $!
kill -USR1 $!
```

```text
2692
[1] 2693
2693
```

- `2692` is the PID of our shell.
- `[1] 2693` comes from Bash: the new background job has job number 1 and PID 2693.
- `echo $!` prints the same PID, 2693. So `kill -USR1 $!` sends the signal to our `sleep`.

After `kill`, nothing seems to happen. We press Enter one more time:

```text
[1]+  User defined signal 1   sleep 300
```

Bash tells us about a finished background job only when it prints the next prompt. That is why we needed the extra Enter. The text names the signal that ended the job. So the default action of `SIGUSR1` is to **end** the process, although its name sounds harmless. In [section 4](#4-script-2-a-number-on-request-losovacsh) a script catches this signal and does something useful with it.

We repeat the same steps with other signals. Each time, Bash reports a different reason:

| We send | Bash reports |
|---|---|
| `kill -USR1 $!` | `User defined signal 1` |
| `kill $!` or `kill -s TERM $!` | `Terminated` |
| `kill -9 $!` | `Killed` |
| Ctrl+C, while `sleep 300` runs in the foreground | `^C` |
| Ctrl+\, while `sleep 300` runs in the foreground | `^\Quit (core dumped)` |

The last two signals in our table do not end a process. They pause it and continue it:

```bash
sleep 300 &
kill -STOP $!
jobs
kill -CONT $!
jobs
kill %1
```

```text
[1] 2696
[1]+  Stopped                 sleep 300
[1]+  Running                 sleep 300 &
```

The first `jobs` shows `Stopped`: the process is paused, but it still exists. After `SIGCONT`, the second `jobs` shows `Running` again. The last line, `kill %1`, ends the job, so that nothing stays behind.

A signal also leaves a mark in the exit status. When a signal ends a foreground command, `echo $?` prints **128 plus the signal number**: `130` after Ctrl+C (128 + 2) and `131` after Ctrl+\ (128 + 3).

[Back to top](#table-of-contents)

---

## 2. Getting the Sample Files

All examples are in two directories on the server. We copy both into a new directory in our home, so that we can change the files freely:

```bash
mkdir ~/lab8
cd ~/lab8
cp -r /public/priklady/signaly /public/priklady/procesy .
ls
```

```text
procesy  signaly
```

`cp -r` copies a directory with everything inside it. The dot at the end means "into the current directory".

### The Files

```bash
ls -l signaly
```

```text
total 5
-rw-r--r-- 1 student student  406 Nov 30 21:39 enh_losovac.sh
drwxr-xr-x 2 student student   12 Nov 30 21:39 examples
-rw-r--r-- 1 student student  338 Nov 30 21:39 losovac.sh
-rw-r--r-- 1 student student  148 Nov 30 21:39 nekoncim.sh
-rw-r--r-- 1 student student  208 Nov 30 21:39 s.c
-rw-r--r-- 1 student student 2247 Nov 30 21:39 signaly.txt
-rw-r--r-- 1 student student  154 Nov 30 21:39 test.sh
-rw-r--r-- 1 student student  309 Nov 30 21:39 vyberac.sh
-rw-r--r-- 1 student student   52 Nov 30 21:39 y.sh
```

```bash
ls -l procesy
```

```text
total 16
-rw-r--r-- 1 student student  598 Nov 30 21:39 1.c
-rw-r--r-- 1 student student  624 Nov 30 21:39 2.c
-rw-r--r-- 1 student student  715 Nov 30 21:39 3.c
-rw-r--r-- 1 student student  934 Nov 30 21:39 4.c
-rw-r--r-- 1 student student  922 Nov 30 21:39 5.c
-rw-r--r-- 1 student student 1854 Nov 30 21:39 6.c
-rw-r--r-- 1 student student  779 Nov 30 21:39 7.c
-rw-r--r-- 1 student student 3296 Nov 30 21:39 8.c
-rw-r--r-- 1 student student  225 Nov 30 21:39 Makefile
-rw-r--r-- 1 student student 2342 Nov 30 21:39 os_base.c
-rw-r--r-- 1 student student 1156 Nov 30 21:39 os_base.h
```

The directory `signaly` holds more files than we need. We use only the three scripts in this table. The file names are Slovak, so the table also gives their meaning:

| File | Directory | What it shows | Section |
|---|---|---|---|
| `nekoncim.sh` ("I am not ending") | `signaly` | A script that catches Ctrl+C. | [3](#3-script-1-a-script-that-refuses-to-stop-nekoncimsh) |
| `losovac.sh` ("the one who draws a number") | `signaly` | A script that prints a random number when a signal arrives. | [4](#4-script-2-a-number-on-request-losovacsh) |
| `vyberac.sh` ("the one who picks") | `signaly` | A script that starts `losovac.sh` and sends it signals. | [5](#5-script-3-one-script-signals-another-vyberacsh) |
| `Makefile` | `procesy` | The instructions that build all C programs. | [7](#7-building-the-programs-with-make) |
| `1.c` | `procesy` | One process creates a second process. | [9](#9-program-1-one-process-becomes-two-1c) |
| `2.c` | `procesy` | One process creates a second thread. | [10](#10-program-2-one-process-two-threads-2c) |
| `3.c` | `procesy` | One process creates many processes. | [11](#11-program-3-many-child-processes-3c) |
| `4.c` | `procesy` | One process creates many threads. | [12](#12-program-4-many-threads-one-shared-variable-4c) |
| `os_base.h`, `os_base.c` | `procesy` | Helper code that programs 5, 6, and 8 use. | [13](#13-semaphores-and-the-helper-library-os_baseh-os_basec) |
| `5.c` | `procesy` | A semaphore lets one thread in at a time. | [14](#14-program-5-a-semaphore-as-a-guard-5c) |
| `6.c` | `procesy` | Semaphores put threads in a fixed order. | [15](#15-program-6-threads-in-a-fixed-order-6c) |
| `7.c` | `procesy` | Two processes use one semaphore. | [16](#16-program-7-a-semaphore-between-two-processes-7c) |
| `8.c` | `procesy` | A `printf` function that we write ourselves. | [17](#17-program-8-our-own-printf-8c) |

### Make the Scripts Executable

We try to start the first script:

```bash
cd ~/lab8/signaly
./nekoncim.sh
```

```text
bash: ./nekoncim.sh: Permission denied
```

The listing above explains the error. Every script has the permissions `-rw-r--r--`, with no `x`, so Linux refuses to run the file. We add the execute permission to the three scripts and check the result:

```bash
chmod +x nekoncim.sh losovac.sh vyberac.sh
ls -l nekoncim.sh losovac.sh vyberac.sh
```

```text
-rwxr-xr-x 1 student student 338 Nov 30 21:39 losovac.sh
-rwxr-xr-x 1 student student 148 Nov 30 21:39 nekoncim.sh
-rwxr-xr-x 1 student student 309 Nov 30 21:39 vyberac.sh
```

There is a second way to start a script: `bash nekoncim.sh`. It needs no execute permission, because we start `bash` and `bash` only reads the file. For `losovac.sh` this second way is not enough. The script `vyberac.sh` starts it as `./losovac.sh`, so the file itself must be executable.

### One Terminal or Two

All three scripts run in a loop that never ends. This gives us a practical problem. While a script runs in the foreground, the terminal is busy, and we have no prompt where we could type `kill`. There are two ways to solve it.

**Way 1: a second terminal.** We open a second connection to the server in a new window. The script runs in the first window, and we type `kill` in the second one. The command `tty` prints the name of the terminal, so we can tell the two windows apart:

```bash
tty
```

```text
/dev/pts/1
```

The other window prints a different name, for example `/dev/pts/0`.

**Way 2: one terminal and background jobs.** We move the script to the background, and the prompt comes back. These are the tools:

| We type | What happens |
|---|---|
| `command &` | The command starts in the background. We get the prompt back at once. |
| Ctrl+Z | The foreground command is stopped (paused). We get the prompt back. |
| `bg` | The stopped command continues in the background. |
| `fg` | The command comes back to the foreground. Now Ctrl+C and Ctrl+Z reach it again. |
| `jobs` | Lists the background and stopped commands of this terminal. `jobs -l` adds their PIDs. |

We try the whole circle once with `sleep 300`:

```bash
sleep 300
```

We press Ctrl+Z:

```text
^Z
[1]+  Stopped                 sleep 300
```

```bash
bg
jobs
```

```text
[1]+ sleep 300 &
[1]+  Running                 sleep 300 &
```

```bash
fg
```

```text
sleep 300
```

Now `sleep 300` is in the foreground again. We press Ctrl+C to end it, and `jobs` prints nothing.

Both ways work for every example. With one terminal, there is one thing to expect: a background script still writes to the same screen. Its output can appear in the middle of the command that we are typing. This looks untidy, but our command is not damaged. We finish typing and press Enter.

### Clean Up Before the Next Example

Our scripts never end by themselves, and some of them start other processes. So before we go to the next example, we check that nothing is left. First we start two jobs, so that there is something to find:

```bash
sleep 300 &
sleep 400 &
jobs -l
ps
```

```text
[1] 2724
[2] 2725
[1]-  2724 Running                 sleep 300 &
[2]+  2725 Running                 sleep 400 &
    PID TTY          TIME CMD
   2713 pts/1    00:00:00 bash
   2724 pts/1    00:00:00 sleep
   2725 pts/1    00:00:00 sleep
   2726 pts/1    00:00:00 ps
```

`jobs -l` shows the jobs of this terminal with their PIDs. `ps` shows every process of this terminal. We end the first job with the default `SIGTERM` and the second one with `SIGKILL`, and then we look again:

```bash
kill %1
kill -9 %2
jobs
ps
```

```text
[1]-  Terminated              sleep 300
[2]+  Killed                  sleep 400
    PID TTY          TIME CMD
   2713 pts/1    00:00:00 bash
   2727 pts/1    00:00:00 ps
```

The terminal is clean when `jobs` prints nothing and `ps` shows only `bash` and `ps` itself.

`ps` shows one terminal only. To see our processes from **all** terminals, we add our user name:

```bash
ps -u $USER
```

```text
    PID TTY          TIME CMD
     32 ?        00:00:01 sshd
     33 pts/0    00:00:00 bash
   2710 ?        00:00:00 sshd
   2713 pts/1    00:00:00 bash
   2728 pts/1    00:00:00 ps
```

Here we see both terminals, `pts/0` and `pts/1`, each with its own `bash`. The two `sshd` lines are our two connections to the server. We will need `ps -u $USER` when a process stays alive after its script has ended.

[Back to top](#table-of-contents)

---

## 3. Script 1: A Script That Refuses to Stop (`nekoncim.sh`)

> **Planned.** Question: what happens when a script catches Ctrl+C?
>
> - Run it and press Ctrl+C: the script prints `Ja nekoncim!` and continues. `trap` replaced the default action.
> - Press Ctrl+Z: the script stops, because it does not catch `SIGTSTP`. Check with `jobs`, continue with `bg` and `fg`.
> - Send `SIGINT` with `kill -INT PID` instead of Ctrl+C: the answer comes late. We explain why: Bash runs the handler only after `sleep 3` finishes, and Ctrl+C also reaches `sleep`.
> - `kill %1` sends `SIGTERM`, which the script does not catch, so it ends.
> - `kill -9` always works.
> - Experiment: add a second `trap` for `SIGTERM`, then try to trap `SIGKILL`.

[Back to top](#table-of-contents)

---

## 4. Script 2: A Number on Request (`losovac.sh`)

> **Planned.** Question: how can a script sleep and still answer a signal immediately?
>
> - `$RANDOM` and the arithmetic `$(($RANDOM%10+1))`.
> - Run it in the foreground: it waits, and we cannot type. Move it to the background and send `SIGUSR1` three ways.
> - Why the loop is `sleep infinity &` followed by `wait`, and not a simple `sleep`: `wait` returns as soon as a caught signal arrives.
> - Look with `ps`: the script has a child, `sleep infinity`.
> - Experiment from the comment in the file: remove `kill -9 $!` and `wait $!`. Every signal now leaves one more `sleep infinity` behind.
> - Kill the script with `kill -9`: its `sleep infinity` stays alive without a parent. We find it and remove it.

[Back to top](#table-of-contents)

---

## 5. Script 3: One Script Signals Another (`vyberac.sh`)

> **Planned.** Question: can we stop `losovac.sh` by sending a signal to `vyberac.sh`?
>
> - `vyberac.sh` starts `losovac.sh` in the background, keeps its PID from `$!`, and sends it `SIGUSR1` again and again.
> - Press Ctrl+C: who receives the signal? `vyberac.sh` catches it and kills `losovac.sh` with `kill -9`, but `vyberac.sh` itself continues and now reports `No such process`.
> - Why `kill -INT` does nothing to `losovac.sh` here: a script that starts a command with `&` makes it ignore `SIGINT`.
> - `kill %1` reaches the whole job. `kill PID` reaches one process. We compare what is left in `ps` after each.
> - Cleaning up: `killall`, and a pipeline that finds PIDs by name with `ps`, `grep`, `tr`, and `cut`.

[Back to top](#table-of-contents)

---

## 6. Practice Tasks: A PID File and Cleanup

> **Planned.** Question: how do we make the two scripts find each other and clean up after themselves?
>
> - Task 1: `losovac.sh` writes its PID into `/tmp/losovac.PID` and removes the file when it ends, also when it ends unexpectedly.
> - Task 2: `vyberac.sh` reads the PID from that file and does not use `$!`.
> - Task 3: `losovac.sh` ends its own `sleep infinity` when it exits, so nothing is left behind.
> - For each task: the goal, a hint, and a solution we can compare with.

[Back to top](#table-of-contents)

---

## 7. Building the Programs with `make`

> **Planned.** Question: how do eight `.c` files become eight programs with one command?
>
> - `gcc` comes from the package `build-essential`.
> - Read the `Makefile` line by line: `wildcard`, `patsubst`, the rule `%.exe : %.c os_base.c os_base.h`, `$@` and `$<`, `-lpthread`, `.PHONY`.
> - Run `make`, look at the new `.exe` files.
> - Change one file and run `make` again: only that file is built. Run `make clean`.

[Back to top](#table-of-contents)

---

## 8. Seeing Processes and Threads with `ps`

> **Planned.** Question: how do we see a parent, a child, and a thread?
>
> - `ps -eLf`: the columns `PID`, `PPID`, `LWP`, and `NLWP`. One line per thread.
> - `ps aux --forest`: the tree of parents and children.
> - How we use them in the next sections: start a program with `&`, look, then end it.

[Back to top](#table-of-contents)

---

## 9. Program 1: One Process Becomes Two (`1.c`)

> **Planned.** Question: what does `fork()` do?
>
> - Run `./1.exe`: two lines, two different PIDs. In each process the thread ID is the same as the PID.
> - `fork()` returns twice: `0` in the child, the child's PID in the parent.
> - Run it with any argument: both processes loop forever. `ps -eLf` and `ps aux --forest` show two processes, one the parent of the other.
> - Kill the child first, then the parent. Then the other way round, and see who becomes the new parent.
> - Why the prompt comes back before the child's last line.

[Back to top](#table-of-contents)

---

## 10. Program 2: One Process, Two Threads (`2.c`)

> **Planned.** Question: how is a thread different from a child process?
>
> - Run `./2.exe`: the same PID on both lines, but two different thread IDs.
> - `ps -eLf` shows one PID on two lines, with `NLWP` 2.
> - One `kill` ends both threads, because they live in one process.
> - The variable `indefinite` is set after the thread starts, and the thread still sees it. Threads share memory. In `1.c` the child has its own copy.
> - Experiment: remove `pthread_join` and measure with `time`.

[Back to top](#table-of-contents)

---

## 11. Program 3: Many Child Processes (`3.c`)

> **Planned.** Question: what does each child get when one parent creates many?
>
> - Run it without an argument: `Segmentation fault`. We read why, and what `atoi` returns for a word.
> - `./3.exe 3`: `cnt` is 0 in every child. Each child counts in its own copy.
> - `Zomrel som` appears before the children finish. The parent does not wait.
> - Run it with a second argument: the children run forever without a parent. We end them with `killall` and with `kill -9 PID{1..9}`.
> - Experiment 1: uncomment `fflush(stdout)` and `sleep(1)`. The lines of different children mix.
> - Experiment 2: remove `return 0; //???`. Every child now creates its own children. We count them.

[Back to top](#table-of-contents)

---

## 12. Program 4: Many Threads, One Shared Variable (`4.c`)

> **Planned.** Question: what goes wrong when all threads look at the same variable?
>
> - `./4.exe 5` prints the wrong numbers. Every thread received the address of `i`, not its value.
> - Follow `i` and `j` in time: the first loop, the `sleep(1)`, the second loop.
> - Experiment 1: move the two `sleep(1)` lines, as the comments ask, and see the numbers change.
> - Experiment 2: switch to the lines marked `#2`. Each thread now gets its own copy.
> - `cnt = cnt+1` in many threads, and words from different threads on one line.

[Back to top](#table-of-contents)

---

## 13. Semaphores and the Helper Library (`os_base.h`, `os_base.c`)

> **Planned.** Question: what is a semaphore, and what do the `OS_...` lines in the next programs do?
>
> - A semaphore is a counter with two operations: down and up. Down waits when the counter is 0.
> - The real functions: `sem_init`, `sem_wait`, `sem_post`, `sem_destroy`.
> - The helper macros add a message to each one: `entering`, `blocked`, `os_sem_up`.
> - `OS_WORK` and `OS_CS_WORK` pretend to work for one second. `OS_CS_WORK` reports when two threads are inside at the same time.
> - The watchdog thread reports a probable deadlock after five seconds without work.

[Back to top](#table-of-contents)

---

## 14. Program 5: A Semaphore as a Guard (`5.c`)

> **Planned.** Question: how do we let only one thread in at a time?
>
> - Run it without an argument, then `./5.exe 5`: one `entering`, the others `blocked`, then one thread per second.
> - Compare with `4.exe` using `time`: correct, but slower.
> - The semaphore keeps the threads apart. It does not repair the argument `&i`.
> - Experiment: start the semaphore at 0, then at 2. We see a program that waits forever, then two threads inside together.

[Back to top](#table-of-contents)

---

## 15. Program 6: Threads in a Fixed Order (`6.c`)

> **Planned.** Question: how do we make threads run in the order of a diagram?
>
> - Read the diagram: P1, then P2, then P3 and P4 beside P5, then P6.
> - The threads are created in the opposite order on purpose. The semaphores decide, not the order of creation.
> - All semaphores start at 0. Here a semaphore means "the thread before me is finished".
> - Why P2 does up twice and P6 does down twice.
> - Read the output line by line, including the `ERROR` about P3 and P5, and what it tells us.
> - Experiment: remove one `OS_SEM_UP` and wait for the watchdog message.

[Back to top](#table-of-contents)

---

## 16. Program 7: A Semaphore Between Two Processes (`7.c`)

> **Planned.** Question: how can two processes use the same semaphore?
>
> - After `fork()` each process has its own memory, so a normal semaphore would be copied, not shared.
> - `sem_open("guard", ...)` gives both processes the same semaphore, found by its name.
> - Run it: the child waits ten seconds for the parent. While it waits, we look at `/dev/shm`.
> - `sem_post`, `sem_close`, and `sem_unlink`.

[Back to top](#table-of-contents)

---

## 17. Program 8: Our Own `printf` (`8.c`)

> **Planned.** Question: why are lines whole with processes and mixed with threads?
>
> - `myPrintf` collects text in a buffer and writes it when a newline arrives. A semaphore guards the buffer.
> - First half, threads: all threads share one buffer, so their words mix.
> - Second half, processes: each child has its own copy of the buffer, so every line is whole.
> - Experiment from the comments in `main`: print without a newline, call `fork()`, and see the text twice.
> - This connects sections 11, 12, and 14.

[Back to top](#table-of-contents)

---

## 18. Common Mistakes

> **Planned.** One table: what we typed, what went wrong, and the fix.

[Back to top](#table-of-contents)

---

## 19. Cheat Sheet

> **Planned.** One code block with the commands of the lab, and one table with the C functions.

[Back to top](#table-of-contents)

---

## 20. Sources

> **Planned.** Links to the Bash manual and the Linux man pages we used.

[Back to top](#table-of-contents)
