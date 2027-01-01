---
name: squillo
description: Pure-Blood Web Push library (package webpush) implementing RFC 8291 aes128gcm message encryption, RFC 8188 single-record framing, and RFC 8292 VAPID ES256 JWT signing with zero unsafe and zero FFI. Use when building encrypted browser push requests, verifying VAPID JWTs, classifying push service HTTP outcomes, or writing deterministic PushSender tests.
---

# squillo (`webpush`)

Pure-Blood, zero-`unsafe`, zero-FFI Web Push request builder depending only on Blood's official `tls` package.

## Install

```sh
blood pkg add github:tedin7/squillo@v0.1.1 --name webpush --caps Fs,Random
```

Add the transitive `tls` grant in `package.blood` (or `workspace.blood`):

```blood
grants: [
    Grant { via: ["webpush", "tls"], caps: [.Fs] }
]
```

Run `blood map --sig` to inspect exported signatures across `error.blood`, `vapid.blood`, `ece.blood`, and `protocol.blood`.

## Key API

- **VAPID (`vapid.blood`):** `VapidKey.from_private_bytes`, `VapidKey.from_private_b64url`, `public_b64url`, `extract_origin`, `sign_vapid_jwt`, `build_vapid_auth_header`, `verify_vapid_jwt`, `der_to_p1363`, `p1363_to_der`.
- **Encryption (`ece.blood`):** `encrypt_aes128gcm_deterministic`, `decrypt_aes128gcm`, `encrypt_payload` (max 3,992 plaintext bytes unpadded; `HEADER_LEN = 86`, `TAG_LEN = 16`, `DEFAULT_RECORD_SIZE = 4096`).
- **Protocol (`protocol.blood`):** `PushSubscription`, `PushUrgency`, `PushOptions`, `PushRequest`, `DeliveryOutcome`, `build_push_request`, `build_push_request_deterministic`, `classify_response`, `PushSender` (`FakeOk`, `FakeExpired`).

## Guardrails

- Blood's `std.crypto` and `tls` are pre-alpha and unaudited.
- Keep zero network I/O inside `webpush`.
- Verify with `blood check --all-errors && blood test --release && blood lint`.
