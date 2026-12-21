---
slug: elliptic-curves
title: "Elliptic Curve Cryptography"
author: Aaron Wolf
description: A conceptual and hands-on introduction to elliptic curve cryptography, the public-key system behind most modern HTTPS, SSH, and messaging.
sidebar_position: 6
license:
  type: CC BY-NC 4.0
  attribution_required: true
source:
  canonical_url: https://wolfcodes.dev
---

## What is elliptic curve cryptography?

**Elliptic curve cryptography (ECC)** is a family of public-key systems built on the math of points on a curve. It does the same jobs as [Diffie-Hellman](./dh.md) and [RSA](./rsa.md), agreeing on keys and making [digital signatures](./digital-signatures.md), but with much smaller keys.

ECC was proposed independently by Neal Koblitz and Victor Miller in 1985. Today it's the default almost everywhere:

- **HTTPS**: Most websites agree on keys with elliptic-curve Diffie-Hellman (ECDH) and use ECDSA certificates
- **SSH**: `ssh-keygen -t ed25519` creates an elliptic-curve key
- **Messaging**: Signal and WhatsApp use Curve25519
- **Cryptocurrency**: Bitcoin and Ethereum sign transactions with the curve secp256k1

## Why this matters

Elliptic curves give the same security as RSA with far smaller keys:

| Security level | RSA key size | ECC key size |
|----------------|--------------|--------------|
| 128-bit | 3,072 bits | 256 bits |
| 192-bit | 7,680 bits | 384 bits |
| 256-bit | 15,360 bits | 512 bits |

Smaller keys mean faster handshakes, less data sent over the network, and less work for phones and tiny devices. That's why modern protocols switched from RSA and classic Diffie-Hellman to ECC.

## What is an elliptic curve?

An **elliptic curve** is the set of points $(x, y)$ that satisfy an equation of the form:

$$
y^2 = x^3 + ax + b
$$

Despite the name, it has nothing to do with ellipses. Drawn on a graph over the real numbers, a typical curve looks like a sideways, stretched "S" with a smooth bulge on the left. Two properties matter:

- **It's symmetric across the x-axis**: If $(x, y)$ is on the curve, so is $(x, -y)$.
- **A straight line through two points on the curve hits exactly one more point** (with a couple of special cases we'll handle below).

## Adding points

The key idea of ECC is that we can "add" two points on the curve to get a third point that's _also_ on the curve.

**How point addition works:**
1. Draw a straight line through points $P$ and $Q$.
2. The line crosses the curve at exactly one more point.
3. Reflect that point across the x-axis. The result is $P + Q$.

To add a point to itself ($P + P$, called **point doubling**), use the tangent line at $P$ instead.

What about $P$ plus its own reflection? The line between them is vertical and never hits a third point. We define the answer as a special **point at infinity**, written $O$. It acts like zero: $P + O = P$.

This "addition" isn't ordinary addition, but it follows the same rules you're used to. The order doesn't matter, and you can group additions however you like. That's what lets us build a cryptosystem on it.

## From geometry to numbers

Smooth curves and real numbers are great for intuition, but computers need exact whole numbers. So cryptography uses elliptic curves **modulo a prime**, the same clock math from [Diffie-Hellman](./dh.md) and [RSA](./rsa.md).

The "curve" stops looking like a curve and becomes a scattered set of points on a grid. The addition formulas stay the same, just with every calculation done $\bmod p$:

$$
\text{slope} = \frac{y_2 - y_1}{x_2 - x_1} \bmod p
$$

$$
x_3 = \text{slope}^2 - x_1 - x_2 \bmod p
$$

$$
y_3 = \text{slope} \cdot (x_1 - x_3) - y_1 \bmod p
$$

When doubling a point, the slope comes from the tangent line instead:

$$
\text{slope} = \frac{3x_1^2 + a}{2y_1} \bmod p
$$

Division mod $p$ means multiplying by the **modular inverse**, which Python calculates with `pow(number, -1, p)`.

## The one-way function

Adding a point to itself over and over is called **scalar multiplication**:

$$
kG = \underbrace{G + G + \cdots + G}_{k \text{ times}}
$$

Here's the lock that makes ECC work:

- **Easy direction**: Given $k$ and $G$, computing $kG$ is fast, even when $k$ is a 256-bit number.
- **Hard direction**: Given $G$ and the result $kG$, finding $k$ is practically impossible on a large curve.

The hard direction is called the **elliptic curve discrete logarithm problem**. It's the curve version of the problem Diffie-Hellman relies on, where finding $a$ from $g^a \bmod p$ is hard. On elliptic curves the best known attacks are even slower, which is why ECC keys can be so much smaller.

## ECC in Python

:::warning
This uses a tiny textbook curve for learning. Real curves use 256-bit primes and carefully chosen parameters. Use a vetted library for anything real.
:::

We'll use the curve $y^2 = x^3 + 2x + 2 \bmod 17$:

```python
P_MOD = 17  # the prime modulus
A = 2       # curve parameter a
B = 2       # curve parameter b

INFINITY = None  # the point at infinity


def is_on_curve(point):
    if point is INFINITY:
        return True
    x, y = point
    return (y * y - (x ** 3 + A * x + B)) % P_MOD == 0
```

### Point addition

This function follows the formulas above, including the special cases:

```python
def add_points(p1, p2):
    # adding the point at infinity is like adding zero
    if p1 is INFINITY:
        return p2
    if p2 is INFINITY:
        return p1

    x1, y1 = p1
    x2, y2 = p2

    # a point plus its reflection is the point at infinity
    if x1 == x2 and (y1 + y2) % P_MOD == 0:
        return INFINITY

    if p1 == p2:
        # tangent line (point doubling)
        slope = (3 * x1 * x1 + A) * pow(2 * y1, -1, P_MOD)
    else:
        # line through two points
        slope = (y2 - y1) * pow(x2 - x1, -1, P_MOD)
    slope %= P_MOD

    x3 = (slope * slope - x1 - x2) % P_MOD
    y3 = (slope * (x1 - x3) - y1) % P_MOD
    return (x3, y3)
```

### Scalar multiplication

Adding $G$ to itself $k$ times would take forever when $k$ is a 256-bit number. Instead we use **double-and-add**, which looks at the binary digits of $k$. It's the same trick Python's `pow()` uses to compute huge powers quickly.

```python
def multiply(k, point):
    result = INFINITY
    addend = point
    while k:
        if k & 1:  # if the lowest binary digit of k is 1
            result = add_points(result, addend)
        addend = add_points(addend, addend)  # double
        k >>= 1  # move to the next binary digit
    return result
```

**How it works:** to compute $13G$, notice that 13 is `1101` in binary, so $13G = 8G + 4G + G$. We get $2G, 4G, 8G$ by doubling, which takes a handful of steps instead of 13. For a 256-bit $k$, that's about 256 doublings instead of $2^{256}$ additions.

### Walking around the curve

Let's pick the **generator point** $G = (5, 1)$ and keep adding it to itself:

```python
G = (5, 1)
print(is_on_curve(G))  # True

point = G
for k in range(1, 21):
    print(k, point)
    point = add_points(point, G)
```

**Output:**

```text
1 (5, 1)
2 (6, 3)
3 (10, 6)
4 (3, 1)
5 (9, 16)
...
17 (6, 14)
18 (5, 16)
19 None
20 (5, 1)
```

The points jump around the grid in no obvious pattern. After 19 steps we reach the point at infinity, and then the cycle starts over. We say $G$ has **order 19**. Real curves are chosen so that the order is an enormous prime, around $2^{256}$.

### Elliptic-curve Diffie-Hellman (ECDH)

Now we can run [Diffie-Hellman](./dh.md) using points instead of powers. The structure is identical:

| | Classic Diffie-Hellman | Elliptic-curve Diffie-Hellman |
|-|------------------------|-------------------------------|
| Public setup | prime $p$, generator $g$ | curve, generator point $G$ |
| Private key | number $a$ | number $a$ |
| Public key | $g^a \bmod p$ | point $aG$ |
| Shared secret | $(g^b)^a = (g^a)^b$ | $a(bG) = b(aG)$ |

```python
alice_private = 3
bob_private = 9

alice_public = multiply(alice_private, G)
bob_public = multiply(bob_private, G)
print(alice_public)  # (10, 6)
print(bob_public)    # (7, 6)

# each side combines their private key with the other's public key
alice_shared = multiply(alice_private, bob_public)
bob_shared = multiply(bob_private, alice_public)
print(alice_shared)  # (13, 7)
print(bob_shared)    # (13, 7)
```

Both arrive at the same point without ever sending a private key.

### Why the curve has to be big

An eavesdropper sees $G$ and Alice's public point $(10, 6)$. On our tiny curve, they can just try every $k$:

```python
for k in range(1, 19):
    if multiply(k, G) == alice_public:
        print("Alice's private key is", k)  # 3
        break
```

There are only 18 possibilities here. On a real curve like Curve25519 there are about $2^{252}$, and even the best known attacks would take longer than the age of the universe.

## ECC in practice

Real code uses a library and a standard curve. Here's ECDH with **X25519** (Diffie-Hellman on Curve25519), using the [`cryptography`](https://cryptography.io/) package:

```python
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey

alice_private = X25519PrivateKey.generate()
bob_private = X25519PrivateKey.generate()

alice_shared = alice_private.exchange(bob_private.public_key())
bob_shared = bob_private.exchange(alice_private.public_key())

print(alice_shared == bob_shared)  # True
print(len(alice_shared))           # 32 (bytes)
```

That's a 32-byte public key doing the job of a 384-byte (3,072-bit) RSA key.

The curves you'll run into most:

| Curve | Used for | Notes |
|-------|----------|-------|
| **P-256** (secp256r1) | HTTPS certificates, government systems | Standardized by NIST |
| **Curve25519** | X25519 key exchange, Ed25519 signatures | Designed by Daniel J. Bernstein to be fast and hard to misuse |
| **secp256k1** | Bitcoin, Ethereum | Chosen by Bitcoin's creator |

### Choosing curves you can trust

Not every curve is safe. Some have hidden weaknesses, and the choice of parameters matters. In 2013, leaked documents suggested that the NSA had backdoored **Dual_EC_DRBG**, an elliptic-curve random number generator that NIST had standardized. NIST withdrew it in 2014.

That episode is part of why many developers prefer curves like Curve25519, whose parameters come from simple, explainable choices with "nothing up my sleeve."

**Rule of thumb:** never pick your own curve parameters. Use X25519 for key exchange and Ed25519 for signatures unless a standard or system requires something else.

## ECC and quantum computers

ECC has the same weakness as RSA and classic Diffie-Hellman: a large enough quantum computer running **Shor's algorithm** could solve the elliptic curve discrete logarithm problem efficiently. Smaller keys actually make ECC an _earlier_ target than RSA. [Breaking RSA](./breaking-rsa.md) covers what that means and what's replacing it.

## Summary

- **ECC** builds public-key cryptography from points on a curve $y^2 = x^3 + ax + b$, calculated $\bmod p$.
- **Point addition** combines two points into a third, and **scalar multiplication** ($kG$) repeats it, quickly, using double-and-add.
- Computing $kG$ is easy. Finding $k$ from $kG$ is the hard **elliptic curve discrete logarithm problem**.
- **ECDH** is Diffie-Hellman with points instead of powers.
- ECC gives RSA-level security with far smaller keys, which is why it's the modern default. Use standard curves like **X25519** and **Ed25519**, never homemade ones.
