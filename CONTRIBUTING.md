# Contributing to the release archive

This repository archives the team's Instagraamam lab builds. Use your own GitHub account and coordinate the publication date with the project owner.

## Before publishing

- Confirm the destination is [JijoShibu/Instagraamam](https://github.com/JijoShibu/Instagraamam).
- Publish only the assigned version and at most one version per India Standard Time calendar day. Verify the previous version is already published.
- Confirm there is no existing release, draft or conflicting tag for this version.
- Use the exact archived APK and matching backend, with the agreed names Instagraamam-vX.Y.apk and Instagraamam-backend-vX.Y.zip. The historical v1.0 is an APK-only exception.
- Compare both local SHA-256 hashes with SHA256SUMS.txt. Review the archive for secrets, private data, signing keys and deployment files before uploading publicly.
- Commit the exact version README at releases/vX.Y/README.md on main. It must describe changes since the previous version, installation, asset hashes and QA status. Verify the file on main before tagging.
- Prefer a signed commit. Use the GitHub web editor or an authorized signing method, and check the green Verified badge on the commit. Record an unsigned result honestly. Existing tags and commits are historical records.

## Publish

1. On the Releases page, draft a release named Instagraamam vX.Y using tag vX.Y and the exact commit containing the version README.
2. Include a concise summary of changes since the previous version, link to the README at the tag, and retain the historical QA status. Select regular release unless the project owner requests a pre-release.
3. Attach the APK, paired backend ZIP and SHA256SUMS.txt. Verify names, sizes and hashes after uploading.
4. Verify that today's publication slot is still free and publish. Set the newest regular release as the latest release.
5. Open the published release and tagged README. Download the attachments, compare hashes, confirm the original commit and badge status, and report the result and publication time to the project owner.

## After publishing

- Update the release index on main with the new version, actual publication date, changes and release link.
- Record the result in the team's release calendar. Keep missed slots and unavailable versions accurately documented.
- Keep historical tags, release IDs, publication timestamps and original release assets intact. Correct documentation through new commits and link those commits from release notes when needed.
- Run the release archive verification workflow after publication. The automated integrity check complements the manual check, local QA and separate device/backend acceptance.

The main-branch history is protected against deletion and force pushes. Normal README commits remain available to members with write access. The archive is for authorized lab use and no general-purpose licence has been granted.
