# Instagraamam


Instagraamam is an intentionally vulnerable Android training app. In guided lab sessions, learners compare examples of weak authentication, local storage, cryptography, and exposed Android components with safer designs.


**My contribution:** I helped plan the exercises, coordinate the work, support implementation, test the app, and write documentation. Other team members developed the application.


## One lesson from the lab


A mobile app can sign a user out while leaving sensitive values in local storage. A reviewer should check which values remain on the device and whether the app still needs them. The simplest fix for an unnecessary value is to stop storing it. Where a value must persist, use appropriate platform protection and define when the app will clear it. Retest the sign-out flow with dummy data and record what remains.


## Training build


[Download insta_graamam_release.apk from Google Drive](https://drive.google.com/file/d/1axp6nnJQlxwJz9EQOZhtgBL-6nh7hNrs/view?usp=drive_link). The shared file name has no version number. Its build version has not been verified. Use an isolated training device or emulator with fictional accounts and data.

## Archived releases

| Version | Release notes | Download |
|---|---|---|
| v1.0 | [Baseline and installation](releases/v1.0/README.md) | [Private GitHub Release](https://github.com/JijoShibu/Instagraamam/releases/tag/v1.0) |

v1.1-integration has a historical build record. Its original APK has not been verified in the available archive.
