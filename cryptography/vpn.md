---
slug: vpn
title: "How VPNs Work"
author: Aaron Wolf
description: How VPNs tunnel network traffic through an encrypted connection, with a close look at WireGuard and mesh VPNs like Tailscale.
sidebar_position: 10
license:
  type: CC BY-NC 4.0
  attribution_required: true
source:
  canonical_url: https://wolfcodes.dev
---

## What is a VPN?

A **VPN** (virtual private network) creates an encrypted **tunnel** between your device and another network, so your device behaves as if it were plugged directly into that network.

Think of your home network. At home, your laptop can reach your file server at `192.168.1.20`. At a coffee shop, it can't, because that address only exists inside your home network. Connect to a VPN running at home, though, and `192.168.1.20` works again, as if you'd never left.

People use VPNs for two quite different reasons:

- **Remote access**: Reaching a private network from outside, such as a company network or your homelab. This is what VPNs were invented for.
- **Privacy**: Commercial VPN services route all your internet traffic through their servers, which hides it from the local network and your internet provider.

Both use the same technology. This page focuses on how it works and on **WireGuard**, the modern VPN protocol you're most likely to run yourself.

## Why this matters

[HTTPS](./https.md) and [SSH](./ssh.md) each protect **one application's** connection: your browser talking to a website, or your terminal talking to a server. A VPN works a level lower. It protects **all** the network traffic between your device and the other network, for every app, including ones with no encryption of their own.

That makes a VPN the safest way to reach a homelab from outside. Instead of exposing each service (your media server, your dashboards, SSH) to the whole internet, you expose a single VPN port. Everything else stays private and is reachable only by devices holding the right keys.

## Tunneling

The core idea of a VPN is **encapsulation**: putting one network packet inside another.

**What happens when you send a packet through a VPN:**
1. An app on your laptop sends a packet to `192.168.1.20`, a private address on your home network.
2. Your VPN software intercepts it before it reaches the real network.
3. It **encrypts the entire packet**, including the private destination address and the contents.
4. It wraps the encrypted packet inside a new, ordinary packet addressed to your home VPN server's public IP address.
5. The outer packet crosses the internet like any other.
6. The VPN server receives it, decrypts it, and sends the original packet out onto your home network.

Here's a simplified version in Python, using ChaCha20-Poly1305, the same cipher WireGuard uses. Real packets are binary, but text headers make it easier to see what's going on:

```python
import os

from cryptography.hazmat.primitives.ciphers.aead import ChaCha20Poly1305

# a key both ends of the tunnel already share
key = ChaCha20Poly1305.generate_key()

# the packet your app wants to send, to a private address
inner_packet = b"to=192.168.1.20 port=8096 | GET /movies HTTP/1.1"

# the VPN encrypts the whole thing...
nonce = os.urandom(12)
encrypted = ChaCha20Poly1305(key).encrypt(nonce, inner_packet, None)

# ...and wraps it in a packet addressed to the VPN server
outer_packet = b"to=203.0.113.7 port=51820 | " + encrypted
print(outer_packet[:40])
# b'to=203.0.113.7 port=51820 | \xb1\x15\xed\xe8...' (random bytes)
```

Someone watching the network sees the outer address, the server's public IP and the VPN port, followed by random-looking bytes. They can't see the real destination, the service, or the request.

On the other end, the VPN server unwraps it:

```python
header, payload = outer_packet.split(b" | ", 1)
print(ChaCha20Poly1305(key).decrypt(nonce, payload, None))
# b'to=192.168.1.20 port=8096 | GET /movies HTTP/1.1'
```

**Important:** A real VPN also has to agree on that shared key securely, prove each side's identity, and change keys regularly. That's what the handshake is for, and it's where WireGuard shines.

## What a VPN does and doesn't hide

**Hidden from the network you're on** (coffee shop Wi-Fi, your internet provider):
- Which sites and services you connect to
- The contents of all your traffic, even unencrypted traffic
- Your DNS lookups, if they also go through the tunnel

**Not hidden:**
- **That you're using a VPN.** Observers can see encrypted traffic going to the VPN server.
- **How much and when.** The size and timing of traffic are still visible.
- **Anything from the VPN server itself.** The tunnel ends there. From that point on, traffic travels normally.

That last point matters for commercial VPNs. A privacy VPN doesn't remove the need to trust someone. It **moves** that trust from your internet provider to the VPN company, which can now see everything your provider used to. For a homelab VPN, the server is your own machine, so you're trusting yourself.

## VPN protocols

| Protocol | First released | Notes |
|----------|----------------|-------|
| **IPsec** | 1990s | Built into most operating systems and routers. Powerful, but notoriously complex to configure. |
| **OpenVPN** | 2001 | Builds its tunnel on TLS, the same protocol as [HTTPS](./https.md). Flexible and widely supported, but a large codebase. |
| **WireGuard** | 2016 | Small, fast, and modern. Built into the Linux kernel since 2020. |

For a homelab today, WireGuard is the usual choice.

## WireGuard

WireGuard was created by security researcher Jason A. Donenfeld. Its defining idea is **simplicity**. The core is only a few thousand lines of code, small enough for one person to review, compared to the hundreds of thousands of lines in OpenVPN plus the TLS library it depends on. Less code means fewer places for bugs to hide.

### No negotiation

Most protocols, like TLS and [SSH](./ssh.md#the-ssh-handshake), start by **negotiating** which algorithms to use. That flexibility is also a weakness: attackers have repeatedly tricked connections into falling back to older, weaker options.

WireGuard has no negotiation at all. Every connection uses the same fixed set of algorithms:

| Job | Algorithm | Covered in |
|-----|-----------|------------|
| Key exchange | Curve25519 (X25519) | [Elliptic Curves](./elliptic-curves.md) |
| Encryption | ChaCha20-Poly1305 | [Caesar Cipher and Enigma](./caesar-and-enigma.md) (symmetric ciphers) |
| Hashing and key derivation | BLAKE2s, HKDF | [Hashes](./hashes.md) |

If one of these is ever broken, the plan is to release a new version of WireGuard, not to add options.

### Keys are just Curve25519 keys

A WireGuard identity is simply an X25519 key pair. With the WireGuard tools installed, you generate one like this:

```bash
wg genkey | tee private.key | wg pubkey > public.key
```

There's nothing WireGuard-specific about these keys. They're the same keys from the [Elliptic Curves](./elliptic-curves.md) page, written in base64. This Python produces keys in the same format:

```python
import base64

from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey

private_key = X25519PrivateKey.generate()

private_bytes = private_key.private_bytes(
    serialization.Encoding.Raw,
    serialization.PrivateFormat.Raw,
    serialization.NoEncryption(),
)
public_bytes = private_key.public_key().public_bytes(
    serialization.Encoding.Raw, serialization.PublicFormat.Raw
)

print(base64.b64encode(private_bytes).decode())  # keep this secret
print(base64.b64encode(public_bytes).decode())   # share this with peers
```

Each key is 32 bytes, which is 44 characters of base64.

:::warning
This is to show what WireGuard keys are. For real tunnels, generate keys with `wg genkey` or your VPN app.
:::

### Cryptokey routing

WireGuard has no usernames, passwords, or certificates. Each device, called a **peer**, is identified only by its public key. A config file lists the peers you trust and which addresses belong to each one.

Here's what a homelab server's config might look like (the keys are placeholders):

```ini
[Interface]
# this machine's private key and its address inside the VPN
PrivateKey = <server private key>
Address = 10.0.0.1/24
ListenPort = 51820

[Peer]
# your laptop
PublicKey = <laptop public key>
AllowedIPs = 10.0.0.2/32

[Peer]
# your phone
PublicKey = <phone public key>
AllowedIPs = 10.0.0.3/32
```

**How it works:**
- **Outgoing:** To send a packet to `10.0.0.2`, WireGuard finds the peer whose `AllowedIPs` contains that address (the laptop) and encrypts it to the laptop's public key.
- **Incoming:** When a packet arrives, WireGuard decrypts it, sees which peer's key it came from, and checks that the inner packet's address is in that peer's `AllowedIPs`. If not, the packet is dropped.

WireGuard calls this **cryptokey routing**. A packet that claims to come from `10.0.0.2` is accepted only if it was encrypted by the laptop's key. Being able to decrypt a packet proves who sent it.

This is the same trust model as SSH's `authorized_keys`: you decide directly which public keys are allowed in.

### The handshake

WireGuard's handshake is built on the **Noise protocol framework** (also used by WhatsApp and the Lightning Network) and takes a single round trip.

Peers combine several Diffie-Hellman exchanges: between their long-term keys, and between fresh ephemeral keys. This proves both identities and agrees on session keys in one step, without any signatures. Two more design choices stand out:

- **Fresh keys every two minutes.** WireGuard runs a new handshake roughly every two minutes, so a stolen key only exposes a small window of traffic. This gives it strong **forward secrecy**.
- **Silence to strangers.** WireGuard doesn't respond at all to packets that aren't from a known peer. To a port scanner, a WireGuard server looks like nothing is there.

:::note
WireGuard's key exchange uses Curve25519, so like everything else built on elliptic curves, it's vulnerable to a future quantum computer (see [Breaking RSA](./breaking-rsa.md)). WireGuard has an optional **pre-shared key** setting that mixes an extra shared secret into every handshake. Because that part is symmetric, it isn't broken by Shor's algorithm, so it adds a layer of post-quantum protection.
:::

## Mesh VPNs

A traditional VPN is shaped like a **hub**: every device connects to one central server. That works, but setting it up for a homelab means opening a port on your router, possibly dealing with a changing home IP address, and copying public keys between devices by hand.

**Mesh VPNs** like **Tailscale**, **Headscale** (an open-source alternative to Tailscale's server), and **NetBird** automate those chores on top of WireGuard:

- **Key distribution**: Each device generates its own WireGuard key pair. A **coordination server** shares the _public_ keys between your devices. Private keys never leave the device.
- **Direct connections**: Devices connect straight to each other instead of through a hub, even when both are behind home routers. The coordination server helps them find each other.
- **Relays as a fallback**: When a direct connection is impossible, traffic goes through a relay server. It's still WireGuard-encrypted end to end, so the relay can't read it.
- **No open ports**: Your homelab doesn't need any port forwarding at all.

### The trade-off

The coordination server decides **which public keys your devices trust**. It never sees your traffic, but a compromised or malicious coordination server could add its own key to your network. Tailscale offers a feature called Tailnet Lock to require your own devices to approve new keys, and Headscale lets you run the coordination server yourself.

**Rule of thumb:** a hosted mesh VPN is the easiest way to reach a homelab safely. Running WireGuard (or Headscale) yourself is more work, but nobody else is involved in deciding what your network trusts.

## Summary

- A **VPN** encrypts and **encapsulates** network packets so a remote device acts as if it's on a private network.
- It protects **all** traffic between your device and the VPN server, for every app, but the VPN server itself can see everything that leaves the tunnel.
- **WireGuard** is the modern default: small, fast, and built on Curve25519, ChaCha20-Poly1305, and BLAKE2s, with **no algorithm negotiation**.
- WireGuard identities are just **X25519 public keys**, and **cryptokey routing** ties each peer's key to the addresses it's allowed to use.
- **Mesh VPNs** like Tailscale automate WireGuard key distribution and connections, at the cost of trusting a coordination server.
- For a homelab, a VPN lets you expose **one** carefully protected entry point instead of many services.
