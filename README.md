# CipherLab: Interactive Text Cipher & Cryptanalysis Tool

**Course:** Computer Programming (1st Semester UG), Bahria University Islamabad
**Section:** BSE-1A
**Language:** C++ (console application)

CipherLab is a command-line tool that lets you encrypt and decrypt text with three classic ciphers, analyse how often each letter appears in a message, automatically crack Caesar-encrypted text, and save or load your work as a session file.

---

## Team Members

| Name | Registration No. | GitHub Username | Responsibility |
|------|------------------|-----------------|----------------|
| Ahmed Sajjad | 09-131262-011 | [ahmedsajjadmir-del](https://github.com/ahmedsajjadmir-del) | Frequency analysis, Caesar auto-cracking, file handling (save/load sessions) |
| Maryam Rizwan | 09-131262-043 | [maryamrizwangul-star](https://github.com/maryamrizwangul-star) | Cipher implementations (Caesar, Vigenere, Substitution) and the main menu |

---

## Problem Statement

Everyday text messaging has no lightweight way to experiment with message security. CipherLab gives students and beginners a small tool to encrypt a message, see how letter frequencies expose weak ciphers, and break a simple cipher, all from the command line.

---

## Features

1. **Three ciphers**
   - **Caesar**: shifts every letter by a number (any integer, negative shifts work too).
   - **Vigenere**: uses a keyword (letters only, e.g. `LEMON`).
   - **Substitution**: uses a 26-letter scrambled alphabet (a default key is provided if you press Enter).
2. **Encrypt / Decrypt** the current text with the chosen cipher and key. Upper/lower case is preserved; spaces, digits and punctuation stay unchanged.
3. **Frequency analysis**: prints a `#` histogram of letter counts, the total number of letters, and the most common letter.
4. **Auto-crack Caesar**: tries all 26 shifts, scores each against typical English letter frequencies (chi-squared), and shows the most likely shift and decrypted text.
5. **Save / Load session** to a text file (cipher type, key and text).
6. **Input validation**: invalid keys, invalid numbers, empty text, over-long input and corrupted session files are all handled without crashing.

---

## C++ Concepts Used

| Concept | Where it is used |
|---------|------------------|
| **Loops** | Walking through text and keys, trying all 26 shifts, printing histogram bars, the main menu loop (`while`) |
| **Conditionals** | Menu `switch`, letter-case checks, key validation, error handling |
| **User-defined functions** | Every feature is its own function (`caesarEncrypt`, `countFrequencies`, `crackCaesar`, `saveSession`, ...) |
| **Arrays** | `char` arrays for text and keys, `int counts[26]` for letter frequencies, `ENGLISH_FREQ[26]` table, `seen[26]` / `inverse[26]` for substitution keys |
| **Pointers** | Pointer arithmetic to walk through strings (`for (char* p = text; *p != '\0'; p++)`), passing structs by pointer, `copyString` |
| **Structures** | `FreqReport` (counts, total letters, most common letter) and `CipherSession` (text, key, cipher type) |
| **File handling** *(bonus)* | `ifstream` / `ofstream` for saving and loading sessions, with a header check and safe loading into a temporary copy |

---

## Project Structure

```
CipherLab/
├── main.cpp        # Menu, user input, connects all the modules
├── Ciphers.h       # Cipher function declarations
├── Ciphers.cpp     # Caesar, Vigenere and Substitution ciphers
├── Analysis.h      # FreqReport struct, MAX_TEXT, analysis declarations
├── Analysis.cpp    # Frequency counting, histogram, Caesar cracking
├── FileIO.h        # CipherSession struct, save/load declarations
├── FileIO.cpp      # Saving and loading session files
└── README.md
```

---

## How to Run

### Option 1: Visual Studio

1. Create a new **Empty Project** (C++ Console App).
2. Add all the `.cpp` and `.h` files to the project (Add > Existing Item).
3. Press **Ctrl + F5** to build and run.

### Option 2: Command line (g++)

Make sure `g++` is installed, then from the project folder run:

```bash
g++ -std=c++11 main.cpp Ciphers.cpp Analysis.cpp FileIO.cpp -o cipherlab
```

Then start the program:

```bash
./cipherlab        # Linux / macOS
cipherlab.exe      # Windows
```

---

## How to Use

1. When the program starts, type your message.
2. Pick an option from the menu:

| Option | Action |
|--------|--------|
| 1 | Change the current text |
| 2 | Choose a cipher and key |
| 3 | Encrypt the current text |
| 4 | Decrypt the current text |
| 5 | Frequency analysis (histogram) |
| 6 | Auto-crack a Caesar cipher |
| 7 | Save session to a file |
| 8 | Load session from a file |
| 9 | Show the current session |
| 0 | Exit |

Typical workflow: **2** (choose cipher and key) → **3** (encrypt) → **5** (see the frequencies) → **6** (crack it back, if it is Caesar).

---

## Sample Run

```
====================================
          WELCOME TO CIPHERLAB
====================================
Enter your message: HELLO
====================================================
                  >> CIPHERLAB <<
====================================================
  Caesar | Vigenere | Frequency Analysis | Cracking
----------------------------------------------------
1. change text
2. Choose cipher and key
...
Choice: 2

1. Caesar (key: a number)
2. Vigenere (key: a word)
3. Substitution (key: 26 different letters)
Select cipher: 1
Enter shift number (e.g. 3): 3
Cipher set to Caesar with key 3

Choice: 3
Encrypted text: KHOOR

Choice: 5

Letter frequencies:
H | # (1)
K | # (1)
O | ## (2)
R | # (1)
Total letters: 5
Most common letter: O
```

---

## Session File Format

Session files are plain text with four lines:

```
CIPHERLAB_SESSION
<cipher type: 0-3>
<key>
<text>
```

---

## Limitations

- Maximum text length is 500 characters; maximum key length is 60 characters.
- Auto-cracking works for **Caesar** only, and may be unreliable on short texts (the program warns below 20 letters).
- Only the English alphabet (A-Z) is encrypted; other characters are left as they are.

---

## Real-World Usefulness

CipherLab shows, in a practical way, why simple ciphers are weak: a Caesar cipher can be broken in milliseconds using nothing but letter frequencies. It is useful as a learning tool for basic cryptography and text-processing logic.
