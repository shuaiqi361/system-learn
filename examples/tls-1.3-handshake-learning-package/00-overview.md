# TLS 1.3 handshake — overview

> *Illustrative example: this single overview file demonstrates the structure that `00-overview.md` takes for every package. The other 8 files (`01-prerequisites.md` through `08-extended-topics.md`) are written by the skill at runtime.*

## What is this?

TLS 1.3 (RFC 8446, August 2018) is the current TLS protocol version. The "handshake" is the part of the protocol that runs at connection setup, before any application data flows: it negotiates a cipher suite, authenticates the server (and optionally the client), establishes a shared secret, and derives the symmetric keys that protect the rest of the connection. Compared to TLS 1.2, the handshake is **simplified, faster, and encrypts more** — it's a 1-RTT handshake (one round-trip) by default, with an opt-in 0-RTT path for resumption, and everything after `ServerHello` is encrypted under a derived handshake key (the certificate is no longer in the clear).

Synonyms / adjacent terms: HKDF key schedule, ECDHE key agreement, AEAD record protection, post-quantum hybrid handshake (an extension of this protocol — different topic).

It is **not**: HTTPS as a whole (HTTPS = HTTP over TLS — TLS is the transport-security layer; HTTP is what runs on top). Not VPN (IPsec / WireGuard are different protocols entirely). Not Kerberos.

## Why it matters / where it's used

- **Every HTTPS connection on the modern web** uses TLS 1.3 by default in current browsers (Chrome, Firefox, Safari) and current server software (nginx, OpenSSL ≥1.1.1, BoringSSL, Go `crypto/tls`).
- **QUIC's cryptographic handshake is TLS 1.3** — QUIC reuses the TLS 1.3 key schedule and message types but layers them over UDP with its own framing.
- **OpenSSH is moving to TLS 1.3-style key derivation** for its post-quantum migration; the design conversation borrows heavily from TLS 1.3's architecture.
- **HTTP/3** runs over QUIC, which means in production TLS 1.3 is the cryptographic layer of HTTP/3 traffic.

## Interview relevance

Comes up in **security engineering**, **systems / network engineering**, **infra / SRE**, and **backend** interviews. Common question shapes:

- "Walk me through the TLS 1.3 handshake from `ClientHello` to `Finished`." — implementation-internals depth.
- "Why is TLS 1.3 1-RTT when TLS 1.2 was 2-RTT?" — protocol design depth.
- "What's 0-RTT and why is it dangerous?" — security-tradeoffs depth.
- "How does HKDF derive the traffic keys?" — cryptographic-primitive depth.
- Combined with cert validation, key rotation, post-quantum migration topics for senior roles.

Depth target: a staff-security-engineer should read your answer and feel you've actually shipped a TLS implementation or done serious security review on one — not just read the RFC abstract.

## The Pareto map — what to prioritize

**Vital (study cold)** — the 20% that comes up constantly:

- **The handshake message sequence** — `ClientHello → ServerHello + EncryptedExtensions + Certificate + CertificateVerify + Finished → Finished`. You should be able to draw this from memory and explain why each message exists.
- **The HKDF key schedule** — how `Early Secret`, `Handshake Secret`, `Master Secret` derive from PSK (or zero) and the ECDHE shared secret, and how each derives the per-direction traffic secrets via `HKDF-Expand-Label`. Interviewers love this because it tests both protocol *and* cryptographic-primitive understanding in one question.
- **Why everything after `ServerHello` is encrypted** — including the certificate. This is *the* design change from TLS 1.2 and motivates a lot of follow-ups (middlebox compatibility, ECH).
- **0-RTT semantics and replay risk** — the early-data key, why 0-RTT is replayable, why apps must opt in only for idempotent operations.

**Important (know when to use)**:

- **Resumption with PSK + ticket** — `NewSessionTicket`, `pre_shared_key` extension, the binders.
- **`KeyUpdate`** — rotating traffic keys mid-connection without full renegotiation.
- **Downgrade protection** — the sentinel bytes in `ServerHello.random` that prevent forced downgrade to TLS 1.2.
- **Cipher suite simplification** — only AEAD-with-PRF combos remain; RC4, CBC, MD5, SHA-1 are gone.

**Niche / advanced**:

- **Encrypted Client Hello (ECH, RFC 9460)** — encrypts the SNI. Important for privacy roadmap; not yet universal.
- **Post-quantum hybrid handshakes** — the `kyber768nistp256` style key share extensions; how the handshake composes a classical and a PQ KEM.
- **Exporter keys** — application-defined key material derived from the handshake, used by protocols like EAP-TLS and DTLS-SRTP.

**Deprecated / avoid**:

- **TLS 1.2-and-earlier mental model** — stop thinking in terms of "the cipher-suite string" (`TLS_RSA_WITH_AES_256_GCM_SHA384`). TLS 1.3 separates key exchange (ECDHE), signature (`signature_algorithms`), and AEAD (cipher suite proper). Mixing them is a TLS 1.2-ism.
- **Renegotiation** — TLS 1.3 has no renegotiation. Implementations sometimes still expose it for backward compatibility, but new code shouldn't use it. Use `KeyUpdate` instead.
- **Static RSA key transport** — gone. Only ECDHE / DHE for forward secrecy. If your mental model still has a "RSA key exchange" path in TLS 1.3, update it.

## How this package is organized

- **`01-prerequisites.md`** — what to know first: HKDF, AEAD construction, ECDHE, X.509 cert basics.
- **`02-fundamentals.md`** — the protocol concepts, handshake message anatomy, key schedule.
- **`03-internals.md`** — how OpenSSL, BoringSSL, and Go's `crypto/tls` actually drive the handshake state machine. Real file paths and function names.
- **`04-practical-issues.md`** — middlebox brokenness, 0-RTT replay handling, certificate transparency, post-quantum migration friction.
- **`05-code-examples.md`** — minimal handshake driver in C and Go; HKDF derivation by hand; record-layer framing.
- **`06-interview-questions.md`** — exactly 10 questions across difficulty + types.
- **`07-pitfalls-and-red-flags.md`** — TLS 1.2 mental models that don't apply, common 0-RTT bugs, MAC-then-encrypt confusion.
- **`08-extended-topics.md`** — DTLS 1.3, ECH, post-quantum migration, QUIC reuse, certificate transparency.

## Suggested reading order

- **30 minutes**: `00 → 02 → 07`. Gets you the protocol shape + the key schedule + the common landmines.
- **2 hours**: all 9. Read in order, but spend extra time on `03-internals.md` and `06-interview-questions.md`.
- **Deep prep for staff-level**: read `03` against an open OpenSSL or Go source tree and trace the actual functions.

## Notes on this example

The other 8 files are produced by the skill at runtime when you run `/system-learn tls 1.3 handshake`. The Pareto map above is the kind of thing the skill confirms with you *before* writing — so if your interview target is, say, a smartcard / IoT shop where 0-RTT is irrelevant but post-quantum hybrid is critical, you'd reshape priorities accordingly and the skill would weight all subsequent files toward your map.
