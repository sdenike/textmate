# Releasing TextMate Revived

This document describes how releases of the `sdenike/textmate` fork are cut today: **on the
maintainer's Mac, with `bin/release`**. Until 2026-12-26 a GitHub Actions workflow did this; it was
removed with every other workflow (see CLAUDE.md, "CI and releases run on this machine").

## TL;DR

```sh
bin/ci        # the gate: secrets scan, app build, every listed test suite
bin/release   # sign, notarize, staple, publish, bump the Homebrew cask
```

Nothing is triggered by a push or a merge. A release happens only when someone runs `bin/release`.

## The version is defined in `CHANGELOG.md`

The first `## DATE (vX.Y.Z-revived)` heading at the top of `CHANGELOG.md` is the
single source of truth for the version `bin/release` tags, titles, and
writes release notes from.

Because `bin/release` reads that heading directly, the git tag and
GitHub Release title always match what's at the top of `CHANGELOG.md` when it
runs.

Heading format (matched by `^## .* (v.*)$`):

```
## 2026-05-28 (v2.1.1-revived)
```

The `-revived` suffix is **required** (`bin/release` refuses a version without it).

## How to cut a release

1. Add a new entry to the **top** of `CHANGELOG.md`, above the previous one:
   `## YYYY-MM-DD (vX.Y.Z-revived)`, followed by `### Section` headings and `*` bullets.
2. Verify the notes render as intended: `bin/extract_changes -v X.Y.Z-revived -o - CHANGELOG.md`.
3. Merge to `master`, check out an up-to-date `master`, and run `bin/ci`. A pass records the tested
   tree's hash; `bin/release` will not publish a tree that has not passed.
4. Run `bin/release`. On success there is a `vX.Y.Z-revived` tag, a public GitHub Release with
   `TextMate-X.Y.Z-revived.tbz` attached, and an updated Homebrew cask.
5. Confirm an installed older build is offered the update (see "How users get the update" below).

`bin/release --dry-run` builds, signs and verifies, prints the release notes, and stops. It
publishes nothing and can be run from any branch.

## What `bin/release` does

It refuses to start unless the work tree is clean, `HEAD` is `origin/master`, the tag does not
exist on `origin`, `bin/ci` passed on this exact tree, and the notarization login is stored. Then:

1. **Build the signed app** with `xcodebuild`, passing the Developer ID identity as its hash and
   `OTHER_CODE_SIGN_FLAGS="--timestamp"`. The previous build product is deleted first, because
   `assemble_resources.sh` never removes stale resources. Hardened runtime comes from
   `Xcode/Base.xcconfig`.
2. **Sign inside-out**: re-sign every embedded Mach-O, re-seal nested bundles, then re-sign the
   outer `.app` with release entitlements (`CS_GET_TASK_ALLOW=false`). This matters because
   `assemble_resources.sh` copies some embedded binaries with a plain `cp`, which Xcode's own
   embed-and-sign step never touches.
   **The Quick Look extension is re-sealed with its entitlements file.** `codesign --force` without
   `--entitlements` replaces the signature and drops them, and an extension without
   `com.apple.security.app-sandbox` is never loaded. Every release up to v3.0.0-revived.30 shipped
   that way. The script now fails if the entitlement is missing after signing.
3. **Verify** `codesign --verify --deep --strict` and the hardened runtime flag.
4. **Notarize** with `notarytool submit --wait`, reading the status from the JSON (`--wait` can exit
   0 on `Invalid`).
5. **Staple** the ticket (retried until it propagates) and check Gatekeeper with `spctl --assess`.
6. **Build the `.tbz`** and **extract release notes** with `bin/extract_changes`.
7. **Create the GitHub Release** with `gh release create`, targeting the released commit. A `-beta`
   version is published as a prerelease.
8. **Bump the Homebrew cask** in `sdenike/homebrew-tap` (see "Homebrew").
9. **Remove the signed app from the build tree**, so no second launchable copy is left behind.

## Homebrew

Installed via the central tap, which serves every one of this account's apps:

```sh
brew tap sdenike/tap
brew install --cask textmate-revived
```

The cask is `auto_updates true` because TextMate updates itself from GitHub Releases — Homebrew
installs it and then stays out of the updater's way. It also declares `depends_on macos: :tahoe`
and `depends_on arch: :arm64`, matching the fork's constraints.

**Cask updates are automatic.** `bin/release` clones the tap, rewrites `version` and `sha256` in
`Casks/textmate-revived.rb` from the archive it just published, and pushes to the tap's default
branch with the maintainer's own `gh` login. The tap's commit history is the audit trail. If this
step fails the release itself is already published; fix the cask and push it by hand.

## First-time setup on a releasing machine

Two things must exist, and neither is stored in this repository:

1. **A "Developer ID Application" certificate with its private key in the login keychain.**
   `security find-identity -v -p codesigning` lists it. `bin/release` picks it up by hash.
2. **A stored notarization login**, as a `notarytool` keychain profile named `textmate-notary`
   (override with `NOTARY_PROFILE=<name>`):

   ```sh
   xcrun notarytool store-credentials textmate-notary
   ```

   It asks for the Apple ID, the team identifier and an **app-specific password** from
   <https://account.apple.com> → Sign-In and Security → App-Specific Passwords — not the Apple ID
   password itself. Run it in a real terminal; it needs to prompt.

Also needed: `gh` logged in with push access to `sdenike/textmate` and `sdenike/homebrew-tap`, and
the Homebrew packages `bin/ci` names (`multimarkdown`, `gitleaks`, `mercurial`, `subversion`).

**Never write the Apple ID, the team identifier or the password into this repository**, a commit
message, an issue or a pull request. Refer to the keychain profile by name.

The secrets the old workflow used (`MAC_CERTIFICATE_P12`, `MAC_CERTIFICATE_PWD`, `APPLE_ID`,
`APPLE_ID_PWD`, `APPLE_TEAM_ID`, `HOMEBREW_TAP_TOKEN`) were deleted from the GitHub repository's
settings on 2026-12-27. Only `GITLEAKS_LICENSE` remains there, and nothing reads it.

## How users get the update

The app does **not** poll the GitHub Releases API. It fetches git's smart-HTTP
ref advertisement —
`https://github.com/sdenike/textmate.git/info/refs?service=git-upload-pack`,
what `git ls-remote` reads — set in `Applications/TextMate/src/AppController.mm`.
That endpoint is unmetered, so update checks cannot be starved by
`api.github.com`'s 60-requests-per-hour-per-IP quota.

From that advertisement `SoftwareUpdate` picks the highest `refs/tags/v*`
version (the beta channel includes `-beta` tags; the others skip them, so beta
users converge back onto stable once it catches up) and *derives* the asset URL
from the same host and path rather than querying for it:
`https://github.com/sdenike/textmate/releases/download/vX.Y.Z/TextMate-X.Y.Z.tbz`
(`OakUpdateAssetURLForVersion`). That is why the feed URL and `bin/release`'s
asset naming must stay in step — the updater assumes the convention.

The download installs only if the extracted bundle carries a valid Developer ID
Application signature whose Team Identifier matches the **running** app
(`Frameworks/SoftwareUpdate/src/OakDownloadManager.mm`). It then swaps the
bundle in place and relaunches. A build signed by a different team — or
unsigned — is refused.

**This is why the feed URL matters.** Until 2026-08-13 it pointed at
`textmatelives/textmate`, so this fork's users would have been offered a
different project's builds. The Team Identifier check meant those would have
been rejected rather than installed, but updates could never have succeeded.

## Gotchas

- **Merging a `CHANGELOG.md` change no longer publishes anything.** Until `bin/release` is run,
  `master` names a version that does not exist as a release.
- **The top entry wins.** Only the first `## ... (vX.Y.Z)` heading is read, so the new entry must be
  above the previous one.
- **`-revived` is mandatory**; `bin/release` stops on a version without it.
- **Tags are immutable here.** To re-release, bump to a new version; the script will not overwrite
  an existing tag.
- **A release built without the Developer ID** cannot be consumed by the updater (the trust gate
  requires the same team), so a `bin/deploy-local` build is never a release.
- **A freshly installed release registers its Quick Look extension only after the app has been
  launched once.** Check with `pluginkit -m -p com.apple.quicklook.preview`.
