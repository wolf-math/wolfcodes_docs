---
slug: breaking-rsa
title: "Breaking RSA"
author: Aaron Wolf
description: How RSA keys get broken, from factoring small keys and implementation mistakes to Shor's algorithm and the move to post-quantum cryptography.
sidebar_position: 7
license:
  type: CC BY-NC 4.0
  attribution_required: true
source:
  canonical_url: https://wolfcodes.dev
---

## What does it mean to break RSA?

[RSA](./rsa.md) publishes two numbers, the modulus `n` and the exponent `e`, and keeps one number secret: the private key `d`. **Breaking RSA** means recovering `d`, or otherwise reading messages, from only the public information.

Everything about RSA's security comes down to one fact: `n` is the product of two primes, `p` and `q`, and **if you can find `p` and `q`, you can compute `d`**. The whole system rests on a bet that multiplying two primes is easy but splitting the result back apart is hard.

This page looks at what happens when that bet fails: with small keys, with careless implementations, and with a quantum computer.

## Cracking a small key

Suppose Eve intercepts Alice's public key and a message Bob sent her:

```python
n = 3233
e = 17

encrypted_message = [1632, 884, 884, 1632, 281, 690, 1992,
                     1632, 884, 1992, 1773, 1632, 1107, 2235]
```

To break it, Eve just has to factor `n`. The simplest way is **trial division**: try dividing by every number up to $\sqrt{n}$.

```python
def factor(n):
    if n % 2 == 0:
        return 2, n // 2

    i = 3
    while i * i <= n:  # only need to check up to the square root
        if n % i == 0:
            return i, n // i
        i += 2  # skip even numbers

    raise ValueError(f"{n} is prime")
```

From there, she follows the exact same steps Alice used to make her key:

```python
p, q = factor(n)
print(p, q)  # 53 61

phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)  # same as calculate_d() on the RSA page
print(d)  # 2753

decrypted = [pow(c, d, n) for c in encrypted_message]
print("".join(chr(m) for m in decrypted))  # attack at dawn
```

**What happens:**
1. Factoring `n` gives Eve `p` and `q`.
2. With `p` and `q`, she computes $φ(n)$, which is supposed to be secret.
3. With $φ(n)$ and the public `e`, she computes the private key `d`.
4. With `d`, she can decrypt everything.

Factoring is the only hard step. Everything after it is instant.

## Why big keys hold up

Trial division needs about $\sqrt{n}$ steps, so every 2 bits added to `n` doubles the work. Here's how long it would take at a billion divisions per second:

| Size of `n` | Steps (roughly) | Time |
|-------------|-----------------|------|
| 32 bits | 33,000 | instant |
| 64 bits | 2 billion | about 2 seconds |
| 128 bits | $9 \times 10^{18}$ | about 300 years |
| 256 bits | $10^{38}$ | $10^{21}$ years |
| 2048 bits | $10^{307}$ | $10^{291}$ years |

The universe is about $1.4 \times 10^{10}$ years old.

Mathematicians have much better factoring algorithms than trial division. The best, the **general number field sieve**, is what researchers use to set factoring records. The largest RSA challenge number factored so far, RSA-250 (829 bits), was cracked in 2020 using about 2,700 years of combined computer time. A 2048-bit key is still far out of reach. That's why 2048 bits is today's minimum, and why key sizes have grown over time.

## Breaking RSA without factoring

In real life, attackers rarely beat the math. They beat the _implementation_.

### Textbook RSA leaks patterns

Look at Eve's intercepted message again:

```text
[1632, 884, 884, 1632, 281, 690, 1992, 1632, 884, ...]
```

The [RSA page](./rsa.md) encrypts each letter separately, and RSA on its own is **deterministic**: the same input always gives the same output. So every `a` becomes `1632` and every `t` becomes `884`.

That makes per-letter RSA a fancy substitution cipher, and it falls to the same **frequency analysis** that breaks the [Caesar cipher](./caesar-and-enigma.md). Eve doesn't need to factor anything. The most common number is probably `e`, `t`, or `a`.

**How real systems fix this:** they never encrypt raw messages with RSA. They add random **padding** (a scheme called OAEP), so encrypting the same message twice gives different results. In practice, RSA was mostly used to encrypt a random symmetric key, and the actual data was encrypted with that key.

### Shared primes

Every RSA key needs two _random_ primes. What if two different devices accidentally pick the same prime?

```python
from math import gcd

shared_prime = 1000003
n1 = shared_prime * 999983   # device 1's public modulus
n2 = shared_prime * 1000033  # device 2's public modulus

common = gcd(n1, n2)
print(common)        # 1000003
print(n1 // common)  # 999983
print(n2 // common)  # 1000033
```

Factoring either number alone is hard, but finding the **greatest common divisor** of two numbers is fast, even for 2048-bit numbers. One `gcd()` call breaks both keys.

This isn't hypothetical. In 2012, two research teams collected millions of public keys from the internet and computed the GCD of every pair. They broke the keys of tens of thousands of devices, mostly routers and firewalls that generated keys right after booting, before they had gathered enough randomness.

**Rule of thumb:** RSA is only as strong as the random numbers used to create the key.

## Quantum computers and Shor's algorithm

In 1994, mathematician Peter Shor showed that a sufficiently powerful **quantum computer** could factor large numbers efficiently. Unlike a better classical algorithm, **Shor's algorithm** doesn't just make factoring somewhat faster. It changes how the difficulty scales, so adding more bits no longer saves you.

### Factoring is secretly about patterns

Shor's insight starts with a purely classical trick. Pick any number `a` and look at its powers $\bmod n$. Eventually they repeat:

```python
n = 15
a = 7
print([pow(a, x, n) for x in range(1, 9)])
# [7, 4, 13, 1, 7, 4, 13, 1]
```

The sequence repeats every 4 steps, so we say the **period** is `r = 4`. It turns out that knowing the period almost always reveals the factors:

```python
from math import gcd


def find_period(a, n):
    """The slow part: find the smallest r where a^r mod n == 1."""
    value = a % n
    r = 1
    while value != 1:
        value = (value * a) % n
        r += 1
    return r


def factor_with_period(n, a):
    if gcd(a, n) != 1:
        return gcd(a, n), n // gcd(a, n)  # lucky guess

    r = find_period(a, n)
    if r % 2 == 1:
        return None  # odd period: try a different a

    half = pow(a, r // 2, n)
    if half == n - 1:
        return None  # unlucky: try a different a

    return gcd(half - 1, n), gcd(half + 1, n)
```

```python
print(factor_with_period(15, 7))    # (3, 5)
print(factor_with_period(3233, 3))  # (61, 53)
print(factor_with_period(3233, 2))  # None, so try another a
```

**How it works:** if $a^r \equiv 1 \pmod n$, then $a^r - 1$ is a multiple of `n`. When `r` is even, $a^r - 1$ splits into $(a^{r/2} - 1)(a^{r/2} + 1)$, and each of those usually shares a factor with `n`. The `gcd()` pulls that factor out.

The catch is `find_period()`. For a 2048-bit `n`, the period can be astronomically long, and checking one power at a time is even slower than trial division.

### The quantum part

That's where the quantum computer comes in. A quantum computer can work with a huge number of powers of `a` at once and then use a step called the **quantum Fourier transform** to find the repeating pattern among them, much like how a tuner picks out the pitch of a note. Shor's algorithm finds the period quickly. Everything else, the `gcd()` steps, runs on an ordinary computer.

:::important
Shor's algorithm doesn't only break RSA. A variation solves the **discrete logarithm problem**, which breaks [Diffie-Hellman](./dh.md) and [elliptic curve cryptography](./elliptic-curves.md) too. Almost all public-key cryptography in use today falls to it.
:::

### How close is this?

Not close yet, but closer than it used to be:

- Quantum computers have only factored tiny numbers like 15 and 21 with Shor's algorithm.
- Today's machines have relatively few qubits (quantum bits), and they're **noisy**: errors creep in faster than calculations can finish. Running Shor's algorithm on a real key requires error correction, which takes many physical qubits to make each reliable "logical" one.
- Estimates of what it would take keep falling. In 2019, researchers estimated about 20 million noisy qubits to break RSA-2048 in about 8 hours. A 2025 estimate brought that down to under a million qubits, running for less than a week.

Nobody knows when, or if, a machine that size will exist. The day it does is often called **Q-Day**.

### Harvest now, decrypt later

If Q-Day might be years away, why worry now?

Because an attacker can **record encrypted traffic today** and decrypt it once a quantum computer exists. This is called **harvest now, decrypt later**. Anything that needs to stay secret for a long time, such as medical records, state secrets, or private messages, is already at risk if it's protected only by RSA or elliptic curves.

### What about symmetric ciphers and hashes?

They're in much better shape. A different quantum algorithm, **Grover's algorithm**, speeds up brute-force search, but only enough to cut a key's effective strength in half. A 256-bit AES key still offers about 128 bits of security against a quantum attacker, which is plenty. The fix is just to use bigger keys and hashes, such as AES-256 and SHA-256.

## What replaces RSA?

The answer is **post-quantum cryptography**: new public-key systems built on math problems that quantum computers aren't known to solve efficiently. Importantly, it runs on ordinary computers. You don't need a quantum computer to defend against one.

In 2024, after an eight-year public competition, NIST published the first post-quantum standards:

| Standard | Replaces | Based on |
|----------|----------|----------|
| **ML-KEM** (FIPS 203, formerly Kyber) | Diffie-Hellman / RSA key exchange | Lattices |
| **ML-DSA** (FIPS 204, formerly Dilithium) | RSA / ECDSA signatures | Lattices |
| **SLH-DSA** (FIPS 205, formerly SPHINCS+) | RSA / ECDSA signatures | Hashes only |

The main approach, **lattice-based cryptography**, relies on a problem called **learning with errors**. Solving a system of linear equations is something you learned in high school algebra. Add a small random error to every equation, though, and recovering the original solution becomes extremely hard, for classical and quantum computers alike.

### It's already happening

You've probably already used post-quantum cryptography. Since late 2024, major browsers and services like Cloudflare and Google have used a **hybrid** key exchange called `X25519MLKEM768`. It combines elliptic-curve X25519 with ML-KEM, so a connection stays secure as long as _either_ one holds up. You can see it negotiated live in [How HTTPS Works](./https.md).

NIST has also proposed retiring RSA and elliptic-curve cryptography: deprecating them by 2030 and disallowing them by 2035.

## Summary

- RSA's security depends entirely on **factoring `n` being hard**. Factor `n` and the private key falls out immediately.
- Small keys are broken in seconds, but 2048-bit keys are far beyond any classical computer.
- Real-world breaks usually come from **implementation mistakes**: textbook RSA without padding, or weak randomness that leads to shared primes.
- **Shor's algorithm** turns factoring into period finding, which a large quantum computer could do quickly. It breaks RSA, Diffie-Hellman, and ECC alike.
- **Harvest now, decrypt later** makes the threat urgent even before quantum computers exist.
- **Post-quantum cryptography** like ML-KEM and ML-DSA is the replacement, and it's already deployed in hybrid form across the web.
