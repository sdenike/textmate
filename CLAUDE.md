# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Where the plan lives

`HANDOFF.md` is the snapshot — current state, and its **Next** section holds the whole remaining
phase plan with the design spec's own wording quoted for each phase. `STREAM.md` is the newest-first
play-by-play; its top entry always says where the last session stopped. Read HANDOFF first, STREAM
only when you need the reasoning behind a decision. The design spec itself is
`docs/superpowers/specs/2026-08-12-textmate-revived-design.md`.

## Shared code hub

`~/Development/fauxframework` holds proven, app-neutral code and hard-won lessons shared by every
app (private repository `sdenike/fauxframework`). Its `CLAUDE.md` has the full rules.

- **Before writing anything general** (crypto, auth, caching, keychain, networking, design tokens,
  shared UI, build scripts), **and before spending more than a few minutes on a platform quirk or
  odd error**, run this with two or three different words (the job, the API name, the error text):

  ```sh
  git -C ~/Development/fauxframework pull -q --ff-only; ~/Development/fauxframework/scripts/find.sh <words>
  ```

  `HAVE` = open that one file and start from it. `NOT YET` = read it where it lives and lift it into
  the hub. `LESSON` = use it. `PENDING` = someone is on it. Never read `INDEX.md` whole or send a
  subagent to explore the hub.
- **Before ending a session:** bring general, tested code into the hub; add one line to
  `LESSONS.md` for anything that took more than 15 minutes to work out; push a fix to the hub when
  you fix hub-derived code.
- **Hub changes:** own git worktree, `scripts/check.sh`, commit own files by name, rebase, push.
  Leave nothing staged or unpushed. Commit and push this repository too, so hub rows point at real
  commits.

State on 2026-12-25: nothing in the hub replaces code here — its entries are Swift for iOS,
TypeScript and C, and this tree is Objective-C++ with small SwiftUI islands. 32 lessons from this
file were copied to the hub's `LESSONS.md`, and five "Not here yet" rows point at
`OakUIConstructionFunctions` (glass), `Xcode/scripts/gen_mate_version.sh`,
`bin/verify_resources.sh`, `bin/bench/` and `bin/build`. This repository's fork constraints (arm64
only, system Ruby 2.6.10, no copyleft-derived code into the hub) still apply to anything moved
either way.

## CI and releases run on this machine, not on GitHub

There are no workflows under `.github/` any more (removed 2026-12-26). The account's GitHub Actions
allowance is used up by its private repositories, and the symptom is not an error: a job queues for
15 minutes with no runner assigned (`runner_name` empty, zero steps) and is cancelled with no log.
Six macOS runs in a row went that way on two runner labels while Linux jobs started in seconds, which
read as a runner outage for a day. Do not add a workflow back.

- **`bin/ci`** is the gate: `gitleaks` over the whole history, the app build, then the 22 suites in
  its hand-maintained `TESTS` list. Logs land in `~/build/textmate-revived/ci/`, and a pass records
  the tested **tree** hash in `ci/passed` (only from a clean tree). Run it before merging to master.
  It deletes the built `TextMate.app` afterwards unless given `--keep-app`. It needs `multimarkdown`, `gitleaks`,
  `mercurial` and `subversion` from Homebrew: without `hg` and `svn`, `scm_test` fails 2 of 84 by assertion.
- **`bin/release`** publishes the version at the top of `CHANGELOG.md`: Developer ID build, re-sign
  of every Mach-O and nested bundle, notarize, staple, `.tbz`, GitHub release, Homebrew cask bump. It
  refuses unless the tree is clean, `HEAD` is `origin/master`, the tag is new and `bin/ci` passed on
  that tree. `bin/release --dry-run` stops after signing and publishes nothing. First used for
  `v3.0.0-revived.30` on 2026-12-26, end to end.
- **Merging a `CHANGELOG.md` change no longer cuts a release.** Nothing is triggered by a push; a
  release happens only when someone runs `bin/release`.
- The notarization login is a `notarytool` keychain profile (`textmate-notary` by default), stored
  once with `xcrun notarytool store-credentials`. The signing identity is looked up by hash at run
  time. Neither the Apple ID nor the team identifier appears in this repository.
- The six secrets the old workflow used were deleted from the GitHub repository settings on
  2026-12-27. Only `GITLEAKS_LICENSE` is still stored there, and nothing reads it.

Older sections below still say "CI" where they describe what the GitHub workflows did at the time.

**History after `d1f6a566` (2026-08-13) was rewritten on 2026-12-27** to take the team identifier, the Apple ID and
session trailers out of every commit; `STREAM.md` has the details. Hashes cited in the tracked files were updated, but a
hash from an old note, a pull request page or another clone may be from before: look it up in
`~/build/textmate-revived/history-rewrite/commit-map.txt`. Never merge or push a branch from a clone made before that
date, because it carries the old commits back in. A rewrite like that must stay partial (`--refs … ^<base>`): a full one
strips signatures and changes upstream's hashes.

## Fork constraints

This is `sdenike/textmate` (remote `origin`), a fork of `textmate/textmate` targeting macOS 26 /
Apple Silicon. `textmatelives` is a *separate remote* this fork merges from — not this repository.
Links in shipped docs must point at `sdenike/textmate`.

**`gh` resolves to upstream `textmate/textmate` in this clone, not to the fork.** It picks its
default repo by its own remote precedence rather than by `origin`, so `gh pr view 24` fails with
*"Could not resolve to a PullRequest with the number of 24"* -- upstream's numbering is in the
1400s and ours is not -- and `gh pr list` returns upstream's PRs. Nothing warns you, and the error
reads as a missing PR rather than a wrong repository. Worse, a number that happens to exist
upstream resolves to the wrong PR silently. **Pass `-R sdenike/textmate` on every `gh` invocation**
that touches PRs, runs, or releases.

Hard constraints declared by the maintainer:
- arm64 only — do not add x86_64 fallbacks
- System Ruby 2.6.10 only — no bundled Rubies, no downloads, no 1.8 compatibility code
- Forward compatible (macOS 26+); zero traces of Ruby 1.8 anywhere

## Build system

`TextMate.xcodeproj` is the build (Phase 2 replaced `./configure` + `bin/rave` + `ninja`
entirely — there is no other build path). It is generated, committed, and normally does not
need regenerating: `xcodegen generate --spec project.yml` only if `project.yml` itself changes.
`project.yml` is now hand-maintained directly; the `.rave`-reading generator that used to emit
it, `bin/rave2yaml`, was deleted along with the `.rave` files it read.

`xcodebuild -project TextMate.xcodeproj -scheme TextMate -configuration Release build` produces
the app; ⌘B works from inside Xcode too. The only build dependency is `multimarkdown`, installed
via Homebrew. (`boost` and `google-sparsehash` were listed here until 2026-08-14 but were removed
from the tree in v3.0.0-revived.6 — `Base.xcconfig:81` records dropping `/opt/homebrew/include`
along with them. Nothing includes either; the stale entry survived because boost happens to be
installed on the maintainer's machine.) Dependencies are not checked automatically the way
`./configure` used to check them — `Xcode/Base.xcconfig`'s `HEADER_SEARCH_PATHS` hardcodes
`/opt/homebrew/include`, so a MacPorts prefix does not currently work. `capnp` is **not** a
dependency — Cap'n Proto was removed by the textmatelives merge. `ragel` is also **not** a
dependency: `Frameworks/plist/src/ascii.cc` (formerly `ascii.rl`) is a hand-written ASCII plist
parser, ported from the ragel-generated state machine and verified byte-for-byte against it
across quoting, escaping, and unterminated-input edge cases before the switch.

The compiler config is C++20 (`CLANG_CXX_LANGUAGE_STANDARD = c++20`), ObjC ARC, deployment target
macOS 26.0, all set in `Xcode/Base.xcconfig`. Precompiled headers live in
`Shared/PCH/prelude.{c,cc,m,mm}`. `NULL_STR` is passed via `GCC_PREPROCESSOR_DEFINITIONS`. The
legacy `REST_API` macro (formerly `https://api.textmate.org`) was removed in PR #9; the fork
makes no `api.textmate.org` calls (see "Bundle delivery" below).

Header resolution: each framework's public headers are symlinked into `Xcode/include/<name>/`,
and a target's `HEADER_SEARCH_PATHS` lists only the `Xcode/include/<dep>` roots for frameworks it
actually depends on — this reproduces the old rave build's compiler-enforced dependency isolation
(a target cannot `#include` a framework's headers without declaring a dependency on it). See
`docs/benchmarks/2026-08-12-header-strategy.md` for why this shape was chosen over a flat `-I`.

Common commands:

```sh
bin/setup-hooks                    # ONCE per clone: installs the gitleaks pre-commit hook
bin/build                          # PREFERRED: builds TextMate via xcodebuild
bin/build <Framework>/test         # Build and run a framework's test suite (e.g. scm/test)
bin/build <target>                 # Build any other Xcode target (e.g. mate)
bin/deploy-local                   # Install the built app to /Applications, replacing the prior build

xcodebuild -project TextMate.xcodeproj -scheme TextMate -configuration Release build
```

**Prefer `bin/build` over bare `xcodebuild`.** An environment problem breaks Xcode's Ruby-based
script phases (`bin/gen_test` and `bin/gen_html` still shell out to system Ruby) with an error that
points at the wrong culprit, and `bin/build` guards against it: Ruby version managers (chruby,
rbenv, rvm) export `GEM_HOME`/`GEM_PATH`. The build's helper scripts run under system Ruby 2.6 via
`#!/usr/bin/env ruby` and then try to dlopen native gems built for a different Ruby, failing with
`Symbol not found: _rb_cArray (LoadError)`. That reads like a broken build; it is a leaked shell
environment.

Build output goes to `~/build/textmate-revived/xcode` — `SYMROOT`/`OBJROOT`/`SHARED_PRECOMPS_DIR`
are overridden in `Xcode/Base.xcconfig` because xcodebuild otherwise writes a launchable
`TextMate.app` into `<project>/build` inside the working copy, where Spotlight indexes it as a
duplicate.

`bin/deploy-local` **moves** rather than copies: it verifies the installed bundle's
`CFBundleIdentifier` matches what was built, then deletes the build copy, so no launchable
duplicate is left in the build tree. That costs a relink on the next build, not a full rebuild.
It reads `CFBundleIdentifier` from the freshly built app and refuses to replace a
bundle in `/Applications` whose identifier differs — it will not clobber an unrelated TextMate install.

**A `bin/deploy-local` build can never self-update, and that is correct.** Local builds are ad-hoc
signed (`CODE_SIGN_IDENTITY = -` in `Xcode/Base.xcconfig`), so they carry `Signature=adhoc` and
`TeamIdentifier=not set`. `OakDownloadManager` only installs an update whose Developer ID Team
Identifier matches the **running** app's, so Check for Updates downloads the release and then
refuses it with *"The downloaded update is not signed by the expected developer."* That is the
guard working — it is what stops a build signed by someone else replacing yours — not a signing
bug. Confirm which you are running with:

```sh
codesign -dv --verbose=2 /Applications/TextMate.app 2>&1 | grep -E 'Signature|TeamIdentifier'
```

To get a self-updating app, install the real release instead of a local build:

```sh
brew install --cask textmate-revived     # or download the .tbz from Releases
```

Self-hosted building (pressing ⌘B inside a running TextMate.app to rebuild TextMate itself, via
the optional Ninja bundle and `.tm_properties`' old `TM_NINJA_TARGET` mapping) no longer works —
neither ninja nor that mapping exist anymore. Build from Xcode or the command line instead.

**Swift compiles in this tree, and the bridge works in only one direction without care.** Measured
2026-08-18 by a throwaway spike on the `TextMate` app target, run before any island was designed.
`CLANG_ENABLE_MODULES = NO` does **not** block Swift — the Swift compiler's ClangImporter uses
modules internally regardless of that target-level Clang setting. `SWIFT_VERSION = 6.0` was already
set in `Xcode/Base.xcconfig` and needed no change, no other build setting had to be added, and no
Swift runtime is embedded: `Contents/Frameworks` stays absent because the runtime is ABI-stable in
macOS 26. Adding a `.swift` path to a target's `sources` in `project.yml` plus `xcodegen generate`
is the whole mechanism.

Four facts, each of which fails silently or misleadingly when you get it wrong:

- **Swift declarations must be `public`, not merely `@objc`.** An `internal @objc` class compiles,
  lands in the `.swiftmodule`, and is simply *absent* from the generated `TextMate-Swift.h`. The
  symptom is not "file not found" — the header exists and parses fine, all 383 lines of it, just
  with zero `@interface` in it. ObjC++ then fails with `use of undeclared identifier`, which reads
  like a typo rather than an access-level problem.
- **ObjC++ → Swift works.** `#import "TextMate-Swift.h"` from a `.mm` compiles and links; the
  mangled symbol and its ObjC thunk (`…greetingSSyFZTo`) both appear in the built binary.
- **Swift → ObjC++ does not, and cannot.** A bridging header is parsed as **C/ObjC, never ObjC++**,
  so C++ in it is a syntax error rather than an unsupported feature. Pointing one at
  `OakUIConstructionFunctions.h` yields `function definition declared 'typedef'` and `parameter
  'NSUInteger' was not declared, defaults to 'int'; ISO C99 and later do not support implicit int`.
- **This tree's ObjC headers do not stand alone either.** They take their AppKit and Foundation
  imports from `GCC_PREFIX_HEADER = prelude.mm`, and that prefix header is *not* applied when
  ClangImporter compiles the bridging header. `OakRolloverButton.h` alone produces `unknown type
  name 'NSNotificationName'`, `cannot find interface declaration for 'NSButton'` and `unknown type
  name 'BOOL'`.

So a bridging header here must be a **narrow, self-contained, pure-ObjC shim** — one that
`#import <Cocoa/Cocoa.h>` itself and declares only plain ObjC types, typically a protocol the Swift
island calls back out through. It is not a window onto the app's real headers. That shape was
verified to build alongside `import SwiftUI` in the same spike. Never point a bridging header at
`Xcode/include/<framework>/`.

## Architecture

Objective-C++. Low-level data structures and parsing are C++; AppKit/Cocoa surfaces are ObjC++ wrapping the C++ types. See `INTERNALS.md` for the buffer/layout/tree internals.

The two largest layers worth knowing:

- **Text core** — `Frameworks/buffer` (`ng::buffer_t`: text storage, lines, scopes, marks), `Frameworks/layout` (`ng::layout_t`: visual layout + drawing), `Frameworks/OakTextView` (`OakTextView`, `GutterView`, `OakDocumentView`). All built on `oak::basic_tree_t`, an AA-tree with binary-indexed offsets.
- **SCM** — Two-tier. `Frameworks/scm` (C++ `scm::shared_info_t`, `scm::info_t`, drivers under `src/drivers/`) does the actual `git status` work behind a per-instance dispatch queue and an FSEvents watcher. `Frameworks/FileBrowser/src/SCMManager.mm` (`SCMRepository`) is the ObjC consumer that subscribes via `info_t::push_callback`. The C++ side is the source of truth — do not reintroduce a parallel ObjC subsystem that re-runs git itself.

`Frameworks/HTMLOutput` was migrated from legacy `WebView` to `WKWebView` for macOS 26. The bundle-output bridge runs through three custom `WKURLSchemeHandler`s (`x-txmt-filehandle`, `tm-file`, `tm-system`) in `Frameworks/HTMLOutput/src/helpers/`. `tm-system` is the synchronous variant required by the git bundle's commit dialog.

### Liquid Glass (Phase 6)

`Frameworks/OakAppKit/src/OakUIConstructionFunctions` — the shared UI-construction header, imported
by 46 files — gained the glass vocabulary on 2026-08-14:

```objc
NSGlassEffectContainerView* OakCreateGlassContainer (CGFloat spacing = 0);
NSGlassEffectView*          OakCreateGlassBackground (NSGlassEffectViewStyle style, NSColor* tint = nil);
struct OakGlassMetrics { CGFloat cornerRadius; NSEdgeInsets contentInsets; };
OakGlassMetrics             OakGlassChromeMetrics ();
NSView*                     OakWrapInGlass (NSView* bar, NSGlassEffectViewStyle style);
```

**Adoption is complete: `NSVisualEffect` no longer appears anywhere in the tree.** All 12 sites
moved across, finishing at `fba3c3ed`. Design:
`docs/superpowers/specs/2026-08-14-liquid-glass-design.md`.

**`OakWrapInGlass` is the one to reach for**, and 8 of the 10 adoption sites use it — the file
browser's header and actions bars, the HTML output and editor status bars, the pasteboard chooser,
the filter-list chooser, the choice menu, and the Bundles prefs footer. It exists because a bar
cannot simply gain a glass subview and keep adding controls to itself: `NSGlassEffectView` guarantees
placement only for `contentView`, and the SDK header is explicit that "arbitrary subviews aren't
guaranteed specific behavior with regard to z-order in relation to the content view or glass effect".
So it moves the controls into a holder that becomes the glass's `contentView`, pins the glass to the
bar's four edges, and **returns the holder**. Add controls to the return value, never to `bar`.

The remaining two call `OakCreateGlassBackground` directly because they are single controls rather
than bars: `OakToolTip` and `OakKeyEquivalentView`.

**Two of the five entry points have no production caller, and one of those is a real gap.**
`OakGlassChromeMetrics` is called only by `OakCreateGlassBackground` itself (and tests) — fine, that
is the contract working. `OakCreateGlassContainer` is called only by tests, which means **no adjacent
glass surfaces are currently merged** — including the file browser's header and actions bars, the
exact case the header's own comment cites as the motivating example. Merging needs a container with
non-zero `spacing` whose `contentView` holds both glass views. If a seam shows between two stacked
bars, this is why; it is unbuilt, not broken.

`OakGlassChromeMetrics()` currently returns `cornerRadius = 12` and `contentInsets = {8, 12, 8, 12}`.
`OakKeyEquivalentView` deliberately overrides the radius to 8 — at 22 points tall, anything from 11
up clamps to a full capsule.

Three facts about the SDK that the constructors encode, each of which is easy to get wrong:

- **`NSGlassEffectView` hosts content through its `contentView` property**, not by adding subviews.
- **A container merges adjacent glass only with a non-zero `spacing`.** Apple's header: the default
  of zero "is sufficient for batch processing eligible glass effect views, while *avoiding
  distortion and merging effects* for other views in close proximity." Merging also applies to
  descendants of the container's `contentView`, not to direct subviews.
- **`OakGlassChromeMetrics().cornerRadius` is applied by `OakCreateGlassBackground`.**
  `contentInsets` has no counterpart property on `NSGlassEffectView` — it is advisory data for
  callers building constraints.

The header documents that contract but says nothing about how the view behaves under Auto Layout,
which is the only thing an adoption site needs. The spec's **"Verified behaviour of
`NSGlassEffectView`"** table records that, measured against real AppKit rather than inferred. Read
it before adopting glass anywhere. The two that otherwise cost an afternoon each: `contentView`'s
`superview` is a private `ContentHolderView` and **not** the glass view, and a glass view with no
`contentView` has a `fittingSize` of `0 × 0`, so a glass backdrop without content silently
collapses.

Two facts about verifying glass, both established by measurement on 2026-08-14 and both easy to get
backwards:

- **`-AppleInterfaceStyle Dark` on the command line does not force appearance.** The value does land
  in `NSArgumentDomain` and `stringForKey:` returns it, but AppKit takes `effectiveAppearance` from
  the system setting and ignores it — so a screenshot harness built on it renders both "appearances"
  identically while passing. `NSApp.appearance` is the only mechanism that works, and the generated
  test runner creates no `NSApplication`, so a harness must call `sharedApplication` itself or the
  assignment is a silent no-op on nil.
- **Glass does render into an offscreen `cacheDisplayInRect:`**, with no visible window, no
  activation policy, and no screen-recording permission. The same view with and without a glass
  subview differs by 0.44 mean absolute RGB inside the glass rect while the region outside it is
  bit-identical, and live `screencapture` of the same window agrees to within 0.015. That is why the
  Liquid Glass increments verify with a headless render test rather than manual screenshots.

Two traps found while adopting glass on the first real control, both of which pass every test:

- **Handing a view to `NSGlassEffectView.contentView` makes AppKit pin it to fill the glass**, so
  the content's own intrinsic height propagates up and can override the *host* control's declared
  size. `OakKeyEquivalentView` silently shrank from 22 points to 16 this way. If a control has an
  `intrinsicContentSize` and gains a glass background, pin its size explicitly — at priority 999
  rather than required, so a host that sets its own still wins — and put a plain holder view between
  the glass and the real content so the content keeps its natural height instead of stretching.
- **A test binary is not the app.** Images loaded from a framework bundle (`OakCreateCloseButton`'s,
  for one) do not resolve in a bare test runner, and `NSButton` quietly falls back to drawing its
  default "Button" title. Renders produced by `OakAppKit_test` are therefore representative of
  layout and material, not of every subview. Check bundle-loaded imagery in the running app.

**The tab bar is an `NSTitlebarAccessoryViewController`, and three of its layout properties do
nothing.** `DocumentWindowController.mm` puts the tab bar in the window's titlebar row with
`layoutAttribute = NSLayoutAttributeRight` — the default, `Bottom`, gives it a separate strip below
the titlebar, and that attribute is the *entire* mechanism. `titlebarAppearsTransparent`,
`titleVisibility` and `NSWindowStyleMaskFullSizeContentView` were each measured and none of them
moves the accessory into that row. (`titleVisibility = Hidden` is still set, but only so the document
title does not sit behind the tabs.)

A `Right` accessory sizes from its view's **frame**, and measured against real AppKit:

- it does **not** stretch the view to the window width;
- an Auto Layout **width constraint on that view has no effect** — the view stays 0 wide;
- **`autoresizingMask = NSViewWidthSizable` has no effect either** — resize the window and the view
  keeps its old width and right-aligns.

So `_tabBarContainer` is frame-sized and maintained by hand in `windowDidResize:`. That looks like
something to clean up into a constraint; it is not. The traffic lights end at x = 69, so the tab
bar's leading inset is 77, derived at runtime from the zoom button's frame rather than hardcoded so
it collapses to 0 in full screen.

**Dragging the window by the empty tab bar depends on `mouseDownCanMoveWindow`, and macOS 27
changed what that needs.** The empty space right of the last tab is a background `OakTabView` with a
nil `tabItem`; its `mouseDragged:` calls `performWindowDragWithEvent:`. Measured on macOS 27.3,
2026-12-25, with synthetic drags (`cliclick`) against the deployed app:

- With `-[OakTabBarView mouseDownCanMoveWindow]` returning `NO` (as it did since upstream), the
  call is reached and **silently does nothing** — only the 77-point strip by the traffic lights
  moved the window. The background view answering `YES` by itself is not enough; the bar must too.
- With a constant `YES`, the drag works and AppKit treats the bar as titlebar, so it also handles a
  double-click on empty space itself (zoom or minimize, per System Settings).
- AppKit reads the answer **when the mouse-down is dispatched**, before any handler runs. Setting a
  flag in `mouseDown:`, or only around the `performWindowDragWithEvent:` call, has no effect.

So both overrides answer `YES` (the background `OakTabView` only when its `tabItem` is nil; real tabs
answer `NO` and are torn off instead). **The background view has no `doubleAction` any more.** Upstream
opened a new tab on a double-click there, and for one release (`.30`) the overrides answered `NO` on the
second click to keep that; the maintainer asked for standard title bar behaviour on 2026-12-26, so the
double-click now belongs to AppKit. Do not restore `newTab:` there: with `YES` in force it would both
open a tab and zoom. The event
handed to `performWindowDragWithEvent:` is the stored mouse-down, as `NSWindow.h` asks. `lldb`
cannot attach to the ad-hoc local build to trace AppKit here ("Not allowed to attach"), so the
above is from behaviour, not from a backtrace.

**Framework artwork must be flattened into the app bundle, and the glob has been wrong twice.**
`Xcode/scripts/assemble_resources.sh` copies images from `Frameworks/` into `Contents/Resources/`,
because the frameworks are statically linked and `+[NSImage imageNamed:inSameBundleAsClass:]`
resolves through `+[NSBundle bundleForClass:]` to the app bundle itself. A miss is **silent** — the
control just draws empty.

Artwork lives in `gfx/`, `resources/` **and** `icons/`, in `.png`, `.pdf` **and** `.tiff`. The
v3.0.0-revived.18 fix globbed only `gfx/*.png` and missed 40 files, including the entire gutter icon
set, which is PDF. Never verify this with a threshold ("at least N images present"); compare the sets:

```sh
APP=~/build/textmate-revived/xcode/Release/TextMate.app/Contents/Resources
comm -23 <(find Frameworks -type f \( -name '*.png' -o -name '*.pdf' -o -name '*.tiff' \) \
             -not -path '*/tests/*' -exec basename {} \; | sort -u) \
         <(ls "$APP" | sort -u)          # must print nothing
```

**The glob has now been wrong three times, and the third was not about images at all.**
`assemble_resources.sh` matched only `*.png`, `*.pdf`, `*.tiff`, so **every other resource type in
every framework was silently dropped** from Phase 2 onward — xibs, plists, xslt, html, js. Confirmed
missing from shipped builds while referenced by live code: `Charsets.plist`
(`OakEncodingPopUpButton.mm`), `svn_status.xslt` (`scm/src/drivers/svn.cc`), `bindings.plist` and 36
`.icns` (`TMFileReference.mm`), `HTMLOutputWKWebView.js` and `error_not_found.html`
(`HOBrowserView.mm`), plus **12 xibs that were never compiled at all** — Terminal preferences, the
whole Bundle Editor (8), `CustomizeEncodings`, `Pasteboard Selector`, `TabSizeSetting`.

The symptom is always silence: the pane renders empty, the popup has no entries, the feature just
does nothing. The Terminal preferences pane looked like a click that failed to register; it was
actually an empty view being pinned to `fittingSize` of 0x0 by `OakTransitionViewController`, with
the previous pane still visible underneath.

Flattening relies on every resource basename under `Frameworks/` being unique. **`bin/verify_resources.sh`
now checks the whole set difference at build time** and fails when anything does not ship, so this
class of bug cannot recur silently.

For a collision check by hand, use NUL delimiters — the obvious form is wrong:

```sh
# WRONG: splits on spaces, so "Bookmark Hover Add Template.pdf" yields false positives
find Frameworks -name '*.png' -o -name '*.pdf' | xargs -n1 basename | sort | uniq -d

# RIGHT
find Frameworks -type f -print0 | xargs -0 -n1 basename | sort | uniq -d
```

**`assemble_resources.sh` copies but never deletes, so an incremental build keeps resources you
removed from the source.** After the About window's Contributions page was deleted on 2026-08-16,
`** BUILD SUCCEEDED **` still produced a bundle containing the stale 1,536 KB `Contributions.html`
and its `js/` directory — the script regenerates `About.html`, `Legal.html` and `CHANGELOG.html`
and simply leaves anything else already sitting in `Resources/` untouched. The bundle measured
*larger* after the removal, not smaller.

CI builds clean so releases are unaffected, but any local measurement of bundle size, and any check
that a resource is really gone, must delete the target directory first:

```sh
rm -rf ~/build/textmate-revived/xcode/Release/TextMate.app/Contents/Resources/About && bin/build
```

The size only dropped — 27,704 KB to 26,164 KB — once that was done. Treat a size figure from an
incremental build as an upper bound, never as evidence a resource was removed.

**Check Reduce Transparency before drawing any conclusion from a screenshot.** macOS flattens every
vibrancy and glass material at the compositor when it is on:

```sh
defaults read com.apple.universalaccess reduceTransparency    # 1 = on, and glass will look flat
```

This machine had it **on** through most of the Liquid Glass work and the maintainer turned it **off**
on 2026-08-15, so notes written before then describe a flattened rendering. Do not assume either
state; run the check.

While it is on, glass still renders as a distinct rounded surface, so screenshots confirm geometry,
layout and control placement — they **cannot** confirm that a surface looks translucent, and a
flat-looking material is not evidence that the material is wrong. This already produced one false
claim in the spec (that `NSVisualEffectMaterialTitlebar` does not map to glass on macOS 26), since
retracted.

Renders are verified by looking at them, not only by checking them. The first batch from the
snapshot harness had four distinct checksums at exactly the right dimensions and was still useless —
the glass had no backdrop to refract and a placeholder button covered the text. Checksums prove the
render *varied*; only looking proves it is *right*.

The deployment target is macOS 26.0, so never write `@available(macOS 26, *)` guards or
`NSVisualEffectView` fallbacks around these — every branch would be dead code. Third-party examples
(iTerm2's included) carry such guards; do not copy them.

`OakTextView`'s own drawing is deliberately out of scope: text needs an opaque backdrop.

### Setup Assistant (Phase 6)

`Applications/TextMate/src/SetupAssistant/` is the onboarding island: a three-step SwiftUI wizard
(welcome, appearance, bundles) that replaces `FirstLaunchBundleInstaller`'s modal window at first
launch and is re-runnable from `Help → Setup Assistant…`. Gated by a new `didRunSetupAssistant`
default (`SetupAssistantGating.h`) rather than a reuse of the legacy
`kUserDefaultsDidPromptForDefaultBundlesKey` — every existing user already has the old key set, and
reusing it would hide the assistant from exactly the people the appearance step exists for. The Help
entry point never consults that gate; it always shows.

**`TextMate-Bridging-Header.h` reaches only `SetupAssistantTypes.h`, and that header must stay a
narrow, self-contained, pure-ObjC shim** — the constraint the Swift section above establishes in
general (ClangImporter compiles a bridging header as C/ObjC only, with no prefix header, so
anything it imports must stand alone). `SetupAssistantTypes.h`'s own file comment states the rule
it follows: no C++, nothing under `Xcode/include/`, `#import <Cocoa/Cocoa.h>` for its own needs
rather than relying on a prefix header supplying it. `TMThemeChoice` and `TMBundleChoice` are plain
Objective-C mirrors of `theme_ptr` and `BundleSpec` for the same reason — neither real type can
cross this header, one being C++ and the other living behind `Xcode/include/`.

**`SetupAssistantCore` exists as its own `library.static`** (`SetupAssistantTypes.mm`,
`SetupAssistantGating.mm`) because `TextMate_test` compiles only `bin/gen_test`'s generated runner
(see Tests below) — anything the runner's tests exercise has to come from a library both `TextMate`
and `TextMate_test` link, the same shape `PreferencesMigration` already used. `t_setup_assistant.mm`
reaches the gating predicate and the never-suggest merge through it. `SetupAssistantWindowController.mm`
and the SwiftUI view itself stay out of that library and in the `TextMate` app target's own
sources instead — they need AppKit/SwiftUI, which a lightweight test tool has no reason to carry —
so the window controller's C++ theme extraction is verified by hand rather than by this suite.

### Settings panes as SwiftUI islands (Phase 6)

`Frameworks/Preferences` keeps its **AppKit shell** — `Preferences.mm` owns the window, toolbar,
pane switching, key equivalents and persistence, and is deliberately untouched. Each *pane* is
ported individually: its `loadView` installs an `NSHostingView` and the SwiftUI content lives in
Swift. Five are done — Software Update, Projects, Variables, Files, Terminal. Bundles is not.

The design is `docs/superpowers/specs/2026-08-20-settings-swiftui-panes-design.md`. Read it before
porting another pane; it records why About was dropped entirely and why the order is what it is.

**Seven things here are non-obvious and each has already cost a build cycle or a shipped defect.**

- **Every ObjC++ bridge function needs `extern "C"`** (`#ifdef __cplusplus` … `}`). Without it the
  definition gets a C++-mangled symbol while Swift's plain-C parse of the bridging header expects an
  unmangled one — nine undefined symbols at link. **`Preferences_test` cannot catch this**: its tests
  call the same functions from ObjC++, which mangles identically. Only a full `bin/build` exposes it.
  `SettingsSupportBridge.h` carried this defect latent on master for two panes.
- **Audit nullability explicitly with `_Nonnull`/`_Nullable`.** An unaudited `NSString*` imports into
  Swift as `String?`, not `String!`. The bare `nullable`/`nonnull` contextual keywords **fail to
  parse** in the bridging header's plain-C compile — `unknown type name 'nullable'` — so the
  underscore spellings are mandatory here.
- **The pane is sized from `fittingSize`** (`OakTransitionViewController.mm:42`), which sizes the
  *window* and clamps to the screen. A SwiftUI `Table` has **no intrinsic size in either direction**:
  the Variables pane measured 154×399 without an explicit frame, and with a `minHeight` its height
  tracked the row count — 9 rows 454, 40 rows 1074 — clamping the window and putting the add/remove
  buttons off-screen. Give a table pane a fixed `.frame(width:height:)` and let it scroll internally.
  Measure `fittingSize` at several row counts and confirm it is constant.
- **`settings_t::set` is expensive and non-atomic.** It does two full `read_file` parses then
  `fopen(global_settings_path(), "w")` — a truncate-and-rewrite. A SwiftUI `TextField` fires its
  binding setter **per keystroke** (measured: 30 calls for 9 characters), so binding one straight to
  `settings_t` rewrites the user's global settings on every character, and a crash inside any one
  leaves it empty. Commit on Return, focus loss **and window close** — Settings is a shared singleton
  window whose view is never removed, so without a `willCloseNotification` hook the edit is lost.
- **`SettingsPane`** (`SettingsFormStyle.swift`) is the shared wrapper; use it rather than `Form`
  directly, so "uniform and modern" stays one decision. Its `.scrollDisabled(true)` is right for a
  form — a tall form should grow `fittingSize` rather than clip — and does **not** reach a `Table`'s
  own scroller.
- **Hosting an AppKit control is sometimes correct.** `OakEncodingPopUpButton` stays and is hosted
  via `NSViewRepresentable`: its API is one property, but it reads `Charsets.plist` and maintains a
  user-customisable subset, so rebuilding it means rebuilding `CustomizeEncodings.xib` too. It
  reports `intrinsicContentSize` 206×24, so no zero-size trap — but a hosted control does not inherit
  `LabeledContent`'s trailing alignment and needs placing explicitly.
- **A `Text` with no width constraint reports its UNWRAPPED width as `fittingSize`, the mirror image
  of the zero-size trap above.** The Terminal pane's two descriptive paragraphs, given only
  `.fixedSize(horizontal: false, vertical: true)` to make them report a real wrapped height, measured
  a 744-point-wide pane instead of the ~490 every sibling pane settles at: `fittingSize`'s query
  proposes unbounded width, and `fixedSize(horizontal: false, …)` passes that straight through rather
  than capping it, so the paragraph reports its ideal *unwrapped* single-line width instead of
  wrapping. Adding `.frame(maxWidth: 400, alignment: .leading)` ahead of the `fixedSize` call fixed it
  back to 490×498, matching the family — a long paragraph in a form needs an explicit width cap, not
  just a height fix.

**Negated checkboxes are the recurring trap.** Several panes bind a positively-phrased label to a
`disable…` key through `NSNegateBooleanTransformerName` — Projects and Files have three each, and
Terminal has one key doing it three ways (the "Accept rmate connections" checkbox's value, plus the
port field's and the interface popup's `enabled`). A lost negation silently inverts the setting while
the checkbox looks correct, and no test in this tree can catch it. Verify by `defaults export`,
toggling every control, exporting again and diffing.

**`Preferences_test` exists now** (it did not before Phase 6) and is wired into
`bin/ci`'s hand-maintained `TESTS` list — **new `<name>_test` targets
must be added there by hand**, as that file's own comment says. Testable logic lives in
`PreferencesSupport`, a small `library.static`, because the full `Preferences` library drags AppKit,
`settings_t` and a dozen frameworks into a test tool that needs none of them.

## Tests

CxxTest-style, but home-grown: `bin/gen_test` reads each `tests/t_*.{cc,mm}` file, finds top-level `void test_*()` functions, and emits a single runner with `main()`. Assertions are `OAK_ASSERT`, `OAK_ASSERT_EQ`, `OAK_ASSERT_NE`. Filesystem fixtures use `test::jail_t` from `Frameworks/test`.

Each framework's `<name>_test` Xcode target generates its runner via an `Xcode/scripts/gen_test.sh <name>` build-phase script, which itself globs `Frameworks/<name>/tests/t_*.{cc,mm}` (or `vendor/<name>/tests/` for vendor targets like Onigmo) — there is no more `default.rave` `tests` directive declaring that glob per framework. Run via `bin/build <framework>/test`, or `xcodebuild -project TextMate.xcodeproj -target <framework>_test -configuration Release build CODE_SIGNING_ALLOWED=NO` followed by running the produced binary directly.

Runner flags (parsed by the generated runner via `getopt_long`, `bin/gen_test:155-189`):
- `-v` verbose, `-m` measure, `-r N` repeat, `-b` benchmarks, `-p`/`--parallel`, `--no-parallel` (`-P` is not actually wired despite the runner's own usage text — its getopt string is `"bmpr:vhV"`)

**Eight** frameworks' test runners are `.mm` (buffer, document, BundlesManager, FileBrowser, ns, encoding, SoftwareUpdate, and OakAppKit) and call Cocoa APIs that assert `NSThread.isMainThread`; `bin/build` and CI pass `--no-parallel` for exactly those eight. The first seven match what ninja's `RunTest` rule did; `OakAppKit_test` was added 2026-08-14 for the Liquid Glass work and postdates that baseline, so `gen_test.sh`'s own comment still names only seven. **Do not force it universally** — `settings_test`'s `t_track_paths.cc` depends on real wall-clock time passing between filesystem operations across concurrently running tests and reliably fails 1/9 under forced serial execution despite passing under the (parallel) default; found by testing, not assumed.

There is no name-based test filter. To run a subset, either run the test binary directly (`~/build/textmate-revived/xcode/Release/<name>_test -v`) or temporarily edit the test source.

Each `<name>_test` target's **only** source is the runner `gen_test.sh` generates into
`$(DERIVED_FILE_DIR)`; that runner is what pulls in `tests/t_*.{cc,mm}`. Until 2026-08-14 those 28
script phases declared `outputFiles:` and no `inputFiles:`, so Xcode skipped regeneration whenever
the output already existed and never noticed a test file had changed — **adding or editing a test
did nothing while the suite reported green**. Reproduced at the time: appending a test asserting
`false` still gave `** BUILD SUCCEEDED **` and `2 tests passed`. All 28 phases now carry
`basedOnDependencyAnalysis: false`, the same pattern the resource-assembly phases use, so the runner
is regenerated on every test build. If you ever see a test you just wrote pass without running,
check that key first.

`gen_test.sh` then **compares before replacing** — `cmp -s "$out~" "$out"` — and only moves the new
runner into place when its contents differ. Both halves are needed and they fix opposite problems:
the always-run phase stops a changed test being missed, while the comparison stops an unconditional
`mv` bumping the generated file's mtime on every build, which would force a recompile and relink of
every test target every time — a real cost on targets with large dependency lists (`document_test`,
`FileBrowser_test`, `TextMate_test`). Remove either half and you trade one problem for the other.

Tests that shell out to git must call `git init -b master` (not bare `git init`) — modern git's `init.defaultBranch` defaults to `main` and breaks tests that assume `master`.

**`bin/gen_test` wraps each test file in `namespace <filename> { … }`.** Four consequences worth
knowing before they cost you an afternoon. `OAK_ASSERT_EQ` stringifies both operands on failure, so
asserting on a type with no `to_s()` fails to compile — define an overload in the test file, as
`t_OakCompareVersionStrings.mm` does for `NSComparisonResult`. But defining one inside that implicit
namespace **hides the global `to_s` overloads from unqualified lookup**, which breaks unrelated
assertions elsewhere in the same file with a confusing error. Add `using ::to_s;` near the top when
you introduce a local overload.

Third, and absolute: **a test file cannot declare an Objective-C class.** Objective-C forbids
`@interface` and `@implementation` inside a C++ namespace, and the wrap is unconditional with no
escape hatch (`bin/gen_test:14,17-19,29`). A tree-wide grep confirms no `t_*.mm` anywhere declares
one. A test needing a custom `NSView` subclass has to get it from the framework under test, or the
test has to be restructured to avoid one — reaching for a separate non-globbed source file means a
`project.yml` change, so exhaust the alternatives first.

Fourth — the one that bites when you copy an assertion between files — **a `to_s` overload defined
in one test file is invisible to its siblings in the same target**, because each lives in its own
namespace. The symptom is `no viable 'begin' function`, from the generic `to_s(_T const&)` fallback
trying to iterate the operand, and it reads as though the assertion itself is wrong when the
identical line compiles fine one file over. Found 2026-08-14 moving
`OAK_ASSERT_EQ(view.style, NSGlassEffectViewStyleRegular)` from `t_glass.mm`, which defines the
overload, into `t_key_equivalent_view.mm`, which does not. Prefer `OAK_ASSERT(a == b)` over
duplicating the overload into the second file.

**Never use `OAK_ASSERT_EQ` on a raw Objective-C object pointer.** Use `OAK_ASSERT(a == b)`. There
is no `to_s` overload for `NSView*` and friends, so the comparison silently resolves to
`bin/gen_test`'s generic `to_s(_T const&)`, which range-fors over the pointer. It compiles — you get
only a `may not respond to 'countByEnumeratingWithState:objects:count:'` warning — but when that
assertion *fails*, `to_s` throws `NSInvalidArgumentException`, and the generated runner catches only
`std::exception const&`. The binary aborts with SIGABRT (exit 134) instead of reporting which test
failed, so the assertion actively destroys the information it exists to give you. That warning is
the tell. `OAK_ASSERT_EQ` is fine on numbers, `BOOL`, `std::string` and anything else with a real
`to_s`.

**`scm_test` hung CI twice, and the cause was a test helper waiting on nothing.** Fixed
2026-08-25 in `Frameworks/scm/tests/t_gutter_diff_integration.cc`; the shape is worth knowing
because it is easy to write again.

The helper waited for `compute`'s completion with `while(!done) CFRunLoopRun();`. **`CFRunLoopRun`
returns immediately when the runloop has no input sources**, so that is not a wait — it is a
busy-spin with nothing bounding it and nothing failing it. The binary finishes locally in under 10
seconds (82 of 84, the 2 being the documented `hg`/`svn` skips), but CI twice burned the full
`timeout-minutes: 30` and was killed with `Terminate orphan process: pid (...) (scm_test)` roughly
23 minutes after the last line of build output, with **no test results at all** — the runner prints
only at the end, so a killed job names no test. The second was on a branch whose diff touches
nothing under `Frameworks/scm/`.

**A deadline alone does not fix it.** `CFRunLoopRunInMode` returns `kCFRunLoopRunFinished`
immediately in the same situation, so a deadline-only loop still pegs a core until it expires. The
loop has to check that return value and back off:

```cpp
CFAbsoluteTime const deadline = CFAbsoluteTimeGetCurrent() + 10;
while(!done && CFAbsoluteTimeGetCurrent() < deadline)
{
    if(CFRunLoopRunInMode(kCFRunLoopDefaultMode, 0.05, true) == kCFRunLoopRunFinished)
        usleep(10000);
}
OAK_ASSERT(done);
```

The assertion carries as much weight as the deadline. Without it the helper returns a
default-constructed `result_t` on timeout and the failure surfaces as confusing value mismatches
downstream instead of naming the real problem. `scm::wait_for_status` (`scm.cc:459`) already had
this shape, defaulting to 30 s at `scm.h:58`.

Verified by disabling `compute` so the callback could never fire: the suite failed in ~11 s rather
than hanging. Note that `scm_test`'s runner is a `.cc` runner and therefore runs **parallel** — it
is not one of the eight forced to `--no-parallel` — so three affected tests' deadlines overlap
rather than summing.

A survey of `dispatch_sync`, `dispatch_semaphore_wait`, `CFRunLoop*`, `sleep`, `waitpid` and the ten
`io::exec` git/hg/svn shell-outs found no other unbounded wait in `scm`. If a hang recurs anyway, it
will now at least name a test.

## Performance (Phase 7)

Two hot paths dominate opening a file, and both are now fixed. Read this before
optimising anything here — several plausible-looking changes were measured and
rejected, and the reasons are not obvious from the code.

**`bundles::value_for_setting` (`Frameworks/bundles/src/wrappers.cc`) memoises its
query, and the bound matters.** It discarded the *entire* cache past 1000 entries;
a real 1 MB C++ file produces ~61,000 distinct scope contexts, because nesting
extends the scope path, so the cache filled, wiped and refilled without ever
paying off. Raised to 50000 — a 1 MB reopen went from 15,559 ms to 5,820 ms.

**Do not key that cache on `scope_t::hash()`.** It looks like the obvious
improvement over building a string key, and it measured **13× slower**.
`scope.cc:16` XOR-chains each node's atoms into its parent's hash; XOR is
self-cancelling and scope paths repeat atoms whenever constructs nest, so distinct
scopes collapse onto shared values and `unordered_map` lookups degenerate into
linear bucket walks. The hash is fine as a change detector, unusable as a bucket
key. The expensive-looking string key distributes properly and is load-bearing.

**`scope::selector_t::does_match` has a fast-reject** (`Frameworks/scope/src/match.cc`).
`path_t` precomputes its literal first scope component at parse time, and
`does_match` scans the ancestor chain for it before running the recursive matcher.
It scans the **whole chain, not just the root** — an unanchored path's first
component may match below the root, which is how `source.php` matches a scope
rooted at `text.html.php`. A root-only check would silently break every embedded
language. It falls back to the full matcher for any `*` in the first component and
for parenthesised sub-selectors.

**Deferring work off the main thread is not the lever it appears to be.**
`initiate_repair` (`Frameworks/buffer/src/parsing.cc`) already parses on a background queue and bounces
the completion back every ~10-20 lines, so the main thread answers Apple Events in
~470 ms during a load *without* any change. Deferring the symbol list until after
first paint was implemented twice, correctly, and measured flat both times.

**Batching the parser's dispatch measured flat — the third such result here.**
`initiate_repair` (`Frameworks/buffer/src/parsing.cc`) parses **exactly one line per invocation**,
each costing a `dispatch_async`, a `CFRunLoopPerformBlock`, a `CFRunLoopWakeUp` and a `substr` copy.
A 64,219-line buffer is 64,219 round-trips, and cutting that to 5,838 — **11× fewer** — moved the
wall clock from a median of 1.0385 s to 1.034 s, inside a 2.9% spread. Reverted.

So dispatch overhead is not the cost. What remains, on the evidence, is the **synchronous
continuation**: `update_scopes` → `did_parse` → `symbols_t::did_parse` → `bundles::value_for_setting`.
That fires every `limit_redraw` lines regardless of how the parse is dispatched, which is exactly why
batching could not help it.

**`limit_redraw` is not a batch size, whatever it looks like.** Trace the recursion through
`update_scopes` (`parsing.cc:83-113`) and it only counts down to gate how often `did_parse` fires;
every step still goes through `initiate_repair`'s own dispatch for a single line.

**`wait_for_repair` cannot be used to exercise the async parser.** It *cancels* any in-flight
dispatch and reparses inline, so a test built on it never touches `initiate_repair` at all. The
headless benchmark added alongside this result pumps a runloop until a `did_parse` callback confirms
full coverage instead.

**A benchmark that runs is not a benchmark that measures.** The first version of
`t_parse_benchmark.cc` produced stable, believable timings and was useless for the question it was
built to answer. Its grammar was flat — six sibling patterns, no nesting — so the 1 MB fixture
generated **7 distinct scope contexts**. A real 1 MB C++ file generates ~61,000, because nesting
extends the scope path and combinations compound.

Consequence: `bundles::value_for_setting` was **0% of samples**, the settings cache never came within
three orders of magnitude of its 50000 bound, and the whole `query` → `does_match` path the Phase 7
work targeted was untouched. It could neither confirm nor refute anything about that code. The fix
was to make the grammar nest (`namespace` → `class` → `function` → block, scope names spliced from
begin-captures, the same technique `C.tmbundle` uses) and to generate correspondingly nested,
uniquely-named source. It now yields **66,436 distinct contexts**, with a floor assertion so it
cannot silently regress to 7.

**That still was not enough**, and the second gap is subtler: the fixture registered **zero Settings
items**, so `bundles::query()` had nothing to scan and never reached selector matching at all. The
population matters as much as the count — measured against the real install, there are **272 Settings
items across 54 bundles** (169 bare selectors, 51 descendant, 28 comma-separated, 10 with `&|-`, 3
parenthesised, 3 with `L:`/`R:`/`B:`, 1 wildcard). A fixture of only trivial selectors would flatter
the fast-reject, which explicitly falls back to the full matcher for `*` and parenthesised
sub-selectors.

**Only 53 of those 272 declare `showInSymbolList`** — and that is the only setting `did_parse`
queries. 53 selectors × 66,436 contexts is where the historical "~3.25M evaluations" figure comes
from.

**The `does_match` fast-reject is confirmed to work, by controlled experiment rather than inference.**
With it, runs cluster at a median of 1.096 s; with it scratch-reverted, **10 of 10** runs landed in a
~2.10 s cluster and never in the fast one. It now accounts for ~4.3% of main-thread samples, down
from the 72% the pre-fix profile recorded. That is the Phase 7 work doing its job, and it is the
first time anything in this repo has actually tested it.

Three traps in profiling this, each of which silently produces a wrong answer rather than an error:

- **`sample` returns an empty call graph with no error** on a locally-built binary when Developer
  Mode is off — headers present, nothing between them. The binary is adhoc/linker-signed with no
  `get-task-allow`, so `task_for_pid` is denied. `sudo` alone is **not** sufficient;
  `DevToolsSecurity -enable` is what makes it work. Check `DevToolsSecurity -status` before believing
  an empty profile.
- **`cache_search` has no symbol at `-Os` with ThinLTO** — it is inlined into `bundles::search`,
  confirmed with `nm`. Its absence from a profile is a symbol artifact, not evidence it is cheap.
- **This machine's timings are bimodal** — roughly 1.10 s and 2.10 s clusters for identical builds,
  reproduced with the old fixture too, so it predates any of this work. Report clusters, not just a
  median, or a run that lands in the wrong cluster reads as a regression.

**The honest conclusion on open time: it is close to what this architecture gives.** Three plausible
changes have now measured flat — deferring the symbol list twice, and batching the parse dispatch.
The two Phase 7 fixes did the real work, and both are now confirmed effective against a realistic
workload.

**There is a headless benchmark now: `bin/build buffer/test` then `buffer_test -b`.** It builds a
synthetic ~1 MB / 64,219-line buffer with a real grammar and times a full async parse — no window, no
Launch Services, no interference with a running app, which is what makes it usable while someone is
editing. `t_parse_benchmark.cc` also carries a correctness test asserting batched output matches
synchronous, since **no existing test enabled async parsing at all**.

**And calling into the bundles layer from a background thread crashes on quit.**
`value_for_setting`'s cache is a function-local `static`; `exit()` destroys it on
the main thread while an in-flight parse block still uses it. The mutex does not
help — it is a member of the object being destroyed. `query()`/`cache_search()`
reach further statics in `query.cc` with the same exposure.

## Benchmarking

`bin/bench/` has three harnesses and they measure different things:

- `measure.sh` — launch time and RSS
- `measure-open.sh` — file open, waiting for **CPU quiescence**
- `measure-responsive.sh` — **time-to-responsive**, how long the main thread stays
  too busy to answer a bounded Apple Event

`measure-open.sh` cannot show a win from deferring work, because quiescence
includes the deferred work by definition. Use `measure-responsive.sh` for that.

**Never hand-roll an open-and-wait-for-idle loop.** TextMate restores previously
open documents at launch, so such a loop times session restore rather than the
open; this produced a nonsensical negative reading and invalidated two figures.

`measure-responsive.sh` contains a **bash 3.2 workaround**: macOS's stock
`/bin/bash` is 3.2 and its parser fails on `case` inside `$( ... | while ... )`
with ``syntax error near `;;'``. It parses fine under Homebrew bash 5.x — broken
exactly where the harness runs.

Two measurement traps, both of which have already produced wrong conclusions here:

- **Cross-session comparisons are invalid.** The unchanged `undead` binary measured
  661 ms at Phase 0 and ~1137 ms months later; that drift is larger than anything
  this fork has changed, and comparing across it once produced a confident "24%
  regression" that was really a 28% improvement — the sign was wrong.
- **This machine drifts within a session too.** Identical builds have varied 28%
  across three consecutive rounds. Alternate sides and report spreads, not medians
  alone.

`xctrace --launch <path>` resolves through Launch Services by bundle id, **not** by
the path given, so it profiles `/Applications/TextMate.app` instead of your build.
Changing the copy's `CFBundleIdentifier` does not help. Use `sample` on a directly
executed binary.


## QuickLook

`Contents/PlugIns/QuickLookExtension.appex` replaced the `.qlgenerator` in Phase 6. The generator
was not merely deprecated — macOS had stopped loading it, so previews were silently broken in every
shipped build.

Four things about this cost a day between them; none is guessable from the code:

- **`.appex` requires EXACT UTIs.** The legacy `.qlgenerator` matched by *conformance*, so declaring
  `public.source-code` covered every language beneath it. `QLSupportedContentTypes` does not: a
  `.rb` file is `public.ruby-script` and will not match `public.source-code`. The extension declares
  ~165 exact UTIs for that reason. Carrying the old three-entry list across meant macOS never
  invoked it at all.
- **Extensions must be sandboxed.** Removing the sandbox makes the `.appex` unloadable —
  `pkd` logs *"plug-ins must be sandboxed"* and it never registers. Access to
  `~/Library/Application Support/TextMate/` and `~/Library/Caches/com.shelbydenike.TextMate/` comes
  from temporary-exception entitlements. **The home root (`/`) must also be granted**, because
  `path::passwd_entry()` validates it with `access(pw_dir, R_OK)`.
- **`qlmanage` is useless here.** `qlmanage -m plugins` cannot see app extensions (Safari's own is
  equally absent) and `qlmanage -p` *crashes* on any `.appex`, Apple's own included. Use
  `pluginkit -m -p com.apple.quicklook.preview`. Deploying a new bundle drops the registration —
  restore it with `pluginkit -a <path to .appex>`.
- **Deleting a build does not unregister it.** Stale `TextMate.app` copies keep their LaunchServices
  claims, and 62 of them advertising the retired `.qlgenerator` at Default rank pre-empted the new
  extension entirely. Clean up with `lsregister -u <path>`, not just `rm -rf`.

**Every signed release up to v3.0.0-revived.30 shipped the extension unable to load, and no test could see it.**
The release re-signs each nested bundle with `codesign --force`, and without `--entitlements` that *replaces* the
signature Xcode made and drops its entitlements, `com.apple.security.app-sandbox` included. The "must be sandboxed"
rule above then applies: `pluginkit -m -p com.apple.quicklook.preview` simply does not list it. Local builds are ad-hoc
and never re-signed, so every check of Quick Look done during development passed. Found 2026-12-26 by installing the
release through Homebrew and comparing
`codesign -d --entitlements - --xml <appex>` (empty) with `Xcode/generated/QuickLookExtension.entitlements`.
`bin/release` now passes that file when it re-seals the `.appex` and fails if the sandbox entitlement is missing
afterwards. A freshly installed release registers the extension only after the app has been launched once.

Diagnosing it needs care: `log show` returns nothing at all in some sandboxes, and reading that
silence as "the extension never ran" sent two rounds of investigation the wrong way. Sampling the
live process (`sample <pid>`) is what actually located the hang.

## Opening a downloaded file — a Gatekeeper trap that is not ours

macOS 26.6.2 refuses to open a file that carries **both** `com.apple.quarantine` and a per-file
`com.apple.LaunchServices.OpenWith` binding. `open` returns `-128` (`userCanceledErr`), the file
never opens, and Gatekeeper puts up *"Apple could not verify "<name>" is free of malware that may
harm your Mac or compromise your privacy."* — naming the **document**, which is what makes it read
as an editor bug. Reported 2026-09-01 against a `.yaml` downloaded from a GitHub release.

Established by intervention on identical content, not inferred:

| `com.apple.quarantine` | `com.apple.LaunchServices.OpenWith` | result |
|---|---|---|
| yes | no | opens |
| no | yes | opens |
| yes | yes | **blocked** |

Two controls matter, because both invite a wrong diagnosis:

- **The bound app's signature is irrelevant.** The binding named `com.shelbydenike.TextMate`, an
  adhoc-signed local build that `spctl -a` rejects, so the obvious theory is our own signing.
  Rewriting the binding to point at notarized `/System/Applications/TextEdit.app` blocks identically.
- **The requesting app is irrelevant.** `open -a TextEdit` on the same file fails the same way. The
  per-file binding is resolved before the open regardless of which app was asked for, so a control
  run with an Apple app does *not* exonerate the file.

Content is irrelevant too: the real 1,663-byte compose file with only a bare quarantine xattr opens
fine, while `hello: world` carrying the full xattr set is blocked.

The binding is written by Finder's one-off **Open With**, and it survives renaming — which is why the
same file failed as both `.yaml` and `.txt`. Per-file escape:

```sh
xattr -d com.apple.LaunchServices.OpenWith <file>    # keeps quarantine, unblocks the open
```

Choosing a **default** handler instead (Get Info → Open with → Change All) writes the LaunchServices
database rather than an xattr, and never creates the pair. That is the concrete argument for the
file-type association UI (`LSSetDefaultRoleHandlerForContentType`) that HANDOFF lists as scoped but
unbuilt: it steers users onto the mechanism that does not trip this.

**One place now does touch it, and it is not a workaround for an OS policy: `mate`'s installer.** A Homebrew-installed bundle is quarantined, and
`TerminalPreferences.mm`'s `cp_path` copied `mate` out of it with the flag attached (`copyfile` with
`COPYFILE_ALL`, or `/bin/cp -p` on the admin path). A bare Mach-O has no stapled notarization ticket,
so Gatekeeper blocked `/usr/local/bin/mate` with *"Apple could not verify “mate”…"* the instant
`updateMateIfRequired` ran `mate --version` at launch -- reported 2026-10-13 after a `brew upgrade`, and
it read as an app-signing problem because stripping quarantine from the `.app` alone changed the dialog
from "TextMate" to "mate" rather than fixing it. The signature was never wrong (`spctl` accepted the
bundle, the stapled ticket validated, no nested Mach-O failed `codesign --verify`).

**Skipping xattrs in the copy does not work**: `COPYFILE_DATA|STAT|ACL` and `cp -pX` both still produced a
quarantined destination, so `clear_quarantine` removes it explicitly afterwards. Diagnose this class of
report with `xattr -l` on the *installed* `mate` (`mateInstallPath` in defaults), not on the app.

Nothing in this tree reads or writes quarantine — `com.apple.quarantine`, `LSQuarantine` and
`LSFileQuarantineEnabled` appear nowhere in the source — so there is no code fix here, and adding one
would mean working around an OS policy the app is not party to.

## Versions that must track the app

Three binaries carry a version that has to follow the app's, and **two of them had drifted**, each
silently. The app's own comes from `CHANGELOG.md`: `assemble_resources.sh`'s `app_version()` greps
the first `## ... (v...)` heading and `expand_plist.sh` substitutes it into `${APP_VERSION}`. That
is the single source; anything that needs the version derives it from there.

**`mate` collided with upstream's, which made the fork unable to replace an upstream install.**
`Applications/mate/src/mate.mm` hardcoded `AppVersion = "2.13.3"` -- upstream TextMate's number,
never bumped. `+[TerminalPreferences updateMateIfRequired]` only replaces the installed binary when
`OakCompareVersionStrings(old, new) == NSOrderedAscending`, so `2.13.3` vs `2.13.3` compared *equal*
and it never updated. A user upgrading from real TextMate keeps a `mate` that looks up
`com.macromates.TextMate`, gets `Can't find TextMate.app`, and nothing ever fixes it. Reported by
the maintainer 2026-08-27; Settings -> Terminal -> Uninstall then Install is the manual escape.

`updateMateIfRequired` also *trusted* `kUserDefaultsMateInstallVersionKey` -- a remembered value that
can be stale, absent, or describe a binary somebody else replaced. It now runs the installed
`mate --version` and believes that, falling back to the default only when the binary cannot be run.
(`io::exec` on a missing path returns `NULL_STR`: `posix_spawn` fails `ENOENT`, `process_t::pid`
stays `-1`, and `vexec` returns before `waitpid` -- no crash, no hang.)

**The version-parsing regex was `([\d.]+)`, which stops at a hyphen.** On `3.0.0-revived.27` it
captures `3.0.0`, so every release would store the same string and recreate the collision one
release later. It captures `\S+` now.

**An environment variable exported by `bin/build` cannot carry this, and looked like it worked.**
The release build (`bin/release`, and `release.yml` before it) invokes `xcodebuild` **directly**, and so does
Xcode's ⌘B -- `bin/build` is the one path where it does not matter. A first attempt threaded the
version through `TEXTMATE_MATE_VERSION` and verified green locally while every shipped binary would
have fallen back to the hardcoded default. Use a **build script phase**, as
`Xcode/scripts/gen_mate_version.sh` now does: it writes `mate_version.h` into `$DERIVED_FILE_DIR`,
carries `basedOnDependencyAnalysis: false` so it always runs, and `cmp`s before replacing so it does
not force a recompile every build. Both halves are needed, for the same opposite reasons the test
runners' phases document above.

**The QuickLook extension's version was a hardcoded literal and macOS requires it to match.**
`Applications/QuickLookExtension/Info.plist` said `3.0.0-revived.25` -- correct the day it was
written, stale the next day when the app went to `.26`, and nothing kept them in sync, so it would
go stale on *every* release. The build says so (`The CFBundleShortVersionString of an app extension
must match that of its containing parent app`) but the runtime failure is the silent one this whole
extension exists to fix: it fails to register and previews stop working.
`Xcode/scripts/sync_quicklook_version.sh` now rewrites the built `.appex`'s plist from the same
`app_version()`. The literal left in the source plist is `0.0.0` -- deliberately not mistakable for
a real version. Verify with `pluginkit -m -p com.apple.quicklook.preview`, which prints the
registered version; `qlmanage` cannot see app extensions at all.

`CFBundleVersion` is a plain literal (`9800`) on both and is not derived from anything.

## Bundle delivery

**`BundleSpec.origin` is derived at load and never persisted**, so every spec read back from
`Bundles.plist` arrives as `TMBundleOriginUser` regardless of what it was. Each seed in
`BundleRegistry.reload` must therefore re-assert its own origin on the *existing-spec* path, not
only when it creates a spec — `seedMandatory` always did; `seedShippedDefaults` did not, so on any
profile that had launched the app once, **0 of the 41 `DefaultBundles.plist` bundles were Shipped**.
Fixed 2026-08-19. The failure is silent and reads as a data problem: the Setup Assistant's bundles
step renders empty and Preferences → Bundles' "Revert to Default" greys out, because both resolve
through `origin == TMBundleOriginShipped`. Do not "fix" this by persisting `origin` — it is derived
from three catalogues that change between releases, and a persisted copy goes stale the moment a
bundle moves between them. (`Bundle.recommended`, set from the same check at
`BundlesManager.mm:1012`, currently has **no reader anywhere** — there is no recommended badge in
the prefs pane, so nothing was mis-rendering there.)

Only **three** bundles are actually forked. `Frameworks/BundlesManager/src/MandatoryBundles.h` pins
`textmatelives/{bundle-support,text,source}.tmbundle`, each ported to Ruby 2.6.10 — plus
`textmate/themes.tmbundle` at `MandatoryBundles.h:53`, which still points at **upstream**. Every
other bundle is fetched from wherever the catalogue names — see below, because the catalogue is not
where this file used to say it was.

**The authoritative catalogue is `Support/DefaultBundles.plist` inside
`sdenike/bundle-support.tmbundle`**, vendored into the app by `bin/fetch_embedded_bundles.sh` at
whatever sha `MandatoryBundles.h` pins. It moved there in `2b828aa0` (2026-05-22) from
`Applications/TextMate/resources/`. `AvailableBundles.plist` sits beside it and is a *different
tier* — the bundles you can install on demand. A bundle that ships by default, like Apache or C, is
in `DefaultBundles.plist` and **not** in `AvailableBundles.plist`; looking in the wrong one finds
nothing and reads as though the entry does not exist.

**`bin/generate_available_bundles.rb` is dead code.** It reads `MISSING_BUNDLES_TO_ADD.md`, which has
never existed in git; it writes `Applications/TextMate/resources/AvailableBundles.plist`, a path
removed by that same 2026-05-22 rename; nothing invokes it; and it hardcodes
`https://github.com/textmatelives/#{fork}` as the owner. Do not reach for it to regenerate a
catalogue — edit `DefaultBundles.plist` in the fork and bump the pin.

**Repointing the catalogue does not repoint an already-installed bundle.** `seedShippedDefaults`'
existing-spec branch (`BundleRegistry.mm:158-179`) writes only `category` and `origin`; `url` and
`ref` are read from the catalogue **only when the spec does not already exist**. `BundleFetcher`
never consults the catalogue at all — it builds its codeload URL straight from `spec.url`
(`BundleFetcher.mm:58,64-65`). So changing a URL reaches **fresh installs only**.

An existing install changes over by exactly two routes, neither automatic:

- **"Revert to Default"** in Settings → Bundles, which calls `revertBundleToDefault:`
  (`BundlesManager.mm:346-363`) → `updateBundle:url:ref:` → `addBundleFromURL:`, and that last one
  does mutate the spec (`spec.url = url; spec.ref = resolvedRef;`, `BundlesManager.mm:216-217`).
  Conveniently the button **enables itself**: `bundleIsEditedShippedDefault:` becomes true precisely
  because the recorded URL now differs from the catalogue's.
- **`removeSpecForUUID:`** followed by a reload, which re-seeds from the catalogue as if fresh. Note
  it does not delete the bundle directory on disk.

A version bump or sha change does neither — those drive `ensureMandatoryBundlesOnDisk`, which does
not apply to non-mandatory specs.

**Nothing verifies the catalogue.** No test, CI step or checksum would catch a bad URL, a duplicate
UUID or a malformed entry. `BundlesManager_test` contains only `t_filetype_lookup.mm`, and
`bin/verify_resources.sh` checks resource *presence*, not plist content. The `plutil -lint` that
exists lives inside the dead generator above and never runs.

**Six bundles are now forked under `sdenike`, not four.** Beyond the four in `MandatoryBundles.h`,
`apache.tmbundle`, `c.tmbundle` and `objective-c.tmbundle` were forked on 2026-08-29 to fix
`when X: Y` — Ruby 1.8's colon `case`, a hard `SyntaxError` since 1.9. Their entries in
`DefaultBundles.plist` point at the forks. Note the checker reports only the **first** syntax error
per file: two of those three had further colon-`when`s on the following lines that no report
mentioned.

`bin/reset_bundles.sh` symlinks `~/src/github.com/textmatelives/bundles/` and
`bundle-support.tmbundle` into `~/Library/Application Support/TextMate/Managed/Bundles/` — but
**those source repositories do not exist on this machine**, so that path is currently inoperative.
The 54 entries in `Managed/Bundles/` are real directories downloaded via codeload, not symlinks.
Do not assume the symlink wiring is in effect; check before relying on it.

The `REST_API` macro and its `api.textmate.org` source were removed in PR #9; bundle delivery is now git-URL/codeload-based (`BundlesManager.mm` fetches via `BundleFetcher` from `codeload.github.com`, `BundleFetcher.mm:65`). `BundlesManager.mm` still polls every 3h via `NSBackgroundActivityScheduler`. Packaging for distribution is unresolved.

### RESOLVED 2026-08-13 — mandatory bundles now come from our own forks

The blocker below is fixed. Four forks were created under `sdenike`, all writable, and
`MandatoryBundles.h` repointed at them:

| Pin | Now | Forked from |
|---|---|---|
| Bundle Support | `sdenike/bundle-support.tmbundle` | textmatelives |
| Text | `sdenike/text.tmbundle` | textmatelives |
| Source | `sdenike/source.tmbundle` | textmatelives |
| Themes | `sdenike/themes.tmbundle` | textmate (upstream) |

Each fork's HEAD sat exactly at the previously pinned SHA, so the only content delta is our own
two commits — no unintended upstream drift came along with the move. **The release no longer
depends on any third-party repository.**

`sdenike/bundle-support.tmbundle` now carries `Support/shared/bin/ruby18`, a shim beside the
existing `ruby` one. It makes all 27 `#!/usr/bin/env ruby18` commands across 13 bundles run,
translating 1.8's `-K` flag to `-EUTF-8` (dropping it is wrong — with `LANG` unset,
`default_external` falls back to US-ASCII and non-ASCII text breaks). **It is a stopgap and the
affected bundles still need forking and porting properly** — several also use `iconv`,
`parsedate`, `Config::CONFIG`, `TimeoutError` and `Object#type`, which no shim can rescue. Read
the shim's own header comment; it says the same thing.

A single `sdenike/textmate-bundles` monorepo was considered and is **not possible** without
rewriting `BundleFetcher`: it parses a bundle URL into owner/repo only, fetches
`codeload.github.com/{owner}/{repo}/tar.gz/{ref}`, and requires `info.plist` at the tarball root.
TextMate is one-bundle-per-repository by design.

`bin/fetch_embedded_bundles.sh` now also scrubs `src/`. Bundle Support ships `find_app.cc` and a
`default.rave` there; the prebuilt `find_app` binary ships separately, so they have no runtime
use, and without the scrub every pin bump silently reintroduced a `.rave` file that `d07cc0c8`
had deleted.

**The same script also thins every prebuilt Mach-O in the embedded bundles to arm64.** Upstream
ships `find_app`, `plist.bundle` and `keychain.bundle` universal, which put 144 KB of dead Intel
code in the app. These are vendored artifacts we do not compile, so the fetch script is the only
place the arm64-only rule can be enforced — thinning the checked-in copies alone would be undone by
the next pin bump, exactly like the `src/` scrub beside it. The pass skips already-thin binaries
(`lipo` errors on those) and warns rather than failing if a fat binary has no arm64 slice, since
silently shipping an Intel-only helper is worse than a noisy fetch.

### Historical — the blocker this replaced

`MandatoryBundles.h` pins `textmatelives/{bundle-support,text,source}.tmbundle` as **mandatory**:
bundles the app embeds so a fresh, offline launch still works, and which users cannot remove or
repoint. Verified 2026-08-13 via the GitHub API: this account has **`push=false` and `admin=false`
on all three**, and belongs to no organizations. They are themselves forks (`fork=true`) of the
upstream `textmate/*` bundles.

Consequences, all of which shape the eventual bundle phase:

- Fixes to Bundle Support, Text or Source **cannot be upstreamed**. The embedded copies under
  `Applications/TextMate/support/Bundles/` are generated artifacts (`fetch_embedded_bundles.sh`
  `rm -rf`s and re-copies each from its pinned sha), so any local fix there is discarded the next
  time that pin moves. See the warning comment on the Source pin.
- The `ruby18` compatibility shim that would fix all 27 broken shebangs at once — one file beside
  the existing `ruby` shim in `bundle-support.tmbundle/Support/shared/bin/` — cannot be shipped
  for the same reason.
- `AvailableBundles.plist`, the catalogue of installable bundles, also lives inside
  `Bundle Support.tmbundle/Support/`. So even *hiding* bundles from the installer needs the same
  write access as fixing them; it is not the cheaper option it appears to be.
- The app's offline bootstrap depends on a third party's repositories.

The fix, when the bundle phase starts: re-fork those three under an account we control and
repoint these pins. Until then, treat the embedded copies as read-only generated output.

### Ruby 2.6 in bundles — mostly solved by shims, and the earlier triage was wrong

Bundles are where Ruby actually executes, and the fork's "zero traces of Ruby 1.8" rule stops at the
app boundary. Retriaged 2026-08-28 against the 54 installed bundles. **The 2026-08-13 triage this
replaces was wrong on every axis it measured**, so treat any number here as needing re-verification
before you act on it too.

**First, the tool that produced the wrong numbers.** This machine's interactive `grep` is a wrapper
that execs `ugrep … -I`, and `-I` **skips binary files**. Bundle commands are frequently binary
plists, so a bare `grep` silently misses them — that alone accounted for 11 undercounted files.
**Use `/usr/bin/grep` explicitly** whenever you search the bundle tree, and decode command bodies
with `plutil -convert xml1 -o -`.

What the corrected triage found, against `/usr/bin/ruby` 2.6.10 with every construct actually
executed rather than inferred:

| Claimed 2026-08-13 | Actually |
|---|---|
| 24 `ruby18` shebangs across 13 bundles | **14 files, 2 bundles** (Gist 10, Active4D 4) — and they *work*, see below |
| `Object#type` ~5 files | **0** — all 597 candidates were `attr_accessor :type`, `Struct` members, or scope-name strings |
| `String#each` ~19 files | **0** — all 409 were `Array#each` or `IO#each` |
| `$KCODE`, `jcode` "confirmed absent entirely" | **present** — `$KCODE` ×3 (HTML), `jcode` ×9 across 6 bundles |

Java, Python, YAML, Lua, Perl, Source, Groovy and Cron were all listed as broken and are now clean.

**The `ruby18` shebangs are not broken, because the shim is reachable.**
`Bundle Support.tmbundle/Preferences/Shared Support Path.tmPreferences` carries **unscoped**
`shellVariables` — no `scope` key, so `selector_t::does_match` returns an engaged `optional` and it
matches everything — which `bundles::scope_variables` (`wrappers.cc:148-182`) merges into the
environment that `OakCommand` hands to `execve`:

```
TM_SUPPORT_PATH = $TM_BUNDLE_SUPPORT/shared
PATH            = $PATH:$TM_SUPPORT_PATH/bin
RUBYLIB         = $TM_SUPPORT_PATH/lib${RUBYLIB:+:$RUBYLIB}
LC_CTYPE        = ${LC_CTYPE:-en_US.UTF-8}
```

`$TM_SUPPORT_PATH/bin` is exactly where the `ruby18` shim lives, so `#!/usr/bin/env ruby18`
resolves. **This is the only mechanism that reaches a command carrying its own shebang.**
`Support/shared/lib/bash_init.sh` also sets `RUBYLIB` and `LC_CTYPE`, but `fix_shebang`
(`Frameworks/command/src/runner.mm:134-138`) only injects the line that sources it when
`command->substr(0, 2) != "#!"` — i.e. for shebang-**less** commands only. Anything you need a
shebang'd command to see must go in the `.tmPreferences`, not in `bash_init.sh`.

**Compatibility shims, not forks.** The remaining fatal constructs were fixed by adding shims to
`Support/shared/lib/` in `sdenike/bundle-support.tmbundle` — the one bundle we control — rather than
forking the seven third-party bundles that contain them (Apache, Ruby, Markdown, SQL, HTML,
TextMate, Mercurial). `require` resolves through `$RUBYLIB`, so one repo fixes all of them and
anything similar we have not looked at, with no permanent divergence from upstream:

- **`jcode.rb`** — `jlength`, `jcount`, `jsize` over the natives. An **empty** shim is *not*
  sufficient: 1.9+ has `each_char`/`chars` natively but not `jlength`/`jcount`, and four callers use
  them (Markdown's two setext headings, TextMate's `copy_as_rtf.rb:126`, Text's Word Count ×4).
  Apache's four `-rjcode` commands call nothing from it.
- **`parsedate.rb`** — `ParseDate.parsedate` over `Date._parse`, reshaped to 1.8's 8-element array.
  Note `Date._parse` returns `:mday`, not `:day`, and no `:wday` at all.
- **`iconv.rb`** — `Iconv.iconv`/`Iconv.conv` plus the `Failure`/`InvalidEncoding`/`IllegalSequence`
  classes so a `rescue` naming them parses.

**Two traps the iconv shim would have shipped silently.** `String#encode(enc, enc)` same-to-same is a
**no-op that validates nothing** — the obvious implementation of a validate-or-raise idiom does
nothing at all. And `invalid: :raise` / `undef: :raise` are not legal option values (`:replace` is
the only one) and raise `ArgumentError` immediately, which looks like the validation working. The
shim bounces through UTF-16 when `to == from` instead.

**`LC_CTYPE` was missing entirely, and it silently corrupted counts.** Nothing set a locale for
shebang'd commands, so `Encoding.default_external` fell back to US-ASCII and non-ASCII stdin raised
`invalid byte sequence in US-ASCII`. Text's Word Count reported **25 characters where the answer is
22** — it was counting bytes. Set as a deferred default (`${LC_CTYPE:-en_US.UTF-8}`) so a user's own
locale wins; `.tm_properties` overrides win regardless, since `variables_for_path` runs after
`scope_variables`.

**`Support/shared/bin/ruby` is not actually reached for a plain `ruby` shebang.** The `PATH` value
**appends** `$TM_SUPPORT_PATH/bin`, and the base `PATH` from `sysctl user.cs_path` is
`/usr/bin:/bin:/usr/sbin:/sbin`, so `#!/usr/bin/env ruby` finds `/usr/bin/ruby` first. The shim only
wins for names with no system binary — which is why `ruby18` works and `ruby` does not.
`TM_RUBY` remains the documented override hook; do not introduce a second Ruby discovery scheme. But
do not assume the `ruby` shim is in the path of execution, because it is not.

**What is still broken, and why a shim cannot fix it.** `SQL.tmbundle`'s `db_browser.rb` has two of
its own defects, both pre-existing and both in a repo we do not own:

1. Its rescue fallback is `content.unpack('C*').map { |ch| ch < 128 ? ch : ?? }.pack('C*')`. `?c` was
   an Integer in 1.8 and is a one-character String from 1.9 on, so `pack('C*')` gets a mixed array
   and raises `TypeError`.
2. `Support/lib/json.rb` appends its directory with `$: <<`, so Ruby 2.6's bundled json-2.7.1 gem
   wins the `require 'json/version'` race and `JSON::VARIANT_BINARY` is undefined — `NameError`
   before the `json/pure` fallback is ever reached.

Fixing those means forking `sql.tmbundle`. Not done; the three commands affected are Execute
Line/Selection as Query, Document for Current Word, and Table Browser.

Also unaddressed, and not worth a fork on their own: `Config::CONFIG` in
`Ruby.tmbundle/Support/vendor/rcodetools/setup.rb:788` (a vendored gem installer no command calls),
and `$KCODE = 'U'` in three HTML commands (warning only under 2.6, the code still runs).

**`bin/check_bundle_commands` is the regression net for all of this.** It walks every installed
bundle and reports Ruby-1.8-era breakage **without executing any command body** — bundle commands
create GitHub gists, stop Apache, run SQL and send mail, so executing them to test them is not an
option. Requires are checked by extracting them and running *only* the requires in a child process,
under a spawn environment derived from `Shared Support Path.tmPreferences` rather than hardcoded.

Three checks: per-interpreter syntax (`ruby -c`, `perl -c`, `python3 -m py_compile`, `bash -n`),
require resolution, and a removed-API scan whose fatal/warning table is self-verified against the
running `/usr/bin/ruby` at startup so it cannot drift.

Findings are **bucketed**, and only `ruby18` sets the exit code — `missing_gem`, `unresolved` and
`warning` are informational. The first version reported 116 fatals and explained most of them away
in prose; a checker whose exit code is always 1 is worse than no checker. It exits 0 when the
bundles directory is absent, so it is safe in CI.

Two behaviours worth knowing before you trust or extend it:

- **It knows about the shims.** A `jlength` call is not a finding when the body requires `jcode` and
  that require resolves — and the method names come from reading `jcode.rb` itself, not a hardcoded
  list, so it keeps working if the shim changes. Satisfaction is scoped to the **same body**: two
  findings deliberately remain, because `copy_as_rtf.rb`'s `-rjcode` lives in the *calling* command's
  shebang and `doctohtml.rb`'s only `jlength` sits in a function with no caller anywhere in the
  54-bundle corpus.
- **Ambiguous receivers go to a "needs manual inspection" bucket that does not fail the build.** The
  retriage rejected **597** `.type` and **409** `.each` candidates as false positives after
  inspection; a scanner that reports those as fatal is generating work, not finding bugs.

Two build-environment bugs surfaced while writing it, both worth remembering: batching requires into
one child with `$LOAD_PATH.replace` wipes RubyGems' lazily-activated paths between jobs and produces
a false `LoadError` for a perfectly present gem; and a leaked chruby/rbenv `GEM_HOME`/`GEM_PATH`
breaks system Ruby's `require` the same way `bin/build`'s header already documents for native
extensions, so the script re-execs itself with a clean environment.

**It found a category every previous audit missed: 14 syntax errors.** The earlier triages scanned
for library and API breakage and never checked whether the code *parses*. `when X: Y` — Ruby 1.8's
colon form of `case` — is a hard `SyntaxError` since 1.9, and it is live in Apache, C and
Objective-C. `Bundle Support`'s own `shelltokenize.rb` has an `invalid multibyte escape`. Four live
`Python.tmbundle` commands and `Markdown.tmbundle`'s `html2text.py` are Python 2. **No shim can fix
any of these** — a file with a syntax error cannot load — so they need edits in place, and for the
third-party ones that means forking.

**Gist and Active4D are orphans.** Neither appears in `Bundles.plist`, `AvailableBundles.plist`,
`DefaultBundles.plist` or `MandatoryBundles.h`, and neither has a `.git`. There is nothing upstream
to fork or repoint. Gist's last recorded change is literally *"HACK: Force Ruby v1.8 for now"* from
2014. Their 14 `ruby18` shebangs work via the shim; beyond that they are unmaintained.

**How a change to Bundle Support reaches a running app.** `ensureMandatoryBundlesOnDisk` runs
unconditionally on every launch — it is *not* the 3-hour poll, which explicitly excludes mandatory
bundles — and compares the installed `.sha` against the pin compiled into `MandatoryBundles.h`,
copying the embedded copy over `~/Library/Application Support/TextMate/Managed/Bundles/` on
mismatch. So the loop is: push to the fork, bump the sha in `MandatoryBundles.h`, run
`bin/fetch_embedded_bundles.sh`, `bin/build`, `bin/deploy-local`, relaunch. No Check for Updates, no
deleting anything by hand. Verified end to end 2026-08-28.
