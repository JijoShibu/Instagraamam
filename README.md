# Instagraamam

In
| [v1.17](releases/v1.17/README.md) | Dec 24 | Story and profile refresh, Story menu improvements, inline video controls and a shared recipient drawer. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.17) |stagraamam is an intentionally vulnerable Android training app. In guided lab sessions, learners compare examples of weak authentication, local storage, cryptography, and exposed Android components with safer designs.

**My contribution:** I helped plan the exercises, coordinate the work, support implementation, test the app, and write documentation. Other team members developed the application.

[Latest GitHub release](https://github.com/JijoShibu/Instagraamam/releases/latest) · [All releases](https://github.com/JijoShibu/Instagraamam/releases) · [Team release guide](CONTRIBUTING.md)

## One lesson from the lab

A mobile app can sign a user out while leaving sensitive values in local storage. A reviewer should check which values remain on the device and whether the app still needs them. The simplest fix for an unnecessary value is to stop storing it. Where a value must persist, use appropriate platform protection and define when the app will clear it. Retest the sign-out flow with dummy data and record what remains.

## Archived releases

Each row links to the version's changes, installation information and checksum record. Dates are in December 2026, India Standard Time (IST).

| Version | Published (IST) | Changes | Download |
|---|---|---|---|
| [v1.0](releases/v1.0/README.md) | Dec 2 | Original Android training build. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.0) |
| [v1.2](releases/v1.2/README.md) | Dec 3 | Authenticated image loading, legacy media and Story publishing feedback. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.2) |
| [v1.3](releases/v1.3/README.md) | Dec 4 | Sign-in recovery, comment replies and likes, Home actions. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.3) |
| [v1.4](releases/v1.4/README.md) | Dec 5 | Demo accounts, seeded content and lab reset procedure. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.4) |
| [v1.5](releases/v1.5/README.md) | Dec 7 | Avatar and chat photo uploads, voice note normalization. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.5) |
| [v1.6](releases/v1.6/README.md) | Dec 8 | Notes, Close Friends, Reel sharing and rapid-comment handling. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.6) |
| [v1.7](releases/v1.7/README.md) | Dec 9 | Profile Posts/Reels, relationship lists, shared cards and carousel fixes. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.7) |
| [v1.8](releases/v1.8/README.md) | Dec 10 | Linked post Stories, comment-like notifications and navigation fixes. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.8) |
| [v1.9](releases/v1.9/README.md) | Dec 11 | PostgreSQL locking and notification migration fixes. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.9) |
| [v1.10](releases/v1.10/README.md) | Dec 14 | Home scroll-to-top, full-frame images, profile counts and gestures. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.10) |
| [v1.11](releases/v1.11/README.md) | Dec 16 | Mentions, mixed-media posts, Highlights and Reel-to-Story sharing. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.11) |
| [v1.12](releases/v1.12/README.md) | Dec 17 | Blocking, reports, inline chat media, search and Reel recovery. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.12) |
| [v1.13](releases/v1.13/README.md) | Dec 18 | Saved items, Reposts, original audio and recommendation controls. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.13) |
| [v1.14](releases/v1.14/README.md) | Dec 21 | Mixed discovery, inline Reposts, circular Highlights and poster recovery. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.14) |
| [v1.15](releases/v1.15/README.md) | Dec 22 | Selected-post search navigation, named Saved collections, chat history clearing and preview improvements. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.15) |
| [v1.16](releases/v1.16/README.md) | Dec 23 | Home Story loading and retry, refreshable lists, background carousel publishing, Reel controls and social alerts. | [Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.16) |

The v1.1 integration build has a historical record. Its original APK could not be verified against the recorded checksum, so it has no archive release. A matching backend for v1.0 has not been identified. The v1.13 README was corrected after publication; the release links to the exact corrected file while its original tag is preserved.

## Installing and checking a release

1. Open the version README and download its APK, matching backend ZIP (when available), and `SHA256SUMS.txt` from the release page.
2. Compare the SHA-256 hashes before installing. On Windows, run `Get-FileHash -Algorithm SHA256` with each downloaded filename. On Linux, run `sha256sum -c SHA256SUMS.txt`.
3. Follow the version's installation and backend instructions in an isolated, authorized lab. Preserve existing data and queues when upgrading compatible versions.
4. Review the version's verification section for the historical QA status. A regular GitHub release is an archive designation; full device and hosted acceptance is recorded separately.

## Repository layout

- `README.md` provides the project overview and release index.
- `releases/<version>/README.md` describes each version and records its checksums.
- GitHub Releases holds the versioned APK, paired backend ZIP and checksum manifest. GitHub's generated source-code archives contain the tagged repository documentation.
- `CONTRIBUTING.md` explains how team members publish and verify releases.

## Use and permissions

This project is for authorized security training in controlled lab environments using test data. The archive contains intentionally vulnerable builds. No general-purpose software licence has been granted by this repository. Ask the project owners before reusing or redistributing the materials.
