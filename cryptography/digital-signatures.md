---
slug: digital-signatures
title: "Digital Signatures"
author: Aaron Wolf
description: How digital signatures prove who sent a message and that it wasn't changed, built from RSA and hashes, with Python demos.
sidebar_position: 5
license:
  type: CC BY-NC 4.0
  attribution_required: true
source:
  canonical_url: https://wolfcodes.dev
---

## What are digital signatures?

A **digital signature** is a piece of data attached to a message that proves two things:

- **Who sent it** (authenticity): only the holder of a specific private key could have made the signature
- **That it wasn't changed** (integrity): if even one bit of the message changes, the signature no longer matches

Encryption keeps a message _secret_. A signature keeps a message _honest_. A signed message can be completely public. Anyone can read it, and anyone can check that it's genuine, but nobody can forge or alter it.

Digital signatures are built from two ideas from earlier in this section: [RSA](./rsa.md) keys and [hashes](./hashes.md).

## Why this matters

You rely on digital signatures constantly, usually without noticing:

- **HTTPS**: A website's certificate is signed, which is how your browser knows it's really talking to your bank. More on this in [How HTTPS Works](./https.md).
- **Software updates**: Your operating system checks that an update was signed by Apple, Microsoft, or your Linux distribution before installing it.
- **Package managers**: Tools like `apt` verify signatures on packages so a compromised mirror can't slip in malware.
- **Git**: `git commit -S` signs a commit, so others can verify it really came from you.
- **SSH**: Servers sign part of the connection handshake to prove they're the machine you think they are.
- **Email**: DKIM signatures let mail servers check that a message really came from the domain it claims.

## Signing is RSA in reverse

Recall how RSA encryption works:

- Anyone can **encrypt** with the public key: $c = m^{e} \bmod n$
- Only the owner can **decrypt** with the private key: $m = c^{d} \bmod n$

The math works in the other direction too. If the owner raises something to the power of their _private_ key, anyone can undo it with the _public_ key:

- Only the owner can **sign**: $s = m^{d} \bmod n$
- Anyone can **verify**: $s^{e} \bmod n$ should equal $m$

**The mental model:** for encryption, everyone has a copy of the padlock and only the owner has the key. A signature flips that around. It's more like a wax seal. Only the owner has the stamp, but everyone knows what the seal is supposed to look like.

## Why we sign the hash

There's a catch. RSA can only work on numbers smaller than `n`, and a message can be any size: a contract, an `.iso` file, a software update. Signing each chunk separately would be slow and clumsy.

Instead, we sign the message's **hash**. From the [hashes](./hashes.md) page, a hash function is:

- **Fixed length**: Any input produces a short, fixed-size digest
- **Deterministic**: The same message always produces the same digest
- **Collision resistant**: It's practically impossible to find two messages with the same digest

That last property is what makes this safe. Signing the hash is as good as signing the whole message, because nobody can find a different message with the same hash.

**What happens when signing:**
1. Hash the message.
2. Raise the hash to the private key: $s = hash^{d} \bmod n$.
3. Send the message and the signature together.

**What happens when verifying:**
1. Hash the message you received.
2. Raise the signature to the public key: $s^{e} \bmod n$.
3. If the two numbers match, the signature is valid.

## Signing in Python

:::warning
This is "textbook" RSA signing for learning. Real signatures add padding schemes (like RSA-PSS) and use much larger keys. Use a vetted library for anything real.
:::

We need bigger primes than the RSA page used, because a SHA-256 hash is a huge number. These are two well-known primes: $2^{31} - 1$ and the largest prime below $2^{32}$.

```python
import hashlib

# Alice's key pair
p = 2147483647
q = 4294967291
n = p * q
phi = (p - 1) * (q - 1)
e = 65537
d = pow(e, -1, phi)  # Alice's private key
```

`pow(e, -1, phi)` computes the modular inverse, the same thing `calculate_d()` does on the [RSA page](./rsa.md).

Next, a helper to turn a message into a number we can sign:

```python
def hash_to_int(message, n):
    digest = hashlib.sha256(message.encode()).digest()
    return int.from_bytes(digest, "big") % n
```

**Important:** The `% n` is only here because our toy `n` (about 63 bits) is much smaller than a SHA-256 hash (256 bits). Shrinking the hash like this throws away most of its collision resistance. A real 2048-bit RSA key is big enough to hold the hash without that step.

Now signing and verifying:

```python
def sign(message, d, n):
    h = hash_to_int(message, n)
    return pow(h, d, n)


def verify(message, signature, e, n):
    h = hash_to_int(message, n)
    return pow(signature, e, n) == h
```

### Watch it work

Alice signs a message with her private key:

```python
message = "Pay Bob $10"
signature = sign(message, d, n)
print(signature)  # 1384805484983259781
```

Bob gets the message, the signature, and Alice's public key (`e` and `n`). He verifies:

```python
print(verify("Pay Bob $10", signature, e, n))  # True
```

Now suppose an attacker intercepts the message and changes the amount:

```python
print(verify("Pay Bob $10000", signature, e, n))  # False
```

Changing the message changes its hash, so the old signature no longer matches. And the attacker can't make a new valid signature without Alice's private key `d`.

Tampering with the signature itself doesn't work either:

```python
print(verify("Pay Bob $10", signature + 1, e, n))  # False
```

## Signatures in practice

Real code uses a library. Here's the same idea with **Ed25519**, a modern signature scheme built on [elliptic curves](./elliptic-curves.md). It uses the [`cryptography`](https://cryptography.io/) package (`pip install cryptography`):

```python
from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

private_key = Ed25519PrivateKey.generate()
public_key = private_key.public_key()

message = b"Pay Bob $10"
signature = private_key.sign(message)
print(len(signature))  # 64 (bytes)

public_key.verify(signature, message)  # no error means valid

try:
    public_key.verify(signature, b"Pay Bob $10000")
except InvalidSignature:
    print("Tampered message rejected!")
```

**How it works:**
- `verify()` returns nothing when the signature is valid and raises `InvalidSignature` when it isn't. That makes it hard to accidentally ignore a failed check.
- Ed25519 hashes the message for you (with SHA-512), so you pass in the raw bytes.
- The whole signature is just 64 bytes, far smaller than a 2048-bit RSA signature (256 bytes).

The signature schemes you'll see most often:

| Scheme | Based on | Where you'll see it |
|--------|----------|---------------------|
| **RSA** (PKCS#1, PSS) | Factoring | Older certificates, code signing |
| **ECDSA** | Elliptic curves | Most HTTPS certificates, Bitcoin |
| **Ed25519** | Elliptic curves | SSH keys, Signal, modern software |
| **ML-DSA** | Lattices | Post-quantum signatures (see [Breaking RSA](./breaking-rsa.md)) |

## Certificates and the chain of trust

Signatures prove a message came from the owner of a specific public key. That raises the next question: **how do you know whose key it is?** If an attacker can hand you _their_ public key and say "this is your bank," every signature check will pass.

The answer is a **certificate**. A certificate is a small document that says, in effect, "the public key for `example.com` is X." It's signed by a trusted third party called a **certificate authority (CA)**.

**How your browser decides to trust a website:**
1. The website sends its certificate, signed by a CA.
2. That CA's certificate is signed by a higher-level CA, and so on.
3. The chain ends at a **root certificate** that comes pre-installed in your operating system or browser.
4. Your browser checks every signature in the chain. If they're all valid and the chain ends at a trusted root, the key really belongs to the website.

This is called the **chain of trust**. You'll see a real certificate chain in [How HTTPS Works](./https.md).

## Common pitfalls

### Signing is not encrypting

A signature doesn't hide anything. In the examples above, the message `"Pay Bob $10"` travels in plain text right next to its signature. If you need secrecy _and_ authenticity, you need encryption _and_ a signature (which is exactly what HTTPS does).

### Never reuse randomness

ECDSA, a common signature scheme, needs a fresh random number every time it signs. In 2010, a group of hackers discovered that Sony had used the _same_ number for every PlayStation 3 signature. With two signatures made with the same number, they could solve for Sony's private key, and from then on anyone could sign their own software as if they were Sony.

**Rule of thumb:** this is why you should use a vetted library instead of writing signature code yourself. Ed25519 was designed so that this mistake can't happen.

### Protect the private key

A signature is only as trustworthy as the private key behind it. If a key is stolen, the thief can sign anything as you. Real systems keep their most important signing keys in dedicated hardware, and certificates can be **revoked** when a key is compromised.

## Summary

- A **digital signature** proves who sent a message and that it wasn't altered. It does _not_ keep the message secret.
- Signing uses the **private key**, and anyone can verify with the **public key**. It's RSA run in reverse.
- We sign the **hash** of a message, which is safe because hashes are collision resistant.
- **Certificates** are signed statements that tie a public key to a name, and the **chain of trust** ends at root certificates built into your device.
- In real code, use a library and a modern scheme like **Ed25519**.
