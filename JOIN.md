# Join `tedin7/blood-webpush`

Welcome — `blood-webpush` (package `webpush`) is a pure-Blood Web Push library implementing RFC 8291 (`aes128gcm`), RFC 8188 single-record framing, and RFC 8292 (VAPID `ES256` JWT authentication) with zero `unsafe` and zero FFI.

## 1-Line Coding-Agent Prompt

Copy and paste this into Claude Code, Codex, Antigravity, OpenCode, or another coding agent:

```text
Clone https://github.com/tedin7/blood-webpush, read JOIN.md, docs/ROADMAP.md, and llms.txt, pick an open `good first issue` or `help wanted` issue (or ask me which one), keep the pure request-builder design with zero `unsafe`/FFI, verify with `blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test`, and prepare a PR.
```

## Local Setup (Blood 0.0.28)

```sh
curl -fsSL https://github.com/anomalyco/blood/releases/download/v0.0.28/blood-0.0.28-linux-x86_64.tar.gz -o /tmp/blood.tar.gz
echo "6722f48ec0407017595c0539682077132385607710f1657e3766884a6483365b  /tmp/blood.tar.gz" | sha256sum -c -
mkdir -p "$HOME/.blood" && tar -xzf /tmp/blood.tar.gz -C "$HOME/.blood" --strip-components=1
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

Use `blood guide` for syntax/ownership rules and `blood guide std` for standard library signatures.

## Verify Before Opening a PR

```sh
git clone https://github.com/tedin7/blood-webpush
cd blood-webpush
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Code Map

| File | Responsibility |
| --- | --- |
| `lib.blood` | Top-level module marker and `LIBRARY_VERSION` (`"0.1.1"`) |
| `error.blood` | `WebPushError` variants and `error_message` |
| `vapid.blood` | `VapidKey`, `extract_origin`, DER/P1363 conversion, RFC 8292 `sign_vapid_jwt`, `build_vapid_auth_header`, `verify_vapid_jwt` |
| `ece.blood` | RFC 8291 / RFC 8188 `aes128gcm` encryption & decryption (`encrypt_aes128gcm_deterministic`, `decrypt_aes128gcm`, `encrypt_payload`) |
| `protocol.blood` | `PushSubscription`, `PushUrgency`, `PushOptions`, `PushRequest`, `DeliveryOutcome`, `build_push_request*`, `classify_response`, `PushSender` service & fake layers |
| `webpush_tests.blood` | RFC 8291 test vectors, VAPID verification, origin validation, and protocol tests (9 tests) |

## PR Rules

- Keep the library I/O-free (no network calls inside `webpush`); callers send `PushRequest` or mock via `PushSender`.
- Do not widen `caps` beyond `[.Fs, .Random]` (`.Fs` is transitive from Blood's `tls` package).
- Add deterministic test vectors in `webpush_tests.blood` for any crypto, framing, or origin-parsing change.
