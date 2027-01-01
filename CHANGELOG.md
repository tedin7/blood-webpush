# Changelog

## Unreleased

- Added GitHub Pages showcase with interactive VAPID / RFC 8291 header & payload inspector (`index.html`, `.nojekyll`, `site/headline.png`, `site/share.png`, `site/demo.mp4`).
- Added `skills/squillo/SKILL.md`, `SECURITY.md`, and `CHANGELOG.md`.

## v0.1.1

- Pure-Blood Web Push request-builder (`webpush`) implementing RFC 8291 (`aes128gcm`), RFC 8188 single-record framing, and RFC 8292 (VAPID `ES256` JWT via deterministic RFC 6979 signatures).
- Byte-for-byte RFC 8291 Appendix A test vector + Node.js `crypto` cross-interop verification (`9` tests passing on Blood `0.0.28`).
