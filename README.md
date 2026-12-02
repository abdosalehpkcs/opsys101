# Lab 10: Page Faults

We count the page faults that one short program fragment causes, for three page replacement algorithms.

- The fragment is one loop that adds two arrays of 1000 numbers and stores the results in a third array.
- The system has a page size of 1024 words, and the program has 4 page frames.
- The program has just started the fragment, and none of the pages it needs is loaded.
- The question: how many page faults happen while the fragment runs, with FIFO, with the optimal algorithm, and with LRU?
- We solve the task in a spreadsheet. This document shows how to fill each part of the spreadsheet, and how to get the formula for the total from it.
- The example is on the lab server: `/public/priklady/fragment.txt` holds the task, and `/public/priklady/fragment.ods` is the spreadsheet.
- The text of the task and the labels in the spreadsheet are in Slovak. We translate them where we use them.

---

## The Task

```bash
cat /public/priklady/fragment.txt
```

```text
Fragment programu:
for(i=0, n=1000; i<n; i++) C[i] = A[i] + B[i]

Majme vypoctovy system s velkostou stranky 1024 slov.
Majme program, ktory ma pridelene 4 strankove ramy.
Uvazujme, ze program prave zacal vykonavat uvedeny
fragment programu a nema nacitanu ani jednu stranku
potrebnu na jeho vykonanie.

Po kompilacii moze adresny priestor fragmentu vyzerat priblizne takto:
          addr   data
          0x0040 mov R1, [ZERO]
          0x0041 mov R2, [n]
LOOP:     0x0042 cmp R1, R2
          0x0043 jeq END
          0x0044 mov R3, [A + R1]
          0x0045 add R3, [B + R1]
          0x0046 mov [C + R1], R3
          0x0047 add R1, [ONE]
          0x0048 jmp LOOP
END:      0x0049
            ...
A:        0x1800      #- 0x1BFF storage A
B:        0x1C00      #- 0x1FFF storage B
C:        0x2000      #- 0x23FF storage C
ONE:      0x2400 1
ZERO:     0x2401 0
n:        0x2402 1000

Kolko page faults nastane pocas vykonavania tohto fragmentu
s pouzitim algoritmu vyberu obete:
a) FIFO - first in first out
b) optimalneho algoritmu
c) LRU - least recently used
```

---

## The Program

### What it does

```c
for(i=0, n=1000; i<n; i++) C[i] = A[i] + B[i]
```

`A`, `B`, and `C` are arrays of 1000 numbers. The loop takes element `i` of `A`, adds element `i` of `B`, and stores the sum in element `i` of `C`. It does this for `i` = 0, 1, 2, ... 999, so the loop body runs **1000 times**.

### The compiled program

The CPU does not run the C line. It runs the instructions that the compiler made from it. The task shows these instructions with their addresses. Three rules are enough to read them:

- `R1`, `R2`, and `R3` are **registers**: small stores inside the CPU. Using a register does not touch memory.
- Square brackets mean *the memory word at this address*. `[ZERO]` is the word at address `0x2401`. `[A + R1]` is the word at address `A` plus the value in `R1`.
- Every instruction is stored in memory too, one word for each instruction. The CPU must read an instruction from memory before it can run it. This read is called a **fetch**.

The program uses five areas of memory:

| Area | Addresses | What is there |
|---|---|---|
| code | `0x0040` to `0x0049` | The instructions. |
| A | from `0x1800` | Array `A`. |
| B | from `0x1C00` | Array `B`. |
| C | from `0x2000` | Array `C`. |
| constants | `0x2400` to `0x2402` | The three words `ONE` = 1, `ZERO` = 0, and `n` = 1000. |

Each array has a block of 1024 words and uses the first 1000 of them. For example, `A[0]` is at `0x1800` and `A[999]` is at `0x1BE7`.

Now the instructions, one by one. `R1` holds `i`, `R2` holds `n`, and `R3` holds the sum.

| Address | Instruction | Meaning |
|---|---|---|
| `0x0040` | `mov R1, [ZERO]` | `i = 0` |
| `0x0041` | `mov R2, [n]` | Put `n`, which is 1000, into `R2`. |
| `0x0042` | `cmp R1, R2` | Compare `i` with `n`. |
| `0x0043` | `jeq END` | If they are equal, jump to `END`: the loop is finished. |
| `0x0044` | `mov R3, [A + R1]` | `R3 = A[i]` |
| `0x0045` | `add R3, [B + R1]` | `R3 = R3 + B[i]` |
| `0x0046` | `mov [C + R1], R3` | `C[i] = R3` |
| `0x0047` | `add R1, [ONE]` | `i = i + 1` |
| `0x0048` | `jmp LOOP` | Jump back to `LOOP`. |

### The memory accesses

Every instruction uses memory at least once: the fetch of the instruction itself, from the **code** area. An instruction with square brackets then reads or writes one more word. The picture shows every memory access in the order it happens, with one colour for each area. All the pictures below use the same five colours.

![The nine instructions with a coloured box for every memory access. Every instruction first uses the code area. The two mov instructions before the loop also use the constants. In the loop, cmp, jeq and jmp use only code, the mov that reads A uses A, the add that reads B uses B, the mov that writes C uses C, and the add that reads ONE uses the constants. The part before the loop runs once and makes 4 accesses. One pass of the loop runs 1000 times and makes 11 accesses: code, code, code, A, code, B, code, C, code, constants, code. Leaving the loop makes 2 accesses.](images/program-accesses.svg)

Together this is 4 + 11 × 1000 + 2 = **11 006 memory accesses**.

Every pass touches the same areas in the same order. Only the element inside `A`, `B`, and `C` changes, and it never leaves the block of its array.

---

## The Spreadsheet

The spreadsheet has one small table for the pages and three large tables, one for each algorithm.

| Rows | Label in the spreadsheet | What we write there |
|---|---|---|
| 1 | `Algoritmy vyberu obete` | The title: *victim selection algorithms*. |
| 3 to 8 | `Typ stranky`, `Linearna Adresa`, `Adresa binarne`, `Cislo stranky` | For each area: its name, its addresses in hex and in binary, and its page number. |
| 10, 19, 29 | `prechod slučkou 0`, `prechod slučkou 1`, ... | Nothing. These are headers: *loop pass 0*, *loop pass 1*, ... Each header covers 11 columns. |
| 11, 20, 30 | `postupnosť stránok → (reference string)` | The reference string: the pages that the program uses, in order. |
| 12 to 15, 21 to 24, 31 to 34 | `FIFO`, `Optimalny`, `LRU` | The pages that are in memory, one column for each memory access. |
| 16, 25, 35 | no label of its own | `P` under every column with a page fault. |
| 17, 26, 36 | `total Page faults` | The formula and the total. |

The three large tables are filled in the same way. They differ only in the rule that chooses which page leaves memory.

---

## Pages

*Spreadsheet rows 3 to 8.*

Memory is cut into **pages** of 1024 words. A **page frame** is a place in main memory that holds one page. The program has 4 page frames, so at most 4 of its pages are in memory at the same time. First we find the page of each area.

An address has two parts. 1024 = 2¹⁰, so the last 10 bits of an address are the **offset**: the position inside the page. The bits in front of them are the **page number**.

![Five areas with the first and the last address of their page in binary. The first 6 bits are the page number and the last 10 bits are the offset. Code: 0x0000 to 0x03FF, page 0. Array A: 0x1800 to 0x1BFF, page 6. Array B: 0x1C00 to 0x1FFF, page 7. Array C: 0x2000 to 0x23FF, page 8. Constants: 0x2400 to 0x27FF, page 9. Inside one area the page number bits do not change, only the offset bits change.](images/pages.svg)

To fill one row, for example array `A`:

1. **`Linearna Adresa`**: write the first and the last address of the page in hex: `0x1800 - 0x1BFF`.
2. **`Adresa binarne`**: write the same two addresses in binary: `0001 1000 0000 0000 - 0001 1011 1111 1111`.
3. **`Cislo stranky`**: cut off the last 10 bits. The bits that are left, `000110`, are the page number: **6**.

A page starts where the last 10 bits are all 0 and ends where they are all 1. The task gives these two addresses for the arrays. The code, at `0x0040` to `0x0049`, lies inside page 0, which runs from `0x0000` to `0x03FF`. The constants, at `0x2400` to `0x2402`, lie inside page 9, which runs from `0x2400` to `0x27FF`.

To check a page number in decimal, divide the address by 1024 and drop the remainder: `0x1800` is 6144, and 6144 ÷ 1024 = 6.

The program needs **5 pages** (0, 6, 7, 8, 9) and has **4 page frames**. The five pages can never be in memory all together. This is why the page faults do not stop after the start of the program.

---

## The Reference String

*Spreadsheet rows 11, 20, and 30.*

The **reference string** is the list of pages that the program uses, in order. We take the memory accesses from [The memory accesses](#the-memory-accesses) and write the page number in place of the area.

![Each area is replaced by its page number: code is 0, A is 6, B is 7, C is 8, constants is 9. Row 11 of the spreadsheet then holds 0 9 0 9 in columns C to F for the part before the loop, and 0 0 0 6 0 7 0 8 0 9 0 for every pass of the loop: columns G to Q for pass 0, columns R to AB for pass 1, and so on.](images/reference-string.svg)

To fill the row:

1. Columns `C` to `F`, the part before the loop: `0 9 0 9`.
2. Columns `G` to `Q`, under `prechod slučkou 0`: `0 0 0 6 0 7 0 8 0 9 0`.
3. Every other pass has the same 11 numbers. Copy columns `G` to `Q` and paste them under each of the next headers.
4. Rows 20 and 30 hold the same string. Copy row 11 into them.

The whole string has 11 006 numbers. We do not fill 11 006 columns. We fill columns only until the table starts to repeat, and we calculate the rest.

---

## How to Fill a Table

Each of the three tables has one column for each memory access. The four rows under the reference string show the pages that are in memory **after** this access. We fill the columns from left to right. For each column:

1. Read the page in the reference string.
2. Look for this page in the column on the left.
3. **The page is there.** This is a **hit**: there is no page fault.
4. **The page is not there.** This is a **page fault**: write `P` under the column. The page is loaded into memory. If the column on the left already holds 4 pages, one of them must leave first.

The page that leaves is called the **victim**. The three algorithms differ only in how they choose it.

The spreadsheet writes a new page at the **top** of the column. The pages that stay move down.

### When to stop

Every pass of the loop has the same 11 references. So at the end of each pass, compare its last column with the last column of the passes before it. When two of them are the same, the table repeats from there, and we stop.

### From the table to the formula

Count the `P` marks in each part of the table. Then:

```text
total = page faults before the loop
      + page faults in pass 0
      + page faults in the part that repeats × the number of times it repeats
```

The two accesses for leaving the loop both use page 0. In all three tables page 0 is in memory at that moment, so they add no page fault.

---

## FIFO

*Spreadsheet rows 10 to 17.*

**FIFO** means *first in, first out*. The victim is the page that has been in memory for the longest time.

A new page always goes on top, so the oldest page is always in the bottom row. On a hit nothing changes: copy the column on the left.

![Two examples. Hit: column M needs page 0, which is in column L, so column M is a copy of column L and there is no P. Page fault: column N needs page 8, which is not in column M. Column M is full, so its bottom page, page 0, leaves. Pages 7, 6 and 9 move down one row, page 8 goes on top, and P is written under the column.](images/fifo-step.svg)

Now the whole table, column by column:

![Rows 10 to 16 of the spreadsheet, columns C to AB. Before the loop there are 2 page faults, in columns C and D. Pass 0 has 5 page faults, in columns J, L, N, O and P. Pass 1 has 5 page faults, in columns U, W, Y, Z and AA. The column at the end of pass 0 and the column at the end of pass 1 are both 9, 0, 8, 7.](images/fifo.svg)

Page 0 holds the code, so it is used in almost every column. FIFO does not look at this. In column `N` page 0 is the oldest page, so it leaves, and in column `O` it must be loaded again. This is the extra page fault in every pass.

The formula:

```text
before the loop      2
pass 0               5
passes 1 to 999      5 in every pass, 999 passes:  5 × 999 = 4995

total                2 + 5 + 4995 = 5002 page faults
```

In row 17 we write it in one line, with `P` for a page fault: `2P + 5P + 5P*999 = 5002P`.

---

## Optimal

*Spreadsheet rows 19 to 26.*

The **optimal** algorithm looks into the future. The victim is the page that will not be used for the longest time.

To find it, look to the right in the reference string and find the next use of each page that is in memory. The page whose next use is the farthest away leaves. The position of a page in the column does not matter. On a hit nothing changes: copy the column on the left.

![Column N needs page 8, which is not in memory, and column M is full with pages 7, 6, 9 and 0. Page 0 is used again in column O, page 9 in column P, page 6 in column U and page 7 in column W. Page 7 is used again last, so page 7 leaves and column N becomes 8, 6, 9, 0.](images/optimal-step.svg)

No real system can use this algorithm, because it does not know the future. We use it to compare: no algorithm can have fewer page faults.

![Rows 19 to 25 of the spreadsheet, columns C to AX, drawn in two parts. Before the loop there are 2 page faults, in columns C and D. Pass 0 has 3 page faults, in columns J, L and N. Pass 1 has 1 page fault, in column W. Pass 2 has 2 page faults, in columns AF and AL. Pass 3 has 1 page fault, in column AU. The column at the end of pass 0 and the column at the end of pass 3 hold the same four pages: 0, 6, 8 and 9.](images/optimal.svg)

Columns `Q` and `AX` hold the same four pages in a different order. For this algorithm the order does not matter, because the victim is chosen from the reference string, not from the position in the column.

Here the part that repeats is **three passes** long: passes 1, 2, and 3, with 1 + 2 + 1 = 4 page faults. After pass 0 there are 999 passes, and 999 ÷ 3 = 333 groups of three.

The formula:

```text
before the loop      2
pass 0               3
passes 1 to 999      4 in every 3 passes, 333 groups:  4 × 333 = 1332

total                2 + 3 + 1332 = 1337 page faults
```

In row 26: `2P + 3P + 4P*333 = 1337P`.

---

## LRU

*Spreadsheet rows 29 to 36.*

**LRU** means *least recently used*. The victim is the page that has not been used for the longest time.

After **every** access the page that was used moves to the top, also on a hit. Then the bottom row always holds the victim. This is the one difference from FIFO: in the FIFO table a hit changes nothing.

![Two examples. Hit: column O needs page 0, which is in column N. There is no P, but page 0 was just used, so it moves to the top and page 8 moves down. Page fault: column N needs page 8, which is not in column M. Column M is full, so its bottom page, page 9, leaves. Pages 0, 7 and 6 move down one row, page 8 goes on top, and P is written under the column.](images/lru-step.svg)

Now the whole table, column by column:

![Rows 29 to 35 of the spreadsheet, columns C to AB. Before the loop there are 2 page faults, in columns C and D. Pass 0 has 4 page faults, in columns J, L, N and P. Pass 1 has 4 page faults, in columns U, W, Y and AA. Page 0 never leaves memory. The column at the end of pass 0 and the column at the end of pass 1 are both 0, 9, 8, 7.](images/lru.svg)

Page 0 is used so often that it never reaches the bottom row, so it never leaves memory. This saves one page fault in every pass.

The formula:

```text
before the loop      2
pass 0               4
passes 1 to 999      4 in every pass, 999 passes:  4 × 999 = 3996

total                2 + 4 + 3996 = 4002 page faults
```

In row 36: `2P + 4P + 4P*999 = 4002P`.

---

## Results

| Algorithm | Before the loop | Pass 0 | The part that repeats | Total |
|---|---|---|---|---|
| FIFO | 2 | 5 | 5 in every pass, 999 times | **5002** |
| Optimal | 2 | 3 | 4 in every 3 passes, 333 times | **1337** |
| LRU | 2 | 4 | 4 in every pass, 999 times | **4002** |

- The optimal algorithm has the fewest page faults, but it needs to know the future.
- LRU is better than FIFO here, because it keeps page 0, the page with the code, in memory.
- With all three algorithms the page faults never stop, because the program needs 5 pages and has 4 page frames.
