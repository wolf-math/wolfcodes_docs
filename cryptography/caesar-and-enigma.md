---
slug: caesar-and-enigma
title: "Caesar Cipher and Enigma"
author: Aaron Wolf
description: An introduction to encryption and symmetric ciphers, from the Caesar shift cipher to the Enigma machine, with Python demos of both.
sidebar_position: 1
license:
  type: CC BY-NC 4.0
  attribution_required: true
source:
  canonical_url: https://wolfcodes.dev
---

## What is encryption?

**Encryption** is scrambling a message so that only the people who _should_ read it _can_ read it. The readable message is called the **plaintext**, the scrambled version is the **ciphertext**, and the secret that turns one into the other is the **key**.

This article covers two famous ciphers, about 2,000 years apart:

- **The Caesar cipher**: about as simple as encryption gets
- **The Enigma machine**: the most advanced cipher of World War II

They're very different, but they share one important trait: both are **symmetric ciphers**. That idea is the foundation for everything else in this section.

You can clone my [encryption demo repo](https://github.com/wolf-math/encryption-demo) to experiment with the cryptography code from this section.

## Symmetric ciphers

A **symmetric cipher** uses the _same key_ to encrypt and decrypt. If I lock a message with a key, you need that exact key to unlock it.

Symmetric ciphers are:
- **Shared-secret**: Both parties must know the key before any messages are sent
- **Fast**: The math (or machinery) is usually simple compared to the alternatives
- **Fragile at the handoff**: If someone intercepts the key, they can read everything

That last point is the big problem. How do you safely get the key to someone in the first place? You can't encrypt it, because you don't have a shared key yet. For most of history the answer was "meet in person" or "send a courier with a codebook." We'll come back to this at the end.

## The Caesar cipher

Encryption is ancient. There are examples of substitution ciphers in Egyptian hieroglyphs and Spartan military messages. The most famous early cipher, though, belongs to Julius Caesar, who reportedly used a **shift cipher** with a shift of 3 to protect military messages. Today we call any shift cipher a **Caesar cipher**.

### How does a shift cipher work?

Shift every letter forward in the alphabet by the number in the key. With a shift of 4, each letter in the top row gets replaced by the letter beneath it:

|a|b|c|d|e|f|g|h|i|j|k|l|m|n|o|p|q|r|s|t|u|v|w|x|y|z|
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|E|F|G|H|I|J|K|L|M|N|O|P|Q|R|S|T|U|V|W|X|Y|Z|A|B|C|D|

The message "i like python" becomes "M PMOI TCXLSR". Letters near the end wrap around to the start, so `w` becomes `A`. A [printable cipher wheel](https://www.perkley.com/cipher-wheel/) makes this easy to do by hand.

To decrypt, shift backward by the same amount. Same key, both directions. That's what makes it symmetric.

### A Caesar cipher in Python

```python
import string

ALPHABET = string.ascii_uppercase


def caesar_encrypt(message, shift):
    result = ""
    for char in message.upper():
        if char in ALPHABET:
            index = (ALPHABET.index(char) + shift) % 26
            result += ALPHABET[index]
        else:
            result += char  # leave spaces and punctuation alone
    return result


def caesar_decrypt(ciphertext, shift):
    return caesar_encrypt(ciphertext, -shift)
```

```python
secret = caesar_encrypt("i like python", 4)
print(secret)                     # M PMOI TCXLSR
print(caesar_decrypt(secret, 4))  # I LIKE PYTHON
```

**How it works:**
- Each letter is converted to its position in the alphabet (A = 0, B = 1, ..., Z = 25).
- The shift is added, and `% 26` wraps anything past Z back around to A.
- Decrypting is just encrypting with a negative shift.

This is modular arithmetic, the same "clock math" that shows up again in [Diffie-Hellman](./dh.md) and [RSA](./rsa.md), just with much smaller numbers.

### Is a Caesar cipher secure?

No.

Don't use it for anything more serious than passing notes in class. There are two easy ways to break it.

**Brute force.** There are only 25 useful shifts, so just try them all:

```python
secret = "M PMOI TCXLSR"

for shift in range(1, 26):
    print(shift, caesar_decrypt(secret, shift))
```

**Output:**

```text
1 L OLNH SBWKRQ
2 K NKMG RAVJQP
3 J MJLF QZUIPO
4 I LIKE PYTHON
5 H KHJD OXSGNM
...
```

Only one line isn't gibberish.

**Frequency analysis.** A Caesar cipher always maps a given letter to the same ciphertext letter. If `E` becomes `I` once, it becomes `I` every time. Because of that, the patterns of the language survive encryption. In English, `E`, `T`, and `A` are the most common letters, so the most common letters in a long ciphertext are probably one of those. Figure out one letter and you've found the shift.

A cipher that always swaps each letter for the same replacement is called **monoalphabetic**. Every monoalphabetic cipher is vulnerable to frequency analysis, even fancier ones that scramble the alphabet randomly instead of just shifting it.

:::note
The key insight: **a good cipher needs a huge number of possible keys _and_ needs to hide the patterns in the plaintext.** The Caesar cipher fails at both. Enigma was designed to fix both.
:::

## The Enigma machine

The **Enigma machine** was an electromechanical cipher device invented by German engineer Arthur Scherbius at the end of World War I. It was sold commercially in the 1920s, and the German military adopted modified versions in the late 1920s. By World War II, Germany used it for most of its secret military communication and believed it was unbreakable.

From the outside it looks like a typewriter in a wooden box. Press a key and, instead of typing, one of 26 little lamps lights up to show the encrypted letter.

### What's inside

An Enigma (the common Army and Air Force model) has four main parts:

| Part | What it does |
|------|--------------|
| **Plugboard** | Cables that swap pairs of letters (A↔B, C↔D, ...) on the way in and on the way out |
| **Rotors** | Three wheels, each with scrambled internal wiring that substitutes one letter for another |
| **Reflector** | A fixed wheel at the end that sends the signal back through the rotors a second time |
| **Lampboard** | 26 lamps that show the resulting ciphertext letter |

**What happens when you press a key:**
1. The rightmost rotor turns one position (more on this below).
2. Electric current goes through the plugboard, which may swap the letter.
3. The current passes through the three rotors, right to left, getting substituted at each one.
4. The reflector bounces it back.
5. The current passes back through the three rotors, left to right.
6. It goes through the plugboard again.
7. A lamp lights up with the encrypted letter.

That's up to nine substitutions for a single keypress.

### Why the rotors matter

Here's the clever part. **The rotors move with every keypress**, like the digits of an odometer. The right rotor steps every time. Once it completes a full turn, it nudges the middle rotor forward one step, and the middle rotor eventually nudges the left one.

Because the wiring path changes on every letter, the substitution changes on every letter too. Type `AAAAA` and you won't get the same letter five times:

```text
AAAAA → BDZGO
```

A cipher that uses many different substitutions throughout a message is called **polyalphabetic**. Each letter is effectively encrypted with a different alphabet, so simple frequency analysis falls apart. The most common ciphertext letter no longer tells you anything useful, because `E` turns into something different almost every time.

The three rotors don't return to their starting positions until about 17,000 keypresses later, which is far longer than any message.

### What is the key?

For a Caesar cipher, the key is one number. For Enigma, the key is the **machine's settings**:

- **Rotor order**: Which three rotors (out of a box of five) go in, and in what order
- **Starting positions**: Which letter each rotor starts on
- **Plugboard pairs**: Which letters are swapped (usually 10 pairs)
- **Ring settings**: An extra adjustment to each rotor's alphabet ring

Operators got these settings from a monthly codebook with a new setting for every day. Both the sender and the receiver needed the same codebook, so Enigma has exactly the same key-distribution problem as Caesar's courier.

How many possible keys is that? Leaving out ring settings:

| Setting | Possibilities |
|---------|---------------|
| Rotor order (3 of 5) | 5 × 4 × 3 = 60 |
| Starting positions | 26 × 26 × 26 = 17,576 |
| Plugboard (10 pairs) | 150,738,274,937,250 |
| **Total** | **about 159 quintillion (1.59 × 10²⁰)** |

Compare that to Caesar's 25. Trying every Enigma setting by hand was hopeless.

### Enigma is symmetric (and its own inverse)

Enigma is a symmetric cipher in the strongest sense. Thanks to the reflector, **encrypting and decrypting are the exact same operation**. Set a second machine to the same settings, type in the ciphertext, and the plaintext lights up. Operators didn't need a separate "decrypt mode."

The reflector also guarantees that **no letter ever encrypts to itself**. An `A` can become any other letter, but never `A`. That sounds like a nice scrambling property. It turned out to be a fatal flaw.

## A simplified Enigma in Python

Let's build an Enigma. This version uses the real historical wiring for rotors I, II, and III and reflector B, so it produces the same output as a real machine. To keep the code readable, it leaves out ring settings.

:::warning
This is a historical toy for learning. Enigma has been broken for over 80 years. Never use it to protect real data.
:::

### The wiring

Each rotor's wiring is written as a scrambled alphabet: rotor I sends `A` to `E`, `B` to `K`, `C` to `M`, and so on. The **notch** letter is the position at which a rotor pushes its left neighbor forward.

```python
import string

ALPHABET = string.ascii_uppercase

# historical wirings: (wiring, notch)
ROTORS = {
    "I":   ("EKMFLGDQVZNTOWYHXUSPAIBRCJ", "Q"),
    "II":  ("AJDKSIRUXBLHWTMCQGZNPYFVOE", "E"),
    "III": ("BDFHJLCPRTXVZNYEIWGAKMUSQO", "V"),
}

# the reflector swaps letters in pairs: A<->Y, B<->R, C<->U, ...
REFLECTOR_B = "YRUHQSLDPXNGOKMIEBFZCWVJAT"
```

### The machine

```python
class Enigma:
    def __init__(self, rotor_names, positions, plugboard_pairs=""):
        # rotors are listed left to right, e.g. ["I", "II", "III"]
        self.wirings = [ROTORS[name][0] for name in rotor_names]
        self.notches = [ROTORS[name][1] for name in rotor_names]
        self.positions = [ALPHABET.index(p) for p in positions]

        # every letter maps to itself unless it's plugged to another
        self.plugboard = {letter: letter for letter in ALPHABET}
        for pair in plugboard_pairs.split():
            a, b = pair[0], pair[1]
            self.plugboard[a] = b
            self.plugboard[b] = a

    def step(self):
        """Turn the rotors like an odometer before each keypress."""
        left, middle, right = 0, 1, 2
        right_at_notch = ALPHABET[self.positions[right]] == self.notches[right]
        middle_at_notch = ALPHABET[self.positions[middle]] == self.notches[middle]

        if middle_at_notch:
            # a quirk of the real machine: the middle rotor
            # steps itself along with the left rotor ("double stepping")
            self.positions[left] = (self.positions[left] + 1) % 26
            self.positions[middle] = (self.positions[middle] + 1) % 26
        elif right_at_notch:
            self.positions[middle] = (self.positions[middle] + 1) % 26

        self.positions[right] = (self.positions[right] + 1) % 26

    def through_rotor(self, index, rotor, forward):
        """Send a letter through one rotor, accounting for how far it has turned."""
        offset = self.positions[rotor]
        wiring = self.wirings[rotor]
        shifted = (index + offset) % 26
        if forward:
            out = ALPHABET.index(wiring[shifted])
        else:
            out = wiring.index(ALPHABET[shifted])
        return (out - offset) % 26

    def press(self, letter):
        """Press one key and return the letter that lights up."""
        self.step()

        letter = self.plugboard[letter]
        index = ALPHABET.index(letter)

        for rotor in (2, 1, 0):  # right to left
            index = self.through_rotor(index, rotor, forward=True)

        index = ALPHABET.index(REFLECTOR_B[index])

        for rotor in (0, 1, 2):  # left to right
            index = self.through_rotor(index, rotor, forward=False)

        return self.plugboard[ALPHABET[index]]

    def encrypt(self, message):
        result = ""
        for char in message.upper():
            if char in ALPHABET:  # real Enigmas had no space key
                result += self.press(char)
        return result
```

**How it works:**
- `step()` turns the rotors _before_ each letter, just like the real machine.
- `through_rotor()` applies a rotor's substitution. The `offset` math accounts for the rotor being turned, which is what changes the substitution on every keypress.
- `press()` follows the same path as the current in the real machine: plugboard → rotors → reflector → rotors → plugboard.

### Watch it work

Same letter, different output every time:

```python
machine = Enigma(["I", "II", "III"], "AAA")
print(machine.encrypt("AAAAAAAAAAAAAAA"))  # BDZGOWCXLTKSBTM
```

Not a single `A` in the output, either.

Now let's send a real message. The sender and receiver both look up today's settings in their codebooks:

```python
settings = (["I", "II", "III"], "WLF", "AB CD EF")

sender = Enigma(*settings)
secret = sender.encrypt("attack at dawn")
print(secret)  # KIGZKVPERBHB
```

The receiver sets up an identical machine and types in the ciphertext. Remember, there's no decrypt function. Encrypting the ciphertext gives back the plaintext:

```python
receiver = Enigma(*settings)
print(receiver.encrypt(secret))  # ATTACKATDAWN
```

**Important:** The receiver needs a fresh machine reset to the starting positions. If you reuse `sender`, its rotors have already moved 12 steps and you'll get gibberish.

## How Enigma was broken

Enigma's huge key space made brute force by hand impossible, but it was still broken through a mix of mathematics, machinery, and human error.

- **Poland cracked it first.** In 1932, mathematician Marian Rejewski of the Polish Cipher Bureau used permutation theory to work out the rotors' wiring. Poland built machines called _bomby_ to speed up finding daily settings. In July 1939, weeks before the war began, they shared everything with Britain and France.
- **Bletchley Park scaled it up.** In Britain, Alan Turing and Gordon Welchman designed the **Bombe**, an electromechanical machine that tested thousands of rotor settings rapidly to find the ones consistent with a guess.
- **Cribs gave the guesses.** Codebreakers looked for **cribs**, short pieces of plaintext they expected to appear, like `WETTERBERICHT` ("weather report"), which showed up in daily weather messages.
- **The reflector gave the cribs away.** Since no letter can encrypt to itself, codebreakers slid a crib along the ciphertext and threw out any position where a letter lined up with itself. That narrowed down where the crib could be, which is exactly what the Bombe needed.
- **People made mistakes.** Operators reused settings, sent predictable messages, and picked lazy keys. Captured codebooks helped too.

Breaking Enigma gave the Allies a steady stream of intelligence, known as **Ultra**, and historians widely credit it with shortening the war.

:::note
Notice what broke Enigma: not the size of the key space, but **patterns** (a predictable flaw and predictable messages). Modern ciphers like AES are designed so that the ciphertext reveals nothing about the plaintext, even if attackers know or choose parts of the plaintext.
:::

## From symmetric to asymmetric

Caesar and Enigma both depend on the sender and receiver sharing a secret ahead of time. Distributing codebooks was a major security risk: every captured codebook compromised a whole month of traffic.

So what if two people who have _never met_ want to talk securely, over a network anyone can listen to? That's the problem **asymmetric** cryptography solves, where each person has a separate public key and private key. The first solution was published in 1976: the [Diffie-Hellman key exchange](./dh.md).

Symmetric ciphers didn't go away, though. Modern systems use asymmetric cryptography to agree on a key, then switch to a fast symmetric cipher (usually AES) for the actual data. Every HTTPS connection works like this.

## Summary

- **Encryption** turns readable plaintext into ciphertext using a key.
- **Symmetric ciphers** use the same key to encrypt and decrypt, so both sides must share it in advance.
- The **Caesar cipher** is monoalphabetic with only 25 keys, so brute force or frequency analysis breaks it immediately.
- **Enigma** is polyalphabetic. Its rotors change the substitution on every keypress, and it has about 1.59 × 10²⁰ possible settings.
- Enigma was still broken, thanks to Polish mathematics, the Bombe, cribs, its never-encrypts-to-itself flaw, and operator mistakes.
- The shared-key problem behind both ciphers led to asymmetric cryptography, starting with [Diffie-Hellman](./dh.md).
