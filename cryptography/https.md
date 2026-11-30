---
slug: https
title: "How HTTPS Works"
author: Aaron Wolf
description: A walkthrough of a real HTTPS connection, showing where key exchange, signatures, certificates, hashes, and symmetric encryption each fit in.
sidebar_position: 8
license:
  type: CC BY-NC 4.0
  attribution_required: true
source:
  canonical_url: https://wolfcodes.dev
---

## What is HTTPS?

**HTTPS** is ordinary HTTP, the language browsers and web servers speak, sent through an encrypted connection called **TLS** (Transport Layer Security). The padlock in your browser's address bar means TLS is protecting the connection.

TLS provides three guarantees:

- **Confidentiality**: Nobody between you and the server can read the traffic
- **Integrity**: Nobody can change the traffic without being detected
- **Authentication**: You're really talking to the website you asked for, not an impostor

No single algorithm does all three. TLS combines nearly every idea in this section into one handshake. This page puts the pieces together.

## See it for yourself

You can inspect a real TLS connection from your terminal with `openssl`:

```bash
echo | openssl s_client -connect example.com:443 -servername example.com
```

The output is long. Here are the most interesting lines, trimmed down:

```text
Certificate chain
 0 s:CN=example.com
   i:CN=Cloudflare TLS Issuing ECC CA 3
   a:PKEY: EC, (prime256v1); sigalg: ecdsa-with-SHA256
 1 s:CN=Cloudflare TLS Issuing ECC CA 3
   i:CN=SSL.com TLS Transit ECC CA R2
 ...
Peer signature type: ecdsa_secp256r1_sha256
Negotiated TLS1.3 group: X25519MLKEM768
Verification: OK
Protocol: TLSv1.3
Cipher is TLS_AES_256_GCM_SHA384
```

Your output will look a little different depending on the site, your `openssl` version, and when you run it. Every line maps to something from this section:

| Line | What it means | Covered in |
|------|---------------|------------|
| `Certificate chain` | Who vouches for this server's key | [Digital Signatures](./digital-signatures.md) |
| `ecdsa_secp256r1_sha256` | The server proved its identity with an ECDSA signature on the P-256 curve | [Elliptic Curves](./elliptic-curves.md) |
| `X25519MLKEM768` | Key exchange: elliptic-curve Diffie-Hellman combined with post-quantum ML-KEM | [Diffie-Hellman](./dh.md), [Breaking RSA](./breaking-rsa.md) |
| `AES_256_GCM` | The symmetric cipher that encrypts the actual data | [Caesar Cipher and Enigma](./caesar-and-enigma.md) |
| `SHA384` | The hash used to derive keys and check the handshake | [Hashes](./hashes.md) |

## The TLS 1.3 handshake

Before any web page is sent, the browser (the **client**) and the server run a **handshake** to agree on keys and check identities. TLS 1.3, the current version, does this in a single round trip.

**What happens:**
1. **Client hello**: The browser sends a random number, the ciphers it supports, and a **key share**, its half of a fresh Diffie-Hellman exchange.
2. **Server hello**: The server picks a cipher and sends its own key share.
3. **Shared secret**: Both sides now compute the same secret, exactly like [Diffie-Hellman](./dh.md). From here on, everything is encrypted.
4. **Certificate**: The server sends its certificate chain.
5. **Certificate verify**: The server **signs** a hash of the whole conversation so far with its private key. This proves it owns the key in the certificate and that nobody tampered with the handshake.
6. **Finished**: Both sides send a final check value computed from the shared secret and the conversation. If anything was altered along the way, the values won't match.
7. **Application data**: The browser sends its HTTP request, encrypted with a fast symmetric cipher like AES.

Notice the split. Public-key cryptography (Diffie-Hellman, signatures) is slow, so it's only used for a moment at the start. The actual web page is encrypted with **symmetric** encryption, which is fast. It's the same kind of cipher as Caesar's and Enigma's, just vastly stronger. Public-key cryptography exists to solve the one problem symmetric ciphers never could: getting both sides the same key.

## Why use a fresh key every time?

Every connection generates brand-new Diffie-Hellman keys and throws them away afterward. These are called **ephemeral** keys.

Older versions of TLS also allowed **RSA key exchange**: the browser picked a secret, encrypted it with the server's long-term RSA public key, and sent it over. It worked, but it had a serious flaw. If the server's private key was ever stolen, even years later, an attacker who had recorded old traffic could decrypt _all of it_.

With ephemeral keys, stealing the server's private key lets an attacker impersonate the server in the future, but it can't unlock past conversations. This property is called **forward secrecy**. TLS 1.3 removed RSA key exchange entirely to make forward secrecy mandatory.

The server's long-term key still matters, but now it's used only for **signing**, to prove identity.

## The chain of trust

How does your browser know the certificate is legitimate? Look at the chain from the example above:

```text
example.com
  └── signed by: Cloudflare TLS Issuing ECC CA 3
        └── signed by: SSL.com TLS Transit ECC CA R2
              └── signed by: SSL.com TLS ECC Root CA 2022
```

**How it works:**
- Each certificate contains a public key and is signed by the one above it.
- Your browser checks each [signature](./digital-signatures.md) in turn.
- The chain has to end at a **root certificate** already in your operating system or browser's trust store. Roots are pre-installed, not downloaded.
- The browser also checks that the certificate hasn't expired and that it's actually for the domain you typed.

Certificate authorities (CAs) must verify that you control a domain before issuing a certificate for it. Since 2015, **Let's Encrypt** has issued these certificates for free with automated tools, which is a big reason most of the web now uses HTTPS.

Certificates are also getting shorter lifespans. The `example.com` certificate above is valid for about three months, and industry rules are phasing in even shorter limits over the next few years. A stolen or mis-issued certificate is useful for less time, and automation handles renewal.

## Inspecting TLS in Python

Python's built-in `ssl` module can show you the same information:

```python
import socket
import ssl

hostname = "example.com"
context = ssl.create_default_context()

with socket.create_connection((hostname, 443)) as sock:
    with context.wrap_socket(sock, server_hostname=hostname) as tls:
        print(tls.version())
        print(tls.cipher())

        cert = tls.getpeercert()
        print(dict(item[0] for item in cert["subject"]))
        print(dict(item[0] for item in cert["issuer"]))
        print(cert["notAfter"])
```

**Output:**

```text
TLSv1.3
('TLS_AES_256_GCM_SHA384', 'TLSv1.3', 256)
{'commonName': 'example.com'}
{'countryName': 'US', 'organizationName': 'SSL Corporation', 'commonName': 'Cloudflare TLS Issuing ECC CA 3'}
Feb 22 23:53:08 2027 GMT
```

**How it works:**
- `create_default_context()` turns on certificate checking and hostname checking. Always start from this.
- `wrap_socket()` runs the whole TLS handshake. If the certificate is invalid, it raises an error instead of connecting.
- `server_hostname` tells the server which site you want (many sites share one IP address) and tells Python which name the certificate must match.

:::tip
On macOS with Python installed from python.org, you may see `CERTIFICATE_VERIFY_FAILED: unable to get local issuer certificate`. That Python doesn't use the system's root certificates by default. Run the `Install Certificates.command` script in your Python folder in Applications, or pass `cafile=certifi.where()` from the `certifi` package to `create_default_context()`.

Don't "fix" it by turning off verification. That removes the authentication guarantee entirely.
:::

## Build a mini TLS

To see how the pieces fit, let's build a drastically simplified version of the TLS 1.3 handshake with the [`cryptography`](https://cryptography.io/) package. It uses X25519 for key exchange, Ed25519 for the server's signature, and AES-GCM for the data.

:::warning
This skips many things real TLS needs: certificates, cipher negotiation, replay protection, and a careful key schedule. It's for understanding, not for use. Use `ssl` or a real TLS library in practice.
:::

```python
import os

from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey
from cryptography.hazmat.primitives.asymmetric.x25519 import (
    X25519PrivateKey,
    X25519PublicKey,
)
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives.kdf.hkdf import HKDF


def to_bytes(public_key):
    return public_key.public_bytes(
        serialization.Encoding.Raw, serialization.PublicFormat.Raw
    )


def derive_key(shared_secret):
    """Turn the raw Diffie-Hellman output into a 256-bit AES key."""
    return HKDF(
        algorithm=hashes.SHA256(),
        length=32,
        salt=None,
        info=b"mini-tls traffic key",
    ).derive(shared_secret)
```

First, the server's long-term identity key. In real TLS, its public half would be inside the server's certificate:

```python
server_identity = Ed25519PrivateKey.generate()
server_identity_public = server_identity.public_key()  # the client trusts this
```

### Step 1: Client hello

```python
client_ephemeral = X25519PrivateKey.generate()
client_share = to_bytes(client_ephemeral.public_key())
```

### Step 2: Server hello, signed

The server makes its own ephemeral key and signs both key shares, so the client knows they came from the real server:

```python
server_ephemeral = X25519PrivateKey.generate()
server_share = to_bytes(server_ephemeral.public_key())

transcript = client_share + server_share
server_signature = server_identity.sign(transcript)
```

### Step 3: Client verifies the server

```python
server_identity_public.verify(server_signature, transcript)
print("Server authenticated")
```

If an attacker had swapped in their own key share, this would raise `InvalidSignature` and the client would hang up.

### Step 4: Both sides derive the same key

```python
client_key = derive_key(
    client_ephemeral.exchange(X25519PublicKey.from_public_bytes(server_share))
)
server_key = derive_key(
    server_ephemeral.exchange(X25519PublicKey.from_public_bytes(client_share))
)

print(client_key == server_key)  # True
```

### Step 5: Encrypted traffic

Now the client encrypts its request with AES-GCM, a symmetric cipher that also detects tampering:

```python
nonce = os.urandom(12)  # must never repeat with the same key
ciphertext = AESGCM(client_key).encrypt(nonce, b"GET / HTTP/1.1", None)

print(AESGCM(server_key).decrypt(nonce, ciphertext, None))  # b'GET / HTTP/1.1'
```

If anyone flips even one bit of the ciphertext in transit, `decrypt()` raises `InvalidTag` instead of returning corrupted data. That's the **integrity** guarantee.

**What happens overall:**
- **Diffie-Hellman** (X25519) gave both sides a shared secret without sending it.
- A **signature** (Ed25519) proved the server's identity and protected the handshake.
- A **hash-based key derivation** (HKDF with SHA-256) turned the secret into an encryption key.
- A **symmetric cipher** (AES-GCM) protected the actual data.

That's TLS in miniature.

## What HTTPS doesn't protect

HTTPS is essential, but it's easy to expect too much from the padlock:

- **It doesn't hide which site you visit.** Your internet provider can still see the server's IP address, and usually the domain name too, through DNS lookups and the hostname sent at the start of the handshake.
- **It doesn't make a site trustworthy.** The padlock only means you have a private connection to whoever controls that domain. Phishing sites can get certificates too. Always check the domain itself.
- **It only protects data in transit.** Once your data reaches the server, HTTPS has done its job. How the server stores it is a separate question (see [Hashes](./hashes.md) for how passwords _should_ be stored).

## Summary

- **HTTPS** is HTTP over **TLS**, which provides confidentiality, integrity, and authentication.
- The **handshake** uses ephemeral **Diffie-Hellman** (today usually X25519, increasingly combined with post-quantum ML-KEM) to agree on a key.
- The server proves its identity with a **digital signature**, backed by a **certificate chain** that ends at a root your device already trusts.
- The actual data is encrypted with a fast **symmetric cipher** like AES-GCM.
- **Ephemeral keys** provide forward secrecy: a stolen server key can't decrypt past traffic.
- Every idea in this section, from Caesar's shared key to post-quantum lattices, shows up in a single HTTPS connection.
