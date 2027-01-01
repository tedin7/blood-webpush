# Contributing to `blood-webpush`

Thank you for contributing! `blood-webpush` (`webpush`) is an independent MIT-licensed pure-Blood library.

## Prerequisites

- Blood `0.0.28` (`blood --version`)

See [JOIN.md](JOIN.md) for install commands, `AGENTS.md` for repo notes, and the 1-line coding-agent prompt.

## Development Workflow

1. Fork and create a branch from `main`.
2. Keep the library I/O-free (no network/disk I/O inside `webpush`), with zero `unsafe` and zero FFI.
3. Add deterministic tests in `webpush_tests.blood` (using fixed keys/salts or `std.sys.Random.Fixed`).
4. Run all checks:
   ```sh
   blood check --all-errors
   blood lint
   BLOOD_NO_VERDICT_CACHE=1 blood test
   ```
5. Open a pull request explaining the RFC section affected, test vectors verified, and security considerations.

## Conventions

- **Strict validation:** Use strict unpadded base64url (`Base64.UrlNoPad`, `Base64Mode.Strict`) and return typed `WebPushError` values instead of trapping.
- **Crypto honesty:** Do not claim cryptographic audit status; flag any changes to JWT/HKDF/AEAD code explicitly for review.

## AI Assistance

AI-assisted contributions are welcome provided the author reviews the diff, verifies all tests/vectors locally, and notes any caveats clearly in the PR.
