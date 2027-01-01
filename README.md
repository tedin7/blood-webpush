# blood-webpush

[![CI](https://github.com/tedin7/blood-webpush/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/blood-webpush/actions/workflows/ci.yml)
[![BloodPkg](https://bloodpkg.org/badge/tedin7/blood-webpush.svg)](https://bloodpkg.org/pkg/tedin7/blood-webpush/)

[Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

Pure-Blood Web Push library implementing **RFC 8291** (`aes128gcm` message encryption), **RFC 8188** single-record framing, and **RFC 8292** (VAPID `ES256` JWT authentication).

- Zero `unsafe`
- Zero FFI / C dependencies
- Pure request-builder design (no network I/O inside the library; callers send `PushRequest` using their own HTTP client or mock with `PushSender`)
- Deterministic RFC 6979 ES256 signatures via Blood's official `tls` package
- Deterministic encryption/request functions for pure unit tests, plus `std.sys.Random` convenience wrappers

> **Warning:** Blood's cryptography (`std.crypto` and `tls`) is early pre-alpha and unaudited. Treat this library accordingly before using it in sensitive production environments.

Independent project, not part of Blood. Written with AI assistance.

## Install

Because the repository name contains a hyphen, pass `--name webpush` when adding via `blood pkg add`. Add the transitive `tls` grant in `package.blood` (or `workspace.blood`):

```blood
deps: [
    Dep {
        name: "webpush"
        source: .Git { url: "https://github.com/tedin7/blood-webpush.git", tag: "v0.1.1" }
        caps: [.Fs, .Random]
    }
]
grants: [
    Grant { via: ["webpush", "tls"], caps: [.Fs] }
]
```

Then run `blood pkg lock`.

Equivalently, run:

```sh
blood pkg add github:tedin7/blood-webpush@v0.1.1 --name webpush --caps Fs,Random
```

(If the `Grant` above is not yet in `package.blood`, `blood pkg add` prints the exact line to add and exits without modifying the manifest.)

## Capabilities and Grants

- `webpush` itself performs **no filesystem or network I/O**.
- It declares `caps: [.Fs, .Random]`:
  - `.Fs` solely because Blood's official `tls` package declares `caps: [.Fs]`, and Blood requires a package's `caps` ceiling to cover its dependencies.
  - `.Random` solely for the `std.sys.Random` convenience wrappers `encrypt_payload` and `build_push_request` (which consumers grant via `Dep { caps: [.Fs, .Random] }`).
- In tests you can provide `std.sys.Random.Fixed` or call the deterministic variants (`encrypt_aes128gcm_deterministic`, `build_push_request_deterministic`).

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
// Send HTTP POST to req.url with headers:
//   Authorization: req.authorization
//   Content-Encoding: req.content_encoding  ("aes128gcm")
//   Content-Type: req.content_type          ("application/octet-stream")
//   TTL: req.ttl
//   Urgency: req.urgency
//   Topic: req.topic (when Some)
//   Body: req.body

let outcome = webpush.classify_response(status_code, retry_after_header, response_body)
```

## Public API

### Errors (`error.blood`)
- `pub enum WebPushError`: `InvalidInput(str)`, `InvalidKey(str)`, `PayloadTooLarge(str)`, `InvalidEncoding(str)`, `InvalidPayload(str)`, `VerificationFailed(str)`, `CryptoError(str)`
- `pub fn error_message(err: WebPushError) -> str`

### VAPID — RFC 8292 (`vapid.blood`)
- `pub struct VapidKey { pub private_key: [u8; 32], pub public_key: [u8; 65] }`
- `pub fn VapidKey.from_private_bytes(d: [u8; 32]) -> VapidKey fails { WebPushError }`
- `pub fn VapidKey.from_private_b64url(priv_b64: str) -> VapidKey fails { WebPushError }`
- `pub fn VapidKey.public_b64url(k: VapidKey) -> str`
- `pub fn extract_origin(endpoint: str) -> str fails { WebPushError }`
- `pub fn der_to_p1363(der: [u8]) -> [u8; 64] fails { WebPushError }`
- `pub fn p1363_to_der(raw: [u8; 64]) -> Vec<u8>`
- `pub fn sign_vapid_jwt(key: VapidKey, audience: str, subject: str, exp_unix: i64) -> str fails { WebPushError }`
- `pub fn build_vapid_auth_header(key: VapidKey, endpoint: str, subject: str, exp_unix: i64) -> str fails { WebPushError }`
- `pub fn verify_vapid_jwt(public_key_65: [u8], token: str) fails { WebPushError }`

### Encryption — RFC 8291 / RFC 8188 (`ece.blood`)
- Constants: `DEFAULT_RECORD_SIZE = 4096`, `HEADER_LEN = 86`, `TAG_LEN = 16`, `MAX_RECORD_PLAINTEXT_LEN = 3993`, `MIN_RECORD_SIZE = 18`, `AUTH_SECRET_LEN = 16`, `SALT_LEN = 16`, `P256_PUBLIC_KEY_LEN = 65`
- `pub fn encrypt_aes128gcm_deterministic(plaintext: [u8], ua_public: [u8], auth_secret: [u8], as_private: [u8; 32], salt: [u8; 16], record_size: u32, pad_len: u64) -> Vec<u8> fails { WebPushError }`
- `pub fn decrypt_aes128gcm(body: [u8], ua_private: [u8; 32], auth_secret: [u8]) -> Vec<u8> fails { WebPushError }`
- `pub fn encrypt_payload(plaintext: [u8], ua_public_b64: str, auth_b64: str) -> Vec<u8> needs { std.sys.Random } fails { WebPushError }`

### Protocol & Testing (`protocol.blood`)
- `pub struct PushSubscription { pub endpoint: str, pub p256dh: str, pub auth: str }`
- `pub enum PushUrgency { VeryLow, Low, Normal, High }` with `as_header_value(u: PushUrgency) -> str`
- `pub struct PushOptions { pub ttl_seconds: u32, pub urgency: PushUrgency, pub topic: Option<str> }` with `PushOptions.default()`
- `pub struct PushRequest { pub url: str, pub authorization: str, pub content_encoding: str, pub content_type: str, pub ttl: str, pub urgency: str, pub topic: Option<str>, pub body: Vec<u8> }`
- `pub enum DeliveryOutcome { Delivered { status: u16 }, SubscriptionExpired { status: u16 }, RateLimited { status: u16, retry_after: Option<str> }, Rejected { status: u16, body: str }, TransientError { status: u16, body: str } }`
- `pub fn build_push_request_deterministic(...) -> PushRequest fails { WebPushError }`
- `pub fn build_push_request(...) -> PushRequest needs { std.sys.Random } fails { WebPushError }`
- `pub fn classify_response(status: u16, retry_after: Option<str>, body: str) -> DeliveryOutcome`
- `pub service PushSender { fn send(req: PushRequest) -> DeliveryOutcome fails { WebPushError } }`
- `pub layer PushSender.FakeOk: PushSender`
- `pub layer PushSender.FakeExpired: PushSender`

## Limits

- Single-record `aes128gcm` only (matching RFC 8291 push payloads up to 3992 plaintext bytes unpadded, `plaintext.len + 1 + pad_len <= 3993`, `record_size >= 18`).
- Strict unpadded base64url (`Base64.UrlNoPad`, `Base64Mode.Strict`) for keys, auth secrets, and JWT segments.
- Legacy `aesgcm` (pre-RFC 8291) is not implemented.
- `extract_origin` requires lowercase `https://` and rejects userinfo (`@`), whitespace, control characters, quotes, backslashes, and invalid ports. Default port `:443` is normalized away.
- Built and tested on Blood `v0.0.23` (`check`, `test --release`, `lint`) and `v0.0.24` (`check`, `test --dev`, `lint`).

## Verification

- Exact byte-for-byte **RFC 8291 Section 5 / Appendix A** encryption and decryption test vector (public IETF standard test vector).
- Bidirectional cross-interop tests verified against Node.js `crypto` (`createECDH("prime256v1")`, `hkdfSync`, `createDecipheriv("aes-128-gcm")`, and `verify("sha256", ..., { dsaEncoding: "ieee-p1363" })`) including UTF-8 payloads and non-zero padding.

```sh
blood check --all-errors
blood test --release
blood lint
```

## License

MIT — see [LICENSE](LICENSE).
