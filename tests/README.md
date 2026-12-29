# Windows 3.2.0 security and localization tests

Release version: **3.2.0**. The Profile footer must display **PaperPhoneLite v3.2.0**, matching package metadata and both Windows artifacts.

Run from this Windows repository with Node.js 22+:

```bash
npm ci
npm run typecheck
npm run test:security
npm run test:i18n
npm run build
```

The shared frontend comes from PaperPhoneLite 3.2.0 at `9779241`.

- `authenticatedMessaging.test.cjs`: signed round trips, tampering, mutual verification, replay, key replacement and trust invalidation.
- `signedGroups.test.cjs`: signed distributions, membership, rotations, historical epochs, account isolation, group operation without private verification, and decryption of older text-appearance-protected group messages.
- `sync.test.cjs`: pagination, deduplication, asynchronous cache-before-cursor persistence, failures and account changes.
- `nativeCache.test.cjs`: native asynchronous cache writes, ciphertext-only persistence, disk failures, logout ordering and hydration account isolation.
- `identityRepair.test.cjs` checks staged identity recovery, retries, account isolation and device mismatch.
- `groupAttachments.test.cjs` checks encrypted upload, same-server downloads, size limits and tamper rejection.
- `mediaCache.test.cjs` checks account isolation, concurrent downloads, reconnect reuse, download cancellation, offline reads, and unavailable storage.
- `securityI18n.test.cjs`: 99 security, 15 account deletion, and 11 password recovery keys across eight languages, placeholders, duplicates and locale changes.

Crypto suites use real sodium, X25519, PBKDF2 and AES-GCM. Secret storage is mocked at the Windows secure-storage adapter; these tests do not validate the Windows secure storage, Electron IPC, Tor, notifications or a live server. Native development uses `npm run dev:electron`.

Windows packaging: run `npm run build:win` to produce x64 NSIS and portable executables. Validate installation, Lite/Plus shortcut isolation, Windows secure storage, Tor/WebTunnel, notifications, and cross-device messaging on Windows against a PaperPhoneLite 3.2.0 server. Check identity reset with two-factor authentication, encrypted group attachment playback and saving, manual text appearance unlock, chat control icons, recent emoji and sticker labels, QR controls, and pending/failed group message statuses. Check media playback after restarting offline, Profile cache clearing, inactivity period retrieval and updates, and TOTP password reset with session revocation. Automated suites do not establish live interoperability or OS integration.

See [English guide](../README_EN.md) / [中文说明](../README_CN.md).
