<p align="center">
  <a href="https://tedin7.github.io/squillo/">
    <img src="site/headline.png" alt="squillo — Pure-Blood Encrypted Web Push" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/squillo/"><strong>Live RFC 8291 Inspector</strong></a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="skills/squillo/SKILL.md">Agent Skill</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/squillo/actions/workflows/ci.yml"><img src="https://github.com/tedin7/squillo/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://bloodpkg.org/pkg/tedin7/squillo/"><img src="https://bloodpkg.org/badge/tedin7/squillo.svg" alt="BloodPkg"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/squillo/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="squillo live demo preview">
    </picture>
  </a>
</p>

Pure-Blood Web Push library (`webpush`) implementing **RFC 8291** (`aes128gcm` message encryption), **RFC 8188** single-record framing, and **RFC 8292** (VAPID `ES256` JWT authentication).

- Zero `unsafe`, zero FFI / C dependencies, pure request-builder (no network I/O inside the library)
- Deterministic RFC 6979 ES256 signatures via Blood's official `tls` package
- Deterministic encryption/request functions for pure unit tests, plus `std.sys.Random` convenience wrappers

> **Warning:** Blood's cryptography (`std.crypto` and `tls`) is early pre-alpha and unaudited. Treat this library accordingly before using it in sensitive production environments.

Independent project, not part of Blood. Written with AI assistance.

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

## You need &nbsp;|&nbsp; You write

| You need | You write |
|---|---|
| Parse VAPID P-256 private key | `let vapid = webpush.VapidKey.from_private_b64url(b64)?` |
| Sign RFC 8292 VAPID header | `webpush.build_vapid_auth_header(vapid, endpoint, "mailto:ops@example.com", exp)?` |
| Encrypt `aes128gcm` payload | `webpush.encrypt_payload(bytes, p256dh_b64, auth_b64)?` |
| Build full HTTP `PushRequest` | `let req = webpush.build_push_request(sub, bytes, vapid, subject, exp, opts)?` |
| Classify push HTTP response | `webpush.classify_response(status_code, retry_after, body)` |
| Pure deterministic test call | `webpush.build_push_request_deterministic(...)` |

## Agent Skill

```sh
npx skills add tedin7/squillo
```

## Help build it

> Clone `tedin7/squillo`, read `JOIN.md`, `AGENTS.md`, and `skills/squillo/SKILL.md`, pick an open issue from `https://github.com/tedin7/squillo/issues`, keep zero network I/O in `webpush`, and verify with `blood check --all-errors && blood test --release && blood lint`.

---

## Capabilities and Grants

- `webpush` itself performs **no filesystem or network I/O**.
- Declares `caps: [.Fs, .Random]`: `.Fs` solely for Blood's official `tls` package ceiling; `.Random` solely for `encrypt_payload` and `build_push_request`.

## Quickstart

```blood
let vapid = webpush.VapidKey.from_private_b64url(vapid_priv_b64)?
let sub = webpush.PushSubscription {
    endpoint: "https://push.example.net/v1/send/abc",
    p256dh: user_p256dh_b64url,
    auth: user_auth_b64url,
}
let req = webpush.build_push_request(
    sub,
    std.bytes.of_str("{\"title\":\"Hello\"}"),
    vapid,
    "mailto:ops@example.com",
    exp_unix,
    webpush.PushOptions.default(),
)?
// Send HTTP POST to req.url with req.authorization, req.content_encoding ("aes128gcm"),
// req.content_type ("application/octet-stream"), req.ttl, req.urgency, req.topic, req.body.
let outcome = webpush.classify_response(status_code, retry_after_header, response_body)
```

## Public API

- **Errors (`error.blood`):** `WebPushError`, `error_message`
- **VAPID — RFC 8292 (`vapid.blood`):** `VapidKey`, `from_private_bytes`, `from_private_b64url`, `public_b64url`, `extract_origin`, `der_to_p1363`, `p1363_to_der`, `sign_vapid_jwt`, `build_vapid_auth_header`, `verify_vapid_jwt`
- **Encryption — RFC 8291 / RFC 8188 (`ece.blood`):** `DEFAULT_RECORD_SIZE = 4096`, `HEADER_LEN = 86`, `TAG_LEN = 16`, `MAX_RECORD_PLAINTEXT_LEN = 3993`, `MIN_RECORD_SIZE = 18`, `encrypt_aes128gcm_deterministic`, `decrypt_aes128gcm`, `encrypt_payload`
- **Protocol & Testing (`protocol.blood`):** `PushSubscription`, `PushUrgency`, `PushOptions`, `PushRequest`, `DeliveryOutcome`, `build_push_request_deterministic`, `build_push_request`, `classify_response`, `PushSender` (`FakeOk`, `FakeExpired`)

## Limits & Verification

- Single-record `aes128gcm` only (up to 3,992 plaintext bytes unpadded); strict unpadded base64url; legacy `aesgcm` not implemented.
- Exact byte-for-byte **RFC 8291 Section 5 / Appendix A** vector + Node.js `crypto` cross-interop verification.

```sh
blood check --all-errors
blood test --release
blood lint
```

## License

MIT — see [LICENSE](LICENSE).
