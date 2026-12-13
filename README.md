# PaoZai · 泡仔

A chat app for two people.

PaoZai is a two-person chat app where the messages are your voice. Pair once
with a 6-digit code, then press the bubble at the bottom of the screen, speak,
and let go. There are no groups, no feed and no strangers in it.

<img src="screenshot.webp" alt="screenshot" width="400">

## What it does

- **Pair in seconds.** One person generates a 6-digit code, the other types it in.
  The code is good for 10 minutes and can be regenerated any time.
- **Voice, not typing.** Hold the bubble at the bottom of the screen, speak up to
  60 seconds, release to send. Tap a message to hear it again.
- **See who is there.** A small dot on the other side is green when connected,
  yellow while reconnecting, red when they are away.
- **Only your conversation.** Messages go to your pair and nowhere else. No
  groups, no discovery, no friend suggestions.
- **History that reads like a diary.** Messages are grouped by day with
  "Today" and "Yesterday" markers.
- **Make it yours.** Set an avatar for yourself and for the other side, and pick
  a chat background from your gallery.
- **Never miss one.** A notification tells you the length of a new voice message,
  and the app keeps the connection alive in the background. Optional start on
  boot.
- **Leave cleanly.** Unbinding wipes that pair's history and stops delivery for
  both sides.
- **Speaks your language.** Follow the system, or pick Chinese or English.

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
recommendations. No text chat and no photos — this release is voice only. No
ads.

## Privacy, in plain words

- Each install is its own device identity. The other side only ever sees a random
  handle like `ph_ad0de590bdd5a067` — never your device ID, name or number.
- Voice messages pass through the server so they can be delivered when one side
  is offline. Unbinding deletes that pair's history on the server.
- Avatars and the chat background stay on your phone.
- There is no profile to fill in and no contact list to upload.

## Getting started

You need Android 8.0 or newer, a microphone, and the notification permission if
you want to be alerted about new messages.

1. Open the app. The bubble at the bottom is the only entry point you need.
2. One person taps **Generate my pairing code**; the other types the 6 digits
   within 10 minutes.
3. Hold the bubble, speak, release. That is the whole flow.
4. Open settings for avatars, chat background, notifications, battery
   optimisation and language.

## Questions people ask

**The other side says nothing happens when I send.**
Ask them to check notification permission and battery optimisation for PaoZai;
some phones silently block background apps.

**I changed phones / reinstalled. Do I keep my history?**
No. The device identity lives with the install, so you pair again from scratch.

**Can I undo an unbind?**
No. Unbinding clears that conversation by design.

**Can I talk to more than one person?**
The app is built around 1-to-1. If a device holds more than one pair, settings
lets you switch the active one.

**How long can a voice message be?**
Up to 60 seconds.

## Contact

<open@nistyle.com>
