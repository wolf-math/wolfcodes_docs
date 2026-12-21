---
slug: ssh
title: "How SSH Works"
author: Aaron Wolf
description: How SSH sets up a secure connection, verifies servers with host keys, and logs you in with key pairs, and how it compares to HTTPS.
sidebar_position: 9
license:
  type: CC BY-NC 4.0
  attribution_required: true
source:
  canonical_url: https://wolfcodes.dev
---

## What is SSH?

**SSH** (Secure Shell) is a protocol for securely logging in to and controlling another computer over a network. When you run:

```bash
ssh alice@192.168.1.20
```

you get a terminal on that machine, and everything you type and everything it prints travels through an encrypted connection.

SSH is used for much more than terminals:

- **Remote administration**: Managing servers, Raspberry Pis, and homelab machines
- **Git**: `git@github.com:...` remotes push and pull over SSH
- **File transfer**: `scp` and `sftp` copy files through an SSH connection
- **Port forwarding**: Reaching a service on a remote network through an SSH tunnel

## Why SSH exists

In 1995, a password-sniffing attack hit the network at Helsinki University of Technology. At the time, people logged in to remote machines with tools like `telnet` and `rlogin`, which sent everything, **passwords included**, as plain text. Anyone on the network could read them.

Tatu Ylönen, a researcher there, wrote SSH in response. It spread quickly, and today OpenSSH is installed on almost every Linux and macOS machine. It's the standard way to manage servers.

SSH solves the same three problems as [HTTPS](./https.md):

- **Confidentiality**: Nobody on the network can read the session
- **Integrity**: Nobody can alter commands or output in transit
- **Authentication**: You're connected to the right server, _and_ the server knows it's really you

That last point is where SSH differs most from HTTPS. Websites rarely check who _you_ are with cryptography, but SSH almost always does.

## See it for yourself

Add `-v` (verbose) to any `ssh` command to watch the handshake. You can try it against GitHub, even without an account. If you don't have an SSH key registered with GitHub, the login step is refused, but the key exchange happens first either way:

```bash
ssh -v git@github.com
```

The interesting lines, trimmed:

```text
debug1: Remote protocol version 2.0
debug1: kex: algorithm: mlkem768x25519-sha256
debug1: kex: host key algorithm: ssh-ed25519
debug1: kex: server->client cipher: chacha20-poly1305@openssh.com
debug1: kex: client->server cipher: chacha20-poly1305@openssh.com
debug1: Server host key: ssh-ed25519 SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU
debug1: Authentications that can continue: publickey
```

Your output depends on your OpenSSH version. Older versions show `curve25519-sha256` or `sntrup761x25519-sha512` instead of `mlkem768x25519-sha256`.

| Line | What it means | Covered in |
|------|---------------|------------|
| `mlkem768x25519-sha256` | Key exchange: X25519 Diffie-Hellman combined with post-quantum ML-KEM | [Elliptic Curves](./elliptic-curves.md), [Breaking RSA](./breaking-rsa.md) |
| `ssh-ed25519` | The server proves its identity with an Ed25519 signature | [Digital Signatures](./digital-signatures.md) |
| `chacha20-poly1305` | The symmetric cipher that encrypts the session | [Caesar Cipher and Enigma](./caesar-and-enigma.md) |
| `SHA256:+DiY3...` | A hash of the server's public key, called its **fingerprint** | [Hashes](./hashes.md) |
| `publickey` | GitHub only accepts key-based logins | This page, below |

If the key exchange looks familiar, it should. It's the same hybrid post-quantum design that browsers use for HTTPS. OpenSSH made it the default in version 10.0, in 2025.

## The SSH handshake

**What happens when you connect:**
1. **Version exchange**: Client and server announce which SSH version they speak.
2. **Algorithm negotiation**: Each side lists the key exchange methods, ciphers, and key types it supports, and they pick the best ones they share.
3. **Key exchange**: They run an ephemeral [Diffie-Hellman](./dh.md) exchange to create a shared secret. Both sides also compute a hash of the whole handshake, called the **session identifier**.
4. **Server authentication**: The server **signs** the session identifier with its long-term **host key**. The client checks that signature.
5. **Encryption starts**: Both sides derive symmetric keys from the shared secret. Everything from here on is encrypted.
6. **User authentication**: Now, inside the encrypted connection, you prove who you are with a key or a password.
7. **Session**: You get a shell (or a file transfer, or a tunnel).

Steps 3 through 5 work almost exactly like the [TLS 1.3 handshake](./https.md). The big differences are in how each side proves its identity.

## Verifying the server: host keys

Every SSH server has a long-term key pair called its **host key**, usually created automatically when OpenSSH is installed. During the handshake, the server signs the session with it. That proves the server holds the private key, but it raises the same question we hit with [digital signatures](./digital-signatures.md): **how do you know the key belongs to the right server?**

HTTPS answers that with certificate authorities. SSH, by default, uses a simpler approach called **trust on first use**.

### The first connection

The first time you connect to a new server, you'll see something like:

```text
The authenticity of host '192.168.1.20 (192.168.1.20)' can't be established.
ED25519 key fingerprint is SHA256:Xk3v9...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

SSH is saying: "I've never seen this server before, so I can't vouch for it. Does this fingerprint look right?"

If you answer `yes`, SSH saves the server's public key in `~/.ssh/known_hosts`. On every later connection, it checks that the server presents the _same_ key.

**Rule of thumb:** for a machine on your own network, you can check the fingerprint on the server itself:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

For services like GitHub, compare against the fingerprints they publish in their documentation.

### What a fingerprint is

A fingerprint is just a [hash](./hashes.md) of the server's public key, short enough for a person to compare. Here's GitHub's entry as it would appear in `known_hosts`, and how SSH calculates the fingerprint:

```python
import base64
import hashlib

known_hosts_line = "github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl"

host, key_type, key_base64 = known_hosts_line.split()
key_blob = base64.b64decode(key_base64)

digest = hashlib.sha256(key_blob).digest()
fingerprint = base64.b64encode(digest).decode().rstrip("=")

print(f"SHA256:{fingerprint}")
# SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU
```

That matches the line from `ssh -v` above, and the fingerprint GitHub publishes.

**How it works:**
- The long string in `known_hosts` is the public key, base64-encoded.
- Decoded, it's 51 bytes: the label `ssh-ed25519` plus the 32-byte Ed25519 public key, each with a length in front.
- SHA-256 turns it into a 32-byte digest, which is base64-encoded (without the `=` padding) to make the fingerprint.

### When the key changes

If a server ever presents a _different_ host key, SSH refuses to connect:

```text
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
```

This could mean someone is intercepting the connection and pretending to be the server. That's a **man-in-the-middle attack**.

In a homelab, it usually has an innocent explanation: you reinstalled the OS, which generated a new host key, or your router gave the old IP address to a different machine. Once you're sure that's what happened, remove the old entry:

```bash
ssh-keygen -R 192.168.1.20
```

:::warning
Don't make this warning go away by deleting `known_hosts` or turning off host key checking. That removes the only protection SSH has against an impostor server. Remove just the one entry you've confirmed.
:::

## Proving who you are

Once the connection is encrypted, the server needs to know who you are. There are two common ways.

### Passwords

You type your account password, and it's sent to the server through the encrypted connection. That's far better than `telnet`, but it has weaknesses:

- **The server sees your password.** If the server is compromised or is an impostor, it can capture it.
- **Passwords can be guessed.** Any SSH server on the internet gets a constant stream of automated login attempts.
- **Passwords get reused.** One leaked password can unlock many machines.

### Key pairs

The better option is a **key pair**. You create one on your own computer:

```bash
ssh-keygen -t ed25519
```

This creates two files:

- `~/.ssh/id_ed25519`: your **private key**. It never leaves your computer.
- `~/.ssh/id_ed25519.pub`: your **public key**. You can safely give it to anyone.

You install the public key on the server by adding it to `~/.ssh/authorized_keys`. Each line in that file is one key that's allowed to log in to that account.

**What happens when you log in with a key:**
1. You tell the server which public key you want to use.
2. The server checks that key is in `authorized_keys`.
3. Your SSH client **signs** the session identifier (plus your username) with your private key.
4. The server verifies the signature with the public key from `authorized_keys`.
5. If it's valid, you're in.

Here's that flow in Python with the [`cryptography`](https://cryptography.io/) package:

```python
import os

from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

# on your computer: ssh-keygen
your_key = Ed25519PrivateKey.generate()

# the line you'd add to the server's ~/.ssh/authorized_keys
authorized_keys_line = your_key.public_key().public_bytes(
    serialization.Encoding.OpenSSH, serialization.PublicFormat.OpenSSH
).decode()
print(authorized_keys_line)  # ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA...

# during login: a fresh session identifier from the key exchange
session_id = os.urandom(32)

# your computer signs it
signature = your_key.sign(session_id + b"alice")

# the server verifies it against authorized_keys
trusted_key = serialization.load_ssh_public_key(authorized_keys_line.encode())
trusted_key.verify(signature, session_id + b"alice")
print("Login accepted")
```

Real SSH signs a slightly more structured message, but the idea is the same.

**Why this is better than a password:**
- **Your secret never leaves your computer.** The server only ever sees a signature.
- **Signatures can't be reused.** Each one covers a session identifier that's different for every connection, so an attacker who records your login can't replay it.
- **An impostor server gets nothing useful.** Even if you log in to a fake server, all it gets is a signature that only works for that one fake session.
- **Keys can't be guessed.** An Ed25519 private key is a random 256-bit number.

### Protecting the private key

Your private key is now the thing that gets you in, so protect it:

- **Use a passphrase.** `ssh-keygen` asks for one. It encrypts the private key file, so a stolen laptop or a leaked backup doesn't hand over your key.
- **Use `ssh-agent`.** It holds your unlocked key in memory, so you type the passphrase once per session instead of on every connection.
- **Never copy the private key to other machines.** Make a separate key on each computer you connect _from_. If one is lost, you remove just that key from `authorized_keys`.

## SSH vs HTTPS

Both protocols use the same building blocks, but they make different choices about trust:

| | HTTPS (TLS) | SSH |
|-|-------------|-----|
| Key exchange | Ephemeral (EC)DH, post-quantum hybrid | Ephemeral (EC)DH, post-quantum hybrid |
| Data encryption | AES-GCM or ChaCha20-Poly1305 | ChaCha20-Poly1305 or AES-GCM |
| Server proves identity with | A certificate signed by a certificate authority | A host key you accepted on first use |
| Client proves identity with | Usually nothing (you log in to the website afterward) | A key pair or password, built into the protocol |
| Who decides what to trust | Your browser's built-in root certificates | You, in `known_hosts` and `authorized_keys` |

HTTPS is designed for strangers: millions of people visiting sites they've never seen before, so trust has to come from certificate authorities. SSH is designed for people who manage their own machines, so it lets you decide directly which keys to trust.

:::note
SSH also supports certificates. An organization can run its own SSH certificate authority so that people don't have to accept each server's key by hand. It's common in large companies, but `known_hosts` and `authorized_keys` are all you need for a homelab.
:::

## Summary

- **SSH** gives you an encrypted, authenticated connection to another machine. It replaced tools that sent passwords in plain text.
- The handshake uses ephemeral **Diffie-Hellman** (now often a post-quantum hybrid) to agree on keys, then a fast **symmetric cipher** to encrypt the session.
- Servers prove their identity with a **host key**. SSH trusts a key the first time you accept it and warns loudly if it ever changes.
- A **fingerprint** is a hash of a public key, short enough for people to compare.
- **Key-pair logins** are much safer than passwords: the server only ever sees a signature, and it's tied to one session.
- Protect your private key with a **passphrase**, and make a separate key for each computer you connect from.
