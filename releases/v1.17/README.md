# Instagraamam v1.17

Archived QA candidate for authorized private lab use.

## Changes since v1.16

- Home rechecks an empty Story tray on return and retains the position of Story authors.
- Edit Profile moves into Settings. Profile supports pull-to-refresh and a named accessibility Refresh action.
- The owner Story menu pauses playback and asks for confirmation before archiving or deleting.
- Inline video retains its decoded frame when paused, with clear loading and error states.
- Home toolbar places Create on the left, the app name in the center and Messages on the right. Posts, Reels and Stories use a shared recipient drawer.

## Installation

Android package `in.graamam.app.photosstories`, app label Instagraamam, embedded version 1.17, code 18.

Install the signed APK as an update over v1.16. The backend ZIP is byte-identical to v1.16. A server already on that backend (build `v1.15-code16`, API revision 9) needs no backend update or migration.

| Asset | Original filename | SHA-256 |
|---|---|---|
| Instagraamam-v1.17.apk | Instagraamam-v1.17.apk | 486b4ae6b67a8efc928c4dedaa2947c2b9627bfb8f55cbb225b5331e4cdf801a |
| Instagraamam-backend-v1.17.zip | Instagraamam-backend-v1.17.zip | 4da83236783744718265ffe7a310a3692b8507b5200cecf6c49143762daa8f78 |

## Verification

Historical results record 61 JVM tests, 17 focused Android tests across emulator runs and 244 Django tests passed, with 17 Django skips under SQLite. The exact APK reached sign-in during an offline cold launch. Independent physical-phone, TalkBack and hosted performance acceptance remain pending.

[Previous README](../v1.16/README.md) · [Previous release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.16)
