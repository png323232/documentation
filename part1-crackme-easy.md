# Reverse Engineering with Ghidra, Part 1: `crackme_easy`

A beginner walkthrough: build a small program from source, then use Ghidra to work out how to beat it.

The target is a **crackme**, a program made for reverse engineering practice. It has three levels:

| Level | How the answer is protected | How to beat it |
|---|---|---|
| 1 | Not at all, it's plain text | Find it with `strings` |
| 2 | Scrambled with XOR | Find the key and unscramble it |
| 3 | Calculated from a username | Copy the calculation (a keygen) |

> **Spoiler warning:** this guide contains all the answers. To try it yourself first, stop after [Setup](#setup).

Part 2 will cover `crackme_hard`, the same program with its function names removed.

## Contents

- [Setup](#setup)
- [Open it in Ghidra](#open-it-in-ghidra)
- [Reading `main`](#reading-main)
- [Level 1: hardcoded password](#level-1-hardcoded-password)
- [Level 2: XOR](#level-2-xor)
- [Level 3: serial from a username](#level-3-serial-from-a-username)
- [Bonus: from serial back to name](#bonus-from-serial-back-to-name)
- [C and Ghidra notes](#c-and-ghidra-notes)
- [Takeaways](#takeaways)

## Setup

This was done on Kali Linux (64-bit x86). On an ARM machine the C is the same, but Ghidra will show ARM instructions.

**1. Install the tools**

```bash
sudo apt update
sudo apt install -y build-essential ghidra
```

**2. Get the files**

Put these two in the same folder:

- `crackme.c`: the source code
- `Makefile`: the build instructions

**3. Build**

```bash
make
```

This creates two programs from the same source:

- `crackme_easy`: keeps its function names (used here)
- `crackme_hard`: function names removed with `gcc -s` (Part 2)

Both are built with `-O0`, which turns off optimization and keeps the result close to the source.

**4. Run it**

```bash
./crackme_easy
```

Type anything. It should say `Wrong.` and quit.

## Open it in Ghidra

1. Run `ghidra`.
2. Choose **File > New Project > Non-Shared Project** and name it `rev_poc`.
3. Press `I`, select `crackme_easy`, and accept the defaults.
4. Double-click `crackme_easy` to open the CodeBrowser.
5. When asked to analyze, click **Yes**, then **Analyze**.
6. In the **Symbol Tree**, expand **Functions** and click `main`.

The panels that matter:

| Panel | What it shows |
|---|---|
| Symbol Tree | The list of functions |
| Listing | The machine instructions and raw bytes |
| Decompile | Ghidra's best guess at the original C |

Useful keys:

| Key | Action |
|---|---|
| `L` | Rename the selected item |
| `Ctrl+L` | Change a variable's type |
| `Alt+Left` | Go back |
| `Ctrl+S` | Save |

## Reading `main`

The start of `main` in the decompiler:

```c
read_line("[1] Password: ",local_48,0x40);
iVar1 = check_level1(local_48);
if (iVar1 == 0) {
  puts("Wrong.");
  uVar2 = 1;
}
```

The original variable names aren't in the binary, so Ghidra makes up its own:

| Ghidra | Meaning |
|---|---|
| `local_48` | What the user typed |
| `0x40` | 64, the size of the input buffer |
| `iVar1` | The answer from the check |
| `uVar2` | The value `main` returns (the exit code) |

If `check_level1` returns `0`, the program prints `Wrong.`, so **each check has to return something other than 0**. All three levels follow this pattern: read input, check it, stop if it's wrong.

## Level 1: hardcoded password

`strings` lists runs of readable characters in a file:

```bash
strings crackme_easy | grep -C 5 "Password"
```

One of the results is the password. In the source, the check is:

```c
return strcmp(input, "letmein123") == 0;
```

`strcmp` returns `0` when two strings match, so the check returns `1` (true) for the right password.

**Answer:** `letmein123`

**Lesson:** text written into a program can be read by anyone who has the file.

## Level 2: XOR

`strings` doesn't show this one. After renaming a few variables, `check_level2` looks like this in Ghidra:

```c
stringLength = strlen(input);
if (stringLength == 12) {
  for (i = 0; i < 12; i = i + 1) {
    if ((byte)(input[i] ^ 0x5aU) != encoded[i]) {
      return 0;
    }
  }
  uVar1 = 1;
}
```

What it says:

- The password is **12 characters** long.
- Each character is XORed (`^`) with the key **`0x5a`**.
- The result must match the byte stored in `encoded`.

### Why this can be undone

XOR gives `1` when two bits are different and `0` when they're the same. Using the same key twice gives back the original:

```
password ^ key = encoded
encoded  ^ key = password
```

For the first letter:

```
g     0x67   0110 0111
key   0x5a   0101 1010
             ---------
XOR   0x3d   0011 1101
```

### Getting the bytes

Double-click `encoded` to jump to it in the Listing. In this build it starts at `00102008`. To copy the bytes, select all 12 rows, right-click, and choose **Copy Special... > Byte String**.

```
3d 32 6b 3e 28 3b 05 28 6a 39 31 29
```

### Decoding

```bash
python3 -c 'print("".join(chr(b ^ 0x5a) for b in bytes.fromhex("3d 32 6b 3e 28 3b 05 28 6a 39 31 29")))'
```

**Answer:** `gh1dra_r0cks`

**Lesson:** if the key and the scrambled data are both in the program, it's obfuscation, not security.

## Level 3: serial from a username

This level asks for a username and a serial. No correct serial is stored anywhere. The program calculates it from the username, so the goal is to **pick any name and work out its matching serial**.

### The check

From the source:

```c
if (strlen(name) < 4)
    return 0;

value = strtoul(serial, &end, 16);
return end != serial && *end == '\0' && value == make_serial(name);
```

| Code | Meaning |
|---|---|
| `strlen(name) < 4` | Fail if the name is shorter than 4 characters |
| `strtoul(serial, &end, 16)` | Turn the typed text into a number, reading it as hex |
| `end != serial` | At least one hex digit was read |
| `*end == '\0'` | Nothing was left over after the number |
| `value == make_serial(name)` | The serial is right for this name |

`strtoul` stores the address where it stopped reading in `end`. The two `end` checks only make sure the input is a clean hex number. The last check is the one that matters.

### The algorithm

From the source of `make_serial`:

```c
uint32_t h = 0x1337;

for (size_t i = 0; name[i] != '\0'; i++) {
    h = h * 33 + (unsigned char)name[i];
    h ^= h >> 7;
}
return h;
```

1. Start with `0x1337`.
2. For each letter, multiply by 33 and add the letter.
3. XOR the result with a copy of itself shifted right by 7 bits.
4. After the last letter, `h` is the serial.

This is a small **hash function**. The multiply-by-33 part is similar to a well-known hash called djb2.

### The keygen

There's no need to undo the math. Running the same steps on any name gives its serial.

`keygen.py`:

```python
name = input("Name: ")
h = 0x1337

for letter in name:
    h = (h * 33 + ord(letter)) & 0xffffffff
    h = h ^ (h >> 7)

print(hex(h)[2:])
```

`& 0xffffffff` keeps the number to 32 bits. In C, `uint32_t` does that automatically.

```bash
python3 keygen.py
```

**Example answer:** username `kali`, serial `5fed8a84`

Use plain English letters, and type the name exactly the same way in both places. Capital letters give a different serial.

**Lesson:** if a program can calculate the right answer on your computer, you can copy the calculation.

## Bonus: from serial back to name

The crackme doesn't ask for this, but can you start with `5fed8a84` and get `kali`?

### Option 1: brute force

Try every 4-letter lowercase name until one gives the right serial.

`reverse.py`:

```python
from itertools import product
from string import ascii_lowercase

target = int(input("Serial: "), 16)

for letters in product(ascii_lowercase, repeat=4):
    h = 0x1337
    for letter in letters:
        h = (h * 33 + ord(letter)) & 0xffffffff
        h = h ^ (h >> 7)
    if h == target:
        print("Found:", "".join(letters))
```

That's 456,976 names, which takes about a second or less. Password crackers such as hashcat and John the Ripper use the same basic idea: guess, hash the guess, and compare.

### Option 2: run it backwards

Start from the serial and undo each step, last letter first:

1. Undo the XOR and shift.
2. Find the letter from the remainder after dividing by 33.
3. Subtract the letter and divide by 33.
4. Repeat until `h` is back to `0x1337`.

Step 2 works because `h * 33` divides evenly by 33, so any remainder comes from the letter. There are only 26 lowercase letters, so each one leaves a different remainder.

`backwards.py`:

```python
def undo_xor(h):
    x = h
    for _ in range(4):
        x = h ^ (x >> 7)
    return x

serial = int(input("Serial: "), 16)

for wraps in range(33):
    h = undo_xor(serial) + wraps * 2**32
    name = ""
    while h > 0x1337:
        letter = (h - 97) % 33 + 97
        name = chr(letter) + name
        h = (h - letter) // 33
        if h == 0x1337:
            print("Found:", name)
        h = undo_xor(h)
```

On the last letter, the number can grow past 32 bits and lose its top part. The `wraps` loop tries all 33 amounts that could be missing.

**Limits:** both scripts only handle 4-letter lowercase names as written. `reverse.py` can be extended with a larger `repeat` or more characters, but gets slower quickly. `backwards.py` doesn't work for longer names, because more of the number is lost along the way.

## C and Ghidra notes

**Return values**

- In the check functions, `1` means correct and `0` means wrong.
- In `main`, the return value is the exit code: `0` means success and `1` means failure. Run `echo $?` right after the program to see it.

**Strings and pointers**

- A string is an array of characters ending in a null byte, `\0`.
- `char *s` holds the address of the first character.
- `*s` is the character at that address.
- `&x` is the address of the variable `x`. Passing it lets a function write a value into `x`.

**Common types**

| Source | In Ghidra | Meaning |
|---|---|---|
| `int` | `int`, `undefined8` | Whole number (`undefined8` means 8 bytes, type unknown) |
| `uint32_t` | `uint` | 32-bit number, never negative |
| `size_t` | `size_t`, `ulong` | A size or count |

## Takeaways

- Work backwards from the result: find `Wrong.`, then see what decides whether it's printed.
- Rename things as you work them out. Each good name makes the rest easier to read.
- Separate the housekeeping, like input checks, from the code that decides the answer.
- Try the simple tools first. `strings` was enough for level 1.

**Next:** Part 2, `crackme_hard`. It's the same program without function names, so the first job is finding `main`.
