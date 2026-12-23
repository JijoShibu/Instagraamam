# Instagraamam v1.16

Archived QA candidate for authorized private lab use.

## Changes

Home supports Story loading and retry. Network-backed lists support refresh. Background carousel publishing adds progress and failure recovery. Reel pause controls, profile actions and Android social alerts receive updates.

## Installation

Android package in.graamam.app.photosstories, embedded version 1.16, code 17.

Update the Android app in place. The backend is byte-identical to v1.15 and uses API revision 9. Existing v1.15 servers require no migration.

| Asset | Original filename | SHA-256 |
|---|---|---|
| Instagraamam-v1.16.apk | Instagraamam-v1.16.apk | 52c1c4c536506268d18e5d94c4f81ecc825ea0dacd26e4ba761392732389c64d |
| Instagraamam-backend-v1.16.zip | Instagraamam-backend-v1.16.zip | 4da83236783744718265ffe7a310a3692b8507b5200cecf6c49143762daa8f78 |

## Verification

61 JVM tests, seven Studio-emulator tests and 19 Django tests passed. SQLite skipped two Django checks. Physical-phone audio, hosted latency and scrolling acceptance remain open.

[Previous README](../v1.15/README.md) · [Previous release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.15)
