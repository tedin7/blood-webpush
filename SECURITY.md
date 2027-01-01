# Security Policy

## Pre-Alpha Cryptography Notice

> Blood's `std.crypto` and `tls` packages are early pre-alpha and unaudited. Evaluate this risk before deploying `squillo` in sensitive production environments.

## Reporting a Vulnerability

Please report cryptographic or protocol issues privately via GitHub Security Advisories (`https://github.com/tedin7/squillo/security/advisories/new`).

## Security & Capability Model

- Zero `unsafe`, zero FFI / C dependencies, zero network I/O inside `webpush`.
- `caps: [.Fs, .Random]` — `.Fs` is declared solely because Blood's official `tls` package declares `caps: [.Fs]`; `.Random` is used only in `encrypt_payload` / `build_push_request`.
- Strict unpadded base64url (`Base64.UrlNoPad`, `Base64Mode.Strict`) and strict lowercase `https://` origin validation in `extract_origin`.
