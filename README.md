# Lab 8: Mixed Signals – Part 1

We send signals to running Bash scripts and watch how each script reacts.

This part covers signals and scripts. Processes, threads, and semaphores in C come in Part 2, on the branch `lab8-mixed-signals-2`.

- Sections 1 and 2 explain signals and prepare the files.
- Sections 3 to 5 use three Bash scripts: `nekoncim.sh`, `losovac.sh`, and `vyberac.sh`.
- Section 6 has three practice tasks on those scripts.
- Sections 7 to 9 collect the common mistakes, a cheat sheet with the words of this part, and the sources.
- We work on the lab server, with Bash 5.2. Some examples behave differently on other systems.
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
- [7. Common Mistakes](#7-common-mistakes)
- [8. Cheat Sheet](#8-cheat-sheet)
- [9. Sources](#9-sources)

---

## 1. Signals in One Page

A **signal** is a short message that Linux delivers to a running process. The message has no text. It is only a number, and every number has a name: for example, number `2` is called `SIGINT`.

A signal can come from three places:

- **From the keyboard.** When we press Ctrl+C, the terminal sends `SIGINT` to the program that is running in the foreground.
- **From another process.** The command `kill` sends a signal to the process we choose. We can send signals only to our own processes.
- **From Linux itself.** For example, Linux sends `SIGSEGV` to a program that tries to use memory it does not own. We meet this signal in Part 2.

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

### We Try It: Default Actions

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

The directory `signaly` holds more files than we need. We use only the three scripts in this table. The file names are Slovak, so the table also gives their meaning:

| File | What it shows | Section |
|---|---|---|
| `nekoncim.sh` ("I am not ending") | A script that catches Ctrl+C. | [3](#3-script-1-a-script-that-refuses-to-stop-nekoncimsh) |
| `losovac.sh` ("the one who draws a number") | A script that prints a random number when a signal arrives. | [4](#4-script-2-a-number-on-request-losovacsh) |
| `vyberac.sh` ("the one who picks") | A script that starts `losovac.sh` and sends it signals. | [5](#5-script-3-one-script-signals-another-vyberacsh) |

The directory `procesy` holds the C programs. We use them in Part 2.

### We Make the Scripts Executable

We try to start the first script:

```bash
cd ~/lab8/signaly
./nekoncim.sh
```

```text
-bash: ./nekoncim.sh: Permission denied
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

### We Clean Up Before the Next Example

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

### We Run It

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

### We End the Script

The script catches `SIGINT` and nothing else. Every other signal still has its default action. `kill` with no signal name sends `SIGTERM`:

```bash
kill %1
```

We press Enter once more to see the report:

```text
[1]+  Terminated              ./nekoncim.sh
```

Now `jobs` prints nothing, and `ps` shows only `bash` and `ps`.

### Experiment 1: We Catch `SIGTERM` Too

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

### Experiment 2: We Try to Catch `SIGKILL`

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

### Experiment 3: We Ignore the Signal Instead of Catching It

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

### We Run It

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

### We End the Script: What Stays Behind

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

### We Run It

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

### We Press Ctrl+C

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

### We End the Pair: Job Number or PID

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
```

```text
[1] 3045

PID vyberaca je 3045
PID losovaca je 3046
Losovac caka na vyzvu k losovaniu.
```

```bash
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

### We Find What Is Left by Name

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

So the first `sleep 5` has a second purpose: it gives `losovac.sh` time to get ready. Two processes run at the same time, and nothing promises which one does its next step first. We meet this problem again in Part 2, with processes and threads in C.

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
ls: cannot access '/tmp/losovac.PID': No such file or directory
[1]+  Terminated              ./losovac.sh
```

The file holds the same PID that Bash printed, 3145. We can send the signal without `$!`: we read the PID from the file. After `kill`, the file is gone, so the `EXIT` handler ran.

One thing is not repaired yet. `ps -f` still shows the orphan:

```text
student     3149       1  0 22:18 pts/1    00:00:00 sleep infinity
```

We end it by hand with `kill 3149` and go on to the next task.

### Task 2: We Leave Nothing Behind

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

The first two cases are repaired. The third one cannot be repaired. `SIGKILL` ends the process at once, and no handler runs, not even the one for `EXIT`. This is the practical reason why `kill -9` is our last choice and not our first one. After `kill -9`, `ps -f` still shows the `sleep infinity`, and the PID file is still there:

```text
student     3108       1  0 22:16 pts/1    00:00:00 sleep infinity
```

We clean up by hand:

```bash
kill 3108
rm /tmp/losovac.PID
```

In a shell that has the alias `rm='rm -i'` from Lab 2, `rm` asks first: `rm: remove regular file '/tmp/losovac.PID'?`. We answer `y`.

### Task 3: We Find the Other Script and End Politely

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

**Check 2:** we start `losovac.sh` in the background and `vyberac.sh` in the foreground. After two numbers, we press Ctrl+C. Then we press Enter once more, to see the report of Bash.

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

## 7. Common Mistakes

Each row is a mistake that we met in this part, with the section where we saw it.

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

[Back to top](#table-of-contents)

---

## 8. Cheat Sheet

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
kill -l 10                        # the name of signal number 10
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

# --- looking at processes ---
ps -f                             # this terminal, with PPID
ps -u $USER                       # our processes from all terminals
pgrep -a sleep                    # PID and command of every "sleep"
killall sleep                     # SIGTERM to every "sleep" of ours
ps aux | grep "sleep infinity$" | tr -s " " | cut -d " " -f2    # PIDs by name
```

Keys: Ctrl+C sends `SIGINT`, Ctrl+Z sends `SIGTSTP`, and Ctrl+\ sends `SIGQUIT`, each to the whole foreground job.

### The Words of This Part

| Word | Meaning |
|---|---|
| Signal | A short message to a process. It carries only a number. |
| Default action | What Linux does when a process has no handler for a signal. For most signals, it ends the process. |
| Handler | Code that a process runs when it catches a signal. |
| Orphan | A process whose parent has ended. Its `PPID` becomes 1. |
| PID file | A file in which a program writes its PID, so that other programs can find it. |

Remember: a signal goes to a process, a job number reaches the whole job, and `kill -9` comes last.

[Back to top](#table-of-contents)

---

## 9. Sources

Signals and Bash:

- [signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html): the list of signals, their numbers and default actions, and the rule for `SIGKILL` and `SIGSTOP`.
- [GNU Bash: Signals](https://www.gnu.org/software/bash/manual/html_node/Signals.html): when Bash runs a handler, and why background commands of a script ignore `SIGINT`.
- [GNU Bash: Bourne Shell Builtins](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html): `trap`, with `EXIT`.
- [GNU Bash: Job Control Builtins](https://www.gnu.org/software/bash/manual/html_node/Job-Control-Builtins.html): `kill`, `wait`, `jobs`, `bg`, and `fg`.
- [GNU Bash: Job Control Basics](https://www.gnu.org/software/bash/manual/html_node/Job-Control-Basics.html): jobs, the foreground job, and the signals from the keyboard.
- [GNU Bash: Special Parameters](https://www.gnu.org/software/bash/manual/html_node/Special-Parameters.html): `$$`, `$!`, and `$?`.
- [GNU Bash: Bash Variables](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html): `RANDOM`.

Looking at processes:

- [ps(1)](https://man7.org/linux/man-pages/man1/ps.1.html): `-f`, `-u`, and the column `PPID`.
- [pgrep(1)](https://man7.org/linux/man-pages/man1/pgrep.1.html): finding processes by name.
- [killall(1)](https://man7.org/linux/man-pages/man1/killall.1.html): sending a signal to processes by name.

[Back to top](#table-of-contents)
