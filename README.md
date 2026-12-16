# PaoZai · 泡仔

A private chat app for two people, end-to-end encrypted by default.

PaoZai is a two-person chat app: pair once with a 6-digit code, then hold the
bubble at the bottom of the screen to send voice messages, or double-tap it to
send text and photos. There are no groups, no feed and no strangers in it.

<img src="screenshot.webp" alt="screenshot" width="400">

## What it does

- **Pair in seconds.** One person generates a 6-digit code, the other types it in.
  The code is good for 10 minutes and can be regenerated any time.
- **Voice, text and photos.** Hold the bubble to record up to 60 seconds and
  release to send; double-tap to switch to text or image input. Each voice note
  or photo is capped at 1 MB, and text at 4096 bytes per message.
- **See who is there.** The chat header shows both avatars and their online
  status; once encryption is ready it shows a lock and "End-to-end encryption
  ready". Messages cannot be sent until encryption is fully established.
- **Only your conversation.** Messages go to your pair and nowhere else. No
  groups, no discovery, no friend suggestions.
- **History that reads like a diary.** Messages are grouped by day with
  "Today" and "Yesterday" markers. Separators use server time, so a clock
  difference between the two phones never scrambles the dates.
- **Make it yours.** Set an avatar for yourself and for the other side, and pick
  a chat background from your gallery.
- **Never miss one.** A notification shows the message type and voice length,
  and the app keeps the connection alive in the background. Optional start on
  boot.
- **Leave cleanly.** Unbinding wipes that pair's history, server records and
  local keys, and stops delivery for both sides.
- **Chinese and English, plus update checks.** Follow the system or choose a
  language; settings can check for a newer version.
- **Optional app lock.** When enabled, returning after one minute in the
  background or reopening the app after the process is killed requires unlock.

## Security and privacy

PaoZai is designed so the server only relays data and cannot read your chats:

- **End-to-end encryption (E2EE).** After pairing, each device generates an
  RSA-2048 key pair locally and the public keys are exchanged over the existing
  message channel. A fixed party generates a random AES-256 key and wraps it
  with the other side's RSA key using RSA-OAEP (SHA-256). Every voice message,
  text message and photo is then encrypted with **AES-256-GCM** using a fresh
  12-byte random IV per message; the message `id` is bound in as additional
  authenticated data (AAD) so ciphertext cannot be swapped or tampered with.
- **Keys stay on the device.** Private keys, the shared AES key and local
  plaintext media live in the app's private storage (keys in
  `noBackupFilesDir`, excluded from cloud backup) and are never uploaded. The
  server, database and object storage only hold ciphertext or RSA-wrapped key
  material — no private keys and no plaintext AES key.
- **Safety code for manual verification.** Settings shows a 24-digit safety
  code (six groups of four digits) derived from both public keys. Compare it
  with your partner in person; if both sides match, the public keys were not
  replaced.
- **Trust on first use (TOFU).** The first public key received for a peer is
  pinned locally. If that key later changes, the app flags a key conflict and
  asks you to unbind and pair again instead of silently trusting the new key.
- **Tampering and wrong keys are rejected.** The receiver verifies the
  ciphertext's SHA-256 first, then decrypts with AES-GCM and checks the
  authentication tag. A wrong key or modified ciphertext/IV/message ID fails
  decryption; that message is marked failed and never written to disk.
- **Transport and server hardening.** Live messaging uses HTTPS/WSS (release
  builds trust only system CAs and ship no debug trust config). The server
  applies per-device and per-pair rate limits, validates envelope fields,
  lengths and media types, caps each media file at 1 MB and each device at 200
  sent messages per day. File downloads always go through an authenticated
  server proxy rather than guessable direct object URLs.
- **Logs and notifications stay quiet.** Logs, exceptions and notifications
  never include keys, safety codes, plaintext, message hashes, file names or
  image bytes. Notifications show only the message type and voice length, not
  its content.
- **Local app lock.** The optional app lock unlocks with the system
  PIN/pattern/password, fingerprint, or an in-app custom password. Custom
  passwords are stored only as a salted PBKDF2-HMAC-SHA256 hash (16-byte
  random salt, 210000 iterations), never plaintext, and never appear in logs,
  notifications or exception messages.
- **No extra identity.** No account, phone number or email is required; the
  other side only sees a random handle like `ph_…`. Avatars and chat
  backgrounds stay on your phone, and contacts are never uploaded.
- **Clean unbind and expiry.** Unbinding immediately revokes both connections
  and clears that pair's server messages, stored objects and local keys.
  Inactive pairs expire, and stale pairing codes, orphaned files and expired
  data are cleaned up regularly by the server.

### Honest security boundaries

- Each pair keeps a fixed RSA key and AES key for its lifetime: there is **no
  forward secrecy and no key rotation**. Unbinding and pairing again yields a
  new pair ID and fresh keys.
- The server still sees and stores necessary **metadata** (pair ID, message
  timing, size, type, send frequency). E2EE protects message content, not
  metadata.
- Keys rely on the Android app sandbox and device lock screen. The app does
  **not** defend against rooted or physically compromised devices, and offers
  no key backup or migration — a new phone or reinstall means pairing again.
- Man-in-the-middle protection depends on you and your partner comparing the
  safety code over a trusted channel. The app shows mismatches and blocks
  sending after a key conflict, but cannot verify your partner's identity for
  you.

## Who it is for

- **Couples apart.** A voice note between meetings says more than a paragraph
  of chat.
- **Parents and kids.** People who would rather talk than type, on a phone that
  only has one conversation on it.
- **One close friend.** The person you would call at 11 pm, in an app with no
  audience.
- **Hands-busy moments.** Walking, cooking, driving-adjacent errands: press,
  speak, done.

## What it deliberately does not do

No accounts, no phone number, no email signup. No groups, no feed, no
recommendations. No ads, no tracking, no third-party analytics SDK.

## Getting started

You need Android 8.0 or newer and a microphone, plus the notification
permission if you want to be alerted about new messages.

1. Open the app. The bubble at the bottom is the only entry point you need.
2. One person taps **Generate my pairing code**; the other types the 6 digits
   within 10 minutes.
3. Once the header says **End-to-end encryption ready**, hold the bubble, speak
   and release to send; double-tap the bubble to send text or photos.
4. Open settings for avatars, chat background, app lock, notifications, battery
   optimisation and language, and to compare your safety code with your partner.

## Questions people ask

**The other side says nothing happens when I send.**
Ask them to check notification permission and battery optimisation for PaoZai;
some phones silently block background apps.

**I changed phones / reinstalled. Do I keep my history?**
No. Device identity and encryption keys live with the install, so you pair again
and re-establish end-to-end encryption from scratch.

**Can I undo an unbind?**
No. Unbinding clears that conversation, its server records and local keys by
design.

**Can I talk to more than one person?**
The app is built around 1-to-1. If a device holds more than one pair, settings
lets you switch the active one.

**How long can a voice message be?**
Up to 60 seconds; voice notes and photos are each capped at 1 MB.

**The safety codes don't match — what now?**
Do not keep sending sensitive content. Unbind and pair again, then re-check the
code; a persistent mismatch may mean the connection is being intercepted.

## Contact

<open@nistyle.com>
