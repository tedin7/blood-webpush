# Roadmap — `blood-webpush`

## What it does today (`v0.1.1`)

`blood-webpush` (package `webpush`) is a zero-`unsafe`, zero-FFI pure-Blood Web Push request-builder library depending only on Blood's official `tls` package:

- **VAPID authentication — RFC 8292 (`vapid.blood`):** `VapidKey` parsing/export (`Base64.UrlNoPad`, strict), deterministic RFC 6979 `ES256` signing (`sign_vapid_jwt`), `build_vapid_auth_header`, `verify_vapid_jwt`, DER ↔ IEEE P1363 conversion, and strict lowercase `https://` `extract_origin` normalization.
- **Message encryption — RFC 8291 / RFC 8188 (`ece.blood`):** Single-record `aes128gcm` encryption/decryption (`encrypt_aes128gcm_deterministic`, `decrypt_aes128gcm`, `encrypt_payload` using `std.sys.Random`). Supports up to 3,992 plaintext bytes unpadded (`DEFAULT_RECORD_SIZE = 4096`, `MAX_RECORD_PLAINTEXT_LEN = 3993`, `MIN_RECORD_SIZE = 18`).
- **Protocol & testable service (`protocol.blood`):** `PushSubscription`, `PushUrgency`, `PushOptions`, `PushRequest`, `DeliveryOutcome`, `build_push_request` / `build_push_request_deterministic`, `classify_response`, and `PushSender` service with `FakeOk` and `FakeExpired` layers.
- **Verification:** Byte-for-byte RFC 8291 Appendix A test vector, Node.js `crypto` cross-interop verification (documented in `README.md`), and `9` native Blood tests passing under Blood `0.0.28` (`check`, `lint`, `test`).

> Note: Blood's `std.crypto` and `tls` are pre-alpha and unaudited.

## How we're expanding it

### Near-term

- **`VapidKey` generation helper:** Add a `VapidKey.generate()` helper using `std.sys.Random` (and deterministic seed test coverage) so apps can generate VAPID keypairs in pure Blood.
- **Subscription validation helper:** Add a dedicated `validate_subscription(sub)` helper checking endpoint origin rules, decoded `p256dh` length (65-byte uncompressed P-256 point), and `auth` length (16 bytes) with clear `WebPushError` variants before signing.
- **Richer `Retry-After` parsing & outcome classification:** Parse numeric-second `Retry-After` values cleanly alongside raw header strings in `classify_response` and document `404`/`410`/`413`/`429`/`5xx` edge cases.

### Medium-term

- **Multi-record RFC 8188 streaming option:** Support custom smaller `record_size` multi-record framing if consumers ever need encrypted HTTP payloads beyond a single 4 KiB record.
- **Optional HTTP sender adapter example:** Document a minimal example wiring `PushRequest` to Blood's `http` client in an application package without adding network `.Net` caps to `webpush`.
- **Negative/fuzz test matrix:** Expand `webpush_tests.blood` with malformed DER signatures, non-canonical base64url padding, truncated `aes128gcm` headers, bad auth tags, and expired/wrong-audience JWTs.

### Longer-term

- **Crypto audit tracking:** Track upstream `anomalyco/blood` `std.crypto` and `tls` audits and revisit capability requirements if `tls` drops transitive `.Fs` for pure ECDSA/ECDH primitives.
- **Key rotation helper:** Add guidance/helpers for dual-key VAPID rotation workflows and `exp_unix` clock-skew bounds checks (RFC 8292 24-hour maximum).
