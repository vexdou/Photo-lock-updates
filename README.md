# Photo Lock — Public Updates

This repository is the public distribution channel for Photo Lock Android APK releases.

- App source code remains in the private `vexdou/app-lock` repository.
- APK binaries are attached to GitHub Releases here.
- Photo Lock checks the latest non-draft, non-prerelease release and compares its tag with the installed app version.
- Release tags use semantic versions, for example `v1.3.1`.
- Each release must include one installable `.apk` asset.

## Automated publishing

The private source repository builds the APK and publishes it here using the
`RELEASES_TOKEN` Actions secret. The token should be a fine-grained personal
access token restricted to this repository with **Contents: Read and write**.

Do not upload source code, signing keys, passwords, or other secrets to this
public repository.

## Installing updates

Users download the APK asset from the latest release. Android may ask the user
to approve installation from the browser or file manager. Updates can install
over an existing copy only when both APKs use the same application ID and
signing certificate.
