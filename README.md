# Lab 8: Mixed Signals

We send signals to running scripts and watch how each script reacts. Then we build eight small C programs and see how processes and threads are created, what they share, and how semaphores keep them in order.

- Sections 1 to 5 use three Bash scripts: `nekoncim.sh`, `losovac.sh`, and `vyberac.sh`.
- Section 6 has three practice tasks on those scripts.
- Sections 7 to 17 use eight C programs, `1.c` to `8.c`, a `Makefile`, and the helper files `os_base.h` and `os_base.c`.
- Sections 18 to 20 collect the common mistakes, a cheat sheet with the words of this lab, and the sources.
- We work on the lab server, with Bash 5.2, GCC 13.3, and GNU Make 4.3. Some examples behave differently on other systems.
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

**Core idea:** a script can catch a signal with `trap`. Then the signal does not end the script. It runs a command that we chose.

```bash
#!/bin/bash
echo "Moje PID je $$"

trap 'echo "Ja nekoncim!"' SIGINT

echo "Uspat ma stale mozes pomocou CTRL+Z"
while :
do
echo zijem
sleep 3
done
```

The script prints Slovak text. This is what the messages mean:

| The script prints | Meaning |
|---|---|
| `Moje PID je ...` | My PID is ... |
| `Ja nekoncim!` | I am not ending! |
| `Uspat ma stale mozes pomocou CTRL+Z` | You can still put me to sleep with Ctrl+Z. |
| `zijem` | I am alive. |

### Run It

```bash
cd ~/lab8/signaly
./nekoncim.sh
```

We wait for two lines `zijem`, press Ctrl+C, wait a moment, and press Ctrl+C again:

```text
Moje PID je 2763
Uspat ma stale mozes pomocou CTRL+Z
zijem
zijem
^CJa nekoncim!
zijem
^CJa nekoncim!
zijem
zijem
```

The terminal prints `^C` to show that we pressed the keys. The text after it comes from the script. In [section 1](#1-signals-in-one-page), Ctrl+C ended `sleep 300`. Here the script answers `Ja nekoncim!` and continues. The same signal now has a different result, and the reason is one line of the script.

### Anatomy

| Part | What it does |
|---|---|
| `echo "Moje PID je $$"` | Prints the PID of the script, so that we know where to send signals. |
| `trap 'echo "Ja nekoncim!"' SIGINT` | Tells Bash: from now on, when `SIGINT` arrives, run the command in quotes. The script does not end. |
| `while :` | A loop that never ends. The command `:` does nothing and always succeeds. |
| `echo zijem` and `sleep 3` | Print one word, then wait three seconds. |

The `trap` line has two parts:

```text
trap 'echo "Ja nekoncim!"' SIGINT
     │                     └── which signal
     └──────────────────────── what to run when the signal arrives
```

The command in quotes is called a **handler**. The line `trap` does not run the handler. It only remembers it. The handler runs later, each time the signal arrives.

### Ctrl+Z Still Works

The script catches one signal only, `SIGINT`. Ctrl+Z sends a different signal, `SIGTSTP`. The script has no handler for it, so Linux does the default action and stops the script. This is what the second line of the script promised. We press Ctrl+Z:

```text
^Z
[1]+  Stopped                 ./nekoncim.sh
```

No more `zijem` lines appear. The script is paused, and we have the prompt back.

### A Stopped Script Cannot Answer

While the script is stopped, we send it `SIGINT` with `kill`. We use the PID that the script printed in its first line:

```bash
kill -INT 2763
jobs
```

```text
[1]+  Stopped                 ./nekoncim.sh
```

There is no answer. A stopped process does not run, so it cannot run its handler. The signal is not lost: Linux keeps it until the process continues. We bring the script back with `fg`:

```bash
fg
```

```text
./nekoncim.sh
Ja nekoncim!
zijem
zijem
```

The answer `Ja nekoncim!` is the first thing the script prints after it continues.

### The Same Signal, a Late Answer

We press Ctrl+Z again, and this time we continue the script in the background:

```bash
bg
```

```text
[1]+ ./nekoncim.sh &
zijem
zijem
```

The script runs, and we have a prompt at the same time. Just after a `zijem` line, we send `SIGINT` again:

```bash
kill -INT 2763
```

```text
Ja nekoncim!
zijem
```

The answer came, but not at once. In our run it came two seconds after the `kill`, together with the next `zijem`. With Ctrl+C the answer was immediate. Two facts explain the difference:

1. **Bash runs a handler only between two commands.** While the script waits for `sleep 3` to finish, the handler must wait too.
2. **Ctrl+C does not go to one process.** The terminal sends `SIGINT` to every process of the foreground job. Here that is the script and its `sleep 3`. The `sleep` has no handler, so it ends at once. Now the script is free: it runs the handler and goes on with the loop.

The second fact is also visible in the first output. After each `^CJa nekoncim!`, the next `zijem` appears immediately, and not after the rest of the three seconds. The `sleep` was ended early.

`kill -INT 2763` is different, because it sends the signal to one process only. The `sleep 3` knows nothing about it and runs to its end.

| How we send `SIGINT` | Who gets it | When the answer appears |
|---|---|---|
| Ctrl+C | The script and its `sleep 3`. | At once. |
| `kill -INT PID` | Only the script. | When the current `sleep 3` ends: up to three seconds later. |
| `kill -INT PID`, while the script is stopped | Only the script. | After `fg` or `bg`. |

### End the Script

The script catches `SIGINT` and nothing else. Every other signal still has its default action. `kill` with no signal name sends `SIGTERM`:

```bash
kill %1
```

We press Enter once more to see the report:

```text
[1]+  Terminated              ./nekoncim.sh
```

Now `jobs` prints nothing, and `ps` shows only `bash` and `ps`.

### Experiment 1: Catch `SIGTERM` Too

For the experiments, we change the script in the editor `vim`. Four keys are enough:

| Key | What it does |
|---|---|
| `i` | Start typing text. |
| Esc | Stop typing text. |
| `:wq` and Enter | Save the file and leave. |
| `:q!` and Enter | Leave without saving. |

```bash
vim nekoncim.sh
```

We add one line under the first `trap`:

```bash
trap 'echo "Ja nekoncim!"' SIGINT
trap 'echo "SIGTERM does not end me either!"' SIGTERM
```

We start the script in the background, wait for two `zijem` lines, and try to end it as before:

```bash
./nekoncim.sh &
kill $!
```

```text
[1] 2860
Moje PID je 2860
Uspat ma stale mozes pomocou CTRL+Z
zijem
zijem
SIGTERM does not end me either!
zijem
```

A plain `kill` does not end the script any more. The answer is late again, for the same reason as before: the script first finishes its `sleep 3`. One signal is left that no handler can stop:

```bash
kill -9 $!
```

```text
[1]+  Killed                  ./nekoncim.sh
```

### Experiment 2: Try to Catch `SIGKILL`

If a script can catch `SIGTERM`, can it also catch `SIGKILL`? We change the second `trap` line:

```bash
trap 'echo "SIGKILL does not end me either!"' SIGKILL
```

```bash
./nekoncim.sh &
kill -9 $!
```

```text
[1]+  Killed                  ./nekoncim.sh
```

Bash accepts the line without an error, but the line has no effect. The handler never runs. `SIGKILL` does not reach the code of the process at all: Linux ends the process itself. This is the rule from [section 1](#1-signals-in-one-page), and now we have seen it.

### Experiment 3: Ignore Instead of Catch

We delete the second `trap` line and change the first one. The handler is now empty:

```bash
trap '' SIGINT
```

We run the script in the foreground and press Ctrl+C twice:

```bash
./nekoncim.sh
```

```text
Moje PID je 2810
Uspat ma stale mozes pomocou CTRL+Z
zijem
zijem
^C^Czijem
zijem
```

The terminal shows `^C^C`, and nothing else happens. There is no message, and the `zijem` lines keep their rhythm of three seconds. Empty quotes mean **ignore**. The rhythm tells us one more thing: `sleep 3` was not ended either. A command that the script starts takes over the "ignore" setting from the script.

Ctrl+C is useless now, so we end the script with Ctrl+Z and then `kill %1`.

After the experiments, we take a fresh copy of the script:

```bash
cp /public/priklady/signaly/nekoncim.sh .
chmod +x nekoncim.sh
```

### What We Learned

- A script chooses its reaction to a signal. No `trap` means the default action. `trap 'command' SIGNAL` catches the signal. `trap '' SIGNAL` ignores it.
- Bash runs a handler between two commands. A script that is stopped, or that waits for a long command, answers late.
- `SIGKILL` cannot be caught, so `kill -9` always works. We use it last, because the process gets no chance to finish its work properly. The next script shows what that can leave behind.

[Back to top](#table-of-contents)

---

## 4. Script 2: A Number on Request (`losovac.sh`)

**Core idea:** a signal can be a request, and not only a way to end a program. This script waits. Each time `SIGUSR1` arrives, it prints a random number from 1 to 10.

```bash
#!/bin/bash

echo "Losovac caka na vyzvu k losovaniu."

function losuj()
{
    echo -n $(($RANDOM%10+1))
}

trap 'losuj' USR1

while :
do
    sleep infinity &
    wait
    #skuste zakomentovat nasledujuce dva riadky a sledujte ps aux pri posielani signalu USR1
    kill -9 $!
    wait $! 2> /dev/null
    echo " je vylosovane cislo"
done
```

| The script contains | Meaning |
|---|---|
| `Losovac caka na vyzvu k losovaniu.` | The drawer is waiting for a request to draw. |
| ` je vylosovane cislo` | ... is the number that was drawn. |
| `losuj` | Draw. |
| The comment line | Try to comment out the next two lines, and watch `ps aux` while sending the signal `USR1`. |

### Run It

The numbers come from the Bash variable `$RANDOM`. We look at it first:

```bash
echo $RANDOM
echo $RANDOM
echo $(($RANDOM%10+1))
```

```text
28080
726
7
```

Each time we read `$RANDOM`, it holds a new number between 0 and 32767. `%10` keeps only the remainder after division by 10, which is a number from 0 to 9. `+1` moves it to the range 1 to 10.

Now we start the script in the background and send it `SIGUSR1` three times. We write the signal in three ways, to see that they are the same:

```bash
./losovac.sh &
kill -USR1 $!
kill -s USR1 $!
kill -10 $!
```

```text
[1] 2891
Losovac caka na vyzvu k losovaniu.
7 je vylosovane cislo
9 je vylosovane cislo
6 je vylosovane cislo
```

Every `kill` gives one number, and the number comes at once. In [section 1](#1-signals-in-one-page), the same signal ended `sleep 300`. Here it does not end anything, because the script catches it.

Our shell and the script write to the same screen. So the prompt can land in the middle of a line, for example `7$  je vylosovane cislo`. This is only a matter of appearance.

When we start the script in the foreground, with no `&`, it prints its first line and waits, and we have no prompt. Then we press Ctrl+Z and type `bg`, or we use a second terminal. After `bg`, the variable `$!` holds the PID of the script, as it does after `&`.

### Anatomy

| Part | What it does |
|---|---|
| `function losuj() { ... }` | Defines a function with the name `losuj`. Nothing runs yet. |
| `echo -n $(($RANDOM%10+1))` | Prints a random number from 1 to 10. `-n` means no newline, so the next text continues on the same line. |
| `trap 'losuj' USR1` | The handler: when `SIGUSR1` arrives, run `losuj`. |
| `sleep infinity &` | Starts a `sleep` that never ends, in the background. |
| `wait` | Waits until the background commands end. The script spends almost all its time here. |
| `kill -9 $!` | Ends the `sleep`. Inside the script, `$!` is the PID of that `sleep`. |
| `wait $! 2> /dev/null` | Collects the ended `sleep` and hides one message. Experiment 3 shows which. |
| `echo " je vylosovane cislo"` | Prints the rest of the line. |

### One Round of the Loop

The loop looks strange at first. Why does the script start a `sleep` and end it a moment later? We follow one round:

1. `sleep infinity &` starts a process that waits forever and uses no CPU time.
2. `wait` makes the script wait for that process. Nothing happens for as long as we like.
3. `SIGUSR1` arrives. The command `wait` is special: **it stops waiting as soon as a caught signal arrives**.
4. Bash runs the handler `losuj`, which prints the number, for example `7`.
5. The `sleep infinity` is still running, but its job is done. `kill -9 $!` ends it, and `wait $!` collects it.
6. `echo` prints ` je vylosovane cislo` and ends the line.
7. The loop starts again, with a new `sleep infinity`.

We can see the two processes with `ps -f`. The column `PPID` shows the PID of the parent, which is the process that started this one:

```bash
ps -f
```

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     2886    2881  0 21:48 pts/1    00:00:00 -bash
student     2891    2886  0 21:48 pts/1    00:00:00 /bin/bash ./losovac.sh
student     2892    2891  0 21:48 pts/1    00:00:00 sleep infinity
student     2893    2886  0 21:48 pts/1    00:00:00 ps -f
```

`sleep infinity` (2892) is a child of the script (2891), and the script is a child of our shell (2886). After the three signals, `ps -f` shows a `sleep infinity` with a new PID, 2896. Every round ends the old `sleep` and starts a new one.

### Experiment 1: Why Not a Simple `sleep`?

We test whether the pair `sleep infinity &` and `wait` is really needed. In `vim`, we remove the `&`, so that the line is only:

```bash
    sleep infinity
```

```bash
./losovac.sh &
kill -USR1 $!
kill -USR1 $!
```

```text
[1] 2941
Losovac caka na vyzvu k losovaniu.
```

No number appears, however long we wait. We know the reason from [section 3](#3-script-1-a-script-that-refuses-to-stop-nekoncimsh): Bash runs a handler only between two commands. Now the script waits for a `sleep infinity` in the foreground. That command never ends, so the handler never gets its turn.

This explains the design of the script. `sleep infinity &` lets the script wait without using the CPU, and `wait` lets the signal through at once. We end the script with `kill %1` and put the `&` back.

### Experiment 2: The Two Lines from the Comment

The comment in the script asks us to switch off the two lines below it. We put `#` in front of each:

```bash
    #kill -9 $!
    #wait $! 2> /dev/null
```

```bash
./losovac.sh &
kill -USR1 $!
kill -USR1 $!
kill -USR1 $!
ps -f
```

```text
[1] 2933
Losovac caka na vyzvu k losovaniu.
8 je vylosovane cislo
6 je vylosovane cislo
7 je vylosovane cislo
UID          PID    PPID  C STIME TTY          TIME CMD
student     2926    2921  0 21:49 pts/1    00:00:00 -bash
student     2933    2926  0 21:49 pts/1    00:00:00 /bin/bash ./losovac.sh
student     2934    2933  0 21:49 pts/1    00:00:00 sleep infinity
student     2935    2933  0 21:49 pts/1    00:00:00 sleep infinity
student     2936    2933  0 21:49 pts/1    00:00:00 sleep infinity
student     2937    2933  0 21:49 pts/1    00:00:00 sleep infinity
student     2938    2926  0 21:49 pts/1    00:00:00 ps -f
```

The numbers still come, so the script seems to work. But `ps -f` shows four `sleep infinity` processes: one from the start and one more for each signal. Nobody ends the old `sleep` now, and every round starts a new one. A script like this leaves more and more processes behind, and one day it fills the system.

So the two lines are the cleaning step of the loop: every round removes its own `sleep`. We end the script with `kill %1` and remove the two `#` characters.

### Experiment 3: What `2> /dev/null` Hides

We remove only the end of one line, so that it reads:

```bash
    wait $!
```

```bash
./losovac.sh &
kill -USR1 $!
```

```text
[1] 2946
Losovac caka na vyzvu k losovaniu.
7./losovac.sh: line 18:  2947 Killed                  sleep infinity
 je vylosovane cislo
```

When `wait $!` collects a process that a signal ended, Bash reports it. The report goes to the error output and breaks our line in two. We ended the `sleep` on purpose, so the report is only noise. `2> /dev/null` throws the error output away. We end the script with `kill %1` and take a fresh copy:

```bash
cp /public/priklady/signaly/losovac.sh .
chmod +x losovac.sh
```

### End the Script: What Stays Behind

The script starts another process. So we check what happens to that process when the script ends. We start the script four times, end it in four different ways, and look at `ps -f` each time.

| How we end `losovac.sh` | The script | Its `sleep infinity` |
|---|---|---|
| `kill %1` | Ends. | Ends. |
| `kill $!` | Ends. | **Stays.** |
| `kill -9 $!` | Ends. | **Stays.** |
| Ctrl+C, when the script runs in the foreground | Ends. | **Stays.** |

This is `ps -f` after `kill -9 $!`:

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     2886    2881  0 21:48 pts/1    00:00:00 -bash
student     2903       1  0 21:49 pts/1    00:00:00 sleep infinity
student     2904    2886  0 21:49 pts/1    00:00:00 ps -f
```

The script is gone, but its `sleep infinity` is still here, and its `PPID` is now `1`. A process whose parent has ended is called an **orphan**. Linux gives it a new parent, the process with PID 1. Nobody will ever end this `sleep`, so we must do it. We take its PID from the listing:

```bash
kill 2903
```

Each row of the table has its reason:

- `kill $!` and `kill -9 $!` send the signal to **one process**, the script. The `sleep` gets no signal.
- `kill %1` sends the signal to **every process of job 1**. That is the script and its `sleep`, so both end.
- Ctrl+C also goes to both processes, and still the `sleep` stays. The reason is a rule of Bash: a command that a script starts with `&` ignores `SIGINT`. We meet this rule again in [section 5](#5-script-3-one-script-signals-another-vyberacsh).

So we keep one habit: after we work with `losovac.sh`, we look at `ps -f` and end every `sleep infinity` that is left. In [section 6](#6-practice-tasks-a-pid-file-and-cleanup), we change the script so that it cleans up by itself.

### What We Learned

- A signal can mean "do something now". `SIGUSR1` and `SIGUSR2` have no fixed meaning, so they are free for requests like this.
- `sleep infinity &` followed by `wait` lets a script wait without using the CPU and still answer a signal at once.
- A script is responsible for the processes it starts. When the script ends in the wrong way, they stay behind as orphans.

[Back to top](#table-of-contents)

---

## 5. Script 3: One Script Signals Another (`vyberac.sh`)

**Core idea:** a script can send signals too. `vyberac.sh` starts `losovac.sh`, remembers its PID, and asks it for a number every ten seconds. We use the two scripts to answer one question: can we end `losovac.sh` by sending a signal to `vyberac.sh`?

```bash
#!/bin/bash
echo
echo "PID vyberaca je $$"

./losovac.sh &
tmp=$!
echo "PID losovaca je $tmp"

trap 'kill -9 $tmp' SIGINT

while :
do
    #skuste zakomentovat nasledujuci sleep a zistite ci program bude losovat rychlejsie
    sleep 5
    echo
    echo "Volam losovaca..."
    kill -USR1 $tmp
    sleep 5
done
```

| The script contains | Meaning |
|---|---|
| `PID vyberaca je ...` | The PID of the picker is ... |
| `PID losovaca je ...` | The PID of the drawer is ... |
| `Volam losovaca...` | I am calling the drawer... |
| The comment line | Try to comment out the next `sleep`, and find out whether the program draws faster. |

### Run It

```bash
./vyberac.sh
```

We watch for about twenty seconds:

```text

PID vyberaca je 2990
PID losovaca je 2991
Losovac caka na vyzvu k losovaniu.

Volam losovaca...
8 je vylosovane cislo

Volam losovaca...
1 je vylosovane cislo
```

The first number comes after five seconds, and then one number comes every ten seconds. The lines come from two different processes: `vyberac.sh` prints `Volam losovaca...`, and `losovac.sh` prints the number.

### Anatomy

| Part | What it does |
|---|---|
| `./losovac.sh &` | Starts the other script in the background. |
| `tmp=$!` | Saves the PID of `losovac.sh` in the variable `tmp`. This must happen at once, because `$!` changes with the next `&`. |
| `trap 'kill -9 $tmp' SIGINT` | The handler: when `SIGINT` arrives at `vyberac.sh`, send `SIGKILL` to `losovac.sh`. |
| `sleep 5` | Wait five seconds. |
| `kill -USR1 $tmp` | Ask `losovac.sh` for a number. |
| `sleep 5` | Wait five seconds again, and repeat. |

### Press Ctrl+C

The script is still running in the foreground. We press Ctrl+C and wait:

```text
^C./vyberac.sh: line 19:  2991 Killed                  ./losovac.sh

Volam losovaca...
./vyberac.sh: line 17: kill: (2991) - No such process
```

We read the three steps in this output:

1. Ctrl+C sends `SIGINT`. The handler of `vyberac.sh` runs `kill -9 2991`, and `losovac.sh` ends. Bash reports it in the line with the word `Killed`.
2. `vyberac.sh` itself does **not** end. Its handler does not tell it to. The loop continues.
3. In the next round, `vyberac.sh` calls again. But no process has the PID 2991 any more, so `kill` answers `No such process`.

So the answer to our question is yes. A signal to `vyberac.sh` ended `losovac.sh`, but only because the handler of `vyberac.sh` does exactly that.

We press Ctrl+C a second time:

```text
^C./vyberac.sh: line 1: kill: (2991) - No such process

Volam losovaca...
./vyberac.sh: line 17: kill: (2991) - No such process
```

The first message comes from the handler, which tries to end a process that does not exist. The second one comes from the loop. Ctrl+C cannot end `vyberac.sh` at all, so we stop it with Ctrl+Z and look around:

```text
^Z
[1]+  Stopped                 ./vyberac.sh
```

```bash
ps -f
```

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     2988    2983  0 22:13 pts/1    00:00:00 -bash
student     2990    2988  0 22:13 pts/1    00:00:00 /bin/bash ./vyberac.sh
student     2998       1  0 22:13 pts/1    00:00:00 sleep infinity
student     3002    2990  0 22:13 pts/1    00:00:00 sleep 5
student     3003    2988  0 22:13 pts/1    00:00:00 ps -f
```

`losovac.sh` is gone. Its `sleep infinity` is still here, with `PPID` 1. This is the orphan from [section 4](#4-script-2-a-number-on-request-losovacsh): `SIGKILL` gave `losovac.sh` no chance to clean up. We end everything with one command:

```bash
kill %1
```

After that, `ps -f` shows only `-bash` and `ps -f`. The orphan is gone too, because it was started inside job 1 and still belongs to it.

### Four Processes from One Command

We start the script again, this time in the background. After the first number, we look at the processes:

```bash
./vyberac.sh &
ps -f
```

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     3021    3016  0 22:14 pts/1    00:00:00 -bash
student     3022    3021  0 22:14 pts/1    00:00:00 /bin/bash ./vyberac.sh
student     3023    3022  0 22:14 pts/1    00:00:00 /bin/bash ./losovac.sh
student     3026    3022  0 22:14 pts/1    00:00:00 sleep 5
student     3027    3023  0 22:14 pts/1    00:00:00 sleep infinity
student     3028    3021  0 22:14 pts/1    00:00:00 ps -f
```

We follow the `PPID` column and draw the family:

```text
-bash (3021)                       our shell
└── vyberac.sh (3022)
    ├── losovac.sh (3023)
    │   └── sleep infinity (3027)
    └── sleep 5 (3026)
```

One command line started four processes. All four belong to job 1.

### One Signal for Each Script

Now we send `SIGINT` to one process at a time. First to `losovac.sh`:

```bash
kill -INT 3023
```

Nothing happens. The next round still gives a number, and `ps -f` still shows the process 3023:

```text

Volam losovaca...
7 je vylosovane cislo
```

This is the rule from section 4: **a command that a script starts with `&` ignores `SIGINT`.** `vyberac.sh` started `losovac.sh` with `&`. The rule protects background helpers from a Ctrl+C that was meant for the foreground work.

Then we send the same signal to `vyberac.sh`:

```bash
kill -INT 3022
```

```text
./vyberac.sh: line 19:  3023 Killed                  ./losovac.sh

Volam losovaca...
./vyberac.sh: line 17: kill: (3023) - No such process
```

This is the same result as with Ctrl+C. It comes a few seconds late, because the handler waits for the end of the current `sleep 5`.

| We send `SIGINT` to | Result |
|---|---|
| `losovac.sh` | Ignored. The script continues to draw numbers. |
| `vyberac.sh` | Its handler ends `losovac.sh` with `SIGKILL`. `vyberac.sh` continues. |

We end this run with `kill %1`, as before.

### End the Pair: Job Number or PID

We start the pair two more times and end it in two ways.

**With the job number:**

```bash
./vyberac.sh &
kill %1
ps -f
```

Nothing is left. `%1` means the whole job, so all four processes get `SIGTERM`.

**With the PID of `vyberac.sh`:**

```bash
./vyberac.sh &
kill -9 3045
ps -f
```

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     3021    3016  0 22:14 pts/1    00:00:00 -bash
student     3046       1  0 22:15 pts/1    00:00:00 /bin/bash ./losovac.sh
student     3050    3046  0 22:15 pts/1    00:00:00 sleep infinity
student     3051    3021  0 22:15 pts/1    00:00:00 ps -f
```

Only `vyberac.sh` got the signal. `losovac.sh` is now an orphan with `PPID` 1. It waits for a signal that nobody will send. For a few seconds, the listing can also show a `sleep 5` with `PPID` 1. That one ends by itself.

| We type | Who gets the signal | What is left |
|---|---|---|
| `kill %1` | Every process of job 1. | Nothing. |
| `kill -9 3045` | One process, `vyberac.sh`. | `losovac.sh` and its `sleep infinity`. |

So we have a simple rule: **when a program starts other processes, we end it with its job number.** With PIDs, we must end every process one by one.

### Find What Is Left by Name

After `kill -9 3045`, the command `jobs` prints nothing, because the job is gone. `%1` does not work any more, so we need the PIDs of the two orphans. In a short `ps -f` listing we simply read them. In a long listing, we let the tools from the earlier labs find them. We build the pipeline step by step:

```bash
ps aux | grep "sleep infinity$"
```

```text
student     3050  0.0  0.0   2768  1264 pts/1    S    22:15   0:00 sleep infinity
```

`grep` keeps the lines that end with `sleep infinity`. The `$` means "end of line". Without it, `grep` would also find its own line in the listing.

```bash
ps aux | grep "sleep infinity$" | tr -s " "
```

```text
student 3050 0.0 0.0 2768 1264 pts/1 S 22:15 0:00 sleep infinity
```

`tr -s " "` turns every group of spaces into one space. Now the columns are separated by exactly one space, and `cut` can count them:

```bash
ps aux | grep "sleep infinity$" | tr -s " " | cut -d " " -f2
```

```text
3050
```

The second column is the PID. We can give this result to `kill` directly, with command substitution:

```bash
kill $(ps aux | grep "sleep infinity$" | tr -s " " | cut -d " " -f2)
```

Two shorter tools do similar work. `pgrep -a` prints the PID and the command of every process with the given name:

```bash
pgrep -a sleep
```

```text
3050 sleep infinity
```

`killall` sends `SIGTERM` to every process with the given name:

```bash
killall sleep
```

`killall` wants only the name of the program, `sleep`, without `infinity`. It ends **all** our processes with that name, so we use it only when we are sure that we need none of them.

In our case there are two orphans. We end `losovac.sh` first and then its `sleep infinity`:

```bash
kill 3046
kill 3050
```

### Experiment: The `sleep 5` from the Comment

The comment in the script asks a question: does the program draw faster without the first `sleep 5`? We put `#` in front of that line:

```bash
    #sleep 5
    echo
    echo "Volam losovaca..."
    kill -USR1 $tmp
    sleep 5
```

```bash
./vyberac.sh &
```

```text
[1] 3084

PID vyberaca je 3084
PID losovaca je 3085

Volam losovaca...
./vyberac.sh: line 19:  3085 User defined signal 1   ./losovac.sh

Volam losovaca...
./vyberac.sh: line 17: kill: (3085) - No such process
```

The program does not draw faster. It does not draw at all. Without the first `sleep`, `vyberac.sh` sends `SIGUSR1` immediately after it starts `losovac.sh`. At that moment `losovac.sh` has not reached its `trap` line yet. It has no handler, so the signal has its default action and ends the process. `User defined signal 1` is the same report that we saw in [section 1](#1-signals-in-one-page).

So the first `sleep 5` has a second purpose: it gives `losovac.sh` time to get ready. Two processes run at the same time, and nothing promises which one does its next step first. We meet this problem again later, with processes and threads in C.

We end the script with `kill %1` and take a fresh copy:

```bash
cp /public/priklady/signaly/vyberac.sh .
chmod +x vyberac.sh
```

### What We Learned

- A script can keep the PID of a process it starts, with `$!`, and send signals to it.
- A signal reaches only the processes that we address: one process with a PID, a whole job with `%1`, the foreground job with Ctrl+C. What happens next depends on the handler of each process.
- Background commands of a script ignore `SIGINT`.
- When two processes run at the same time, one of them may not be ready when the other one acts.

[Back to top](#table-of-contents)

---

## 6. Practice Tasks: A PID File and Cleanup

The two scripts work, but sections 4 and 5 showed three weak points:

1. `vyberac.sh` knows the PID of `losovac.sh` only because it started it. The two scripts cannot find each other in any other way.
2. `losovac.sh` leaves its `sleep infinity` behind when it ends.
3. The Ctrl+C handler of `vyberac.sh` uses `SIGKILL`, and `vyberac.sh` itself does not end.

We repair them in three tasks. Each task has a goal, a hint, a solution, and a check. The solution is folded, so that we can try first. If something goes wrong, we take fresh copies of the scripts with `cp` and `chmod +x`, as at the end of sections 4 and 5.

### Task 1: A PID File

**Goal:** `losovac.sh` writes its own PID into the file `/tmp/losovac.PID` when it starts, and removes the file when it ends.

A file like this is called a **PID file**. Any other program can read it and learn where to send signals.

**Hint:** we need one new tool. `EXIT` is not a signal, but `trap` accepts it like one. The handler for `EXIT` runs when the script ends.

```text
trap 'command' EXIT
```

<details>
<summary>Solution</summary>

We add two lines at the top of `losovac.sh`, under `#!/bin/bash`:

```bash
echo $$ > /tmp/losovac.PID
trap 'rm -f /tmp/losovac.PID' EXIT
```

</details>

**Check:**

```bash
./losovac.sh &
cat /tmp/losovac.PID
kill -USR1 $(cat /tmp/losovac.PID)
kill $!
ls /tmp/losovac.PID
```

```text
[1] 3145
Losovac caka na vyzvu k losovaniu.
3145
8 je vylosovane cislo
[1]+  Terminated              ./losovac.sh
ls: cannot access '/tmp/losovac.PID': No such file or directory
```

The file holds the same PID that Bash printed, 3145. We can send the signal without `$!`: we read the PID from the file. After `kill`, the file is gone, so the `EXIT` handler ran.

One thing is not repaired yet. `ps -f` still shows the orphan:

```text
student     3149       1  0 22:18 pts/1    00:00:00 sleep infinity
```

We end it by hand with `kill 3149` and go on to the next task.

### Task 2: Leave Nothing Behind

**Goal:** when `losovac.sh` ends, its `sleep infinity` ends too.

**Hint:** inside `losovac.sh`, the variable `$!` holds the PID of the current `sleep infinity`. A handler can hold several commands, separated by `;`.

<details>
<summary>Solution</summary>

We make the `EXIT` handler longer:

```bash
trap 'rm -f /tmp/losovac.PID; kill $! 2> /dev/null' EXIT
```

`2> /dev/null` hides the error message of `kill` in one special case: the script ends before it has started its first `sleep`, so `$!` is still empty.

</details>

**Check:** we end the script in the three ways that left an orphan in [section 4](#4-script-2-a-number-on-request-losovacsh), and look at `ps -f` and at the PID file after each one.

| How we end `losovac.sh` | `sleep infinity` | `/tmp/losovac.PID` |
|---|---|---|
| `kill $!` | Ends. | Removed. |
| Ctrl+C in the foreground | Ends. | Removed. |
| `kill -9 $!` | **Stays.** | **Stays.** |

The first two cases are repaired. The third one cannot be repaired. `SIGKILL` ends the process at once, and no handler runs, not even the one for `EXIT`. This is the practical reason why `kill -9` is our last choice and not our first one. After `kill -9`, we clean up by hand:

```bash
ps -f
kill 3108
rm /tmp/losovac.PID
```

### Task 3: Find the Other Script and End Politely

**Goal:** we change `vyberac.sh` in three ways.

- It does not start `losovac.sh` any more. It reads the PID from `/tmp/losovac.PID`.
- When the file does not exist, it prints a message and ends with exit status 1.
- When we press Ctrl+C, it sends `SIGTERM` to `losovac.sh`, and then it ends itself.

**Hints:**

| We need | How to write it |
|---|---|
| Test that a file does **not** exist. | `if [ ! -f /tmp/losovac.PID ]` |
| Put the content of a file into a variable. | `tmp=$(cat /tmp/losovac.PID)` |
| End the script from inside a handler. | `trap 'command; exit' SIGINT` |

<details>
<summary>Solution</summary>

```bash
#!/bin/bash
echo
echo "PID vyberaca je $$"

if [ ! -f /tmp/losovac.PID ]
then
    echo "losovac.sh is not running"
    exit 1
fi

tmp=$(cat /tmp/losovac.PID)
echo "PID losovaca je $tmp"

trap 'kill $tmp; exit' SIGINT

while :
do
    sleep 5
    echo
    echo "Volam losovaca..."
    kill -USR1 $tmp
    sleep 5
done
```

</details>

**Check 1:** `losovac.sh` is not running.

```bash
./vyberac.sh
echo $?
```

```text

PID vyberaca je 3113
losovac.sh is not running
1
```

**Check 2:** we start `losovac.sh` in the background and `vyberac.sh` in the foreground. After two numbers, we press Ctrl+C.

```bash
./losovac.sh &
./vyberac.sh
```

```text
[1] 3114
Losovac caka na vyzvu k losovaniu.

PID vyberaca je 3116
PID losovaca je 3114

Volam losovaca...
5 je vylosovane cislo

Volam losovaca...
4 je vylosovane cislo
^C
[1]+  Terminated              ./losovac.sh
```

One key press ended everything. `ps -f` shows only `-bash` and `ps -f`, the file `/tmp/losovac.PID` is gone, and `jobs` prints nothing. This is the chain of events:

1. Ctrl+C sends `SIGINT` to the foreground job. That is `vyberac.sh` and its `sleep 5`. `losovac.sh` is a different job, in the background, so it gets nothing from the keyboard.
2. The handler of `vyberac.sh` sends `SIGTERM` to `losovac.sh`, and then `exit` ends `vyberac.sh`.
3. `SIGTERM` ends `losovac.sh`. Its `EXIT` handler runs first: it removes the PID file and ends the `sleep infinity`.

With `kill -9 $tmp`, as in the original script, step 3 would not happen.

### What We Learned

- A PID file lets two separate programs find each other.
- An `EXIT` handler is the place for cleaning up. It runs for almost every way of ending, but not for `SIGKILL`.
- `SIGTERM` asks a program to end and gives it time to clean up. `SIGKILL` gives it nothing. So we send `SIGTERM` first.

[Back to top](#table-of-contents)

---

## 7. Building the Programs with `make`

**Core idea:** the second part of the lab uses C programs. A `.c` file is only text. Before we can run it, a compiler must translate it into a program. We have eight files, so we let the tool `make` do all the work with one command.

### What We Need

We need two tools: the compiler `gcc` and `make`. We check that both are installed:

```bash
which gcc make
gcc --version | head -1
```

```text
/usr/bin/gcc
/usr/bin/make
gcc (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0
```

When `which` prints nothing, the tools are missing. They come with the package `build-essential` from Lab 2:

```bash
sudo apt-get update
sudo apt-get install build-essential
```

### Run It

```bash
cd ~/lab8/procesy
make
ls
```

```text
building 1.exe
building 2.exe
building 3.exe
building 4.exe
building 5.exe
building 6.exe
building 7.exe
building 8.exe
1.c    2.c    3.c    4.c    5.c    6.c    7.c    8.c    Makefile   os_base.h
1.exe  2.exe  3.exe  4.exe  5.exe  6.exe  7.exe  8.exe  os_base.c
```

There are eight new files, one program for each `.c` file. We compare one pair:

```bash
ls -l 1.c 1.exe
```

```text
-rw-r--r-- 1 student student   598 Nov 30 22:29 1.c
-rwxr-xr-x 1 student student 16960 Nov 30 22:29 1.exe
```

The program has the execute permission `x`, and it is much bigger than its source text. The ending `.exe` is only a name that this `Makefile` chose. Linux does not need it, in the same way as it does not need `.sh` for scripts. We start a program like a script, for example `./1.exe`.

### Anatomy

`make` reads its instructions from the file `Makefile` in the current directory:

```bash
cat -n Makefile
```

```text
     1	SOURCES = $(wildcard [1-9].c)
     2	BINS = $(patsubst %.c, %.exe, $(SOURCES)) 
     3	
     4	%.exe : %.c os_base.c os_base.h
     5		@echo "building $@"
     6		@gcc os_base.c $< -lpthread -o $@
     7	
     8	.PHONY: all
     9	all : $(BINS)
    10		@
    11	
    12	.PHONY: clean
    13	clean:
    14		@rm *.exe
```

A `Makefile` has variables and **rules**. A rule has this form:

```text
target : the files that the target is made from
	the command that makes the target
```

The command line must start with a Tab character, not with spaces.

| Line | Part | What it does |
|---|---|---|
| 1 | `SOURCES = $(wildcard [1-9].c)` | A variable. `wildcard` finds all files that match the pattern: `1.c` to `8.c`. |
| 2 | `BINS = $(patsubst %.c, %.exe, $(SOURCES))` | A second variable. It is the same list with `.c` replaced by `.exe`: `1.exe` to `8.exe`. These are the programs we want. |
| 4 | `%.exe : %.c os_base.c os_base.h` | One rule for every program. `%` stands for the same name on both sides. So `3.exe` is made from `3.c`, `os_base.c`, and `os_base.h`. |
| 5 | `@echo "building $@"` | Prints the message. `$@` is the target, for example `3.exe`. The `@` at the start hides the command itself, so we see only its output. |
| 6 | `@gcc os_base.c $< -lpthread -o $@` | Compiles. `$<` is the first file after the colon, for example `3.c`. `-o $@` gives the name of the result. `-lpthread` adds the library for threads. |
| 8 to 10 | `.PHONY: all` and `all : $(BINS)` | `all` is not a file, and `.PHONY` tells `make` so. The rule only says that every program in `BINS` must exist. `make` with no argument starts here. |
| 12 to 14 | `.PHONY: clean`, `clean:` and `@rm *.exe` | `make clean` removes all the programs. |

Because of the `@`, we never see the real `gcc` command. We ask `make` to show it:

```bash
make -n -B 1.exe
```

```text
echo "building 1.exe"
gcc os_base.c 1.c -lpthread -o 1.exe
```

`-n` means "print the commands and do not run them". `-B` means "act as if everything must be built". Now we see that every program is built from two files: its own `.c` file and `os_base.c`. This is why programs 5, 6, and 8 can use the helper functions from [section 13](#13-semaphores-and-the-helper-library-os_baseh-os_basec).

### `make` Builds Only What Changed

We run `make` a second time:

```bash
make
```

```text
make: Nothing to be done for 'all'.
```

`make` compares the times of the files. It builds a program again only when one of its source files is newer than the program. The command `touch` sets the time of a file to "now", so `make` thinks that the file has changed:

```bash
touch 2.c
make
```

```text
building 2.exe
```

Only one program is built. Now we do the same with the helper file:

```bash
touch os_base.h
make
```

```text
building 1.exe
building 2.exe
building 3.exe
building 4.exe
building 5.exe
building 6.exe
building 7.exe
building 8.exe
```

All eight are built, because line 4 of the `Makefile` says that every program is also made from `os_base.h`.

In the next sections we often change a `.c` file. The order is always the same: we change the file, run `make`, and run the program. When we forget `make`, we run the old program.

### One Program, All Programs, No Programs

```bash
make clean
ls
```

```text
1.c  2.c  3.c  4.c  5.c  6.c  7.c  8.c  Makefile  os_base.c  os_base.h
```

All programs are gone. We can build a single one by its name:

```bash
make 3.exe
ls
```

```text
building 3.exe
1.c  2.c  3.c  3.exe  4.c  5.c  6.c  7.c  8.c  Makefile  os_base.c  os_base.h
```

A plain `make` then builds the seven programs that are missing.

When we run `make clean` twice, the second run gives an error:

```text
rm: cannot remove '*.exe': No such file or directory
make: *** [Makefile:14: clean] Error 1
```

Nothing is broken: there was simply nothing to remove. The last line shows how `make` reports a problem. `Makefile:14` is the line of the command that failed, `clean` is the target, and `Error 1` is the exit status of that command.

### Experiment: A Ninth Program

The pattern `[1-9].c` in line 1 also matches a file `9.c`. We test it. With `vim 9.c`, we write a small program of our own:

```c
#include <stdio.h>

int main()
{
    printf("hello from 9.c\n");
    return 0;
}
```

```bash
make
./9.exe
```

```text
building 9.exe
hello from 9.c
```

We did not change the `Makefile`. The rule in line 4 works for every file whose name fits the pattern.

### Experiment: A Mistake in the Code

Sooner or later we will make a typing mistake in a `.c` file, so we look at one now. In `9.c`, we delete the `;` after `return 0` and run `make`:

```text
building 9.exe
9.c: In function 'main':
9.c:6:13: error: expected ';' before '}' token
    6 |     return 0
      |             ^
      |             ;
    7 | }
      | ~
make: *** [Makefile:6: 9.exe] Error 1
```

The compiler tells us the place and the problem. `9.c:6:13` means file `9.c`, line 6, column 13. The last line comes from `make`: the build of `9.exe` failed, and `make` stopped.

One detail is easy to miss:

```bash
ls 9*
```

```text
9.c  9.exe
```

The file `9.exe` still exists. It is the program from the last build that worked. If we start `./9.exe` now, we run the **old** version, and it looks as if our change had no effect. So we always read the output of `make` before we run the program.

We do not need the ninth program any more:

```bash
rm 9.c 9.exe
```

### What We Learned

- `make` reads the `Makefile` and builds every `N.exe` from `N.c` and `os_base.c`.
- `make` builds again only what has changed.
- After every change in a `.c` file, we run `make`, read its output, and only then run the program.

[Back to top](#table-of-contents)

---

## 8. Seeing Processes and Threads with `ps`

**Core idea:** in the next sections, our programs create new processes and new threads. `ps` can show both, when we ask for the right columns. We learn to read these columns now, on two programs that we study in detail later.

First we need two words:

- A **process** is a running program. It has its own memory and its own PID.
- A **thread** is one line of work inside a process. Every process has at least one thread. A process can start more threads, and all of them live in the same process and share its memory.

### Start Two Programs

```bash
cd ~/lab8/procesy
./1.exe x > /dev/null &
./2.exe x > /dev/null &
jobs -l
```

```text
[1] 3796
[2] 3798
[1]-  3796 Running                 ./1.exe x > /dev/null &
[2]+  3798 Running                 ./2.exe x > /dev/null &
```

For now, we need to know only three things about these programs:

- `1.exe` creates a second **process**.
- `2.exe` creates a second **thread**.
- With any argument, here `x`, both run until we end them.

Both programs print a line every few seconds. `> /dev/null` throws that output away, so that our screen stays clean.

### `ps -f`: Processes and Their Parents

```bash
ps -f
```

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     3730    3724  0 22:32 pts/1    00:00:00 -bash
student     3796    3730  0 22:32 pts/1    00:00:00 ./1.exe x
student     3797    3796  0 22:32 pts/1    00:00:00 ./1.exe x
student     3798    3730  0 22:32 pts/1    00:00:00 ./2.exe x
student     3800    3730  0 22:32 pts/1    00:00:00 ps -f
```

We started two programs, but we see three lines for them.

- `./1.exe x` appears twice. Process 3796 is a child of our shell. Process 3797 has `PPID` 3796, so it is the process that `1.exe` created.
- `./2.exe x` appears once. Its second thread is not visible here, because `ps -f` prints one line for each **process**.

### `ps -Lf`: One Line for Each Thread

The option `-L` adds the threads:

```bash
ps -Lf
```

```text
UID          PID    PPID     LWP  C NLWP STIME TTY          TIME CMD
student     3730    3724    3730  0    1 22:32 pts/1    00:00:00 -bash
student     3796    3730    3796  0    1 22:32 pts/1    00:00:00 ./1.exe x
student     3797    3796    3797  0    1 22:32 pts/1    00:00:00 ./1.exe x
student     3798    3730    3798  0    2 22:32 pts/1    00:00:00 ./2.exe x
student     3798    3730    3799  0    2 22:32 pts/1    00:00:00 ./2.exe x
student     3801    3730    3801  0    1 22:32 pts/1    00:00:00 ps -Lf
```

There are two new columns:

| Column | Meaning |
|---|---|
| `LWP` | The ID of the thread. Linux calls a thread a *light-weight process*, and that gives the three letters. |
| `NLWP` | The number of threads in this process. |

Now `./2.exe x` has two lines. Both lines have the same `PID`, 3798, and different `LWP` values, 3798 and 3799. `NLWP` is 2. This is **one process with two threads**.

`./1.exe x` also has two lines, but with two different `PID` values, and `NLWP` is 1 in each. These are **two processes with one thread each**.

| Program | `PID` | `LWP` | `NLWP` | What it is |
|---|---|---|---|---|
| `1.exe` | 3796 and 3797 | The same as the `PID`. | 1 | Two processes, each with one thread. |
| `2.exe` | 3798 on both lines | 3798 and 3799 | 2 | One process with two threads. |

The first thread of a process always has an `LWP` equal to the `PID`. We can see this in every line with `NLWP` 1.

### `ps -eLf`: The Whole System

`ps -Lf` shows only the processes of our terminal. The option `-e` shows **every** process on the system:

```bash
ps -eLf
```

On a busy system this listing is long. We keep the header line and the lines of our programs with `grep`:

```bash
ps -eLf | grep -E 'PID|exe'
```

```text
UID          PID    PPID     LWP  C NLWP STIME TTY          TIME CMD
student     3796    3730    3796  0    1 22:32 pts/1    00:00:00 ./1.exe x
student     3797    3796    3797  0    1 22:32 pts/1    00:00:00 ./1.exe x
student     3798    3730    3798  0    2 22:32 pts/1    00:00:00 ./2.exe x
student     3798    3730    3799  0    2 22:32 pts/1    00:00:00 ./2.exe x
student     3804    3730    3804  0    1 22:32 pts/1    00:00:00 grep -E PID|exe
```

The pattern `PID|exe` keeps the lines that contain `PID`, which is the header, or `exe`. The last line is `grep` itself, because its own command also contains these words.

We need `-e` in two cases: when we look from a second terminal, and when a process has lost its terminal.

### `--forest`: The Family Tree

In [section 5](#5-script-3-one-script-signals-another-vyberacsh), we followed the `PPID` column and drew the family by hand. `ps` can draw it for us:

```bash
ps -f --forest
```

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     3730    3724  0 22:32 pts/1    00:00:00 -bash
student     3796    3730  0 22:32 pts/1    00:00:00  \_ ./1.exe x
student     3797    3796  0 22:32 pts/1    00:00:00  |   \_ ./1.exe x
student     3798    3730  0 22:32 pts/1    00:00:00  \_ ./2.exe x
student     3805    3730  0 22:32 pts/1    00:00:00  \_ ps -f --forest
```

Every child is drawn under its parent and moved to the right. The same option works with `ps aux`, which shows the whole system:

```bash
ps aux --forest
```

```text
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.0  12020  4644 ?        Ss   14:07   0:00 sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups
root        3714  0.1  0.0  14576  6780 ?        Ss   22:32   0:00 sshd: student [priv]
student     3724  0.4  0.0  14836  4664 ?        S    22:32   0:00  \_ sshd: student@pts/1
student     3730  0.0  0.0   5016  3184 pts/1    Ss   22:32   0:00      \_ -bash
student     3796  0.0  0.0   2680  1148 pts/1    S    22:32   0:00          \_ ./1.exe x
student     3797  0.0  0.0   2680   724 pts/1    S    22:32   0:00          |   \_ ./1.exe x
student     3798  0.0  0.0  10876  1268 pts/1    Sl   22:32   0:00          \_ ./2.exe x
student     3806  0.0  0.0   7928  3032 pts/1    R+   22:32   0:00          \_ ps aux --forest
```

We read the tree from the top: `sshd` is our connection to the server, under it is our shell, and under the shell are our programs.

There are two things to see in the line of `./2.exe x`:

- The `STAT` column shows `Sl`. The letter `l` means that the process has more than one thread.
- The second thread is **not** drawn as a child. A thread is not a child of the process. It is a part of it.

A third tool draws the smallest picture:

```bash
pstree -p $$
```

```text
bash(3730)-+-1.exe(3796)---1.exe(3797)
           |-2.exe(3798)---{2.exe}(3799)
           `-pstree(3807)
```

`pstree` draws the tree that starts at the process we name. `$$` is our shell, and `-p` adds the PIDs. A name in curly braces is a thread: `{2.exe}(3799)` is the second thread of `2.exe`. This one picture shows the whole difference. `1.exe` has a child process, and `2.exe` has a thread.

### Clean Up

```bash
kill %1 %2
```

```text
[1]-  Terminated              ./1.exe x > /dev/null
[2]+  Terminated              ./2.exe x > /dev/null
```

After that, `ps -f` shows only `-bash` and `ps -f`. Job 1 had two processes, and `kill %1` ended both. Job 2 had two threads in one process, and `kill %2` ended that process with both threads.

### Our Routine for the Next Sections

| Step | Command |
|---|---|
| 1. Build after every change. | `make` |
| 2. Start the program in the background. | `./N.exe x &`, with `> /dev/null` when the output is in our way |
| 3. Look at it. | `ps -Lf` for threads, `ps -f --forest` for parents and children |
| 4. End it and check. | `kill %1`, then `ps -f` |

| Command | What it shows |
|---|---|
| `ps -f` | The processes of this terminal, with `PPID`. |
| `ps -Lf` | The same, with one line for each thread and the columns `LWP` and `NLWP`. |
| `ps -eLf` | Every process on the system, with threads. |
| `ps -f --forest` | The processes of this terminal as a tree. |
| `ps aux --forest` | Every process on the system as a tree. |
| `pstree -p $$` | A small tree that starts at our shell. Threads are in curly braces. |

[Back to top](#table-of-contents)

---

## 9. Program 1: One Process Becomes Two (`1.c`)

**Core idea:** `fork()` makes a copy of the running process. After the call there are two processes, and both run the same code. They can tell who is who only from the value that `fork()` returns.

```c
#include <stdio.h>
#include <sys/syscall.h>
#include <unistd.h>

//man syscall
//man fork
//man getpid

#define gettid() syscall(SYS_gettid)

int main (int argc, char * argcv[])
{
    int indefinite = argc > 1;
    pid_t pid = fork(); 
    if (pid == 0)
    {
        do {
            printf("executing child:  pid - %d; tid - %ld\n", getpid(), gettid());
            sleep(3);
        } while(indefinite);
    }
    else
    {
        do {
            printf("executing parent: pid - %d; tid - %ld\n", getpid(), gettid());
            sleep(2);
        } while(indefinite);
    }

    return 0;
}
```

### Run It

```bash
cd ~/lab8/procesy
./1.exe
```

```text
executing parent: pid - 4020; tid - 4020
executing child:  pid - 4021; tid - 4021
```

We started one program and got two lines from two different processes, with the PIDs 4020 and 4021. In each line, `tid` is the same number as `pid`. Each process has one thread, and [section 8](#8-seeing-processes-and-threads-with-ps) told us that the first thread has the same ID as its process.

### Anatomy

| Part | What it does |
|---|---|
| `#define gettid() syscall(SYS_gettid)` | Gives a short name to a request: ask Linux for the ID of the current thread. `getpid()` asks for the ID of the process. |
| `int indefinite = argc > 1;` | `argc` counts the words on the command line, and the name of the program is one of them. With no argument, `argc` is 1 and `indefinite` is 0. With any argument, `indefinite` is 1. |
| `pid_t pid = fork();` | Creates the second process. |
| `if (pid == 0) { ... }` | The part for the child. |
| `else { ... }` | The part for the parent. |
| `do { ... } while(indefinite);` | Runs the body once. It repeats the body for ever only when `indefinite` is 1. |
| `sleep(3)` and `sleep(2)` | The child waits three seconds, the parent two. |

### What `fork()` Does

```text
             one process (4020)
                     │
              pid = fork();
           ┌─────────┴──────────┐
     parent (4020)         child (4021)
     pid is 4021           pid is 0
     runs the else part    runs the if part
```

Before `fork()` there is one process. `fork()` creates a second one, the **child**, as a copy of the first one, the **parent**. The child has the same code and the same variables with the same values. It continues at the same place: just after `fork()`.

There is one difference between the two, and `man fork` describes it:

```text
On success, the PID of the child process is returned in the parent, and 0 is returned in the child.
```

So the program calls `fork()` once, and `fork()` returns twice, once in each process. The `if` then sends each process to its own part of the code.

### Experiment 1: See `fork()` Return Twice

With `vim 1.c`, we add one line before `fork()` and one line after it:

```c
    printf("before fork: I am %d\n", getpid());
    pid_t pid = fork(); 
    printf("after fork:  I am %d, fork returned %d\n", getpid(), pid);
```

```bash
make
./1.exe
```

```text
building 1.exe
before fork: I am 4046
after fork:  I am 4046, fork returned 4047
executing parent: pid - 4046; tid - 4046
after fork:  I am 4047, fork returned 0
executing child:  pid - 4047; tid - 4047
```

- The `before` line appears **once**. At that moment, only one process existed.
- The `after` line appears **twice**. One line of code ran in two processes.
- The parent, 4046, got 4047 from `fork()`, which is the PID of the child. The child, 4047, got 0.

We take a fresh copy of the file before we continue:

```bash
cp /public/priklady/procesy/1.c .
make
```

### The Prompt Comes Back Too Early

The command `time` runs a program and then prints how long it took. The line `real` is the time on the clock:

```bash
time ./1.exe
```

```text
executing parent: pid - 4024; tid - 4024
executing child:  pid - 4025; tid - 4025

real	0m2.003s
user	0m0.000s
sys	0m0.003s
```

The child sleeps for three seconds, but the command is finished after two. Our shell waits only for the process that it started, and that is the parent. The parent ends after its `sleep(2)`. It does not wait for its child.

We run the program again, and as soon as the prompt comes back, we look for the child:

```bash
./1.exe
ps -f
```

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     3954    3948  0 22:38 pts/2    00:00:00 -bash
student     4021       1  0 22:38 pts/2    00:00:00 ./1.exe
student     4022    3954  0 22:38 pts/2    00:00:00 ps -f
```

The child, 4021, is still alive for one more second. Its parent has ended, so its `PPID` is 1. It is an orphan, like the `sleep infinity` in [section 4](#4-script-2-a-number-on-request-losovacsh). One second later, a second `ps -f` does not show it any more.

### Run Forever and Look

With an argument, both processes stay in their loops:

```bash
./1.exe x &
```

```text
[1] 4026
executing parent: pid - 4026; tid - 4026
executing child:  pid - 4027; tid - 4027
executing parent: pid - 4026; tid - 4026
executing child:  pid - 4027; tid - 4027
executing parent: pid - 4026; tid - 4026
executing child:  pid - 4027; tid - 4027
executing parent: pid - 4026; tid - 4026
```

A parent line comes every two seconds and a child line every three seconds. Each process runs its own loop at its own speed.

```bash
ps -f --forest
```

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     3954    3948  0 22:38 pts/2    00:00:00 -bash
student     4026    3954  0 22:38 pts/2    00:00:00  \_ ./1.exe x
student     4027    4026  0 22:38 pts/2    00:00:00  |   \_ ./1.exe x
student     4028    3954  0 22:38 pts/2    00:00:00  \_ ps -f --forest
```

Both processes have the same name, `./1.exe x`, because the child is a copy of the parent. `ps -Lf` shows `NLWP` 1 for both.

### End the Child First

Parent and child are two separate processes, so we can end one of them and leave the other one alive. We start with the child:

```bash
kill 4027
ps -f --forest
```

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     3954    3948  0 22:38 pts/2    00:00:00 -bash
student     4026    3954  0 22:38 pts/2    00:00:00  \_ ./1.exe x
student     4027    4026  0 22:38 pts/2    00:00:00  |   \_ [1.exe] <defunct>
student     4030    3954  0 22:38 pts/2    00:00:00  \_ ps -f --forest
```

The parent continues to print its lines. The child does not run any more, but its line is still in the listing, with the name in brackets and the word `<defunct>`. A process in this state is called a **zombie**.

A zombie has ended. It uses no memory and no CPU time. Only its line in the list of processes is left, because Linux keeps the result of an ended child until the parent asks for it. Our parent never asks.

Now we end the parent too:

```bash
kill 4026
```

```text
[1]+  Terminated              ./1.exe x
```

After that, `ps -f` shows neither of them. When the parent ended, process 1 became the new parent of the zombie and collected it.

### End the Parent First

We start `./1.exe x &` again. This time the parent has the PID 4032 and the child 4033, and we end the parent:

```bash
kill 4032
```

```text
[1]+  Terminated              ./1.exe x
executing child:  pid - 4033; tid - 4033
executing child:  pid - 4033; tid - 4033
```

Bash reports that the job has ended, and `jobs` prints nothing. But the child still prints a line every three seconds.

```bash
ps -f
```

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     3954    3948  0 22:38 pts/2    00:00:00 -bash
student     4033       1  0 22:38 pts/2    00:00:00 ./1.exe x
student     4034    3954  0 22:38 pts/2    00:00:00 ps -f
```

The child is an orphan with `PPID` 1. There is no job any more, so `kill %1` cannot help. We use the PID:

```bash
kill 4033
```

| We end first | What we see | The name for it |
|---|---|---|
| The child | The child stays in the listing as `<defunct>`, until the parent ends. | Zombie |
| The parent | The child continues to run, with `PPID` 1. | Orphan |

`kill %1` avoids both problems. As we saw in section 8, it ends the parent and the child together.

### What We Learned

- `fork()` is called once and returns twice. The child is a copy of the parent. `fork()` returns 0 in the child and the PID of the child in the parent.
- Parent and child are separate processes. Each has its own PID and runs at its own speed, and each can be ended without the other.
- When a parent does not wait for its child, we get an orphan (the parent ends first) or a zombie (the child ends first).

[Back to top](#table-of-contents)

---

## 10. Program 2: One Process, Two Threads (`2.c`)

**Core idea:** `pthread_create()` starts a second thread inside the same process. The new thread does not get a copy of anything. It works with the same memory as the first thread.

```c
#include <pthread.h>
#include <stdio.h>
#include <sys/syscall.h>
#include <unistd.h>

//man pthread_create

#define gettid() syscall(SYS_gettid)
int indefinite;

void* child(void *args)
{
    do {
        printf("executing child: pid - %d tid - %ld\n", getpid(), gettid());
        sleep(3);
    } while(indefinite);
}

int main (int argc, char * argcv[])
{
    pthread_t p1;
    pthread_create(&p1, NULL, child, NULL);
    indefinite = argc > 1;

    do {
        printf("executing parent: pid - %d tid - %ld\n", getpid(), gettid());
        sleep(2);
    } while(indefinite);

    pthread_join(p1, NULL);

    return 0;
}
```

### Run It

```bash
./2.exe
```

```text
executing parent: pid - 4133 tid - 4133
executing child: pid - 4133 tid - 4134
```

The output looks almost the same as the output of `1.exe`. The difference is in the numbers:

| | `1.exe` | `2.exe` |
|---|---|---|
| `pid` in the two lines | Different: 4020 and 4021. | **The same**: 4133 and 4133. |
| `tid` in the two lines | Different, and each one is equal to its own `pid`. | Different: 4133 and 4134. Only the first one is equal to the `pid`. |

There is only one process here. The words `parent` and `child` in the output are just labels. From now on we say **main thread** for the one that runs `main`, and **second thread** for the one that runs `child`.

### Anatomy

| Part | What it does |
|---|---|
| `int indefinite;` | A **global** variable, because it is written outside every function. In `1.c` it was a local variable inside `main`. This difference becomes important in Experiment 1. |
| `void* child(void *args)` | The function that the new thread runs. A thread function must have this form: it takes one pointer and returns one pointer. |
| `pthread_t p1;` | A variable that will hold the ID of the new thread. |
| `pthread_create(&p1, NULL, child, NULL);` | Starts a new thread, which runs the function `child`. |
| `indefinite = argc > 1;` | Sets the global variable. This happens **after** the new thread has started. |
| `pthread_join(p1, NULL);` | Waits until the thread `p1` has finished. |

`pthread_create` has four arguments:

```text
pthread_create(&p1, NULL, child, NULL);
               │    │     │      └── the argument that child() receives; none here
               │    │     └───────── the function that the new thread runs
               │    └─────────────── special settings; NULL means the usual ones
               └──────────────────── where to store the ID of the new thread
```

Here we see the first difference from `fork()`. After `fork()`, the new process continues at the same place as the parent. After `pthread_create()`, the new thread starts at the beginning of the function that we name.

### Run Forever and Look

```bash
./2.exe x &
ps -Lf
```

```text
UID          PID    PPID     LWP  C NLWP STIME TTY          TIME CMD
student     4067    4061    4067  0    1 22:39 pts/2    00:00:00 -bash
student     4137    4067    4137  0    2 22:39 pts/2    00:00:00 ./2.exe x
student     4137    4067    4138  0    2 22:39 pts/2    00:00:00 ./2.exe x
student     4139    4067    4139  0    1 22:39 pts/2    00:00:00 ps -Lf
```

```bash
pstree -p $$
```

```text
bash(4067)-+-2.exe(4137)---{2.exe}(4138)
           `-pstree(4140)
```

The program prints `tid - 4137` and `tid - 4138` in its own lines. These are exactly the numbers in the `LWP` column and in the tree.

### A Signal Goes to the Whole Process

In `1.exe`, we could end the child and leave the parent alive. We try the same here. We send a signal to the ID of the second thread, 4138:

```bash
kill 4138
```

```text
[1]+  Terminated              ./2.exe x
```

After that, `ps -Lf` shows neither of the two lines. The whole program has ended. A signal that we send with `kill` is always for a **process**, and not for one thread. The default action of `SIGTERM` ends the process, and all its threads end with it.

### Experiment 1: Who Sees the Change?

This experiment shows the most important difference between a process and a thread. We make the same small change in `1.c` and in `2.c`: a global variable `value`, which only the child changes.

In `1.c`, we add one line above `main`, and we change the two loops:

```c
int value = 0;
```

```c
        do {
            value = value + 1;
            printf("executing child:  pid - %d; tid - %ld; value - %d\n", getpid(), gettid(), value);
            sleep(3);
        } while(indefinite);
```

```c
        do {
            printf("executing parent: pid - %d; tid - %ld; value - %d\n", getpid(), gettid(), value);
            sleep(2);
        } while(indefinite);
```

In `2.c`, we do the same: `int value = 0;` under `int indefinite;`, the line `value = value + 1;` in the loop of `child`, and `value - %d` with `value` in both `printf` lines.

```bash
make
./1.exe x &
```

We watch for seven seconds and end it with `kill %1`:

```text
executing parent: pid - 4185; tid - 4185; value - 0
executing child:  pid - 4186; tid - 4186; value - 1
executing parent: pid - 4185; tid - 4185; value - 0
executing child:  pid - 4186; tid - 4186; value - 2
executing parent: pid - 4185; tid - 4185; value - 0
executing child:  pid - 4186; tid - 4186; value - 3
executing parent: pid - 4185; tid - 4185; value - 0
```

```bash
./2.exe x &
```

Again we watch for seven seconds and end it with `kill %1`:

```text
executing parent: pid - 4187 tid - 4187 value - 0
executing child: pid - 4187 tid - 4188 value - 1
executing parent: pid - 4187 tid - 4187 value - 1
executing child: pid - 4187 tid - 4188 value - 2
executing parent: pid - 4187 tid - 4187 value - 2
executing child: pid - 4187 tid - 4188 value - 3
executing parent: pid - 4187 tid - 4187 value - 3
```

- **Two processes:** the child counts 1, 2, 3, but the parent prints 0 every time. The child counts in its own copy of `value`. The parent never sees it.
- **Two threads:** the main thread prints 1, 2, 3 after the second thread. There is only one `value`, and both threads use it.

```text
1.exe: two processes                       2.exe: one process

┌──────────────┐   ┌──────────────┐        ┌───────────────────────────────┐
│ parent       │   │ child        │        │           value = 3           │
│ value = 0    │   │ value = 3    │        │  main thread    second thread │
└──────────────┘   └──────────────┘        └───────────────────────────────┘
```

This also explains one detail of the original `2.c`. The line `indefinite = argc > 1;` comes **after** `pthread_create`, and the second thread still sees the new value, because `indefinite` is global and shared. In `1.c`, the variable is set **before** `fork()`, so the child gets the right value in its copy.

Shared memory is useful, because threads can work together on the same data. It is also dangerous, because two threads can change the same data at the same moment. [Section 12](#12-program-4-many-threads-one-shared-variable-4c) shows what goes wrong then.

### Experiment 2: What `pthread_join` Is For

We take fresh copies of both files:

```bash
cp /public/priklady/procesy/1.c /public/priklady/procesy/2.c .
```

In `2.c`, we add one line at the end of the function `child`, under the loop:

```c
    } while(indefinite);
    printf("child: finished\n");
```

```bash
make
time ./2.exe
```

```text
executing parent: pid - 4152 tid - 4152
executing child: pid - 4152 tid - 4153
child: finished

real	0m3.003s
user	0m0.000s
sys	0m0.002s
```

The second thread finishes its `sleep(3)` and prints its last line. The program takes three seconds. Now we switch off the line with `pthread_join`:

```c
    //pthread_join(p1, NULL);
```

```bash
make
time ./2.exe
```

```text
executing parent: pid - 4164 tid - 4164
executing child: pid - 4164 tid - 4165

real	0m2.002s
user	0m0.000s
sys	0m0.003s
```

The line `child: finished` is missing, and the program is one second shorter. The main thread finished its `sleep(2)` and returned from `main`. **When `main` returns, the whole process ends, with all its threads.** At that moment the second thread was in the middle of its `sleep(3)`. It never reached its last line.

`pthread_join` prevents this: the main thread waits until the second thread has finished.

We compare this with `1.exe` once more. There, the parent also ended after two seconds, and the child continued alone as an orphan. A thread cannot do that. It cannot live without its process.

We take a fresh copy of `2.c` and build again:

```bash
cp /public/priklady/procesy/2.c .
make
```

### What We Learned

| | A child process, from `fork()` | A thread, from `pthread_create()` |
|---|---|---|
| Where it starts | At the line after `fork()`. | At the beginning of the function that we name. |
| PID | A new one. | The same as the main thread. |
| Memory | Its own copy. | Shared with the other threads. |
| A signal | Reaches one process. | Reaches the process, and so all its threads. |
| When its creator ends | It continues, as an orphan. | It ends too. |
| How the creator waits for it | With the function `wait()`, which `1.c` does not use. | With `pthread_join()`. |

[Back to top](#table-of-contents)

---

## 11. Program 3: Many Child Processes (`3.c`)

**Core idea:** a loop can call `fork()` many times, so one parent gets many children. Every child has its own copy of all variables, and this parent does not wait for any of them.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int cnt = 0;
int indefinite = 0;

void printed(int num)
{
    printf("hello from child process ");
    printf("(%d) ", getpid());
    //fflush(stdout);  //skus odkomentovat :)
    //sleep(1);
    printf("num %d, cnt %d ", num, cnt);
    printf("\n");
    cnt = cnt+1;
    sleep(5);
}

int main (int argc, char * argv[])
{
    int number = atoi(argv[1]);
    int indefinite = argc > 2;
    for (int i = 0; i < number; i++)
    {
        pid_t pid = fork();
        if (pid == 0)
        {
            do {
                printed(i);
            } while(indefinite);
            return 0; //???
        }
    }

    printf("Zomrel som\n");
    return 0;
}
```

| The program contains | Meaning |
|---|---|
| `Zomrel som` | I have died. |
| `skus odkomentovat :)` | Try to uncomment this :) |

### Run It

We start the program as we started the first two, with no argument:

```bash
./3.exe
echo $?
```

```text
Segmentation fault (core dumped)
139
```

The program needs a number. The line `atoi(argv[1])` reads the first argument. When there is no argument, `argv[1]` points to nothing, and `atoi` tries to read memory that does not belong to the program. Linux stops the program with the signal `SIGSEGV`. This is the third source of signals from [section 1](#1-signals-in-one-page): Linux itself. The exit status confirms it: 139 is 128 + 11, and `kill -l 139` prints `SEGV`.

A word that is not a number does not crash the program:

```bash
./3.exe jj
```

```text
Zomrel som
```

`atoi` returns 0 for text that is not a number. The loop runs zero times, and there are no children.

Now we give it a real number:

```bash
./3.exe 3
```

```text
hello from child process (4292) num 0, cnt 0 
Zomrel som
hello from child process (4293) num 1, cnt 0 
hello from child process (4294) num 2, cnt 0 
```

There are three children, with the PIDs 4292 to 4294, and each one prints a line. The line of the parent is somewhere between them. The order can change from run to run.

### Anatomy

| Part | What it does |
|---|---|
| `int cnt = 0;` | A global counter. |
| `void printed(int num)` | The work of one child. It prints one line in four pieces, adds 1 to `cnt`, and sleeps five seconds. |
| `int number = atoi(argv[1]);` | Turns the first argument into a number: how many children we want. |
| `int indefinite = argc > 2;` | With a second argument, the children repeat their work for ever. This local variable hides the global one with the same name. |
| `for (...) { pid_t pid = fork(); ... }` | The parent calls `fork()` once in each pass of the loop. |
| `if (pid == 0) { ... return 0; }` | Only a child goes in here. It does its work, and then `return 0` ends the child. |
| `printf("Zomrel som\n"); return 0;` | The parent, after the loop. It prints its line and ends. It does not wait. |

### Three Things in the Output

**1. `num` is 0, 1, 2.** Each child gets a copy of `i` with the value that `i` had at the moment of its `fork()`.

**2. `cnt` is 0 in every line.** Every child runs `cnt = cnt+1`, and still the next child prints 0. Each child adds 1 in its own copy of `cnt`. This is the same thing that we saw with `value` in [section 10](#10-program-2-one-process-two-threads-2c).

**3. `Zomrel som` comes before the children have finished.** The parent does not wait:

```bash
time ./3.exe 3
```

```text
real	0m0.002s
```

The children sleep for five seconds, and the command is finished at once. A `ps -f` just after the prompt comes back shows them:

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     4222    4216  0 22:44 pts/2    00:00:00 -bash
student     4292       1  0 22:44 pts/2    00:00:00 ./3.exe 3
student     4293       1  0 22:44 pts/2    00:00:00 ./3.exe 3
student     4294       1  0 22:44 pts/2    00:00:00 ./3.exe 3
student     4295    4222  0 22:44 pts/2    00:00:00 ps -f
```

These are three orphans with `PPID` 1. They end by themselves after their five seconds.

### Children That Never End

With a second argument, every child stays in its loop:

```bash
./3.exe 3 x
```

```text
hello from child process (4302) num 0, cnt 0 
Zomrel som
hello from child process (4304) num 2, cnt 0 
hello from child process (4303) num 1, cnt 0 
hello from child process (4302) num 0, cnt 1 
hello from child process (4304) num 2, cnt 1 
hello from child process (4303) num 1, cnt 1 
hello from child process (4302) num 0, cnt 2 
hello from child process (4304) num 2, cnt 2 
hello from child process (4303) num 1, cnt 2 
```

The prompt comes back at once, because the parent has ended. But three children print a line every five seconds. Now `cnt` grows, and each child counts its own lines: 0, 1, 2. There are three separate counters.

We cannot end them in the usual ways:

- `jobs` prints nothing. The job was the parent, and the parent has ended.
- Ctrl+C does not reach them. They are not the foreground job.

We need their PIDs. They are in the output, and `ps -f` shows them too:

```bash
kill 4302 4303 4304
```

The PIDs of such children often follow each other. Bash can write a list like this for us. We test it with `echo` first:

```bash
echo kill 430{2..4}
```

```text
kill 4302 4303 4304
```

`{2..4}` stands for the numbers 2, 3, 4, and Bash puts each one after `430`. When the list is right, we run the command again without `echo`. A second way is `killall 3.exe`, which finds the processes by name.

### Experiment 1: A Line in Pieces

The function `printed` builds its line with four `printf` calls. Two lines between them are switched off, and one comment asks us to switch them on. We start with the `sleep` only:

```c
    printf("(%d) ", getpid());
    //fflush(stdout);  //skus odkomentovat :)
    sleep(1);
    printf("num %d, cnt %d ", num, cnt);
```

```bash
make
./3.exe 3
```

```text
Zomrel som
hello from child process (4319) num 0, cnt 0 
hello from child process (4320) num 1, cnt 0 
hello from child process (4321) num 2, cnt 0 
```

The lines come one second later, and they are whole. This is a surprise. Each child waited one second in the middle of its line, and still no line is mixed with another.

The reason is that `printf` does not write to the screen at once. It collects the text in a **buffer**, which is a piece of memory inside the process. It writes the buffer to the screen when a newline arrives. So each child writes its whole line in one piece.

Now we switch on the other line too:

```c
    printf("(%d) ", getpid());
    fflush(stdout);  //skus odkomentovat :)
    sleep(1);
    printf("num %d, cnt %d ", num, cnt);
```

```bash
make
./3.exe 3
```

```text
Zomrel som
hello from child process (4334) hello from child process (4335) hello from child process (4336) num 0, cnt 0 
num 1, cnt 0 
num 2, cnt 0 
```

`fflush(stdout)` means "write the buffer to the screen now". Each child writes the first half of its line and then sleeps. During that second, the other children write their first halves. The second halves follow later, and the lines are mixed.

So several processes can share one screen without trouble only as long as each of them writes whole lines. We come back to this buffer in [section 17](#17-program-8-our-own-printf-8c).

### Experiment 2: The `return 0` with the Question Marks

We take a fresh copy and switch off the line that has `//???` after it:

```bash
cp /public/priklady/procesy/3.c .
```

```c
            do {
                printed(i);
            } while(indefinite);
            //return 0; //???
```

```bash
make
./3.exe 3
```

We wait fifteen seconds:

```text
Zomrel som
hello from child process (4354) num 0, cnt 0 
hello from child process (4355) num 1, cnt 0 
hello from child process (4356) num 2, cnt 0 
Zomrel som
Zomrel som
Zomrel som
hello from child process (4358) num 2, cnt 1 
hello from child process (4357) num 1, cnt 1 
hello from child process (4359) num 2, cnt 1 
Zomrel som
Zomrel som
Zomrel som
hello from child process (4360) num 2, cnt 2 
Zomrel som
```

We asked for three children. We count seven `hello` lines and eight `Zomrel som` lines.

Without `return 0`, a child does not end after its work. It is a copy of the parent, so it stands inside the same `for` loop. It goes on with the loop and calls `fork()` itself. Its children do the same.

```text
parent
├── child (num 0, cnt 0)
│   ├── child (num 1, cnt 1)
│   │   └── child (num 2, cnt 2)
│   └── child (num 2, cnt 1)
├── child (num 1, cnt 0)
│   └── child (num 2, cnt 1)
└── child (num 2, cnt 0)
```

- There are **eight processes**, which is 2 × 2 × 2. Every pass of the loop doubles the number of processes.
- Seven of them are children, and each one prints one `hello` line.
- All eight leave the loop in the end, and each one prints `Zomrel som`.
- `cnt` tells the story of each process. A child copies `cnt` from its parent at the moment of `fork()`. The line with `cnt 2` comes from a process whose parent and grandparent had both printed before.

So this one `return 0` keeps a child from acting like a parent. With the argument 10, the program would create 1024 processes. We do not try big numbers here: they can block the server for everybody.

We take a fresh copy again:

```bash
cp /public/priklady/procesy/3.c .
make
```

### What We Learned

- A program that does not check its arguments can be stopped by Linux with `SIGSEGV`.
- Every child has its own copy of all variables. A change in one child is not visible in the parent or in the other children.
- A parent that does not wait leaves orphans. When they never end, we must find them and end them by PID.
- A child must end after its work. If it does not, it continues with the code of the parent.
- `printf` collects text in a buffer and writes it when a newline arrives.

[Back to top](#table-of-contents)

---

## 12. Program 4: Many Threads, One Shared Variable (`4.c`)

**Core idea:** threads share memory. `4.c` gives every thread the address of the same variable, `i`, while the main thread keeps changing it. The result depends on timing, and it is different on every run.

```c
#include <assert.h>
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

volatile int cnt  = 0;
int j = 0;
void *printed(void *num)
{
    sleep(1); //skus ma presuvat
    printf("hello from thread ");
    printf("%d - %d", *(int *)num, j); //#1
    //printf("%d - %d", (int)(intptr_t)num, j); //#2
    printf("\n");
    cnt = cnt+1;
    return NULL;
}

int main(int argc, char *argv[])
{
    int number = atoi(argv[1]);
    pthread_t *ctx = malloc(sizeof(pthread_t)*number);
    assert(ctx);
    int i;
    for (i = 0; i < number; ++i, ++j) {
        assert(pthread_create(ctx+i, NULL, printed, &i) == 0); //#1
        //assert(pthread_create(ctx+i, NULL, printed, (void *)(intptr_t)i) == 0); //#2
    }
    sleep(1); // skus ma presuvat
    for (i = 0; i < number; ++i) {
        assert(pthread_join(ctx[i], NULL) == 0);
    }

    printf("Uspesne bolo vykonanych '%d' printerov\n", cnt);
    return 0;
}
```

| The program contains | Meaning |
|---|---|
| `skus ma presuvat` | Try to move me. |
| `Uspesne bolo vykonanych '5' printerov` | '5' printers ran successfully. |

### Run It

Like `3.exe`, this program needs a number, and it ends with `Segmentation fault` without one. We run it three times with the same number:

```bash
./4.exe 5
./4.exe 5
./4.exe 5
```

```text
hello from thread 0 - 5
hello from thread hello from thread 0 - 5
hello from thread 1 - 5
0 - 5
hello from thread 1 - 5
Uspesne bolo vykonanych '5' printerov
```

```text
hello from thread 5 - 5
hello from thread 5 - 5hello from thread 
5 - 5
hello from thread hello from thread 1 - 5
1 - 5
Uspesne bolo vykonanych '5' printerov
```

```text
hello from thread hello from thread 0 - 5
hello from thread 0 - 5
hello from thread 0 - 5
0 - 5
hello from thread 0 - 5
Uspesne bolo vykonanych '5' printerov
```

We would expect five tidy lines with the numbers 0 to 4. We get something else:

- **The first number is wrong.** We see 0, 1, and 5, some of them several times, and the picture changes with every run.
- **Some lines are broken.** `hello from thread` appears twice on one line, and a pair of numbers stands alone on the next line.
- **The last line is right.** Five threads did run.

These are two separate problems. We take the numbers first.

### Anatomy

| Part | What it does |
|---|---|
| `volatile int cnt = 0;` and `int j = 0;` | Two global variables, so all threads share them. `volatile` tells the compiler that the variable can change at any moment. |
| `void *printed(void *num)` | The function that every thread runs. `num` is the pointer that the thread receives. |
| `sleep(1); //skus ma presuvat` | Every thread first sleeps for one second. |
| The three `printf` lines | Build one line in three pieces. `*(int *)num` means "the `int` that `num` points to". The second number is the global `j`. |
| `cnt = cnt+1;` | Counts the threads that have printed. |
| `pthread_t *ctx = malloc(...)` | Gets memory for the IDs of `number` threads. |
| `assert(x)` | Stops the program with a message when `x` is false. |
| The first `for` loop | Creates the threads. Every thread gets `&i`, the **address** of `i`. Each pass adds 1 to `i` and to `j`. |
| `sleep(1); // skus ma presuvat` | The main thread sleeps for one second. |
| The second `for` loop | Waits for every thread with `pthread_join`. It uses the **same** variable `i` again. |

### Why the Numbers Are Wrong

The key is `&i`. Every thread receives the same address. No thread has a number of its own. All of them look at one variable, which belongs to the main thread, and the main thread keeps changing it.

```text
time     main thread                        the five threads        i
0.0 s    loop 1: creates five threads       start their sleep(1)    0 → 5
0.0 s    sleep(1)                           sleeping                5
1.0 s    loop 2: sets i = 0 and waits       wake up and read i      0, later 1, 2, ...
         for thread 0, then for thread 1
```

At 1.0 s, two things happen at the same moment. The threads wake up and read `i`. The main thread wakes up and sets `i` back to 0 for its second loop. Nobody decides who is first:

- A thread that reads before the main thread sees **5**.
- A thread that reads just after sees **0**.
- A thread that reads a little later sees **1**, because the main thread has moved on to wait for the next thread.

The second number is always 5. Only the first loop changes `j`, and after that loop nobody touches it.

A result that depends on who is faster has a name: a **race condition**.

### Experiment 1: Move the `sleep(1)` Lines

Both `sleep(1)` lines carry the comment "try to move me". We move the first one. In the function `printed`, we take `sleep(1)` from the beginning and put it at the end:

```c
    printf("hello from thread ");
    printf("%d - %d", *(int *)num, j); //#1
    //printf("%d - %d", (int)(intptr_t)num, j); //#2
    printf("\n");
    cnt = cnt+1;
    sleep(1);
    return NULL;
```

```bash
make
./4.exe 5
./4.exe 5
```

```text
hello from thread 3 - 3
hello from thread 3 - 3
hello from thread 4 - 4
hello from thread 4 - 4
hello from thread 5 - 5
Uspesne bolo vykonanych '5' printerov
```

```text
hello from thread 2 - 2
hello from thread 3 - 3
hello from thread 3 - 3
hello from thread 5 - 5
hello from thread 5 - 5
Uspesne bolo vykonanych '5' printerov
```

Now each thread prints as soon as it starts, while the main thread is still in its first loop. The two numbers are equal, because `i` and `j` grow together in that loop. But starting a thread takes a little time. When a new thread finally runs, the main thread has already gone on. So two threads often see the same value, and 0 does not appear at all.

We take a fresh copy and change the other `sleep(1)`. This time we switch off the one in `main`:

```bash
cp /public/priklady/procesy/4.c .
```

```c
    //sleep(1); // skus ma presuvat
```

```bash
make
./4.exe 5
./4.exe 5
```

```text
hello from thread 0 - 5
hello from thread 0 - 5
hello from thread 0 - 5
hello from thread 0 - 5
hello from thread 3 - 5
Uspesne bolo vykonanych '5' printerov
```

```text
hello from thread 0 - 5
hello from thread 0 - 5
hello from thread 0 - 5
hello from thread 0 - 5
hello from thread 0 - 5
Uspesne bolo vykonanych '5' printerov
```

The main thread goes to its second loop at once and sets `i` to 0 long before the threads wake up. Almost every thread sees 0.

| Where the `sleep(1)` lines are | Typical first numbers | Why |
|---|---|---|
| As in the original | 5, 0, 1 | The threads read `i` at the moment when the main thread sets it back to 0. |
| The thread sleeps after it prints | 2 to 5, often in pairs | The threads read `i` while the first loop is still running. |
| The main thread does not sleep | Mostly 0 | The main thread sets `i` to 0 before the threads wake up. |

We did not change the logic of the program at all. We only changed where it waits, and the output changed. A program that gives the right result only with lucky timing is not a correct program.

### Experiment 2: Give Each Thread Its Own Number

We take a fresh copy again. The file has two lines with the mark `#1` and two with the mark `#2`. We switch off the `#1` lines and switch on the `#2` lines:

```bash
cp /public/priklady/procesy/4.c .
```

```c
    //printf("%d - %d", *(int *)num, j); //#1
    printf("%d - %d", (int)(intptr_t)num, j); //#2
```

```c
        //assert(pthread_create(ctx+i, NULL, printed, &i) == 0); //#1
        assert(pthread_create(ctx+i, NULL, printed, (void *)(intptr_t)i) == 0); //#2
```

```bash
make
./4.exe 5
./4.exe 5
```

```text
hello from thread 1 - 5
hello from thread 2 - 5
hello from thread 4 - 5
hello from thread 0 - 5
hello from thread 3 - 5
Uspesne bolo vykonanych '5' printerov
```

```text
hello from thread 0 - 5
hello from thread 3 - 5
hello from thread 2 - 5
hello from thread 1 - 5
hello from thread 4 - 5
Uspesne bolo vykonanych '5' printerov
```

Every number from 0 to 4 appears exactly once. The difference is in what the thread receives:

| Variant | The thread receives | Result |
|---|---|---|
| `#1`: `&i` | The **address** of `i`. The thread reads `i` later, when it has already changed. | Wrong numbers. |
| `#2`: `(void *)(intptr_t)i` | The **value** of `i` at that moment, packed into the pointer argument. | Each thread has its own number. |

The fourth argument of `pthread_create` must be a pointer. Variant `#2` does not put an address there. It puts the number itself there, and the two casts `(void *)(intptr_t)` only make the types fit. Inside the thread, `(int)(intptr_t)num` unpacks the number again.

Two things in this output are still worth a look:

- The second number is still 5. `j` is global, and every thread reads it directly, after the first loop has ended.
- The lines are not in the order 0, 1, 2, 3, 4. All threads wake up at the same moment, and nothing says who prints first.

### Two Problems That Are Still There

**Broken lines.** Even with variant `#2`, a run can look like this:

```text
hello from thread hello from thread 1 - 5
hello from thread 2 - 5
0 - 5
hello from thread 4 - 5
hello from thread 3 - 5
Uspesne bolo vykonanych '5' printerov
```

One line is made by three `printf` calls. Between two of these calls, another thread can print a piece of its own line. In `3.c`, every child process had its own buffer, so the lines stayed whole. Here all threads share one buffer and one screen.

**The counter.** `cnt = cnt+1` looks like one step, but it is three: read `cnt`, add 1, write the result back. Two threads can read the same old value. Then both write the same new value, and one count is lost. In our runs the count was right, also with `./4.exe 200`. But nothing in the program guarantees it.

Both problems have the same form. Several steps belong together, and another thread can come in between them. We need a way to say "only one thread at a time may be here". The next two sections build it.

One more number is useful later:

```bash
time ./4.exe 5
```

```text
real	0m1.004s
```

Each of the five threads sleeps for one second, but they all sleep at the same time. The whole program takes one second.

We take a fresh copy and build again:

```bash
cp /public/priklady/procesy/4.c .
make
```

### What We Learned

- Threads share all global variables, and also everything that they receive as an address.
- When we pass an address, the thread sees every later change. When we pass a value, the thread has its own copy.
- A race condition is a result that depends on timing. Moving one `sleep` is enough to change it.
- Steps that belong together, like three `printf` calls or read-add-write, can be interrupted by another thread.

[Back to top](#table-of-contents)

---

## 13. Semaphores and the Helper Library (`os_base.h`, `os_base.c`)

**Core idea:** a semaphore is a counter that can make a thread wait. It is the tool for both problems that [section 12](#12-program-4-many-threads-one-shared-variable-4c) left open. Programs 5, 6, and 8 use it through a small helper file, which prints a message at every step. So we can watch what the semaphores do.

### What a Semaphore Is

A semaphore is a number with two operations:

| Operation | Other names | What it does |
|---|---|---|
| **down** | wait, P | When the number is above 0, it subtracts 1, and the thread goes on. When the number is 0, the thread stops here and waits. We say that the thread is **blocked**. |
| **up** | post, V | Adds 1. When a thread is waiting in a down, one waiting thread wakes up, takes that 1, and goes on. |

A picture helps: a board with keys. The start value is the number of keys on the board. **Down** means "take a key", and a thread that finds no key waits at the board. **Up** means "hang a key back", and when a thread is waiting there, it takes the key at once.

Two facts make a semaphore useful:

1. **The number never goes below 0.** A thread that would make it negative waits.
2. **Down and up are each one unbreakable step.** Linux guarantees that no other thread can come in between. This is exactly what `cnt = cnt+1` did not have.

The start value decides what a semaphore is good for:

| Start value | Use | We see it in |
|---|---|---|
| 1 | A **guard**. Only one thread at a time can be between a down and the next up. | [Section 14](#14-program-5-a-semaphore-as-a-guard-5c) |
| 0 | A **signal**. A thread waits in a down until another thread says "go" with an up. | [Section 15](#15-program-6-threads-in-a-fixed-order-6c) |
| n | A **limit**. At most n threads at a time. | An experiment in section 14 |

### The Functions in C

The functions come from `#include <semaphore.h>`:

| Code | Meaning |
|---|---|
| `sem_t s;` | A variable that holds one semaphore. |
| `sem_init(&s, 0, 1);` | Prepares the semaphore. The third argument is the start value. The second argument, 0, says that threads of one process use it. |
| `sem_wait(&s);` | Down. |
| `sem_post(&s);` | Up. |
| `sem_destroy(&s);` | We do not need the semaphore any more. |

### The Helper Macros

Our programs do not call these functions directly. They use macros from `os_base.h`. A macro does the same work and also prints a message:

| Macro | Does the same as | Prints |
|---|---|---|
| `OS_SEM_INIT(s, n)` | `sem_init(&s, 0, n)` | Nothing. |
| `OS_SEM_DOWN(s)` | `sem_wait(&s)` | `name: os_sem_down on 's' entering` when the number is above 0, and `... blocked` when it is 0. |
| `OS_SEM_UP(s)` | `sem_post(&s)` | `name: os_sem_up on 's'` |
| `OS_SEM_DESTROY(s)` | `sem_destroy(&s)` | Nothing. |
| `OS_WORK()` | Waits one second, as if the thread did some work. | `name: ---work---` |
| `OS_CS_WORK()` | The same, and it also checks that only one thread is inside. | `name: ---CS-work---`, or a line with `ERROR` |
| `os_base_init(a, b)` | Prepares the helper. `a` is `TRUE` to switch on the watchdog. `b` is `TRUE` when we work with threads. | `Start` |
| `os_base_destroy()` | Closes the helper. | `Stop` |

The `name` at the start of a message is the name of the function in which the macro stands, for example `main` or `printed`. One macro from `os_base.h` shows how this works:

```c
#define OS_SEM_DOWN(pSem) \
    os_sem_down(&pSem, #pSem, __FUNCTION__)
```

`#pSem` turns the name of the variable into text, and `__FUNCTION__` is the name of the current function. So one short line in our program gives a complete message. The function that does the work is in `os_base.c`:

```c
void os_sem_down(sem_t * pSem, const char * semName, const char * threadName)
{
    sem_wait(&printGuard);
    int value = 0;
    sem_getvalue(pSem, &value);
    printf("%s: os_sem_down on '%s' %s\n", threadName, semName, (value > 0) ? "entering" : "blocked");
    sem_post(&printGuard);
    sem_wait(pSem);
}
```

The function reads the current number with `sem_getvalue`, prints `entering` or `blocked`, and then does the real down with `sem_wait(pSem)`.

There is one more thing to see here. The helper uses a semaphore of its own, `printGuard`. It does a down before its `printf` and an up after it. So messages from two threads can never mix. This is the repair for the broken lines of section 12, in three lines of code.

### Try It: One Semaphore, One Thread

Before we use semaphores with many threads, we watch one semaphore in the simplest program. With `vim 9.c`, we write:

```c
#include <pthread.h>
#include <semaphore.h>

#include "os_base.h"

sem_t s;

int main()
{
    os_base_init(FALSE, TRUE);
    OS_SEM_INIT(s, 2);

    OS_SEM_DOWN(s);
    OS_SEM_DOWN(s);
    OS_SEM_UP(s);
    OS_SEM_DOWN(s);

    OS_SEM_DESTROY(s);
    os_base_destroy();
    return 0;
}
```

```bash
make
./9.exe
```

```text
building 9.exe
Start
main: os_sem_down on 's' entering
main: os_sem_down on 's' entering
main: os_sem_up on 's'
main: os_sem_down on 's' entering
Stop
```

We follow the number through the program:

| Line of the program | Number before | Number after | Message |
|---|---|---|---|
| `OS_SEM_INIT(s, 2);` | | 2 | |
| `OS_SEM_DOWN(s);` | 2 | 1 | `entering` |
| `OS_SEM_DOWN(s);` | 1 | 0 | `entering` |
| `OS_SEM_UP(s);` | 0 | 1 | `os_sem_up` |
| `OS_SEM_DOWN(s);` | 1 | 0 | `entering` |

Every down found a number above 0, so the thread never had to wait.

### One Down Too Many

We change two things. In the first line of `main`, we switch on the watchdog. Under the last `OS_SEM_DOWN(s);`, we add two lines:

```c
    os_base_init(TRUE, TRUE);
```

```c
    OS_SEM_DOWN(s);
    OS_WORK();
    OS_SEM_DOWN(s);
```

```bash
make
./9.exe
```

```text
building 9.exe
Start
main: os_sem_down on 's' entering
main: os_sem_down on 's' entering
main: os_sem_up on 's'
main: os_sem_down on 's' entering
main: ---work---
main: os_sem_down on 's' blocked
ERROR: It is probable we have deadlock kill program with ctrl-C
ERROR: It is probable we have deadlock kill program with ctrl-C
ERROR: It is probable we have deadlock kill program with ctrl-C
```

The last down finds the number 0, so the message is `blocked`, and the thread waits for an up. But this program has only one thread. Nobody else can do the up, so the thread waits for ever. A state in which threads wait for something that can never happen is called a **deadlock**.

The `ERROR` lines come from the **watchdog**. It is one more thread, which the helper starts. It looks once a second. When no thread has done `OS_WORK()` or `OS_CS_WORK()` for five seconds, it prints the warning. The watchdog cannot repair anything. It only tells us that something is wrong. Without it, the program would wait in silence.

We end the program with Ctrl+C and remove our test:

```bash
rm 9.c 9.exe
```

### What We Learned

- A semaphore is a number that never goes below 0. A down at 0 waits. An up adds 1 and wakes one waiting thread.
- The start value decides the use: 1 for a guard, 0 for a signal, n for a limit.
- The helper macros do the same as `sem_wait` and `sem_post`, and they print `entering`, `blocked`, and `os_sem_up`. The watchdog warns us about a probable deadlock.

[Back to top](#table-of-contents)

---

## 14. Program 5: A Semaphore as a Guard (`5.c`)

**Core idea:** a semaphore with the start value 1 works as a guard. Only one thread at a time can run the code between the down and the up. This repairs the broken lines and the counter of `4.c`.

```c
#include <assert.h>
#include <pthread.h>
#include <semaphore.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

#include "os_base.h"

sem_t guard;
volatile int cnt = 0;

void *printed(void *num)
{
    OS_SEM_DOWN(guard);
    sleep(1);
    printf("hello from thread ");
    printf("%d", *(int *)num);
    printf("\n");
    cnt = cnt+1;
    OS_SEM_UP(guard);
    return NULL;
}

int main(int argc, char *argv[])
{
    os_base_init(FALSE, TRUE);
    OS_SEM_INIT(guard, 1);

    int number = atoi(argv[1]);
    pthread_t *ctx = malloc(sizeof(pthread_t)*number);
    assert(ctx);
    int i;
    for (i = 0; i < number; ++i) {
        assert(pthread_create(ctx+i, NULL, printed, &i) == 0);
    }
    for (i = 0; i < number; ++i) {
        assert(pthread_join(ctx[i], NULL) == 0);
    }

    printf("Uspesne bolo vykonanych '%d' printerov\n", cnt);

    OS_SEM_DESTROY(guard);
    os_base_destroy();

    return 0;
}
```

The program is `4.c` with a semaphore added. It also needs a number as its argument. Without one, it prints `Start` and then ends with `Segmentation fault`.

### Run It

```bash
./5.exe 3
```

```text
Start
printed: os_sem_down on 'guard' entering
printed: os_sem_down on 'guard' blocked
printed: os_sem_down on 'guard' blocked
hello from thread 0
printed: os_sem_up on 'guard'
hello from thread 1
printed: os_sem_up on 'guard'
hello from thread 2
printed: os_sem_up on 'guard'
Uspesne bolo vykonanych '3' printerov
Stop
```

We read the output step by step:

1. `Start` comes from the helper.
2. The three threads reach `OS_SEM_DOWN(guard)` almost at the same moment. The first one finds the number 1, so it is `entering`, and the number becomes 0. The other two find 0, so they are `blocked`.
3. One second later, the first thread prints its line and does the up. One blocked thread wakes up and goes in. The helper prints no new message for it: `blocked` was its message, and now it simply continues.
4. The same happens once more for the third thread.
5. All three threads were counted, and the helper prints `Stop`.

The `hello` lines are whole, and they come one by one, a second apart.

### Anatomy

| Part | What it does |
|---|---|
| `sem_t guard;` | One global semaphore, shared by all threads. |
| `os_base_init(FALSE, TRUE);` | Prepares the helper: no watchdog, and we work with threads. |
| `OS_SEM_INIT(guard, 1);` | The start value is 1: there is one key. |
| `OS_SEM_DOWN(guard);` | The first line of the thread function: take the key, or wait for it. |
| `sleep(1)`, the three `printf` lines, and `cnt = cnt+1` | The guarded part. |
| `OS_SEM_UP(guard);` | Give the key back. |
| `OS_SEM_DESTROY(guard);` and `os_base_destroy();` | Tidy up at the end. |

```text
OS_SEM_DOWN(guard);        ← only one thread gets past this line
    sleep(1);
    printf(...); printf(...); printf(...);
    cnt = cnt+1;
OS_SEM_UP(guard);          ← now the next thread can go in
```

The code between the down and the up is called a **critical section**. The rule "only one thread at a time" is called **mutual exclusion**. It solves both open problems of `4.c`:

- The three `printf` calls stay together, so no line is broken.
- No other thread can run `cnt = cnt+1` at the same time, so no count is lost.

### The Price Is Time

```bash
time ./5.exe 5
```

```text
real	0m5.004s
```

`4.exe 5` needed one second, and `5.exe 5` needs five. With the guard, the threads do not sleep at the same time. They stand in a queue, and each one has its second alone. The semaphore made the program correct, and it also made it as slow as a program with no threads.

### Experiment 1: Guard Only What Needs a Guard

The `sleep(1)` stands for work that does not touch any shared data. Such work does not need the guard. We move `sleep(1)` above the down:

```c
void *printed(void *num)
{
    sleep(1);
    OS_SEM_DOWN(guard);
    printf("hello from thread ");
    printf("%d", *(int *)num);
    printf("\n");
    cnt = cnt+1;
    OS_SEM_UP(guard);
    return NULL;
}
```

```bash
make
time ./5.exe 5
```

```text
building 5.exe
Start
printed: os_sem_down on 'guard' entering
hello from thread 0
printed: os_sem_up on 'guard'
printed: os_sem_down on 'guard' entering
hello from thread 0
printed: os_sem_up on 'guard'
printed: os_sem_down on 'guard' entering
hello from thread 2
printed: os_sem_up on 'guard'
printed: os_sem_down on 'guard' entering
hello from thread 3
printed: os_sem_up on 'guard'
printed: os_sem_down on 'guard' entering
hello from thread 3
printed: os_sem_up on 'guard'
Uspesne bolo vykonanych '5' printerov
Stop

real	0m1.003s
```

The program takes one second again, the lines are whole, and the count is right. All threads sleep at the same time, outside the guard. Then they go through the guard quickly, one after another. Every down says `entering`: the critical section is now so short that the thread before has already left it.

This gives us a rule: **we keep a critical section as short as possible.**

But the numbers in this output are 0, 0, 2, 3, 3. They are wrong.

### The Numbers Were Right by Luck

In the first run, the numbers were 0, 1, 2, and with ten threads they are 0 to 9. They look right. But `5.c` still gives every thread `&i`, like variant `#1` of `4.c`. So why did it work?

A thread prints `i` at the moment when it is inside the guard. At that moment the main thread is in its second loop, and there `i` is the number of threads that it has already collected. The threads go through the guard one per second, in the order in which they were created, and the main thread collects them in the same order. So thread number k reads `i` just when `i` is k. The number is right, but for the wrong reason.

Experiment 1 changed the timing, and the luck was gone.

So a semaphore gives us mutual exclusion and nothing more. It does not repair a thread that reads a variable that is not its own. That needs the repair from section 12: pass the value, and not the address.

### Experiment 2: A Different Start Value

We take a fresh copy and change only the start value, from 1 to 2:

```bash
cp /public/priklady/procesy/5.c .
```

```c
    OS_SEM_INIT(guard, 2);
```

```bash
make
time ./5.exe 6
```

```text
building 5.exe
Start
printed: os_sem_down on 'guard' entering
printed: os_sem_down on 'guard' entering
printed: os_sem_down on 'guard' blocked
printed: os_sem_down on 'guard' blocked
printed: os_sem_down on 'guard' blocked
printed: os_sem_down on 'guard' blocked
hello from thread 0
printed: os_sem_up on 'guard'
hello from thread 0
printed: os_sem_up on 'guard'
hello from thread 2
printed: os_sem_up on 'guard'
hello from thread 2
printed: os_sem_up on 'guard'
hello from thread 4
printed: os_sem_up on 'guard'
hello from thread 4
printed: os_sem_up on 'guard'
Uspesne bolo vykonanych '6' printerov
Stop

real	0m3.004s
```

Now there are two keys. Two threads are `entering`, and four are `blocked`. Two threads are inside at the same time, so six threads need three seconds.

A semaphore with a start value above 1 limits the number of threads. But it is not mutual exclusion any more. Two threads are in the critical section together, so broken lines and lost counts are possible again. The numbers also come in pairs, 0, 0, 2, 2, 4, 4, because two threads read `i` at the same moment.

Now we try the start value 0, and we switch on the watchdog:

```c
    os_base_init(TRUE, TRUE);
    OS_SEM_INIT(guard, 0);
```

```bash
make
./5.exe 3
```

```text
building 5.exe
Start
printed: os_sem_down on 'guard' blocked
printed: os_sem_down on 'guard' blocked
printed: os_sem_down on 'guard' blocked
ERROR: It is probable we have deadlock kill program with ctrl-C
ERROR: It is probable we have deadlock kill program with ctrl-C
```

There is no key from the beginning. No thread can go in, so no thread ever reaches the up. This is a deadlock, and we end it with Ctrl+C.

| Start value | Threads inside at one time | Time for N threads | Result |
|---|---|---|---|
| 1 | 1 | N seconds | Correct. This is mutual exclusion. |
| 2 | 2 | N / 2 seconds | Faster, but not safe. |
| 0 | 0 | It never ends. | Deadlock. |

We take a fresh copy and build again:

```bash
cp /public/priklady/procesy/5.c .
make
```

### What We Learned

- A semaphore with the start value 1, a down before and an up after, gives mutual exclusion for a critical section.
- Mutual exclusion costs time, because threads must wait. So we keep the critical section short.
- A semaphore does not repair other mistakes. The shared `&i` is still wrong in `5.c`.
- The start value matters. With 2, the guard lets two threads in. With 0, nobody gets in.

[Back to top](#table-of-contents)

---

## 15. Program 6: Threads in a Fixed Order (`6.c`)

**Core idea:** a semaphore with the start value 0 works as a signal between threads. A thread waits in a down until the thread before it says "I have finished" with an up. With a few such semaphores, we make six threads run in the order of a diagram.

```c
/*
 * Napiste program, ktory usporiada thready podla poradia urcenom na obrazku.
 * Na dosiahnutie ciela pouzite minimum prostriedkov synchronizacie
 * 
 *           ____P3____P4____
 *          /                \
 *   P1___P2________P5________P6
 *
 */
#include <pthread.h>
#include <semaphore.h>

#include "os_base.h"

sem_t p1_p2;
sem_t p2_p3p5;
sem_t p3_p4;
sem_t p4p5_p6;

void* P1(void *args)
{
    OS_WORK();
    OS_SEM_UP(p1_p2);
}

void* P2(void *args)
{
    OS_SEM_DOWN(p1_p2);
    OS_WORK();
    OS_SEM_UP(p2_p3p5);
    OS_SEM_UP(p2_p3p5);
}

void* P3(void *args)
{
    OS_SEM_DOWN(p2_p3p5);
    OS_CS_WORK();
    OS_SEM_UP(p3_p4);
}

void* P4(void *args)
{
    OS_SEM_DOWN(p3_p4);
    OS_CS_WORK();
    OS_SEM_UP(p4p5_p6);
}

void* P5(void *args)
{
    OS_SEM_DOWN(p2_p3p5);
    OS_CS_WORK();
    OS_SEM_UP(p4p5_p6);
}

void* P6(void *args)
{
    OS_SEM_DOWN(p4p5_p6);
    OS_SEM_DOWN(p4p5_p6);
    OS_WORK();
}

int main (int argc, char * argv[])
{
    pthread_t p1, p2, p3, p4, p5, p6;

    os_base_init(TRUE, TRUE);

    OS_SEM_INIT(p1_p2, 0);
    OS_SEM_INIT(p2_p3p5, 0);
    OS_SEM_INIT(p3_p4, 0);
    OS_SEM_INIT(p4p5_p6, 0);

    pthread_create(&p6, NULL, P6, NULL);
    pthread_create(&p5, NULL, P5, NULL);
    pthread_create(&p4, NULL, P4, NULL);
    pthread_create(&p3, NULL, P3, NULL);
    pthread_create(&p2, NULL, P2, NULL);
    pthread_create(&p1, NULL, P1, NULL);

    pthread_join(p1, NULL);
    pthread_join(p2, NULL);
    pthread_join(p3, NULL);
    pthread_join(p4, NULL);
    pthread_join(p5, NULL);
    pthread_join(p6, NULL);

    OS_SEM_DESTROY(p1_p2);
    OS_SEM_DESTROY(p2_p3p5);
    OS_SEM_DESTROY(p3_p4);
    OS_SEM_DESTROY(p4p5_p6);
    
    os_base_destroy();

    return 0;
}

//Bonus napiste taketo riesenie kde pouzijete samostatne procesy namiesto threadov.
//pomocka os_base_init(FALSE, FALSE), man sem_init
```

| The file contains | Meaning |
|---|---|
| The comment at the top | Write a program that puts the threads in the order of the picture. Use as few synchronisation tools as possible. |
| The comment at the bottom | Bonus: write the same solution with separate processes in place of threads. Hint: `os_base_init(FALSE, FALSE)`, `man sem_init`. |

### The Task

```text
          ____P3____P4____
         /                \
  P1___P2________P5________P6
```

We read the diagram from left to right. P1 runs first, and P2 runs after it. After P2 there are two branches, which may run at the same time: P3 and then P4 on the upper one, P5 on the lower one. P6 runs last, when both branches have finished.

| Thread | It may start when |
|---|---|
| P1 | At once. |
| P2 | P1 has finished. |
| P3 | P2 has finished. |
| P4 | P3 has finished. |
| P5 | P2 has finished. |
| P6 | P4 **and** P5 have finished. |

### Run It

```bash
./6.exe
```

```text
Start
P6: os_sem_down on 'p4p5_p6' blocked
P5: os_sem_down on 'p2_p3p5' blocked
P4: os_sem_down on 'p3_p4' blocked
P3: os_sem_down on 'p2_p3p5' blocked
P2: os_sem_down on 'p1_p2' blocked
P1: ---work---
P1: os_sem_up on 'p1_p2'
P2: ---work---
P2: os_sem_up on 'p2_p3p5'
P2: os_sem_up on 'p2_p3p5'
ERROR: muttual exclusion violated in CS is: 'P5' and 'P3'
P5: ---CS-work---
P5: os_sem_up on 'p4p5_p6'
P3: ---CS-work---
P3: os_sem_up on 'p3_p4'
P6: os_sem_down on 'p4p5_p6' blocked
P4: ---CS-work---
P4: os_sem_up on 'p4p5_p6'
P6: ---work---
Stop
```

We read the output in four parts:

1. **Five threads are blocked at once**, in the order P6, P5, P4, P3, P2. This is the order in which `main` creates them: P6 first and P1 last, the opposite of the order we want. This is on purpose. It shows that the order of the work comes from the semaphores, and not from the order of creation.
2. **P1 works** and does an up. **P2 works** and does two ups.
3. **P5 and P3 work** at the same time, and each one does its up. The `ERROR` line belongs to this step. We come back to it below.
4. **P4 works**, and then **P6 works** last.

The lines with `work` come in the order P1, P2, P5 and P3, P4, P6. This fits the diagram.

### Anatomy

The names of the semaphores say who signals whom. `p1_p2` goes from P1 to P2. `p2_p3p5` goes from P2 to P3 and P5. `p4p5_p6` goes from P4 and P5 to P6.

All four semaphores start at 0, for example `OS_SEM_INIT(p1_p2, 0);`. So a down always waits until somebody does an up. Every thread has the same three steps:

```text
OS_SEM_DOWN(...)     wait for the signal from the thread before me
OS_WORK()            do my work
OS_SEM_UP(...)       send the signal to the thread after me
```

| Thread | Waits for | Work | Signals |
|---|---|---|---|
| P1 | Nothing. | `OS_WORK()` | `p1_p2` once |
| P2 | `p1_p2` | `OS_WORK()` | `p2_p3p5` **twice** |
| P3 | `p2_p3p5` | `OS_CS_WORK()` | `p3_p4` once |
| P4 | `p3_p4` | `OS_CS_WORK()` | `p4p5_p6` once |
| P5 | `p2_p3p5` | `OS_CS_WORK()` | `p4p5_p6` once |
| P6 | `p4p5_p6` **twice** | `OS_WORK()` | Nothing. |

Two places in this table are special:

- **P2 does two ups.** Two threads wait for it, P3 and P5, and one up lets exactly one waiting thread through.
- **P6 does two downs.** It must wait for two threads, P4 and P5. Each of them brings one up to the same semaphore. P6 goes on only when both ups have arrived.

This explains why `P6: ... blocked` appears twice in the output. We follow the number of `p4p5_p6`:

| Event | Number | P6 |
|---|---|---|
| Start | 0 | Its first down is blocked. |
| P5 does an up. | 0 → 1 → 0 | It wakes up, takes the 1, and reaches its second down. That one is blocked too. |
| P4 does an up. | 0 → 1 → 0 | It wakes up again and does its work. |

In this program, a semaphore counts events: how many of the threads that I wait for have finished.

### Experiment 1: One Up Is Missing

In the function `P2`, we delete one of the two lines `OS_SEM_UP(p2_p3p5);`:

```c
void* P2(void *args)
{
    OS_SEM_DOWN(p1_p2);
    OS_WORK();
    OS_SEM_UP(p2_p3p5);
}
```

```bash
make
./6.exe
```

```text
building 6.exe
Start
P6: os_sem_down on 'p4p5_p6' blocked
P5: os_sem_down on 'p2_p3p5' blocked
P4: os_sem_down on 'p3_p4' blocked
P3: os_sem_down on 'p2_p3p5' blocked
P2: os_sem_down on 'p1_p2' blocked
P1: ---work---
P1: os_sem_up on 'p1_p2'
P2: ---work---
P2: os_sem_up on 'p2_p3p5'
P5: ---CS-work---
P5: os_sem_up on 'p4p5_p6'
P6: os_sem_down on 'p4p5_p6' blocked
ERROR: It is probable we have deadlock kill program with ctrl-C
ERROR: It is probable we have deadlock kill program with ctrl-C
```

With one up, only one of the two waiting threads gets the signal. In this run it is P5. Then the problem spreads:

- P3 waits for ever for its signal from P2.
- So P4 waits for ever for P3.
- So P6 waits for ever for the second up, which only P4 can send.

Three threads wait for something that can never happen. This is a deadlock, and the watchdog reports it. `6.c` switches the watchdog on with `os_base_init(TRUE, TRUE)`. One missing line stopped half of the program.

We end it with Ctrl+C and take a fresh copy:

```bash
cp /public/priklady/procesy/6.c .
```

### The `ERROR` Line in the Normal Run

```text
ERROR: muttual exclusion violated in CS is: 'P5' and 'P3'
```

This line comes from the helper. P3, P4, and P5 do their work with `OS_CS_WORK()`. This macro treats the work as a critical section, and it complains when two threads are inside at the same time.

The diagram allows P3 and P5 to run at the same time, and they do. So the **order** is correct. But if their work used the same shared data, it would not be safe. Order and mutual exclusion are two different jobs, and the semaphores of `6.c` do only the first one.

### Experiment 2: Add a Guard

We know the tool for the second job from [section 14](#14-program-5-a-semaphore-as-a-guard-5c): a semaphore with the start value 1. We add a fifth semaphore under the other four:

```c
sem_t p4p5_p6;
sem_t cs;
```

In P3, P4, and P5, we put a down before `OS_CS_WORK();` and an up after it. This is P3:

```c
void* P3(void *args)
{
    OS_SEM_DOWN(p2_p3p5);
    OS_SEM_DOWN(cs);
    OS_CS_WORK();
    OS_SEM_UP(cs);
    OS_SEM_UP(p3_p4);
}
```

In `main`, we prepare the new semaphore with the start value 1, and we destroy it at the end:

```c
    OS_SEM_INIT(p4p5_p6, 0);
    OS_SEM_INIT(cs, 1);
```

```c
    OS_SEM_DESTROY(p4p5_p6);
    OS_SEM_DESTROY(cs);
```

```bash
make
./6.exe
```

```text
building 6.exe
Start
P6: os_sem_down on 'p4p5_p6' blocked
P5: os_sem_down on 'p2_p3p5' blocked
P4: os_sem_down on 'p3_p4' blocked
P3: os_sem_down on 'p2_p3p5' blocked
P2: os_sem_down on 'p1_p2' blocked
P1: ---work---
P1: os_sem_up on 'p1_p2'
P2: ---work---
P2: os_sem_up on 'p2_p3p5'
P2: os_sem_up on 'p2_p3p5'
P3: os_sem_down on 'cs' entering
P5: os_sem_down on 'cs' blocked
P3: ---CS-work---
P3: os_sem_up on 'cs'
P3: os_sem_up on 'p3_p4'
P4: os_sem_down on 'cs' entering
P4: ---CS-work---
P4: os_sem_up on 'cs'
P4: os_sem_up on 'p4p5_p6'
P6: os_sem_down on 'p4p5_p6' blocked
P5: ---CS-work---
P5: os_sem_up on 'cs'
P5: os_sem_up on 'p4p5_p6'
P6: ---work---
Stop
```

The `ERROR` line is gone. P3 and P5 both get their signal from P2, but only one of them gets the guard. The other one is `blocked` on `cs` and waits for its turn.

In this run the work came in the order P1, P2, P3, P4, P5, P6. In our next run it was P1, P2, P5, P3, P4, P6. Both orders fit the diagram. The diagram fixes the order **inside** a branch, P3 before P4. It leaves the order **between** the two branches free.

The guard has its price, as in section 14. `time ./6.exe` shows 6 seconds for the original and 7 seconds for our version, because P3 and P5 do not work at the same time any more.

Now one program uses semaphores for both jobs:

| Semaphores | Start value | Job |
|---|---|---|
| `p1_p2`, `p2_p3p5`, `p3_p4`, `p4p5_p6` | 0 | Signal: they give the order. |
| `cs` | 1 | Guard: it gives mutual exclusion. |

We take a fresh copy and build again:

```bash
cp /public/priklady/procesy/6.c .
make
```

The file ends with a bonus task: the same order with separate processes in place of threads. Processes do not share memory, so the semaphores of this program would not work between them. The next section shows one kind of semaphore that does, and it ends with a solution of this bonus task.

### What We Learned

- A semaphore with the start value 0 is a signal. A down waits for an event, and an up reports it.
- One up lets one waiting thread through. To wake two threads, we need two ups. To wait for two threads, we need two downs.
- The order of creation does not decide the order of the work. The semaphores do.
- Order and mutual exclusion are separate jobs. A program can need semaphores for both.
- One missing up can stop many threads for ever.

[Back to top](#table-of-contents)

---

## 16. Program 7: A Semaphore Between Two Processes (`7.c`)

**Core idea:** processes do not share memory, so they cannot share an ordinary semaphore variable. A **named semaphore** lives in the system, outside both processes. Each process opens it by its name.

```c
#include <fcntl.h>
#include <semaphore.h>
#include <stdio.h>
#include <unistd.h>

//named semaphores

#define P_COLOR "\033[96m"
#define C_COLOR "\033[95m"
#define E_COLOR "\033[0m"

int main (int argc, char * argv[])
{
    pid_t pid = fork();

    if (pid)
    {
        sem_t * p1 = sem_open("guard", O_CREAT, 0644, 0);
        printf(P_COLOR "parent is running\n" E_COLOR);
        sleep(10);
        printf(P_COLOR "parent guard up()\n" E_COLOR);
        sem_post(p1);
        sem_close(p1);
        sem_unlink("guard");
    }
    else
    {
        sem_t * p1 = sem_open("guard", O_CREAT, 0644, 0);
        printf(C_COLOR "child is waiting\n" E_COLOR);
        sem_wait(p1);
        printf(C_COLOR "child is running\n" E_COLOR);
        sem_close(p1);
    }
    return 0;
}
```

### Run It

```bash
time ./7.exe
```

```text
parent is running
child is waiting
parent guard up()
child is running

real	0m10.003s
```

The first two lines come at once. Then nothing happens for ten seconds, and then the last two lines come together. On the screen, the lines of the parent are light blue and the lines of the child are pink. The strange texts in the code, such as `"\033[96m"`, are commands that tell the terminal to change the colour, and `"\033[0m"` changes it back.

The child waits until the parent does the up, ten seconds later. This is the signal pattern of `6.c`, with the start value 0. The new thing is that it works between two processes.

### Anatomy

| Part | What it does |
|---|---|
| `pid_t pid = fork();` and `if (pid)` | Creates the child. The `if` part runs in the parent, where `pid` is not 0. The `else` part runs in the child. |
| `sem_t * p1 = sem_open("guard", O_CREAT, 0644, 0);` | Opens the semaphore with the name `guard`. **Both** processes run this line. |
| `sleep(10);` and `sem_post(p1);` | The parent waits ten seconds and then does the up. |
| `sem_wait(p1);` | The child does the down. It waits here. |
| `sem_close(p1);` | This process does not need the semaphore any more. |
| `sem_unlink("guard");` | Removes the name from the system. Only the parent does this. |

`sem_open` has four arguments:

```text
sem_open("guard", O_CREAT, 0644, 0);
         │        │        │     └── the start value: 0, so a down waits
         │        │        └──────── the permissions, written as for chmod
         │        └───────────────── create the semaphore if it does not exist yet
         └────────────────────────── the name
```

Both processes run the same line with the same name. The process that comes first creates the semaphore. The second one finds it by its name and gets the same semaphore.

`sem_wait` and `sem_post` are the functions that we know from [section 13](#13-semaphores-and-the-helper-library-os_baseh-os_basec). Only the way to get the semaphore is new. `sem_open` gives us a pointer, so we write `sem_post(p1)` with no `&`.

### Where the Semaphore Lives

We start the program in the background, and we look around during the ten seconds:

```bash
./7.exe &
ls -l /dev/shm
```

```text
-rw-r--r-- 1 student student 32 Nov 30 23:01 sem.guard
```

A named semaphore is a small file in the directory `/dev/shm`. Its name is `sem.` and the name that we chose. Its permissions, `rw-r--r--`, are the `0644` from the code. `/dev/shm` is a directory that Linux keeps in memory, for data that processes share.

```bash
ps -f --forest
```

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     6646    6640  0 23:00 pts/2    00:00:00 -bash
student     6718    6646  0 23:01 pts/2    00:00:00  \_ ./7.exe
student     6719    6718  0 23:01 pts/2    00:00:00  |   \_ ./7.exe
student     6721    6646  0 23:01 pts/2    00:00:00  \_ ps -f --forest
```

These are two processes, parent and child, as in `1.c`. When the program has ended, we look into the directory again:

```bash
ls -l /dev/shm
```

```text
total 0
```

The file is gone. `sem_unlink("guard")` removed it.

### Experiment 1: Interrupt the Program

We start the program in the foreground and press Ctrl+C after three seconds:

```bash
./7.exe
```

```text
child is waiting
parent is running
^C
```

`ps -f` shows no `7.exe`. Both processes were in the foreground job, so Ctrl+C ended both. But the directory is not empty:

```bash
ls -l /dev/shm
```

```text
-rw-r--r-- 1 student student 32 Nov 30 23:01 sem.guard
```

The parent ended before it reached `sem_unlink`. A named semaphore does not belong to a process. It stays in the system until somebody removes it, or until the system starts again. This is the problem of the PID file from [section 6](#6-practice-tasks-a-pid-file-and-cleanup) once more: something is left behind after an unexpected end.

When we run `./7.exe` again, it finds the old semaphore, uses it, and removes it at the end. Nothing goes wrong here, because the number in the old semaphore was still 0. In another program, an old semaphore with another number could make the next run behave wrongly. When we want to be sure, we remove it by hand:

```bash
rm /dev/shm/sem.guard
```

### Experiment 2: Why Not an Ordinary Semaphore?

We test the claim from the core idea. In `7.c`, we replace the named semaphore with an ordinary one, like the `guard` in `5.c`. The `#include` and `#define` lines at the top stay as they are. Under them, we add the variable `s` and change `main`:

```c
sem_t s;

int main (int argc, char * argv[])
{
    sem_init(&s, 0, 0);
    pid_t pid = fork();

    if (pid)
    {
        printf(P_COLOR "parent is running\n" E_COLOR);
        sleep(10);
        printf(P_COLOR "parent guard up()\n" E_COLOR);
        sem_post(&s);
    }
    else
    {
        printf(C_COLOR "child is waiting\n" E_COLOR);
        sem_wait(&s);
        printf(C_COLOR "child is running\n" E_COLOR);
    }
    return 0;
}
```

```bash
make
./7.exe
```

```text
building 7.exe
parent is running
child is waiting
parent guard up()
```

The prompt comes back, and the line `child is running` never appears.

```bash
ps -f
```

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     6646    6640  0 23:00 pts/2    00:00:00 -bash
student     6741       1  0 23:01 pts/2    00:00:00 ./7.exe
student     6742    6646  0 23:01 pts/2    00:00:00 ps -f
```

The child is still here, as an orphan, and it will wait for ever. `fork()` copied the whole memory of the parent, and the semaphore `s` was a part of it. The parent did the up on **its** `s`. The child waits on **its own** `s`, and nobody will ever do an up there. This is the same thing that we saw with `value` in section 10 and with `cnt` in section 11.

```text
an ordinary semaphore after fork()         a named semaphore

parent:  s = 0, up, s = 1                  parent ── up ───┐
                                                           ▼
child:   s = 0, down waits for ever                /dev/shm/sem.guard
                                                           ▲
                                           child ── down ──┘
```

We end the child and take a fresh copy:

```bash
kill 6741
cp /public/priklady/procesy/7.c .
make
```

### Bonus: The Order of `6.c` with Processes

`6.c` ends with a bonus task: the same order, with separate processes in place of threads. With named semaphores, we now have every tool that we need. With `vim 9.c`, we write a new program:

```c
#include <fcntl.h>
#include <semaphore.h>
#include <sys/wait.h>
#include <unistd.h>

#include "os_base.h"

sem_t *p1_p2;
sem_t *p2_p3p5;
sem_t *p3_p4;
sem_t *p4p5_p6;

void P1()
{
    OS_WORK();
    OS_SEM_UP(*p1_p2);
}

void P2()
{
    OS_SEM_DOWN(*p1_p2);
    OS_WORK();
    OS_SEM_UP(*p2_p3p5);
    OS_SEM_UP(*p2_p3p5);
}

void P3()
{
    OS_SEM_DOWN(*p2_p3p5);
    OS_CS_WORK();
    OS_SEM_UP(*p3_p4);
}

void P4()
{
    OS_SEM_DOWN(*p3_p4);
    OS_CS_WORK();
    OS_SEM_UP(*p4p5_p6);
}

void P5()
{
    OS_SEM_DOWN(*p2_p3p5);
    OS_CS_WORK();
    OS_SEM_UP(*p4p5_p6);
}

void P6()
{
    OS_SEM_DOWN(*p4p5_p6);
    OS_SEM_DOWN(*p4p5_p6);
    OS_WORK();
}

int main (int argc, char * argv[])
{
    os_base_init(FALSE, FALSE);

    p1_p2 = sem_open("p1_p2", O_CREAT, 0644, 0);
    p2_p3p5 = sem_open("p2_p3p5", O_CREAT, 0644, 0);
    p3_p4 = sem_open("p3_p4", O_CREAT, 0644, 0);
    p4p5_p6 = sem_open("p4p5_p6", O_CREAT, 0644, 0);

    if (fork() == 0) { P6(); return 0; }
    if (fork() == 0) { P5(); return 0; }
    if (fork() == 0) { P4(); return 0; }
    if (fork() == 0) { P3(); return 0; }
    if (fork() == 0) { P2(); return 0; }
    if (fork() == 0) { P1(); return 0; }

    for (int i = 0; i < 6; i++)
        wait(NULL);

    sem_unlink("p1_p2");
    sem_unlink("p2_p3p5");
    sem_unlink("p3_p4");
    sem_unlink("p4p5_p6");

    os_base_destroy();

    return 0;
}
```

```bash
make
./9.exe
```

```text
building 9.exe
Start
P6: os_sem_down on '*p4p5_p6' blocked
P5: os_sem_down on '*p2_p3p5' blocked
P4: os_sem_down on '*p3_p4' blocked
P3: os_sem_down on '*p2_p3p5' blocked
P2: os_sem_down on '*p1_p2' blocked
P1: ---work---
P1: os_sem_up on '*p1_p2'
P2: ---work---
P2: os_sem_up on '*p2_p3p5'
P2: os_sem_up on '*p2_p3p5'
P3: ---CS-work---
P3: os_sem_up on '*p3_p4'
P5: ---CS-work---
P5: os_sem_up on '*p4p5_p6'
P6: os_sem_down on '*p4p5_p6' blocked
P4: ---CS-work---
P4: os_sem_up on '*p4p5_p6'
P6: ---work---
Stop
```

The work comes in the order of the diagram: P1, P2, P3 and P5, P4, P6. The six functions are almost the same as in `6.c`. This is what changed:

| | `6.c`, with threads | `9.c`, with processes |
|---|---|---|
| The semaphores | Four `sem_t` variables, shared by all threads. | Four named semaphores. We keep a pointer to each one, so we write `*p1_p2` in the macros, and the messages show this star. |
| Creating | `pthread_create` | `fork()`. The child runs its function, and `return 0` ends it. |
| Waiting for the end | `pthread_join`, six times | `wait(NULL)`, six times |
| The helper | `os_base_init(TRUE, TRUE)` | `os_base_init(FALSE, FALSE)`, as the hint in the file says. |

Four points explain these lines:

- **We open the semaphores before the first `fork()`.** Every child gets copies of the four pointers, and all copies point to the same four semaphores in the system. In `7.c`, each process opened the semaphore by itself. Both ways work.
- **`return 0` after each function** ends the child. We know from `3.c` what happens without it: the child would go on with the code of the parent and call `fork()` itself.
- **`wait(NULL)` makes the parent wait until one child has ended.** We call it six times, once for each child. This is the function that `1.c` and `3.c` did not use. No child becomes an orphan here, and no child stays as a zombie.
- **The watchdog is switched off.** It is a thread, and `fork()` copies only the thread that calls it.

While the program runs, the listings show the processes and the semaphores:

```bash
./9.exe &
ps -f --forest
ls -l /dev/shm
```

```text
UID          PID    PPID  C STIME TTY          TIME CMD
student     7079    7073  0 23:25 pts/2    00:00:00 -bash
student     7162    7079  0 23:25 pts/2    00:00:00  \_ ./9.exe
student     7163    7162  0 23:25 pts/2    00:00:00  |   \_ ./9.exe
student     7164    7162  0 23:25 pts/2    00:00:00  |   \_ ./9.exe
student     7165    7162  0 23:25 pts/2    00:00:00  |   \_ ./9.exe
student     7166    7162  0 23:25 pts/2    00:00:00  |   \_ ./9.exe
student     7167    7162  0 23:25 pts/2    00:00:00  |   \_ ./9.exe
student     7169    7079  0 23:26 pts/2    00:00:00  \_ ps -f --forest
```

```text
-rw-r--r-- 1 student student 32 Nov 30 23:25 sem.p1_p2
-rw-r--r-- 1 student student 32 Nov 30 23:25 sem.p2_p3p5
-rw-r--r-- 1 student student 32 Nov 30 23:25 sem.p3_p4
-rw-r--r-- 1 student student 32 Nov 30 23:25 sem.p4p5_p6
```

We see one parent with five children: P1 had already finished when we looked. After the program has ended, `ls -l /dev/shm` shows `total 0`.

One thing is missing in the output: the `ERROR` line about P3 and P5. This does **not** mean that the problem is solved. P3 and P5 still do their work at the same time. The helper remembers who is in a critical section in an ordinary variable. After `fork()`, every process has its own copy of that variable, so the helper cannot see the other processes any more.

The hint in the file also names `man sem_init`. It points to a second solution: ordinary semaphores that are placed in memory that processes share. That needs tools that we have not met. Named semaphores do the same job with the tools that we know.

```bash
rm 9.c 9.exe
```

If we interrupt this program, its four semaphores stay behind, as in Experiment 1. Then we remove them with `rm /dev/shm/sem.p*`.

### What We Learned

- After `fork()`, each process has its own copy of every variable, and a semaphore variable is no exception.
- A named semaphore lives in the system, as a file in `/dev/shm`. Processes open it by name and get the same semaphore.
- A named semaphore stays until `sem_unlink` removes it. A program that ends too early leaves it behind.
- A parent waits for its children with `wait()`.

[Back to top](#table-of-contents)

---

## 17. Program 8: Our Own `printf` (`8.c`)

**Core idea:** `printf` collects text in a buffer before it writes. `8.c` builds a small `printf` of its own, called `myPrintf`, so that we can see this buffer. Then it does the same printing job twice: first with threads, which share the buffer, and then with processes, which each get a copy.

```c
#include <assert.h>
#include <pthread.h>
#include <semaphore.h>
#include <stdarg.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include "os_base.h"

sem_t guard;

__attribute__ ((format (printf, 1, 2)))
void myPrintf(const char *fmt, ...)
{
    OS_SEM_DOWN(guard);
    int res;
    static char *buf = NULL;

    // EXTENSION
    // if fmt==NULL, flush buffer
    // myPrintf(NULL) == fflush(stdout)
    if (!fmt) {
        if (buf) {
            write(1, buf, strlen(buf));
            free(buf);
            buf = NULL;
        }
        OS_SEM_UP(guard);
        return;
    }

    va_list args;
    va_start(args, fmt);

    // format output to `local_buf`
    // assert if error or input is longer than buffer
    char local_buf[2048 + 1];
    int format_res = vsnprintf(local_buf, sizeof(local_buf), fmt, args);
    assert(format_res > 0 && format_res < sizeof(local_buf));
    
    // append local_buf to buf
    size_t new_buf_size = strlen(local_buf) + 1;
    if (buf)
        new_buf_size += strlen(buf);
    assert(buf = realloc(buf, new_buf_size));
    strcat(buf, local_buf);

    // print if contains '\n'
    if (isatty(1) && strchr(buf, '\n')) {
        write(1, buf, new_buf_size);
        free(buf);
        buf = NULL;
    }

    OS_SEM_UP(guard);
}

void *printed(void *num)
{
    myPrintf("Toto");
    myPrintf(" ");
    myPrintf("je");
    myPrintf(" ");
    myPrintf("volanie");
    myPrintf(" ");
    myPrintf("viacerich");
    myPrintf(" ");
    myPrintf("printov");
    myPrintf(" ");
    myPrintf("cislo");
    myPrintf(" ");
    myPrintf("(%d)", *(int*)num);
    myPrintf("\n");
}

void main_process(int argc, char * argv[])
{
    // 3.c
    myPrintf(">>>>>>>>>>>>>>>>>>>>>>>>>>>>\n");
    myPrintf("%s\n", __FUNCTION__);
    myPrintf(NULL); //fflush(stdout)

    int number = atoi(argv[1]);
    int indefinite = argc > 2;
    for (int i = 0; i < number; i++)
    {
        pid_t pid = fork();
        if (pid == 0)
        {
            do
            {
                printed(&i);
            } while(indefinite);
            return;
        }
    }

    myPrintf("<<<<<<<<<<<<<<<<<<<<<<<<<<<<\n");
}

void main_thread(int argc, char *argv[])
{
    // 4.c
    myPrintf(">>>>>>>>>>>>>>>>>>>>>>>>>>>>\n");
    myPrintf("%s\n", __FUNCTION__);
    myPrintf(NULL); //fflush(stdout)

    pthread_t *ctx = malloc(sizeof(pthread_t)*atoi(argv[1]));
    assert(ctx);
    int *ids = malloc(sizeof(int)*atoi(argv[1]));
    assert(ids);
    int i;
    for (i = 0; i < atoi(argv[1]); ++i) {
            ids[i] = i;
            assert(pthread_create(ctx+i, NULL, printed, ids+i) == 0);
    }
    for (i = 0; i < atoi(argv[1]); ++i) {
            assert(pthread_join(ctx[i], NULL) == 0);
    }

    myPrintf("<<<<<<<<<<<<<<<<<<<<<<<<<<<<\n");
}

int main(int argc, char *argv[])
{
    os_base_init(FALSE, TRUE);
    OS_SEM_INIT(guard, 1);

    //myPrintf("Pred forkom");
    ////myPrintf(NULL);
    //fork();
    //myPrintf("Za forkom");

    //myPrintf("Pred forkom\n");
    //fork();
    //myPrintf("Za forkom\n");

    main_thread(argc, argv);
    myPrintf(NULL); //fflush(stdout)
    sleep(5);
    main_process(argc, argv);
    myPrintf(NULL); //fflush(stdout)
    sleep(5);

    OS_SEM_DESTROY(guard);
    os_base_destroy();
    return 0;
}
```

| The program contains | Meaning |
|---|---|
| `Toto je volanie viacerich printov cislo (0)` | This is a call of several prints, number (0). |
| `Pred forkom` and `Za forkom` | Before the fork, and after the fork. |

### Run It

The program needs a number, like `3.c` and `4.c`:

```bash
./8.exe 3
```

About two hundred lines run over the screen. Most of them look like this:

```text
myPrintf: os_sem_down on 'guard' entering
myPrintf: os_sem_up on 'guard'
```

The helper prints these two lines for every call of `myPrintf`, and there are many calls. To see the real output, we want to hide these lines with `grep`. A simple pipe would change the behaviour of the program, because the program checks whether it writes to a terminal. So we use the tool `script`:

```bash
script -q -c "./8.exe 3" /dev/null | grep -a -v "myPrintf: os_sem"
```

| Part | What it does |
|---|---|
| `script -q -c "./8.exe 3" /dev/null` | Runs the program inside a terminal of its own and passes on everything that appears there. The program still thinks that it writes to a terminal. |
| `grep -v "myPrintf: os_sem"` | Hides the lines of the helper. |
| `-a` | Tells `grep` to treat the input as text. We need it because the program also writes one byte that is not text. |

```text
Start
>>>>>>>>>>>>>>>>>>>>>>>>>>>>
main_thread
Toto je volanie TotoviacerichToto   printovjeje volanie  cislo viacerich (0)
volanie  viacerichprintov  printov cislo (1)
cislo (2)
main_process
Toto je volanie viacerich printov cislo (0)
Toto je volanie viacerich printov cislo (1)
Toto je volanie viacerich printov cislo (2)
Stop
Stop
Stop
Stop
```

The output has two halves:

- **After `main_thread`:** three threads print the sentence, and their words are mixed.
- **After `main_process`:** three child processes print the same sentence, and every line is whole.

Two more things are strange, and we explain both below:

- `Stop` appears four times. With the filter, the last `Stop` lines can be missing, because the filter ends together with the parent.
- In our run, a few random characters stood in front of some lines, and the lines of `<` that the code prints were missing. We left the random characters out of the listing above. They come from a small mistake in the program, which we repair in Experiment 3.

### Anatomy

`myPrintf` copies the way in which `printf` works: it collects text, and it writes when a line is complete.

| Step | Code | What it does |
|---|---|---|
| 1 | `OS_SEM_DOWN(guard);` | Only one thread at a time may work with the buffer. |
| 2 | `static char *buf = NULL;` | The buffer. `static` means that the variable keeps its value between calls. There is one `buf` for the whole process. |
| 3 | `if (!fmt) { ... }` | A special case: `myPrintf(NULL)` writes the buffer now and empties it. This is what `fflush(stdout)` does for `printf`. |
| 4 | `va_list`, `va_start`, `vsnprintf` | Builds the text of this call, for example with a number in place of `%d`, in `local_buf`. |
| 5 | `realloc` and `strcat` | Makes `buf` bigger and adds the new text at its end. |
| 6 | `if (isatty(1) && strchr(buf, '\n'))` | If the output is a terminal, and the buffer holds a newline, it writes the buffer to the screen and empties it. `write(1, ...)` writes to the standard output directly. |
| 7 | `OS_SEM_UP(guard);` | The next thread may come in. |

The rest of the program uses `myPrintf`:

| Part | What it does |
|---|---|
| `printed` | Builds one sentence with **14 calls** of `myPrintf`. Only the last call holds the newline. |
| `main_thread` | The loop of `4.c`: it creates the threads and waits for them. Each thread gets `ids+i`, the address of its **own** element in the array `ids`. This is a third way to give a thread its number, and it is a correct one. |
| `main_process` | The loop of `3.c`: it creates the child processes. Each child calls `printed` and then `return`. |
| `main` | Prepares the helper and the guard, runs `main_thread`, waits five seconds, runs `main_process`, waits five seconds, and tidies up. |

### Why the Threads Mix Their Words

All threads live in one process, so they share the one `buf`. The guard does its job: every single call of `myPrintf` is a critical section, and the buffer is never damaged.

But one sentence needs 14 calls. Between two calls of one thread, the other threads add their words to the same buffer:

```text
thread 0:  "Toto"  " "  "je"   ...
thread 1:      "Toto"  " "  "je"   ...          one shared buf:
thread 2:          "Toto"  " "  "je"   ...      "TotoToto Toto je je ..."
```

When one thread adds its `"\n"`, the whole buffer goes to the screen, with the words of all three threads in it. No word is lost. Every word appears three times in total. Only the order is wrong.

This is the lesson of [section 14](#14-program-5-a-semaphore-as-a-guard-5c) from the other side. There the critical section was too long. Here it is too short: the guard protects one call, and we wanted to protect one line.

### Why the Processes Print Whole Lines

`fork()` gives every child a copy of the memory, and `buf` is a part of it. Each child collects its 14 pieces in **its own** buffer. Nobody else can add anything there. When the newline arrives, the child writes one whole line to the screen in one step.

Each child also has its own copy of `guard`. We saw in [section 16](#16-program-7-a-semaphore-between-two-processes-7c) that such a copy does not connect the processes. Here this is fine, because each child needs the guard only for itself.

### Why `Stop` Appears Four Times

`Stop` comes from `os_base_destroy()` at the end of `main`. We expect it once. In `main_process`, a child does this after its work:

```c
            return;
```

This `return` leaves the function `main_process`. It does not end the process. The child comes back into `main` and runs the rest of it: `myPrintf(NULL)`, `sleep(5)`, and `os_base_destroy()`. So the parent and the three children each print `Stop`.

In `3.c`, the same `return 0;` stood directly in `main`, and there it did end the child. A `return` ends a process only when it returns from `main`.

### Experiment 1: One Call for One Line

The guard protects one call of `myPrintf`. So we give it the whole sentence in one call. We replace the 14 lines in `printed` with one line:

```c
void *printed(void *num)
{
    myPrintf("Toto je volanie viacerich printov cislo (%d)\n", *(int*)num);
}
```

```bash
make
script -q -c "./8.exe 3" /dev/null | grep -a -v "myPrintf: os_sem"
```

```text
Start
>>>>>>>>>>>>>>>>>>>>>>>>>>>>
main_thread
Toto je volanie viacerich printov cislo (0)
Toto je volanie viacerich printov cislo (1)
Toto je volanie viacerich printov cislo (2)
main_process
Toto je volanie viacerich printov cislo (0)
Toto je volanie viacerich printov cislo (1)
Toto je volanie viacerich printov cislo (2)
Stop
Stop
Stop
```

The lines of the threads are whole now. One call is one critical section, so one line is one critical section. We take a fresh copy:

```bash
cp /public/priklady/procesy/8.c .
```

### Experiment 2: `fork()` Copies the Buffer Too

In `main`, there are two groups of lines that are switched off. They test what happens to text that is waiting in a buffer when `fork()` comes. We do the same test with the normal `printf`, in a program that is small enough to read at once. With `vim 9.c`, we write:

```c
#include <stdio.h>
#include <unistd.h>

int main()
{
    printf("before fork");
    fork();
    printf(" after fork\n");
    return 0;
}
```

```bash
make
./9.exe
```

```text
before fork after fork
before fork after fork
```

The program prints `before fork` once, before the child exists, and still we see it twice. The text has no newline, so it is still waiting in the buffer when `fork()` comes. `fork()` copies the buffer with everything else. Now two processes hold `before fork`, and each of them writes it later.

We add a newline to the first text and remove the space from the second one:

```c
    printf("before fork\n");
    fork();
    printf("after fork\n");
```

```bash
make
./9.exe
```

```text
before fork
after fork
after fork
```

On the terminal, the newline empties the buffer before `fork()`, and `before fork` appears once. Now we send the same output through a pipe:

```bash
./9.exe | cat
```

```text
before fork
after fork
before fork
after fork
```

Through a pipe, `before fork` appears twice again. `printf` writes at every newline **only when the output is a terminal**. When the output is a pipe or a file, it keeps collecting, so the text is still in the buffer at the moment of `fork()`. This is the reason why we could not simply put `| grep` after `./8.exe 3`.

The safe way is to empty the buffer ourselves before `fork()`:

```c
    printf("before fork\n");
    fflush(stdout);
    fork();
    printf("after fork\n");
```

```bash
make
./9.exe | cat
```

```text
before fork
after fork
after fork
```

Now we can read the lines that are switched off in `main` of `8.c`. They are this same test, written with `myPrintf`: `Pred forkom` with and without a newline, and `myPrintf(NULL)` in the role of `fflush(stdout)`. The test `isatty(1)` in step 6 of `myPrintf` copies the rule that we have just seen: write at a newline only when the output is a terminal.

```bash
rm 9.c 9.exe
```

### Experiment 3: The Mistake in the Program

In our first run, random characters stood in front of some lines, and the lines of `<` were missing. The reason is in these two lines of `myPrintf`:

```c
    assert(buf = realloc(buf, new_buf_size));
    strcat(buf, local_buf);
```

When `buf` is empty, `realloc` gives us new memory. This memory is not clean: it still holds whatever was there before. `strcat` adds our text **after** that old content. So the old content is printed first, and the end of our own text does not fit any more.

The repair is to make the new memory an empty text first:

```c
    int was_empty = (buf == NULL);
    assert(buf = realloc(buf, new_buf_size));
    if (was_empty)
        buf[0] = 0;
    strcat(buf, local_buf);
```

A few lines below, there is a second small thing. The call `write` sends one byte too many, the invisible mark at the end of the text. This is the byte that made us use `grep -a`. We change `new_buf_size` to `strlen(buf)`:

```c
        write(1, buf, strlen(buf));
```

```bash
make
script -q -c "./8.exe 3" /dev/null | grep -a -v "myPrintf: os_sem"
```

```text
Start
>>>>>>>>>>>>>>>>>>>>>>>>>>>>
main_thread
Toto Toto je je Toto je volanievolanievolanie   viacerichviacerich  printovprintovviacerich   cislocisloprintov   (2)(0)cislo

 (1)
<<<<<<<<<<<<<<<<<<<<<<<<<<<<
>>>>>>>>>>>>>>>>>>>>>>>>>>>>
main_process
Toto je volanie viacerich printov cislo (0)
<<<<<<<<<<<<<<<<<<<<<<<<<<<<
Toto je volanie viacerich printov cislo (1)
Toto je volanie viacerich printov cislo (2)
Stop
Stop
```

The random characters are gone, and all the lines of `<` and `>` are here. The words of the threads are still mixed. That was never the mistake. It is the lesson of the program.

A mistake with memory in C often gives random results like these, and they can change from run to run. We take a fresh copy and build again:

```bash
cp /public/priklady/procesy/8.c .
make
```

### What We Learned

- A buffer collects text and writes it later. `printf` writes at a newline only when the output is a terminal.
- Threads share one buffer. A guard around each call keeps the buffer safe, but it does not keep the lines whole. The critical section must cover everything that belongs together.
- Processes each have a copy of the buffer, so their lines stay whole.
- `fork()` copies text that is still waiting in a buffer, and then the text appears twice. We empty the buffer with `fflush(stdout)` before `fork()`.
- A `return` ends a process only when it returns from `main`.

[Back to top](#table-of-contents)

---

## 18. Common Mistakes

Each row is a mistake that we met in this lab, with the section where we saw it.

### Signals and Scripts

| What we did | What happened | What to do | Section |
|---|---|---|---|
| Started `./nekoncim.sh` straight after copying. | `Permission denied`: the copy has no execute permission. | `chmod +x nekoncim.sh` | [2](#2-getting-the-sample-files) |
| Typed `kill` and waited for a report. | Nothing appeared. Bash reports an ended job only with the next prompt. | Press Enter once more. | [1](#1-signals-in-one-page) |
| Sent `SIGUSR1` to a program that does not catch it. | The default action ended the program. | Send it only to a program that has a handler for it. | [1](#1-signals-in-one-page) |
| Pressed Ctrl+C to end `nekoncim.sh`. | The script caught `SIGINT` and continued. | Ctrl+Z, then `kill %1`. | [3](#3-script-1-a-script-that-refuses-to-stop-nekoncimsh) |
| Sent a signal to a stopped script. | No answer. A stopped process cannot run its handler. | Continue it with `fg` or `bg`. | [3](#3-script-1-a-script-that-refuses-to-stop-nekoncimsh) |
| Wrote `trap '...' SIGKILL`. | No error, and no effect. `SIGKILL` cannot be caught. | Nothing. This is a rule of Linux. | [3](#3-script-1-a-script-that-refuses-to-stop-nekoncimsh) |
| Waited for a signal with a plain `sleep infinity`. | The handler never ran. Bash runs a handler only between two commands. | `sleep infinity &` followed by `wait`. | [4](#4-script-2-a-number-on-request-losovacsh) |
| Ended `losovac.sh` with Ctrl+C, `kill PID`, or `kill -9 PID`. | Its `sleep infinity` stayed as an orphan. | `kill %1`, and check with `ps -f`. | [4](#4-script-2-a-number-on-request-losovacsh) |
| Used `kill -9` as the first choice. | No handler ran, also not the one for `EXIT`. A PID file and a `sleep` stayed behind. | Send `SIGTERM` first: a plain `kill`. | [6](#6-practice-tasks-a-pid-file-and-cleanup) |
| Typed `kill %1` when the job had ended. | `no such job`, but child processes were still running. | Find the PIDs with `ps -f` and use them. | [5](#5-script-3-one-script-signals-another-vyberacsh) |
| Sent a signal to a script just after starting it. | The script had not reached its `trap` line, and the default action ended it. | Give the script time to get ready. | [5](#5-script-3-one-script-signals-another-vyberacsh) |
| Wrote `killall "sleep infinity"`. | Nothing was found. `killall` wants the name of the program only. | `killall sleep` | [5](#5-script-3-one-script-signals-another-vyberacsh) |

### Building and Running

| What we did | What happened | What to do | Section |
|---|---|---|---|
| Changed a `.c` file and started the program. | The old program ran. | Run `make` after every change. | [7](#7-building-the-programs-with-make) |
| Started the program after `make` reported an error. | The old program ran. A failed build leaves the old `.exe` in place. | Read the output of `make` first. | [7](#7-building-the-programs-with-make) |
| Ran `./3.exe`, `./4.exe`, `./5.exe`, or `./8.exe` with no argument. | `Segmentation fault`. The program reads an argument that does not exist. | Give the number: `./3.exe 3` | [11](#11-program-3-many-child-processes-3c) |
| Put `\| grep` after a program to filter its output. | The order of the lines changed, or text appeared twice. `printf` does not write at every newline into a pipe. | Know that a pipe is not a terminal. For `8.exe`, use `script`. | [17](#17-program-8-our-own-printf-8c) |

### Processes

| What we did | What happened | What to do | Section |
|---|---|---|---|
| Ended the child of `1.exe` and left the parent. | The child stayed in the listing as `<defunct>`, a zombie. | End the parent too, or use `kill %1` for both. | [9](#9-program-1-one-process-becomes-two-1c) |
| Ended the parent of `1.exe` and left the child. | The child continued to run with `PPID` 1, an orphan. | End it by PID. | [9](#9-program-1-one-process-becomes-two-1c) |
| Ran `./3.exe 3 x` and waited for the end. | The parent ended at once, and the children ran for ever. `jobs` and Ctrl+C could not reach them. | `kill` with their PIDs. | [11](#11-program-3-many-child-processes-3c) |
| Removed the `return 0` of the child in `3.c`. | Every child created children of its own: 8 processes for the argument 3. | A child must end after its work. | [11](#11-program-3-many-child-processes-3c) |
| Expected a change in a child to be visible in the parent. | The parent still had the old value. Each process has its own copy. | Use threads, or a tool made for sharing. | [10](#10-program-2-one-process-two-threads-2c) |
| Printed text with no newline before `fork()`. | The text appeared twice. `fork()` copied the buffer. | `fflush(stdout)` before `fork()`. | [17](#17-program-8-our-own-printf-8c) |
| Used an ordinary semaphore in a parent and its child. | The child waited for ever. Each process had its own copy of the semaphore. | A named semaphore, with `sem_open`. | [16](#16-program-7-a-semaphore-between-two-processes-7c) |
| Pressed Ctrl+C while `7.exe` was running. | The file `/dev/shm/sem.guard` stayed behind. | `rm /dev/shm/sem.guard` | [16](#16-program-7-a-semaphore-between-two-processes-7c) |

### Threads and Semaphores

| What we did | What happened | What to do | Section |
|---|---|---|---|
| Tried to end one thread with `kill`. | The whole process ended, with all its threads. | Nothing. A signal from `kill` is for a process. | [10](#10-program-2-one-process-two-threads-2c) |
| Left out `pthread_join`. | `main` returned, and the process ended before the thread had finished. | Wait for every thread with `pthread_join`. | [10](#10-program-2-one-process-two-threads-2c) |
| Gave every thread `&i`. | All threads read the same variable while it was changing: wrong numbers. | Pass the value, or the address of an element that belongs to one thread only. | [12](#12-program-4-many-threads-one-shared-variable-4c) |
| Trusted a program because its output looked right. | The numbers of `5.exe` were right only by luck, and a change of timing showed it. | Check the code, and not only one run. | [14](#14-program-5-a-semaphore-as-a-guard-5c) |
| Started a guard semaphore at 0. | Every thread was blocked: deadlock. | Start value 1 for a guard, 0 for a signal. | [14](#14-program-5-a-semaphore-as-a-guard-5c) |
| Started a guard semaphore at 2. | Two threads were in the critical section together. | Start value 1. | [14](#14-program-5-a-semaphore-as-a-guard-5c) |
| Put slow work inside the critical section. | The threads ran one after another, and the program was slow. | Keep the critical section short. | [14](#14-program-5-a-semaphore-as-a-guard-5c) |
| Forgot one up. | The threads that waited for it never ran, and others waited for them. | Every thread that waits needs an up from somewhere. | [15](#15-program-6-threads-in-a-fixed-order-6c) |
| Guarded each small step and not the whole line. | The words of different threads were mixed in one line. | The critical section must cover everything that belongs together. | [17](#17-program-8-our-own-printf-8c) |

[Back to top](#table-of-contents)

---

## 19. Cheat Sheet

### Commands

```bash
# --- signals ---
trap -l                           # all signal names with their numbers
kill PID                          # SIGTERM to one process: "please end"
kill -9 PID                       # SIGKILL: cannot be caught; our last choice
kill -USR1 PID                    # a signal by name; also -s USR1 or -10
kill -INT PID                     # the signal of Ctrl+C, to one process only
kill -STOP PID                    # pause a process
kill -CONT PID                    # continue it
kill %1                           # SIGTERM to every process of job 1
kill -l 139                       # which signal gave the exit status 139
echo $$                           # PID of this shell, or of this script
echo $!                           # PID of the last background command

# --- jobs ---
command &                         # start in the background
jobs -l                           # jobs of this terminal, with PIDs
bg                                # continue a stopped job in the background
fg                                # bring a job to the foreground

# --- inside a script ---
trap 'command' SIGINT             # catch a signal
trap '' SIGINT                    # ignore a signal
trap 'command' EXIT               # run a command when the script ends
sleep infinity &                  # wait without using the CPU ...
wait                              # ... and still answer a signal at once
echo $$ > /tmp/name.PID           # write a PID file

# --- looking at processes and threads ---
ps -f                             # this terminal, with PPID
ps -Lf                            # one line for each thread: LWP, NLWP
ps -eLf                           # every process on the system, with threads
ps -f --forest                    # this terminal as a tree
ps aux --forest                   # the whole system as a tree
ps -u $USER                       # our processes from all terminals
pstree -p $$                      # a small tree; threads in curly braces
pgrep -a sleep                    # PID and command of every "sleep"
killall sleep                     # SIGTERM to every "sleep" of ours
ps aux | grep "sleep infinity$" | tr -s " " | cut -d " " -f2    # PIDs by name
echo kill 430{2..4}               # test a list of PIDs before using it

# --- building and measuring ---
make                              # build what has changed
make 3.exe                        # build one program
make clean                        # remove all programs
make -n -B 1.exe                  # show the real compiler command
time ./4.exe 5                    # how long a program runs

# --- named semaphores and filtered output ---
ls -l /dev/shm                    # named semaphores that exist now
rm /dev/shm/sem.guard             # remove one that was left behind
script -q -c "./8.exe 3" /dev/null | grep -a -v "myPrintf: os_sem"
```

Keys: Ctrl+C sends `SIGINT`, Ctrl+Z sends `SIGTSTP`, and Ctrl+\ sends `SIGQUIT`, each to the whole foreground job.

### C Functions

| Function | What it does | Section |
|---|---|---|
| `fork()` | Creates a child process as a copy. Returns 0 in the child and the PID of the child in the parent. | [9](#9-program-1-one-process-becomes-two-1c) |
| `getpid()` | Returns the PID of this process. | [9](#9-program-1-one-process-becomes-two-1c) |
| `wait(NULL)` | The parent waits until one of its children has ended. | [16](#16-program-7-a-semaphore-between-two-processes-7c) |
| `pthread_create(&t, NULL, f, arg)` | Starts a thread that runs the function `f` with the argument `arg`. | [10](#10-program-2-one-process-two-threads-2c) |
| `pthread_join(t, NULL)` | Waits until the thread `t` has finished. | [10](#10-program-2-one-process-two-threads-2c) |
| `atoi(text)` | Turns text into a number. Returns 0 when the text is not a number. | [11](#11-program-3-many-child-processes-3c) |
| `fflush(stdout)` | Writes the buffer of `printf` now. | [11](#11-program-3-many-child-processes-3c) |
| `sem_init(&s, 0, n)` | Prepares a semaphore with the start value `n`. Macro: `OS_SEM_INIT(s, n)`. | [13](#13-semaphores-and-the-helper-library-os_baseh-os_basec) |
| `sem_wait(&s)` | Down: subtract 1, or wait at 0. Macro: `OS_SEM_DOWN(s)`. | [13](#13-semaphores-and-the-helper-library-os_baseh-os_basec) |
| `sem_post(&s)` | Up: add 1 and wake one waiting thread. Macro: `OS_SEM_UP(s)`. | [13](#13-semaphores-and-the-helper-library-os_baseh-os_basec) |
| `sem_destroy(&s)` | Ends the use of a semaphore. Macro: `OS_SEM_DESTROY(s)`. | [13](#13-semaphores-and-the-helper-library-os_baseh-os_basec) |
| `sem_open("name", O_CREAT, 0644, n)` | Opens a named semaphore, and creates it when it does not exist. Returns a pointer. | [16](#16-program-7-a-semaphore-between-two-processes-7c) |
| `sem_close(p)` | This process stops using the named semaphore. | [16](#16-program-7-a-semaphore-between-two-processes-7c) |
| `sem_unlink("name")` | Removes the named semaphore from the system. | [16](#16-program-7-a-semaphore-between-two-processes-7c) |

### The Words of This Lab

| Word | Meaning |
|---|---|
| Signal | A short message to a process. It carries only a number. |
| Default action | What Linux does when a process has no handler for a signal. For most signals, it ends the process. |
| Handler | Code that a process runs when it catches a signal. |
| Process | A running program, with its own memory and its own PID. |
| Thread | One line of work inside a process. Threads of one process share its memory. |
| Orphan | A process whose parent has ended. Its `PPID` becomes 1. |
| Zombie | A process that has ended, but whose parent has not collected it. `ps` shows `<defunct>`. |
| PID file | A file in which a program writes its PID, so that other programs can find it. |
| Buffer | Memory in which text is collected before it is written. |
| Race condition | A result that depends on which thread or process is faster. |
| Critical section | A piece of code that only one thread at a time should run. |
| Mutual exclusion | The rule "only one thread at a time". |
| Semaphore | A number that never goes below 0, with the operations down and up. |
| Deadlock | A state in which threads wait for something that can never happen. |

Remember: a signal goes to a process, a job number reaches the whole job, and `kill -9` comes last. `fork()` copies memory, and threads share it. A semaphore that starts at 1 is a guard, and one that starts at 0 is a signal.

[Back to top](#table-of-contents)

---

## 20. Sources

Signals and Bash:

- [signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html): the list of signals, their numbers and default actions, and the rule for `SIGKILL` and `SIGSTOP`.
- [GNU Bash: Signals](https://www.gnu.org/software/bash/manual/html_node/Signals.html): when Bash runs a handler, and why background commands of a script ignore `SIGINT`.
- [GNU Bash: Bourne Shell Builtins](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html): `trap`, with `EXIT`.
- [GNU Bash: Job Control Builtins](https://www.gnu.org/software/bash/manual/html_node/Job-Control-Builtins.html): `kill`, `wait`, `jobs`, `bg`, and `fg`.
- [GNU Bash: Job Control Basics](https://www.gnu.org/software/bash/manual/html_node/Job-Control-Basics.html): jobs, the foreground job, and the signals from the keyboard.
- [GNU Bash: Special Parameters](https://www.gnu.org/software/bash/manual/html_node/Special-Parameters.html): `$$`, `$!`, and `$?`.
- [GNU Bash: Bash Variables](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html): `RANDOM`.
- [GNU Bash: Brace Expansion](https://www.gnu.org/software/bash/manual/html_node/Brace-Expansion.html): `{2..4}`.

Looking at processes:

- [ps(1)](https://man7.org/linux/man-pages/man1/ps.1.html): `-f`, `-L`, `-e`, `--forest`, and the columns `PPID`, `LWP`, `NLWP`, and `STAT`.
- [pstree(1)](https://man7.org/linux/man-pages/man1/pstree.1.html): the process tree, with threads in curly braces.
- [pgrep(1)](https://man7.org/linux/man-pages/man1/pgrep.1.html): finding processes by name.
- [killall(1)](https://man7.org/linux/man-pages/man1/killall.1.html): sending a signal to processes by name.

Building:

- [GNU Make: Introduction](https://www.gnu.org/software/make/manual/html_node/Introduction.html): rules, targets, and what `make` builds again.
- [GNU Make: Pattern Rules](https://www.gnu.org/software/make/manual/html_node/Pattern-Rules.html): rules with `%`.
- [GNU Make: Automatic Variables](https://www.gnu.org/software/make/manual/html_node/Automatic-Variables.html): `$@` and `$<`.
- [GNU Make: Phony Targets](https://www.gnu.org/software/make/manual/html_node/Phony-Targets.html): `.PHONY`.

Processes and threads in C:

- [fork(2)](https://man7.org/linux/man-pages/man2/fork.2.html): what the child gets, and the two return values.
- [wait(2)](https://man7.org/linux/man-pages/man2/wait.2.html): how a parent collects a child, and what a zombie is.
- [gettid(2)](https://man7.org/linux/man-pages/man2/gettid.2.html): the thread ID.
- [pthreads(7)](https://man7.org/linux/man-pages/man7/pthreads.7.html): an overview of threads, and what threads of one process share.
- [pthread_create(3)](https://man7.org/linux/man-pages/man3/pthread_create.3.html): starting a thread.
- [pthread_join(3)](https://man7.org/linux/man-pages/man3/pthread_join.3.html): waiting for a thread.
- [atoi(3)](https://man7.org/linux/man-pages/man3/atoi.3.html): text to number.

Semaphores:

- [sem_overview(7)](https://man7.org/linux/man-pages/man7/sem_overview.7.html): what a semaphore is, and named against unnamed semaphores.
- [sem_init(3)](https://man7.org/linux/man-pages/man3/sem_init.3.html), [sem_wait(3)](https://man7.org/linux/man-pages/man3/sem_wait.3.html), [sem_post(3)](https://man7.org/linux/man-pages/man3/sem_post.3.html): the three functions behind the helper macros.
- [sem_open(3)](https://man7.org/linux/man-pages/man3/sem_open.3.html), [sem_unlink(3)](https://man7.org/linux/man-pages/man3/sem_unlink.3.html): named semaphores.

Output and buffers:

- [setbuf(3)](https://man7.org/linux/man-pages/man3/setbuf.3.html): when `printf` writes: at a newline for a terminal, later for a pipe or a file.
- [fflush(3)](https://man7.org/linux/man-pages/man3/fflush.3.html): writing the buffer now.
- [isatty(3)](https://man7.org/linux/man-pages/man3/isatty.3.html): testing whether the output is a terminal.
- [script(1)](https://man7.org/linux/man-pages/man1/script.1.html): running a program inside a terminal of its own.

[Back to top](#table-of-contents)
