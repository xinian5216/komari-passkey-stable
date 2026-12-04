# Changes

## 0.1.17-stable.1

- Expose public pre-login endpoints under `/api/public/komari-passkey/*` (sharing the rate-limit budget with `/api/komari-passkey/*`) so Passkey login works when Private Site mode is enabled.
- Write `passkeys.json` atomically with explicit UTF-8 encoding and `0600` file permissions.
- Cherry-pick capability-based `TextEncoder`/`TextDecoder` and `crypto` detection in `src/webauthn-core.cjs` from upstream `dd32603b` without changing the `>=1.4.3` Komari compatibility target.

## 0.1.16-stable.1

- Increase default `session_ttl_seconds` from 43200 (12 hours) to 2592000 (30 days) to match Komari's native session lifetime.
- Patch the build-only cross-spawn dependency to 7.1.2.

## 0.1.15-stable.1

- Validate stored credentials and challenges without rewriting invalid or unknown-version data.
- Return a clear recovery error when the credential store cannot be read.
- Disable detailed plugin and verifier logs by default; add an explicit debug setting.
- Explain recovery and request-limit errors in the English and Chinese interfaces.
- Patch the build-only brace-expansion dependency to 2.1.7 and audit development dependencies in CI.
- Publish complete draft releases before applying GitHub's immutable release protection.

## 0.1.14-stable.1

- Establish a separately maintained Stable fork from Akizon77/komari-passkey@v0.1.13.
- Add bounded request limits and a hard pending-challenge cap without changing credential storage.
- Lock independent build dependencies, validate deterministic release packages and retain original plugin identity.
