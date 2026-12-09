# Changelog

Newest first. Every change to the repo adds an entry here (see "Keep the handoff current" in `/CLAUDE.md`).

Format: `## YYYY-MM-DD — title`, then what changed, why, the branch or commits, and how it was verified.

## 2026-12-09 — Smaller Product Hunt badge, above the headline (main)
- **What:** moved the hero's Product Hunt badge (`a.ph`) from under the buttons to above the "Free · Mac + Android" eyebrow, shrunk to 40px tall (185px wide, from 250×54), with a 1px lift on hover. This is the small, announcement-style placement common on launch pages. The full-size badge under the buttons competed with them. `#hero .ph` in `website/src/styles/sections.css`.
- **Verified:** website `npm test` 34/34, build without warnings, `npm run check` ok. Viewed in `vite preview` at 1440×900 and 375×812: the badge loads at 185×40 above the eyebrow and clears the nav bar on phones.

## 2026-12-09 — Product Hunt badge in the website hero (main)
- **What:** `website/index.html` hero now shows Product Hunt's "Find us on Product Hunt" badge (`a.ph`) under the Download for Mac / Google Play buttons, where launch pages usually put it. It is Product Hunt's own embed link (opens in a new tab, `rel="noopener noreferrer"`) with the light theme, which suits the peach hero. `website/src/styles/sections.css` adds `#hero .ph` (spacing, clickable through the hero copy's `pointer-events: none`, scales down on narrow screens).
- **Verified:** website `npm test` 34/34, build without warnings, `npm run check` ok. Viewed in `vite preview` at 1440×900, the pane width and 375×812: the badge loads at 250×54 under the buttons. On phones it overlaps the robot scene, as the buttons already do.

## 2026-12-09 — MacPip badge in the website footer (chore/play-listing-and-macpip-badge)
- **What:** `website/index.html` footer now has the MacPip "Listed on MacPip" badge as a plain link to `https://macpip.com/apps/unison?ref=badge`, written into the static HTML (not added by script, no `rel`, not hidden), so MacPip's site check can see it. `website/src/styles/base.css` gives it its own footer row (`footer .badge`).
- **Why the dark image only:** the site is always dark (`color-scheme: dark`), so the badge always uses `unison.svg?theme=dark` rather than MacPip's light/dark `<picture>`, which would show the light badge to light-mode visitors.
- **Note:** on 2026-12-09 MacPip's listing page still read "coming soon" and the badge image read "Coming to MacPip". Both are served by MacPip and should change once the listing goes live. After deploying, run "Check my site" at https://macpip.com/badge.
- **Verified:** website `npm test` 34/34, build without warnings, `npm run check` ok, built `dist/index.html` contains the link exactly. Viewed in `vite preview`: badge loads at 204×58 in the footer.

## 2026-11-23 — Mac download count in the README (main)
- Added a live Shields.io count next to the download link so readers can see the total number of `Unison.dmg` downloads across GitHub releases.
- Verified that the badge showed 227 downloads, matching the sum across six public GitHub releases.

## 2026-11-20 — Play listing aimed at search, and a Share button for the Mac app link (main)
- **Why:** searching "Unison" on Play put the app far down a page of other Unison apps, and the listing only mentioned the required Mac app in its last line. On the phone's pairing screen, "Copy" put the Mac link on the phone's clipboard, which is no use before clipboard sync is paired.
- **What:** `docs/play/listing.md`: title `Unison: Phone to Mac Sync`, short description now opens with "Needs free Unison for Mac", the full description says so in its second paragraph, plus notes on the first screenshot's caption and the developer name. `ui/setup/PairStep.kt`: a **Share** button next to Copy opens the share sheet with "Get Unison for Mac: https://venu005.github.io/unison".
- **Pushed to Play** with the `gplay` CLI (en-US title, short and full description; the full description now keeps its line breaks, which the hand-pasted one had lost). Play reviews listing changes before they go live. New service account `unison-play@stepbell-play-47b22f.iam.gserviceaccount.com` (Cloud project "Stepbell Play"), key at `~/.gplay/unison-play-key.json`, granted Unison in Play Console by the owner. See DEV-GUIDE.
- **Verified:** `./gradlew :core:test :app:testDebugUnitTest :app:assembleDebug` passes. The listing read back from a fresh Play edit matches. The Share button isn't tried on a device yet; it ships in the next Android release.

## 2026-11-17 — Release Mac 0.4.5 and point the website at it (main)
- **What:** published https://github.com/Venu005/unison/releases/tag/v0.4.5 (`Unison.dmg`, universal, SHA-256 `7bdffc70…5e51`) with `scripts/make-release.sh`, and set `version: '0.4.5'` in `website/site.config.js`. Also committed the regenerated `mac/MacDroid/Info.plist` (0.4.5 / 9).
- **Verified:** the `releases/latest/download/Unison.dmg` URL returns a file with the same SHA-256. Website `npm test` 34/34, build without warnings, `npm run check` ok.

## 2026-11-17 — Mac 0.4.5 (build 9) (main)
- **What:** version bump in `mac/project.yml` for the title-bar re-layout and logging (entry below). Released with `scripts/make-release.sh`.
- **Verified:** `scripts/make-release.sh --dry-run` built the universal DMG (arm64 + x86_64).

## 2026-11-17 — Mac: re-lay out the main window and log its title bar, against the bar over the QR code (main)
- **Why:** users on Mac 0.4.4 still report the blurred bar with a separator line across the pairing QR code on every unpaired launch, after the 0.4.4 fix (`0a92231`). Resizing or collapsing the sidebar clears it, and it comes back on relaunch. The bar is the detail column's title-bar strip (`NSScrollPocket` / `NSTitlebarBackgroundView`) drawn about 244pt below the top of the window.
- **Couldn't reproduce:** we tried the installed 0.4.4 (paired) and a standalone harness copying the unpaired window path (menu-bar-only app, same `DockPolicy` calls and order, NavigationSplitView, spinner then code, countdown). Each ran with Stage Manager on and off, and with and without the early Dock switch. The strip was always in place. A Release build under another bundle id is not isolated: it asked for the real `dev.macdroid.identity` keychain item, so don't use that for unpaired testing.
- **What:** new `TitlebarGeometry` in MacDroidCore (pure: which views are title-bar pieces, and whether a strip sits below the window's top 120pt band). New `MainWindowLayoutRepair` plus `WindowReader` in the app, attached to `MainWindow`. When the window is shown, again 0.5 s later, and the first time it becomes key, it does a 1pt resize and back (the same re-layout users trigger by hand). It also logs the strip pieces' frames (category `dev.macdroid.window`): info when in place, notice when the re-layout fixed a misplaced strip, warning when it's still misplaced.
- **Verified:** `swift test` 377 (5 new), Mac Debug build (no Swift warnings). A Release build launched on the owner's Mac logs `shown`, `became key` and `settled` with every strip at y=428 h=52 in a 720×480 window, no size drift, and the window looks normal. **Not verified:** that the re-layout clears the bar on an affected Mac, because we never saw it. Ask a reporter for the log line (DEV-GUIDE, Gotchas).

- **What:** added `mac/.desktop-runtime/` to `.gitignore`.
- **Why:** it holds about 65 MB of local build output left over from the dropped Desktop work and kept showing up as untracked.
- **Verified:** `git status` no longer lists it.

## 2026-11-17 — Website: the Google Play links are live (main)
- **What:** `playUrl` in `website/site.config.js` is now the Play listing (https://play.google.com/store/apps/details?id=dev.macdroid.app). Both "Get it on Google Play" buttons (hero and closing CTA) and install step 05 link to it, and `llms.txt` and the JSON-LD (`operatingSystem: "macOS, Android"`) say Android is on Play.
- **How:** the links are now real `<a href="%PLAY_URL%">` tags in `index.html`, filled at build time by `src/seo-plugin.js`, so crawlers and visitors without JavaScript see them. The plugin turns them back into the "Coming soon" label when `playUrl` is `null`. The JS swap in `src/main.js` is gone.
- **Checks:** `npm run check` now fails on an unfilled `%PLAY_URL%`, a missing Play link or leftover "coming soon" text while `playUrl` is set. The old-name (macdroid) check skips the Play URL itself, because the Android package id keeps the old name on purpose. Tests updated for the live state, with the `null` fallback still covered.
- **Why:** the owner shared the live listing URL and asked for it on the site.
- **Verified:** `npm test` 34/34, `npm run build` (no warnings), `npm run check` ok (30 files). The built `index.html` has 3 Play links and no "coming soon". A `playUrl: null` render through the plugin still gives the "Coming soon" labels. Deployed by the website workflow on push to `main`.

## 2026-11-13 — Android 0.5.2: fixes for Play's Accessibility API rejection (main)
- **Why:** Play rejected the 0.5.1 update on 2026-11-13 with two Accessibility API policy issues. (1) "Missing description in Play Listing": the long description didn't mention the AccessibilityService API. (2) "Missing prominent disclosure": the reviewer couldn't find the in-app disclosure. It was only in Settings → Unison control, and the whole app sits behind pairing with a Mac, so a reviewer without one never reached it.
- **Disclosure first:** a new optional first-run setup step, `SetupStep.Control`, comes **before** "Connect to your Mac". It shows the full Accessibility disclosure on screen (`DisclosureContent`, extracted from `DisclosureSheet`), with the consent checkbox, "Agree and open Accessibility" (opens Android's Accessibility settings) and "Not now". It's answered once (`uiPrefs.controlStepDone`) and skipped if control is already on or setup was finished before.
- **Wording:** the disclosure now follows Play's template. The title is "Unison control uses the Accessibility service", and the bullets name the AccessibilityService API and say what it uses, how it's used, who it's shared with (no one), that Unison isn't an accessibility tool, and how to turn it off.
- **Listing:** `docs/play/listing.md` has a new "Accessibility service (Unison control)" section to paste into the long description. `declarations.md`, `app-access.md` and the Accessibility video script describe the new first screen. The video must be re-recorded.
- **Video:** `docs/play/videos/0.5.2/unison-accessibility-0.5.2.mp4` (4:34) shows the following, in order:
  - the fresh-install disclosure, with Agree greyed out until the box is ticked, then Not now;
  - pairing;
  - the Settings disclosure, Agree, and Android's "full control" dialog with Allow;
  - mirroring with Share screen;
  - remote control from the Mac (opening the launcher, typing in search, opening Settings).

  A WhatsApp pop-up and the contacts and SMS previews in search are blurred, and the battery settings stretch is cut. The video is for both the Accessibility API declaration and App access. The folder isn't tracked in git.
- **Version:** Android 0.5.2 (versionCode 8). `:app:bundleRelease` built the signed `app-release.aab` (17.3 MB); `jarsigner -verify` says "jar verified".
- **Verification:** `./gradlew :core:test :app:testDebugUnitTest :app:assembleDebug` pass with no Kotlin warnings. New tests: `controlDisclosureComesFirstAndNeedsNoMac`, `controlStepSkippedWhenAlreadyOnOrSetupDone` and `accessibilityDisclosureFollowsPlaysTemplate`. **On device:** the release APK was installed fresh on the Nothing Phone (3) over wireless adb, replacing the Play 0.5.1 because the signatures differ. A screenshot shows the disclosure as the first screen, with Agree greyed out until the box is ticked. Wireless adb needs the sandbox off here (see DEV-GUIDE).

## 2026-11-09 — Mac 0.4.4 released; website serves it (main)
- **Owner authorization:** commit, merge to `main`, push, publish the release and update the website.
- **What:** `fix/mac-0.4.4-tester-feedback` fast-forwarded into `main` and pushed. `website/site.config.js` `version` is 0.4.4 (the Download button already follows the latest release).
- **Artifact:** `scripts/make-release.sh --dry-run` produced `Unison.dmg` (23,795,351 bytes), SHA-256 `cacad3073274fcbed5a4099c4a336b222f8d5ef88b7a5956b17b45019061ddb2`. The app has `x86_64 arm64`, passes `codesign --verify --deep --strict` (Authority "MacDroid Self-Signed") and reports 0.4.4 build 8. The DMG's executable matches the build. The release build log has no Swift warnings. Published with `gh release create v0.4.4` (the owner's untracked `AGENTS.md`, `docs/unison_feedback.png` and `mac/.desktop-runtime/` were left alone, so the script's clean-tree guard wasn't used).
- **Gates:** `swift test` 372, Mac Debug build, Android `:core:test :app:testDebugUnitTest :app:assembleDebug` (no Android change since), website 34 tests, build and check (30 files).
- **Still pending:** the owner's hands-on check of the 0.4.4 fixes (Mute buttons, Can't scan row, no bar after a first launch or relaunch, the denser QR code scanning).

## 2026-11-09 — Mac 0.4.4: the bar that blocked the QR code (fix/mac-0.4.4-tester-feedback)
- **Why:** the same tester's QR scan failed because a blurred bar with a thin line under it lay across the middle of the code. The bar was on every page until they force-quit and relaunched. It was the window's title-bar background in the wrong place. `DockPolicy` already documents the cause: switching the activation policy (menu-bar app ↔ Dock app) while the window is on screen re-lays the split view out and breaks its title-bar insets. Unison's own window-opening path switches first, but SwiftUI could open the `Window` scene at launch by itself, or restore it, and then `windowDidAppear` switched with the window already up. A fresh install at the pairing screen is exactly that case. After the relaunch the tester was paired, so the window no longer opened by itself.
- **Fix:** on macOS 15+ the window scene has `defaultLaunchBehavior(.suppressed)` and `restorationBehavior(.disabled)` (`openedOnlyByUnison()` in `MacDroidApp`). On macOS 14, `NSQuitAlwaysKeepsWindows` defaults to false. And `applicationWillFinishLaunching` switches to a Dock app before any window exists when no phone is paired (the case where the window opens at launch).
- **QR code:** error correction raised from M (about 15%) to H (about 30%), so a partly covered code or one with glare still scans.
- **Verification:** Mac Debug build succeeds with no Swift warnings; `swift test` 372 pass. Android unchanged since the entry below (its gates passed then). **Not reproduced or checked by hand:** this session can't launch or screenshot GUI apps. The owner should check that a first launch (or quit with the window open, then relaunch) shows no bar, and that the denser QR code scans.

## 2026-11-09 — Mac 0.4.4: closed-tester feedback; production-application draft (fix/mac-0.4.4-tester-feedback)
- **Why:** after the 14-day closed test, a tester (MacBook Pro M5, current macOS) reported four things. They couldn't easily click "Can't scan?". They wanted to mute some apps (Outlook arrived on both Mac and phone). They asked why notifications show the Unison logo. And a dark bar covered the QR code and every screen until they restarted.
- **Can't scan?:** it was a `DisclosureGroup`, where only the small arrow takes clicks on macOS. It's now a plain button: a whole-row "Can't scan? Enter the code on your phone" that shows the address, code and fingerprint (`PairingView`).
- **Mute from the notification:** every mirrored banner has a "Mute <app>" action ("Mute This App" when there's no name). The category signature now includes the mute title, and banners carry `packageName` in `userInfo`. `AppModel.muteApp` sends `notification.mute` (no protocol change) and removes that app's delivered banners. The Notifications page has the same mute on right-click of a card or group header, and as a hover "Mute" button on the group header.
- **Logo:** no change is possible without a paid Apple entitlement (see DECISIONS). The phone app's icon is still attached to each banner.
- **Dark bar:** not reproduced, and no cause found in the code. Restarting cleared it. Asked the tester for their macOS version; tracked in STATUS.
- **Play:** `docs/play/production-application.md` drafts every answer for the "Apply for production" form.
- **Version:** Mac 0.4.4 (build 8). Not released yet.
- **Verification:** `swift test` 372 tests pass (new `categoryCarriesAMuteButtonNamedForTheApp`). The Mac Debug build succeeds with no Swift warnings. Android `:core:test :app:testDebugUnitTest :app:assembleDebug` pass. Not yet checked by hand in the running app: the banner's Mute action, the right-click menus and the new Can't scan row.

## 2026-10-28 — Delete the Desktop branch (main)
- **Why:** the owner asked to delete the parked Desktop work.
- **Change:** deleted the local-only `codex/experimental-desktop-mode` (14 commits, tip `085b299`, never pushed). Its outcome, including the failed no-debugging gate, is now recorded in DECISIONS.md; STATUS no longer lists the branch.
- **Verification:** docs only.

## 2026-10-28 — Desktop parked; local Mac app back on main (main)
- **Why:** the owner wanted Desktop windows without Wireless debugging. An on-phone probe showed Android 17 refuses any activity launch onto an app-owned virtual display (`SecurityException`, even for the probe's own activity), so it isn't possible for a normal app. The owner chose to go back to Unison without Desktop.
- **Change:** no code change on `main`. The Desktop work (ADB/scrcpy native windows, the no-debugging design and its failed gate result) was parked on `codex/experimental-desktop-mode` (deleted later the same day; see the entry above). The local `/Applications/Unison.app` was replaced by a clean universal `main` Release (0.4.3); the Desktop candidate is backed up at `/private/tmp/Unison-desktop-candidate-20261028.app`.
- **Verification:** clean `scripts/make-release.sh --dry-run` on `main` (nothing published); the app has `x86_64 arm64`, passes `codesign --verify --deep --strict`, contains no Desktop/scrcpy resources, launches from /Applications, and no `adb`/`scrcpy` process runs.

## 2026-10-26 — Universal Mac 0.4.3 published; website serves it (main)
- **Merged/pushed:** `db84c61` (universal release tooling) and `8df0f52` (Mac 0.4.3 build 7, website metadata 0.4.3) fast-forwarded into `main` and pushed on the owner's instruction.
- **Release handoff:** recorded publication checks and saved XcodeGen's regenerated tracked `mac/MacDroid/Info.plist` at 0.4.3/build 7 to match `project.yml` and the verified artifact.
- **Published:** https://github.com/Venu005/unison/releases/tag/v0.4.3, latest non-prerelease, `Unison.dmg` (23,785,748 bytes), SHA-256 `22edd53f643cbc5df139b0ba24a6843feeaed0674db9ec8df0e40086cf47563f`. Built with `scripts/make-release.sh --dry-run`, checked before upload, then uploaded as a draft and published with `gh release edit --draft=false --latest`. The owner's untracked `AGENTS.md` was preserved; publishing the verified artifact directly avoided changing or hiding it to satisfy the script's clean-tree guard.
- **Artifact verified:** both built and packaged app contain `x86_64 arm64`, `codesign --verify --deep --strict` passes, the packaged executable matches the build, and Info.plist says version 0.4.3, build 7, minimum macOS 14.0. The DMG was inspected read-only and detached.
- **Gates on merged main:** 371 Swift tests, Mac Debug build, universal Release build, Android core/app tests and debug assembly pass. Website 34 tests, build and check (30 files) pass. Existing Gradle deprecations and documented Xcode environment logs remain; no Swift code warnings.
- **Live verification:** Website workflow https://github.com/Venu005/unison/actions/runs/40276256357 succeeded for `8df0f52`. Live HTML has `softwareVersion: 0.4.3` and the latest-release download URL. Downloading that exact public URL produced a byte-for-byte match with the verified DMG and the SHA-256 above. Physical Intel runtime/core-test verification remains pending as documented in DEV-GUIDE; no installed app or Android release was changed.

## 2026-10-26 — Prepare universal Mac 0.4.3 for publication (codex/intel-mac-support)
- **Owner authorization:** merge to `main`, push, and publish the universal DMG so website downloads serve it.
- **What:** Mac version 0.4.3 (build 7), website version metadata 0.4.3. The existing website download URL follows GitHub's latest release; no link change is needed. Release and deployment verification pending below; physical Intel runtime testing remains pending.
- **Verification:** universal build tooling was reviewed and verified in the preceding entry. Rechecking the versioned DMG, repository gates and website checks before publication.

## 2026-10-26 — Universal Mac release candidate (codex/intel-mac-support)
- **Why:** Intel closed testers need the same Unison download as Apple silicon users on macOS 14+. Release settings now explicitly build `arm64 x86_64` with `ONLY_ACTIVE_ARCH=NO`; Debug keeps the existing native development settings.
- **What:** `scripts/make-release.sh` targets generic macOS and validates each required executable slice with `lipo -verify_arch` before staging or creating a DMG. The signed app is copied unchanged into the package. Version, signing identity, bundle ID, pairing and protocol stay unchanged; nothing has been published or installed.
- **Verified:** `swift test` passed 371 tests in 59 suites; Mac Debug build and Android `:core:test :app:testDebugUnitTest :app:assembleDebug` passed. Shell syntax, generated Release/Debug settings and `git diff --check` passed. No Swift code warnings; Android still reports its existing Gradle deprecations, and Xcode emits the documented environment/AppIntents logs. Task and final reviews found no actionable issues.
- **Candidate:** `scripts/make-release.sh --dry-run` produced `mac/build/release/Unison.dmg` (23 MB), still 0.4.2 build 6, SHA-256 `3e80883b7f5f6273336ccb65d1b5c35fdc7a4a764987517637dd648b51b24ae3`. Built and read-only-mounted packaged apps contain `x86_64 arm64`, pass `codesign --verify --deep --strict`, and have identical main executables. The bundled Swift compatibility library also includes Intel and Apple silicon slices. Minimum OS is 14.0. The old thin binary was rejected before staging, including with a spaced path. The test DMG was detached.
- **Intel test gap:** Intel core compilation passed with both SwiftPM build systems. Neither ran the Intel Swift Testing suite: the installed Xcode's `swiftpm-testing-helper` is arm64-only and fails to load an x86_64 bundle, including under Rosetta. No app code was changed to work around the toolchain. Physical Intel core tests and the hands-on checklist in DEV-GUIDE remain pending. No publication, installed-app replacement or version bump.

## 2026-10-24 — Mac v0.4.2 released; Android 0.5.1 bundle built (main)
- **Mac:** GitHub release `v0.4.2` published with `scripts/make-release.sh`: https://github.com/Venu005/unison/releases/tag/v0.4.2, `Unison.dmg` SHA-256 `f5ed0e8d…fa94`. The app inside is signed with "MacDroid Self-Signed" (checked with `codesign`; version 0.4.2). The website's Download button (`releases/latest/download/Unison.dmg`) now serves it. `website/site.config.js` `version` is 0.4.2, so the site's structured data matches.
- **Android:** `./gradlew :app:bundleRelease` built `app-release.aab` 0.5.1 (versionCode 7); `jarsigner -verify` says "jar verified". It's ready for the owner to upload to the closed-testing track.
- **Play assets:** `docs/play/videos/` and `docs/play/screenshots/` stay local and are listed in `.git/info/exclude` (the videos show personal content), so the release script's clean-tree check passes.
- **Verified:** release page and asset checked with `gh release view`; the latest-download URL resolves (200).

## 2026-10-24 — Closed-test fixes: tab label wrap (Android 0.5.1) and drop on the menu-bar icon (Mac 0.4.2) (main)
- **Android, tab label wrapped:** a tester on a Xiaomi 14 saw the last "s" of "Notifications" drop to a second line in the bottom bar. Cause: five tabs share the width, and the labels had no single-line rule, so a narrow tab (MIUI/HyperOS's larger default font) wrapped. `MainScreen` labels are now `maxLines = 1`, `softWrap = false`, with Material3 `TextAutoSize.StepBased(8.sp … the label style's size)`, so they shrink to fit instead of wrapping. They're unchanged when they already fit.
- **Mac, drag-and-drop closed the popover:** a tester opened the menu-bar popover, then dragged a file towards it, and the popover closed. Cause: pressing the mouse in Finder to start the drag makes Unison inactive, and SwiftUI's `MenuBarExtra(.window)` closes its window as soon as that happens. So the popover's drop target could only be reached by drags that started inside Unison. Fix: the menu-bar **icon** is now a drop target (`Views/Popover/StatusItemDropTarget.swift`). `MenuBarLabel` finds the status item's button in the `NSStatusBarWindow` (retrying for up to 5 s and logging a warning if it isn't found) and puts a drag-only view over it. Clicks pass through the responder chain to the button. The icon highlights while files hover, and a drop sends them through `model.sendFiles`, reading the drag pasteboard at drop time as the sandbox requires. The popover tile hint now says "or drop on the icon". The popover's own drop target stays.
- **Versions:** Android `versionCode` 7 / `versionName` 0.5.1 for the Play upload; Mac 0.4.2 (build 6).
- **Verified:** `swift test` (371), Mac Debug build, `:core:test :app:testDebugUnitTest :app:assembleDebug`, all passing with no code warnings. **Not yet checked on hardware:** the drop on the icon (drag from Finder; the icon must still open the popover on click) and the label on a narrow phone or at a large font size.

## 2026-10-23 — Play declaration videos recorded: accessibility, media projection, connected device (main)
- **What:** `docs/play/videos/unison-accessibility.mp4` (1:56, 1080p, no audio, 7 MB) for Play Console → App content → Accessibility API. Part 1 is the phone: the "Control this phone from your Mac" sheet, Not now, the sheet again, consent, Android's Allow dialog, Unison control On. Part 2 shows the Mac's Unison and mirror windows next to the phone: Mirror → Share screen, clicks, scrolling and typing from the Mac.
- **Media projection:** `docs/play/videos/unison-media-projection.mp4` (1:12) is part 2 on its own, for the `FOREGROUND_SERVICE_MEDIA_PROJECTION` declaration (task: "Media and content projection, streaming"). For `FOREGROUND_SERVICE_CONNECTED_DEVICE` choose "Continuous data transfer to an external device".
- **Connected device:** `docs/play/videos/unison-connected-device.mp4` (1:04) shows the Mac and phone side by side: Unison "Connected", Home, the ongoing "Connected to ‹Mac›" notification, a file sent from the Mac arriving while Unison is in the background ("Received … from Mac"), and Mac text arriving in the phone's clipboard. The Mac file picker and Unison's Recent list (15.5–35 s) are blurred because they showed personal document names.
- **Photos form text:** `docs/play/declarations.md` now has answers under 250 characters each for Play's "Read media images" and "Read media video" fields (242 and 247 characters).
- **How:** the phone was recorded with `adb screenrecord` over wireless debugging, and the Mac with `screencapture -v`. The clips were trimmed and composed with ffmpeg. The owner did the taps, because auto mode doesn't allow toggling accessibility services through adb.
- **Not yet done:** upload each as an unlisted YouTube video and paste the link into the declaration. The take shows carrier promo SMS (Messages widget, about 1:15) and a home-screen photo widget, so blur them if needed before uploading.
- **Verified:** frames checked at the start, the 0:44 join and the end.

## 2026-10-22 — Support section moved above the game; README refreshed (feat/support-before-game)
- **What:** on the home page, Support ("Buy the robot a chai.") now comes before "Throw something at it.", which is the last section above the footer. Owner's request.
- **README:** the intro, the feature table (everything shipped so far), the "Get it" line, a new "Support Unison" section (GitHub Sponsors, plus UPI through the site), pairing step 3 and the roadmap now match what's built.
- **Verified:** website 34/34, build OK, check OK (30 files). The built page has `id="support"` before `id="game"`, and a Playwright screenshot shows Support followed by the game.
## 2026-10-22 — Plan 14: Unison on Google Play (feat/play-store)
- **Merged** to `main` as `554cdcb` on the owner's choice (local, not pushed). On the merged tree: website 34/34 and check OK, the Android gate built successfully, `swift test` 371/371.
- **Task 7, the owner's phone on the signed build:**
  - With the owner's go-ahead, the debug install was uninstalled and the signed 0.5.0 installed through `bundletool build-apks --connected-device` plus `install-apks` (versionCode 6).
  - The owner re-paired and ran the whole flow, reporting "everything works fine": the tour from a fresh install, both disclosure paths, mirroring with a manual Start, and remote control (tapping and typing).
  - A Mac sidebar glitch on the empty Notifications page was found along the way. It already exists in the installed 0.4.1, isn't from this plan, and is recorded under STATUS Known limitations.
- **Final review fixes** (fresh reviewer, whole branch; no Critical findings). Each fix was RED→GREEN:
  - **Step 1 waits for a real connection.** Granting the camera no longer jumps to "You're connected!". `TourFlow.waitingForMac` shows "Point the camera at the QR code on your Mac." (`cameraGrantWaitsForTheConnection`).
  - **No dead end after "Don't allow" twice.** A permission Android won't ask for again (local network, camera) now opens the app's settings from Connect (`PromptRules.openSettingsAfter`, `deniedForGoodOpensSettings`).
  - **The microphone sheet survives rotation.** `MirrorConsentRules` and a saved `microphoneSheet` flag show it again instead of an invisible screen (`mirrorConsentShowsTheSheetAgainAfterRecreation`).
  - **"Not now" no longer leaves a bubble behind.** On the notifications or Unison control sheet it skips that tour step (`TourFlow.declined`, `notNowOnASheetSkipsTheStep`).
  - **"Post notifications" is asked once after the first connection**, so the connection notice and mirror requests can show even when tour step 3 is skipped (`askToPostNotifications`, `UiPrefs.postNotificationsAsked`).
  - **Unison control subscribes to no events.** No `accessibilityEventTypes`, `flagRetrieveInteractiveWindows` or `flagReportViewIds`; it needs only gestures and `canRetrieveWindowContent` (`ControlServiceConfigTest`). Typing must be re-checked on the phone.
  - **The microphone disclosure no longer says "records"** ("streams…, nothing is saved") (`microphoneDisclosureDoesNotSayRecord`).
  - **Scan results go back to the main thread** (ML Kit did this; pairing state is checked then set).
  - **Stale docs:** DEV-GUIDE and ARCHITECTURE no longer describe auto-Start, `ConsentMatcher` or the old setup order.
  - **Verified:** TourFlowTest 17/17, PromptRulesTest 3/3, DisclosureRulesTest 6/6, ControlServiceConfigTest 3/3. The gate built successfully with no warnings.
  - **On the device:** the signed 0.5.0 was installed as an update on the owner's phone (pairing kept). The owner confirmed typing from the Mac still works with no accessibility events ("works perfect").
- **Task 8, part 2, handoff:** STATUS, ROADMAP and README updated; the repo README's "Built with" now says ZXing.
- **Task 1, auto-Start removed and Unison control declared honestly:**
  - Deleted: the auto-press in `MacDroidControlService.onAccessibilityEvent`, `ControlPrefs`, `NodeAdapter`, `ConsentMatcher`/`UiNode` (core), `MirrorPhoneSession.awaitingConsent`, the Settings row "Start mirroring without touching the phone", and `BuildConfig.STORE_BUILD`, with their tests.
  - `control_service.xml` sets `isAccessibilityTool="false"`, drops the System UI `packageNames`, and narrows events to `typeViewFocused`. Gestures and window content stay.
  - The service description no longer mentions pressing Start.
  - On the Mac, `MirrorSession` shows "Tap Start on your phone…" at once (`consentHint` defaults to `.zero`).
  - DECISIONS rows for auto-Start are marked removed.
  - **Verified:** `ControlServiceConfigTest` (3) and `consentHintShowsAtOnceByDefault` went RED→GREEN. Android gate built successfully with no warnings; `swift test` 371/371; `xcodebuild` succeeded.
- **Task 2, on-device QR decoding:**
  - `ui/qr/QrDecode` (ZXing `core` 3.5.3: Y-plane `PlanarYUVLuminanceSource`, `QRCodeReader` with `TRY_HARDER`, retried inverted) replaces ML Kit in `QrScanner`. ML Kit reported diagnostics to Google through `datatransport`.
  - `com.google.mlkit:barcode-scanning` was removed.
  - **Verified:** `QrDecodeTest` (4: plain, row padding, inverted, no code) and `NoTelemetryTest` went RED→GREEN. `releaseRuntimeClasspath` has 0 mlkit/datatransport matches. The gate built successfully with no warnings. Scanning on the phone is checked in Task 7 (fresh install).
- **Task 3, disclosures:**
  - `ui/disclosure/Disclosures` (`Gated`: Notifications, Accessibility, Photos, Microphone, Calls; what, where and why copy; `canAgree`).
  - `DisclosureSheet` (Material 3 bottom sheet, Agree and Not now, and a checkbox for Unison control) and `rememberDisclosed`.
  - The sheet now comes before every launch point:
    - Notifications: the setup step and the Notifications tab;
    - Photos: the setup step and Settings;
    - Unison control: Settings, only when it's off;
    - Microphone: Settings, and `MirrorConsentActivity`, where Not now mirrors without sound;
    - Calls: Settings.
  - **Verified:** `DisclosureRulesTest` (5) went RED→GREEN. A grep audit of every permission or settings launch found each one inside `onAgree`; the two exceptions only open settings for something already granted. The gate built successfully with no warnings.
- **Task 4, tour state machine:**
  - `ui/tour/TourFlow` has 13 `TourTarget`s in 5 groups, with the spec's titles and the prototype's tips.
  - `done` advances only on the highlighted action. `denied` keeps the step open with `retry`. `skipStep`/`end` are blocked during "Connect to your Mac". `restart` starts over.
  - `TourPrefs` (SharedPreferences `tour`) saves the index and the finished flag.
  - **Verified:** `TourFlowTest` (8) went RED→GREEN, and the gate built successfully.
- **Task 5, guided tour UI:**
  - `TourController` (app-wide; `LocalTour`) and `CoachMarkHost`:
    - a dimmed overlay with a pulsing ring around the `Modifier.tourTarget` bounds, and a bubble with "Step N of 5", Skip and End;
    - touches aren't blocked;
    - targets in a popup, sheet or system prompt get the bubble only;
    - a "You're all set" dialog when the tour ends.
  - **Setup:** Welcome and the setup Notifications step are removed.
    - First run is now Connect, Local network (only if still missing), Files, Photos, Battery.
    - `PairStep` is the new "Connect to your Mac": three numbered cards with a Copy link, then **Scan the QR code**, which asks for local network and then the camera and reports done or denied to the tour, plus "Can't scan? Type the code instead".
    - The unused `notificationsSkipped` preference is gone.
  - **Tour hooks:**
    - Send and its Photos item, and the Notifications, Clipboard and Settings tabs.
    - The notification turn-on and Agree; Agree also asks "post notifications", which moved from setup.
    - Send clipboard, and the Unison control row and Agree.
    - Steps whose job is already done skip themselves (notification access or control already on).
    - Settings → About has "Show the tour again", which starts after connecting on a paired phone.
  - Someone who finished setup before this change doesn't get the tour automatically.
  - **Verified:** `TourFlowTest` 11/11, including `pairingFinishesTheConnectStep`, `aGroupAlreadyDoneSkipsItself` and `restartOnAPairedPhoneSkipsConnecting`, all RED→GREEN. `SetupFlowTest` was rewritten (`welcomeIsGoneConnectComesFirst` RED→GREEN). The gate built successfully with no warnings.
  - The debug build is installed on the owner's phone (`install -r`, pairing kept). The tour walk on the device is the owner's to do (no automated taps or screenshots on their phone).
- **Tour fix (owner's on-device check):** "Show the tour again" on a paired but disconnected phone jumped to step 2. Changes:
  - Step 1 now means *connected*: `AppNavHost` finishes it on `ConnectionState.Connected`, not on pairing.
  - `restart()` always starts at step 1.
  - `TourFlow.display(onConnectScreen)` decides the highlight. On the Connect screen it's Scan, or Scan with the retry tip after a declined prompt. Anywhere else, step 1 points at Home's connection card (`TourTarget.StatusCard`): "Open Unison on your Mac and keep it on the same Wi-Fi. This phone connects by itself."
  - `tourTarget` forgets a control when it leaves the screen.
  - **Verified:** `TourFlowTest` 15/15, with `restartAlwaysStartsAtConnect`, `pairedButOffTheConnectScreenPointsAtTheStatusCard`, `onTheConnectScreenItPointsAtScan`, `aDeclinedPromptPointsBackAtScan` and `laterStepsShowTheirOwnTarget` all RED→GREEN. The gate built successfully with no warnings.
- **Task 6, release signing (part 1, before the key):**
  - The `release` build reads the upload key from a gitignored `android/keystore.properties` (`storeFile`, `storePassword`, `keyAlias`, `keyPassword`). Without that file, `bundle`/`package`/`assemble*Release` stop with "Release signing needs android/keystore.properties", and debug and the gates still build.
  - `.gitignore` adds `android/keystore.properties` and `*.jks`.
  - Version 0.5.0 (versionCode 6).
  - `BuildConfig.PHOTOS_GALLERY` (true) gates the setup Photos step and Settings → Photos. `docs/play/photos-fallback.md` gives the exact edits if Play rejects the declaration.
  - **Verified:** `PhotosGalleryFlagTest` RED→GREEN; the gate built successfully; `git check-ignore` matches both files; `bundleRelease` without the key fails with the message.
- **Task 6, part 2 (owner's go-ahead):** created the upload key `~/Keystores/unison-upload.jks` (RSA 4096, PKCS12, alias `upload`, 10000 days, CN=Venusai, C=IN, SHA-256 `1A:78:2E:A4…`) with a generated password. The password is written only to the gitignored `android/keystore.properties` (mode 600). `bundleRelease` builds a signed `app-release.aab` (17 MB) and `jarsigner -verify` says "jar verified". DEV-GUIDE gains "Releasing on Google Play".
- **Task 8, part 1, Play paperwork and privacy page:**
  - `docs/play/` holds the following, ready to paste:
    - `listing.md` (78-character short description, full description, category, contacts, what to keep out);
    - `declarations.md` (Accessibility as not a tool with no data collected, both foreground service types, Photos and videos, the other App content answers);
    - `data-safety.md` ("No data collected", relying on end-to-end encryption between the user's own devices, plus a pre-submit dependency check);
    - `app-access.md` (reviewer steps with the Mac app and Gatekeeper);
    - `video-scripts.md` (5 shot lists);
    - `closed-test.md` (12+ testers for 14 days);
    - `screenshots.md`;
    - `photos-fallback.md`.
  - The privacy page's Accessibility line now matches Plan 14: it reads the text box being typed into, which stays on the phone, and watches no other app. Dated 22 Oct.
  - **Verified:** website 34/34, build OK, check OK (30 files).

## 2026-10-22 — Unison on Google Play: design spec (docs/play-store-spec)
- **What:** brainstormed and wrote `docs/superpowers/specs/2026-10-22-unison-play-store-design.md`, with the clickable guided-tour prototype saved as `docs/superpowers/specs/assets/2026-10-22-guided-tour-prototype.html`.
  - **Scope:** the Play build ships every feature, including Unison control with `isAccessibilityTool="false"` and a full disclosure. Auto-Start is off.
  - **Tour:** a 5-step hands-on guided tour (connect, photo, notifications, clipboard, control).
  - **Disclosures:** a screen for each sensitive permission.
  - **Paperwork:** the declarations, Data safety ("no data collected", relying on end-to-end encryption between the user's own devices), the listing and the closed-test checklist.
  - **Decided after the builder check:** App access instructions instead of a demo mode; replace ML Kit (it sends diagnostics to Google) with an on-device decoder; and a Photos fallback.
  - **One build for everyone (owner):** auto-Start and `STORE_BUILD` are removed entirely, so there is no separate personal build and no `.dev` app id. The owner's phone moves to the signed build once (uninstall, install, re-pair).
- **Plan:** `docs/superpowers/plans/2026-10-22-unison-play-store-14.md`, 8 tasks:
  1. remove auto-Start and declare Unison control honestly;
  2. ZXing in place of ML Kit;
  3. disclosures;
  4. tour state machine;
  5. tour UI;
  6. release signing, App Bundle and version 0.5.0;
  7. the owner's phone on the signed build;
  8. paperwork, privacy page and review.
- **Why:** the owner wants Unison on Play without rejections. Policy findings, with sources, are in the spec's Constraints.
- **Verified:** docs only. The prototype was clicked through end to end in headless Chromium.

## 2026-10-22 — Ignore local tool folders (chore/gitignore-local)
- **What:** `.gitignore` now lists `.claude/` (Claude Code's project settings) and `brag-output/` (the /brag launch-video output). The owner asked for it, so the tree stays clean and `scripts/make-release.sh` can publish in one run.
- **Also:** committed `mac/MacDroid/Info.plist` at 0.4.1 (5). XcodeGen regenerates it from `mac/project.yml` on build, and it was left out of the release commit. The released app was already built as 0.4.1.
- **Verified:** `git status --porcelain` is empty.

## 2026-10-22 — Release 0.4.1: Mac and Android builds with the Support links (chore/release-0.4.1)
- **What:** bumped the versions to 0.4.1 so the new app builds carry Plan 13's links (Mac About "Support Unison", Android "Unison website").
  - Mac: `CFBundleShortVersionString` 0.4.1 and `CFBundleVersion` 5 in `mac/project.yml`.
  - Android: `versionName` 0.4.1 and `versionCode` 5.
  - `site.config.js` `version` set to 0.4.1.
- **Installed:**
  - **Android:** the debug APK, on the owner's Nothing Phone (3) over wireless debugging (`adb install -r`, so the pairing is kept). The phone reports versionName 0.4.1, versionCode 5.
  - **Mac:** the Release `Unison.app` from `scripts/make-release.sh --dry-run`, into `/Applications`. It is signed with the same "MacDroid Self-Signed" leaf `H"be20c074…"`, so keychain access and the pairing are kept, and it was launched.
- **Release:** DMG SHA-256 `60f1eb66a40482675b4976e859ddef4b8fe3b69a31a44430ef7e254388ab2453`, published as GitHub Release `v0.4.1` with the script's notes.
  - The publish was run as `gh release create` by hand, because `make-release.sh` refuses to publish with untracked files in the tree (the owner's `.claude/` and `brag-output/`, which were left alone).
- **Verified:** Android `:core:test :app:testDebugUnitTest :app:assembleDebug` built successfully with no warnings; the release build succeeded.

## 2026-10-22 — Support section live: GitHub Sponsors approved (chore/sponsors-live)
- **Merged** to `main` as `9bdf207` and pushed on the owner's go-ahead. This also pushed Plan 13 (`c6cb7bd`), which had been merged locally.
- **UPI:** `upiId` set to the owner's ID (`…@oksbi`), so the QR code and the pay link on phones are in the build. Test `ships with Sponsors and UPI live` went RED→GREEN; 34/34, check OK. The owner scans the QR code with a real app before the push.
- **What:** the owner's GitHub Sponsors profile was approved, and `https://github.com/sponsors/Venu005` returns 200.
  - `site.config.js` sets `sponsorUrl` to that URL, so the Support section and its nav and footer links are now in the build.
  - `upiId` stays `null` until the owner tests a real ID with two UPI apps.
  - Added `.github/FUNDING.yml` (`github: Venu005`), so the repo shows GitHub's Sponsor button, as the Sponsors dashboard suggests.
  - Test `ships with Sponsors live and UPI off` went RED→GREEN.
- **Verified:** `npm test` 34/34, build with no warnings, check OK on 30 files. The built page has `id="support"`, one Sponsors link and two `#support` links. A Playwright screenshot of `npm run preview` (no env overrides) shows the scene and the button.

## 2026-10-22 — Plan 13: Support Unison (feat/support)
- **Merged** to `main` as `c6cb7bd` on the owner's choice (local merge, not pushed). On the merged tree every gate passed: website 34/34 with check OK, Android build successful, `swift test` 370/370, `xcodebuild` succeeded.
- **Deferred minors from the final review:**
  - `sponsorUrl` isn't validated;
  - check-dist doesn't catch an unmarked `href="#support"`;
  - the chai glass's transmission material also runs on `lite`;
  - the head turn isn't clamped on narrow fine-pointer windows;
  - the "♥" is read aloud and there's no new-tab hint;
  - ROADMAP still says "Support Unison…";
  - `support-still.png` ships while the section is hidden.
- **Owner checklist:** preview the section; click the Mac button; tap the Android row; test the QR code and the UPI link with two real UPI apps before setting `upiId`.
- **Task 1, support settings and build-time filter:**
  - `website/src/support.js` provides `upiLink(id)` and `applySupport(html, site)`. It keeps or cuts the `<!-- support:… -->` and `<!-- upi:… -->` blocks, fills `%SPONSOR_URL%`, `%UPI_ID%` and `%UPI_LINK%`, and inlines the UPI QR code as SVG (dev dependency `qrcode` 1.5.4).
  - A malformed UPI ID stops the build.
  - `site.config.js` gains `sponsorUrl: null` and `upiId: null`.
  - Tests: `test/support.test.js` (7). `npm test` passes 28/28.
- **Final review fixes** (fresh reviewer, whole branch):
  - **Android guard.** `NoPaymentLinksTest` now scans visible strings (string literals and `<string>` bodies, skipping dotted identifiers) for support or supporters, tip or tips, donate, sponsor, chai and buy me. Before, it missed "Support" and "tip". New tests: `catchesMoneyWordingInVisibleText` (RED→GREEN) and `ignoresIdentifiersThatOnlyLookLikeIt`.
  - **UPI on desktop.** The UPI block is a plain `<div data-upi-href>`, and `main.js` turns it into a `upi:` link only on touch screens, because desktop browsers can't open `upi:`.
  - **QR size.** The QR code has the standard 4-module quiet zone and is 120 px wide, so it is easier to scan from a laptop screen.
  - Tests: website 34/34 (RED→GREEN for both new website tests). Playwright: desktop shows a `DIV` with a 120 px QR; touch shows an `A` with `href=upi://pay?…`.
- **Task 7, handoff:**
  - ARCHITECTURE (Support row and the app links), STATUS, ROADMAP and the README round table updated. The spec's Mac label is changed to "Support Unison".
  - All gates passed: website 32/32 with build and check OK; Android build successful; `swift test` 370/370; `xcodebuild` succeeded (Task 6).
- **Task 6, app links:**
  - **Mac:** About gains a "Support Unison" button that opens `…/unison/#support`. It has no "…", per the owner's button rule.
  - **Android:** Settings → About gains a "Unison website" row that opens the home page (`ACTION_VIEW`, with a toast if no browser is installed).
  - `NoPaymentLinksTest` fails if `android/app/src/main` ever contains a Sponsors, UPI or `#support` link, or the words sponsor, donate, tip jar or buy me (Google Play Payments policy).
  - **Verified:** `NoPaymentLinksTest` went RED→GREEN. Android `:core:test :app:testDebugUnitTest :app:assembleDebug` built successfully. `swift test` passed 370 tests, and `xcodebuild` succeeded. The only output line containing "warning" was Xcode's AppIntents metadata note, which is a tool log, not a compiler warning.
- **Task 5, still picture:**
  - `?still` renders one frozen frame: seated, mid-cheers, on a transparent page (`html.still-render`).
  - The frame was cropped into `public/support-still.png` (820×520, 142 KB). The static quality level shows it, with a faded right edge where the rug runs off.
  - **Verified:** reduced-motion screenshots at 1400 px and 390 px show the picture and working copy, and no scene loads. The steps are in DEV-GUIDE.
- **Task 4, bean bag scene:**
  - `makeFullRobot()` in `shared.js` builds the whole robot from `makeRobot`'s head, a lathe torso, and capsule arms and legs on pivots. `makeRobot` itself is unchanged.
  - `src/scenes/support.js` is ported from the spike and driven by `storyAt`/`createIdle`. The robot walks in, hops into the bag and cheers; hovering Sponsor makes it cheer, and clicking makes it sip while the link still opens.
  - On `lite` the robot starts seated and the bag has fewer segments.
  - The canvas sits in a `.stage` block passed to `setup()`, so phones get a correctly sized band above the copy. The pointer is still tracked over the whole section.
  - **Verified:** Playwright screenshots with the env overrides show the walk-in, the seated cheers, the hover cheer, and phone width 390 px (no sideways scroll, no console errors). `npm test` passes 32/32, and the build and check pass.
- **Task 3, story timeline:**
  - `website/src/support/story.js` holds `STORY` (the timings), `storyAt(t)` and `createIdle(random)`.
  - The first seated action is a cheers; after that it alternates with sips every 4.5–6.5 s.
  - A click asks for a sip. It is ignored before the robot sits, and it pushes the next idle action back.
  - Tests: `test/story.test.js` (4). `npm test` passes 32/32.
- **Task 2, Support section markup:**
  - `#support` added to `index.html` after the game section. It is wrapped in support markers, as are the nav (`.opt`) and footer "Support" links.
  - The page's styles are in `sections.css`, which also stacks the scene above the copy below 900 px.
  - The Android robot credit (CC BY 3.0) is in the footer of the home, privacy and 404 pages. The 404 page gains a footer to hold it.
  - `seo-plugin.js` runs `applySupport`. `vite.config.js` accepts `UNISON_SPONSOR_URL` and `UNISON_UPI_ID` for a local preview.
  - `check-dist` changes:
    - skips `upi:` links;
    - requires the credit on every page;
    - fails if the section or a Sponsors link ships while `sponsorUrl` is null, or if either is missing once it is set.
  - **Verified:**
    - Default build: check passes on 28 files, and the page has 0 `id="support"`.
    - Preview build with the env overrides: Playwright screenshots at 1400 px and 390 px show the copy, button, QR code and credit, with no sideways scroll.

## 2026-10-22 — Support Unison (tips): design spec (docs/support-spec)
- **What:** brainstormed and wrote `docs/superpowers/specs/2026-10-22-unison-support-design.md`.
  - **Payment route:** one-time tips through GitHub Sponsors, with a UPI QR code on the website as an extra.
  - **Website:** a new "Support Unison" section with a 3D scene. The full robot walks in with cutting chai, flops into a bean bag, cheers the visitor and sips.
  - **Mac:** a "Support Unison…" button in About.
  - **Android:** only a plain "Unison website" link, with no money wording, for Google Play's Payments policy.
  - The section stays hidden until `sponsorUrl` is set in `site.config.js`.
  - The owner-approved 3D spike is saved as `website/reference/support-beanbag-spike.html`.
- **Plan:** `docs/superpowers/plans/2026-10-22-unison-support-13.md` has 7 tasks: support config and build-time filter, markup and checks, the story timeline, the full robot and the bean bag scene, the still picture, the Mac and Android links, and the handoff. The Mac button is labelled "Support Unison" with no "…", per the owner's existing button rule.
- **Why:** the owner wants a way to receive tips from India and abroad while Unison stays free.
- **Verified:** docs only. The spike was checked in headless Chromium renders and approved by the owner.

## 2026-10-22 — README: drop the "Formerly MacDroid" line (docs/readme-tagline)
- **What:** removed the sub-heading "Formerly MacDroid. Code and internal ids still use that name." from the top of `README.md` at the owner's request. The naming note for contributors stays in `CLAUDE.md` and `docs/handoff/README.md`.
- **Verified:** docs only; the footer change before it is live (merge `fe551bf`, deploy passed).

## 2026-10-22 — Footer credit links to the developer's GitHub (feat/footer-github)
- **What:** "made by Venusai" in the home and privacy footers is a link to https://github.com/Venu005 (`rel="author"`), underlined on hover and focus. The URL lives in `site.config.js` `developer.url` (pages use `%DEV_URL%`) and is also the JSON-LD author/publisher `url`. Owner's request.
- **Verified:** `seo.test.js` author assertion RED→GREEN, `npm test` 21/21, build (no warnings), check ok; live after deploy.

## 2026-10-22 — Bing Webmaster Tools verification (chore/bing-webmaster)
- **What:** Bing's GSC import found no sites (the Google property was minutes old), so the site was added to Bing by hand. Its proof is served both ways: `website/public/BingSiteAuth.xml` at `/unison/BingSiteAuth.xml`, and `<meta name="msvalidate.01">` on the home page from `site.config.js` `verification.bing`. `npm run check` requires the XML file. Test `the home page carries the Bing verification tag; other pages do not` (RED→GREEN).
- **Verified:** `npm test` 21/21, build (no warnings), check ok (28 files); after deploy both proofs are live.

## 2026-10-21 — Google Search Console verification (chore/search-console)
- **What:** the owner's Search Console verification file is served at `/unison/google5e78a886f56186ac.html` (`website/public/`, copied verbatim). `npm run check` requires it and skips `google<token>.html` files in its per-page rules (they're plain text, not pages). Next for the owner: verify the URL-prefix property, then submit `sitemap.xml`, since crawlers won't find `/unison/robots.txt`.
- **Verified:** build (no warnings), check ok (27 files); after deploy the live URL returns the exact text.

## 2026-10-21 — Real install screenshots (feat/install-screenshots)
- **What:** the five install steps now show real screenshots taken on the owner's Mac (macOS 26) with a quarantined copy of the release DMG: the DMG window, "\"Unison\" Not Opened" (only a Done button on this macOS), Privacy & Security's "\"Unison\" was blocked… Open Anyway", the "Open \"Unison\"?" confirmation, and Unison's pairing screen with the QR code blurred (it holds the Mac's local address and a live code). Cropped to the relevant part (no sidebar with the Apple Account, no other files) and padded to 800×600 PNGs in `website/public/install/` (334 KB total). Step 2 and 4 copy now follow the real order: click Done; then Open Anyway, then password or Touch ID. `npm run check` also fails if a local `src`/`href` points at a file missing from `dist` (shown failing with one screenshot removed).
- **Verified:** `npm test` 20/20, build (no warnings), check ok (26 files). Merged to `main` as `e4e1d93` and pushed at the owner's request; the deploy passed and all five `/unison/install/step-N.png` return 200.

## 2026-10-21 — Unsigned DMG so the download opens (fix/unsigned-dmg)
- **What:** while taking the install screenshots, the downloaded `Unison.dmg` was blocked before it opened ("Apple could not verify \"Unison.dmg\""): macOS assesses a signed disk image, and ours was signed with the self-signed certificate. `scripts/make-release.sh` no longer signs the DMG; the app inside stays signed with "MacDroid Self-Signed", so Gatekeeper checks only the app, which is what the site's install steps cover. The `v0.4.0` release asset was replaced with the unsigned build (`gh release upload --clobber`) and its notes now carry the new SHA-256 `cab7af9583c6c190e6e24cd4edc6fb08da1756229b71c00ab0cedf915165fedf`. DECISIONS.md and DEV-GUIDE updated.
- **Verified:** dry run; `codesign -dv` on the DMG says "not signed at all"; the app inside keeps `certificate leaf = H"be20c074…"`; the owner opened a quarantined copy from Downloads without the DMG warning; the downloaded release asset's SHA-256 matches.

## 2026-10-21 — Visible play button on the demo video (fix/video-play-button)
- **What:** the browser's own play button is light grey and disappeared on the light poster (owner). The player now shows a 92 px black play button of our own; pressing it turns on the native controls and plays; it comes back when the video ends. The decorative spinning glow is hidden once a real video is there.
- **Verified:** `npm test` 20/20, build (no warnings), check ok. Merged to `main` as `7521d53` and pushed at the owner's request; the deploy passed and the live script contains the new button.

## 2026-10-21 — Demo video on the website (feat/demo-video)
- **What:** the owner's 22-second demo (`brag-output/brag.mp4`, 1080p H.264, 2.8 MB) is now `website/public/demo.mp4`, re-muxed losslessly with `+faststart` so it starts before it has fully downloaded; `brag.jpg` is its poster (`demo-poster.jpg`). The player placeholder's `data-video-src`/`data-video-poster` point at them, so `main.js` swaps in a `<video controls preload="none">`. The section label is "A quick tour". `npm run check` now fails if a set demo video or poster isn't in `dist` (shown failing with `demo.mp4` removed).
- **Verified:** `npm test` 20/20, build (no warnings), check ok (21 files). Merged to `main` as `5527121` and pushed at the owner's request; the deploy passed and https://venu005.github.io/unison/demo.mp4 serves the 2,789,846-byte file.

## 2026-10-21 — Website live, first Mac release
- **What (owner's go-ahead):** `feat/website` merged into `main` as `d232e89` (`--no-ff`) and pushed. GitHub Pages turned on with source "GitHub Actions" (needed the repo owner's admin token: `venusai-glitch` is a push-only collaborator). The `Website` workflow built, tested, checked and deployed: https://venu005.github.io/unison/. `scripts/make-release.sh` published `v0.4.0` with `Unison.dmg` (SHA-256 `3070f73dca698eb1e99e6155aa0e2ec9820ee69564059ca8bb1003159087d9b1`).
- **Verified live:** `/unison/`, `/unison/privacy/`, `/unison/llms.txt`, `/unison/sitemap.xml`, `/unison/og-image.png` return 200; a missing deep URL returns the custom 404 page; `releases/latest/download/Unison.dmg` returns 200 (11,958,965 bytes). Deferred minors from the final review: per-frame Vector3 allocations in the game, the hero repainting its screen every frame, `/unison/robots.txt` ignored by crawlers until there's a domain (submit the sitemap in Search Console), the 404's canonical pointing home, listeners outliving `stop()`, the grab raycast using the last pointer move, and reduced motion showing the icon instead of a still frame.

## 2026-10-21 — Plan 12: website (feat/website)
- **Repo renamed** by the owner to `Venu005/unison`: site URL is now `https://venu005.github.io/unison/` (base `/unison/`), `origin` points at the new repo, plan and spec updated.
- **Owner feedback (blurry, jagged 3D):** the quality check no longer uses `navigator.hardwareConcurrency`. Brave randomises it, which put a fast Mac on `lite`. `lite` is now only narrow (< 900 px) or touch screens, and it keeps antialiasing at up to 1.5× pixel ratio (`full`: 2×). The hero's laptop and robot are bigger on wide screens (camera 8.4 instead of 9.8). Test `the reported core count is ignored` RED→GREEN; suite 20/20.
- **Owner feedback:** the features section's card grid read as generic, so it's now an editorial list: six full-width sentence rows ("Send files *both ways.*" …) with hairlines; the row whose item just landed in the scene lights up in its colour, a line sweeps under it and its right column shows what arrived. The drag hint moved out of the 3D stage (cards covered it).
- **Final review fixes** (fresh reviewer, Opus; one Critical, four Important):
  1. **The robot could feed itself:** eating a held object left it "held", so letting go marked the eaten object as thrown, and respawns kept leftover throw time. Grab state now lives in `src/game/rules.js` (`grabState`, `eatBody`, `releaseHeld`, `respawnBody`); tests `letting go after the held object was eaten…`, `releasing a held object…`, `a respawned object is never still thrown` (RED→GREEN).
  2. **Old name on canvases:** the clipboard objects read `github.com/macdroid`; now `github.com/Venu005/unison`. The favicon copy drops the icon source's comments. `npm run check` is case-insensitive and scans `.svg` too (RED on the features chunk first).
  3. **Download buttons downloaded nothing:** nav, hero and game buttons now link to `releases/latest/download/Unison.dmg` and then scroll to the install steps; `npm run check` asserts it (RED first).
  4. **No grabbing outside `full`, and "open this on a computer" shown on computers:** grabbing now depends on the pointer (`canGrab`: any non-touch pointer with live 3D; test RED→GREEN), the copy follows `html[data-pointer]`, and reduced motion says the robot is resting. This is what blocked the owner from throwing.
  5. **Release script on a fresh clone:** it wrote its log before creating `mac/build`; reproduced with `mac/build` moved away, fixed (folder created first, staging folder removed on exit), dry run passes from scratch.
  Also: "and updates do too" removed from the install copy (Gatekeeper may ask again for a newly downloaded version). Verified: `npm test` 20/20, build (no warnings), check ok, release dry run from an empty `mac/build`.
- **Task 10, gates:** website `npm test` 16/16, build (no warnings), check ok; Mac `swift test` 370 and Debug build (Task 8, no code warnings); Android `:core:test :app:testDebugUnitTest :app:assembleDebug` passed. STATUS, ROADMAP, README (round table + Website section) updated. Next: whole-branch review, owner check, go-live on the owner's word.
- **Task 9 (deploy workflow):** `.github/workflows/website.yml` (build job: Node 24, `npm ci`, test, build, check, upload `website/dist`; deploy job: `actions/deploy-pages`), on pushes to `main` touching `website/**` and manual runs. ARCHITECTURE gains "Website and releases"; DEV-GUIDE gains "Deploying the website". Verified: `@action-validator/cli` passes; a clean `git archive` checkout runs `npm ci`, 16/16 tests, build (no warnings), check ok. Pages not enabled yet (owner's word, Task 10).
- **Task 8 (release script):** `scripts/make-release.sh [--dry-run]` builds Release, makes `Unison.dmg` (app + Applications shortcut), signs it with "MacDroid Self-Signed", prints the SHA-256 and (without `--dry-run`, clean tree only) publishes `v<version>` to `Venu005/unison` with the SHA-256 in the notes. Verified: dry run wrote an 11 MB DMG; mounted it shows `Unison.app` + `Applications -> /Applications`; DMG `Authority=MacDroid Self-Signed`; app requirement `identifier "dev.macdroid.mac" and certificate leaf = H"be20c074…"`, `codesign --verify --deep --strict` ok; `swift test` 370; Debug build, no code warnings. Nothing published.
- **Task 7 (the game):** `src/game/rules.js` `catchDecision` (eat what you hold or threw in the last `THROW_FRAMES` = 150 frames; anything that just falls on the head bounces) and `src/scenes/game.js`, the mockup's throw-at-the-robot scene with the full robot sitting on the "s" of the Unison wordmark. Grabbing is on only for `full`: on touch screens things still fall and the robot still moves, but a swipe always scrolls the page and the copy says to open it on a computer. Build: three.js is one lazy 503 kB chunk (128 kB gzip), so `chunkSizeWarningLimit` is 600. Verified: `npm test` 16/16 (rules RED first), build with no warnings, check ok.
- **Task 6 (features scene):** `src/scenes/features.js`, the mockup's "One link" scene as a module: two shader lanes, sparks, six item cards with soft glows, arrivals driving the MacBook-style desktop (menu bar, dock, the Unison window, banners) and the Nothing-style phone (dot-matrix clock, back light, flips), drag-to-spin with momentum (pointer capture on the stage), camera push-in on scroll. The two screens redraw only while an arrival animates, plus once a second for the clock. `lite`: no bloom, 250 sparks instead of 700. Verified: build (features chunk 8.5 KB gzip; three.js shared), check ok.
- **Task 5 (hero scene):** `src/scenes/hero.js`, the mockup's Peek scene as a module (`mount(section, quality)`): robot behind the lid with hands over the edge, eye tracking, blink, bob, pop-up, duck and camera swing on scroll; the laptop screen cycles four feature slides. Each slide's blurred glow is rendered once instead of every frame. `lite`: no shadows. Verified: build (hero chunk 122 KB gzip incl. three.js), check ok; browser run left to the owner check (Task 10).
- **Task 4 (capability tiers, shared 3D, lazy mounting):** `src/capability.js` `chooseQuality` gives `static` (no WebGL or reduced motion: a still picture), `lite` (width < 900, touch, ≤ 4 cores: no shadows/antialias, pixel ratio 1) or `full`. `src/three/shared.js` holds the mockup's helpers (robot, MacBook-style laptop, Nothing-style phone, dot-matrix text) plus `setup()` with `dispose()` and `run(s, tick)`, which pauses off-screen and in hidden tabs. `main.js` loads each scene module only when its section is within a screen's height, and falls back to the still picture if it fails. Verified: `npm test` 11/11 (capability RED first), build, check.
- **Task 3 (icons, preview image):** `scripts/render-icon.swift` takes an optional height (square callers unchanged; the Mac app icons re-render byte-identical). `website/scripts/render-assets.sh` renders `og-image.png` (1200×630, from `website/og/og-image.svg`: headline + icon art), `icon-192/512.png`, `apple-touch-icon.png` and copies `favicon.svg`. AppKit's SVG renderer ignores `<tspan>` positions and font weights, so the SVG uses one `<text>` per line and a matching stroke for bold. Verified: sizes with `sips`; `npm run build`, `npm run check` ok.
- **Task 2 (pages, styles, SEO plugin, dist check):** `index.html` (hero, video slot, features, install steps, game, footer; the Play button is a "Coming soon to Google Play" badge), `privacy/index.html` (every Android permission and Mac entitlement in plain words, developer Venusai and contact), `404.html`. `src/seo-plugin.js` fills `%SEO_HEAD%`, `%JSON_LD%` and the URL placeholders from `site.config.js` and emits `sitemap.xml`, `robots.txt`, `llms.txt`, `site.webmanifest`. `npm run check` fails the build on a "MacDroid" leak, a local link outside `/unison/`, a Play link while Play isn't live, a wrong JSON-LD OS or a hero `<h1>` that isn't real text (shown failing on a planted "MacDroid" and on a `/privacy/` link). Verified: `npm test` 6/6, `npm run build` (no warnings), `npm run check` ok.
- **Task 1 (scaffold, config, SEO module):** `website/` Vite package (vite 8.3.5, vitest 5.0.5, three 0.160.0, all exact). `site.config.js` is the single source of the site's name, URLs, developer and Play status. `src/seo.js` generates head tags, JSON-LD (`operatingSystem` "macOS" while Play is null), sitemap, robots, `llms.txt` and the web manifest. Verified: `npm test` 6/6 (RED first: module missing).

## 2026-10-21 — Plan 12: website plan written (feat/website)
- **What:** implementation plan `docs/superpowers/plans/2026-10-21-unison-website-12.md` (10 tasks: scaffold + SEO module, pages + dist check, icons + preview image, capability tiers + shared 3D, the three scenes, release script for `Unison.dmg`, Pages workflow, final gates and go-live on the owner's word). The approved mockup is now in the repo as `website/reference/mockup-v7.html` (it was gitignored scratch).
- **Verified:** docs only.

## 2026-10-21 — Rename merged to main; website design approved
- **What:** `chore/rename-unison` merged into `main` locally as `b67246c` (`--no-ff`) at the owner's request; not pushed. New builds installed on both devices (Mac: `/Applications/Unison.app`, old `MacDroid.app` removed, Dock tile repointed; phone: `:app:installDebug` over wireless debugging). Website design written, reviewed by a fresh builder check and approved by the owner: `docs/superpowers/specs/2026-10-21-unison-website-design.md` (one landing page with three 3D scenes, install steps, privacy page, SEO + `llms.txt`, GitHub Pages; this work also ships the first `Unison.dmg` release; Android shown as "coming soon").
- **Verified on `main`:** `swift test` 370 (tree identical to the branch, where all gates and the cross-platform test passed).

## 2026-10-21 — Renamed to Unison, MIT licence (chore/rename-unison)
- **What:** the product is now **Unison** everywhere a user sees it. "MacDroid" clashed with an existing commercial Android–Mac app (and "Droid"/"Mac" are trademarks). Changed: every user-facing string on both apps (and the tests that check them); the Mac app is built as `Unison.app` (`PRODUCT_NAME`, `CFBundleDisplayName`, local-network usage text, Services port `NSPortName`); Android app, notification-listener and accessibility labels ("Unison control"); the consent matcher now looks for "… with Unison?"; default received-files folders are `~/Downloads/Unison` and `Download/Unison` (files already in the old `MacDroid` folders stay there); README, CLAUDE.md and the handoff docs. Kept on purpose: bundle id `dev.macdroid.mac`, Android package `dev.macdroid.*`, keychain items, Bonjour `_macdroid._tcp`, `X-MacDroid-Session`, the "MacDroid Self-Signed" certificate, module/target/folder names, window-position keys. Added an MIT `LICENSE` (© 2026 Venu005). Rulings in DECISIONS.md.
- **Verified:** `swift test` 370; Mac Release build as `Unison.app` (bundle id unchanged), no code warnings; `:core:test :app:testDebugUnitTest :app:assembleDebug` passed; cross-platform test passed. Not yet tried on the devices: the phone needs the new build for "Unison control" auto-Start to match the renamed consent dialog.

## 2026-10-21 — Merged stable signing to main
- **What:** `fix/stable-signing` merged into `main` locally as `7afb438` (`--no-ff`) at the owner's request. Not pushed.
- **Verified on `main`:** `swift test` 370; Mac Debug build succeeded with no code warnings and carries the certificate-based designated requirement. Android unchanged. Still pending: the owner's check that a rebuild no longer prompts.

## 2026-10-21 — Stable self-signed code signing (fix/stable-signing)
- **What:** every build asked for the keychain password twice, even after "Always Allow". Ad-hoc signing made macOS know the app by its cdhash, which changes every build, and the identity is two keychain items. Users of a downloaded DMG would have seen the same two prompts after every update. New `scripts/make-signing-cert.sh` creates a self-signed "MacDroid Self-Signed" code-signing identity (RSA 2048, 10 years, codeSigning EKU, key usable by codesign without asking). `project.yml` signs with it (`CODE_SIGN_STYLE: Manual`). The designated requirement is now `identifier "dev.macdroid.mac" and certificate leaf = H"be20c074…"`, the same for every build. The Release build is installed in /Applications and running; the Debug copy was quit.
- **Verified:** Release build succeeded; `codesign -dr -` shows the certificate-based requirement; the app launched from /Applications. The owner still has to confirm that a later rebuild doesn't prompt (the first launch under the new signature asks once more).

## 2026-10-21 — Merged the memory pass to main
- **What:** `perf/image-decoding` merged into `main` locally as `bf9adf8` (`--no-ff`) at the owner's request. Not pushed.
- **Verified on `main`:** `swift test` 370; Mac app build, no code warnings. Android is unchanged since its gates passed on the branch.

## 2026-10-21 — Memory pass on the Mac app (perf/image-decoding)
- **What:** the owner asked for the Mac app to stay light, so the Mac code was read for memory and CPU hotspots. Rewriting in Go or Rust was ruled out (see DECISIONS.md). Transfers (chunked, progress throttled to 4 Hz), mirroring (hardware decode, drop to key frame), the notification list (50) and clipboard history (capped) were already fine. Two real problems were fixed:
  1. **Icons, Now Playing art and clipboard images** were drawn with `NSImage(contentsOf:)` in `body`. That re-read the file on every redraw, on the main thread, and decoded it at full size (a 5K screenshot is about 60 MB for a 28 pt square). The new `DownscaledImages` (MacDroidCore) decodes with ImageIO at the drawn pixel size into a bounded `NSCache` (300 images, 32 MB). The new `DownscaledImageView` (app, `Views/Shared`) loads it off the main thread; `AppIconView`, `NowPlayingCard` and `ClipboardView` use it.
  2. **The photo grid's decoded thumbnails** (`AppModel.thumbImages`) are capped at 600; the cache had no limit before.
- **Verified:** `DownscaledImagesTests` RED→GREEN (`aLargeImageIsDecodedAtTheSizeItIsDrawn`, `aSmallImageIsNotEnlarged`, `aMissingOrBrokenFileGivesNil`, `loadKeepsTheDecodeForLaterDrawsAtThatSize`); `swift test` 370; Mac app build, no code warnings; `:core:test :app:testDebugUnitTest :app:assembleDebug` passed (Android unchanged). Not yet measured on the running app with the phone connected.

## 2026-10-16 — Merged the backlog clean-up (Plan 11) to main
- **What:** `fix/backlog` merged into `main` locally as `d11b73f` (`--no-ff`) at the owner's request. Not pushed. New builds installed on the owner's phone (wireless adb, `:app:installDebug`) and the Mac (Debug build relaunched).
- **Verified on `main`:** `swift test` 366; Mac app build (no code warnings); `:core:test :app:testDebugUnitTest :app:assembleDebug` (no warnings); cross-platform test passed.
- **Open:** the owner's 7-step check (plan Task 13) and 8 deferred minors from the final review (listed in the Plan 11 entry below and in STATUS).

## 2026-10-16 — Plan 11: backlog clean-up (fix/backlog)
- **Task 1 (rulings):** owner rulings recorded in DECISIONS.md: free and unsigned for now (with the buy-once model if ever sold), contacts sync dropped, and Volume −/+ go to the Mac player while phone audio plays there. Every owner checklist is ticked as passed (2026-10-16), including the 2 GB+ file; items kept without a code change are marked "Kept (Plan 11)" with the reason in their follow-up lists. Plan: `docs/superpowers/plans/2026-10-16-macdroid-backlog-11.md`. Verified: docs only.
- **Task 2 (mirroring audio):** Volume −/+ in the mirror window change the Mac player's level (16 steps, kept as `mirror.volume`) while the phone's sound plays on the Mac, and they work even with remote control off; otherwise they still go to the phone (`MirrorVolume`, tests `volumeGoesToTheMacWhileItPlaysTheSound`, `volumeStepsByOneSixteenthAndClamps`). The player restarts itself when the output device changes (AirPods), and buffer completions from before a stop/restart no longer push its counter negative (an epoch). Verified: `swift test --filter MirrorVolumeTests` RED→GREEN; Mac app build, no code warnings.
- **Task 3 (mirror window, cursor, scroll):** turning the phone between portrait and landscape keeps the picture's long edge, so the window turns wide instead of short, and it stays on screen (`MirrorWindowFit`; tests `landscapeKeepsTheLongEdge`, `backToPortraitKeepsTheLongEdgeAsTheHeight`, `portraitToPortraitKeepsTheWidth`). The dot cursor shows only over the picture and only while control is on (`InputMapper.pictureRect`, `pictureRectIsCentredAspectFit`). Turning control off mid-drag lifts the finger. Scrolling is measured against the picture, not the whole view (`scrollIsAFractionOfThePictureNotTheView`). Verified: tests RED→GREEN; Mac app build, no code warnings.
- **Task 4 (mirror keyboard):** the mirror view is an `NSTextInputClient`, so dead keys (⌥E E → é) and input methods (Pinyin, Japanese) compose on the Mac and only committed text is sent. Esc leaves full screen first, then means Back. Tab, arrows and function keys are eaten rather than moving focus off the picture; other ⌘ shortcuts still reach the menu (tests `escLeavesFullScreenFirst`, `tabAndArrowsStayOnThePicture`, `otherCommandShortcutsStillReachTheMenu`; `keysMapToActions` now expects arrows to be swallowed). Verified: tests RED→GREEN; Mac app build, no code warnings.
- **Task 5 (remote-control text and gestures):** `input.text` is capped at 4,096 UTF-16 code units on both sides and never splits an emoji's surrogate pair (`InputText.capped`, `TextEdit.cap`; PROTOCOL.md says so). Backspace removes one character as the reader sees it, so a flag or a ZWJ family is one press (`BreakIterator`). A gesture Android refuses no longer stalls the queue until the next input. `CrossPlatformTest`'s back-to-back `delay(300)`/`delay(500)` are one `delay(800)`. Tests: `capsInUtf16UnitsWithoutSplittingAPair`, `textCapNeverSplitsASurrogatePair`, `backspaceRemovesAWholeFlagAndAZwjFamily` (RED→GREEN). Verified: `swift test` 352; Mac app build; `:core:test :app:testDebugUnitTest :app:assembleDebug`, no warnings.
- **Task 6 (Android capture):** on rotate or stop, the virtual display lets go of the encoder's surface before that surface is released. A second start while a session runs is ignored, and a service instance reused after a session ended starts clean, so it can still end. `stream`/`policy` are `@Volatile`. Frames are sent only once the media socket is open (`MediaStreamClient.isOpen`), so nothing queues up late and the codec config goes out exactly once. Platform code with no unit tests; verified by `:app:testDebugUnitTest :app:assembleDebug` with no warnings, and by the owner check at the end of the plan.
- **Task 7 (small wins on Android):** links that the Mac's parser accepts (`|`, `{`, `^`, IDN hosts) are no longer dropped on the phone. `LinkExtractor.isAllowed` checks the scheme and authority itself instead of using `java.net.URI` (`linksSwiftAcceptsAreAllowed`, RED→GREEN). Swiping away the ring notification stops the ringing (delete intent). App names are cached, so media callbacks don't query PackageManager on the main thread each time. The art cache key includes the art's size and the duration, and small placeholders aren't cached. Link notifications use their own id range instead of `url.hashCode()`. The unused `RingSession.timedOut` is removed (the Ringer's timer does the 30 s stop). Verified: `:core:test :app:testDebugUnitTest :app:assembleDebug`, no warnings.
- **Task 8 (small wins on the Mac, plus protocol):** `media.state` gains an optional `speed` (playback rate). The phone sends it, and sends a new state when it changes. The Mac projects the seek bar at that speed, so it no longer drifts at 1.5× (fixture `media.state.json`, PROTOCOL.md, both codecs; tests `mediaStateCarriesTheSpeed`, `projectedPositionAdvancesAtSpeed`, `sendsTheSpeedAndResendsWhenItChanges`). A released seek stays put until the phone catches up, or for 3 s (`MediaPresentation.PendingSeek`, `aReleasedSeekHoldsUntilThePhoneCatchesUp`). The `MediaArt` folder keeps the 8 most recently seen images (`IconCache.prune`, `pruneKeepsTheNewest`). Links opened on the Mac from the phone are limited to 3 in any 10 s (`LinkThrottle`, `linkThrottleAllowsThreeIn10Seconds`). Verified: `swift test` 357; `:core:test :app:testDebugUnitTest :app:assembleDebug`; Mac app build, no code warnings; cross-platform test passed.
- **Task 9 (file transfer on Android):** a cancel that lands while a part is being created no longer leaves the part behind. The engine keeps the part as soon as it exists and deletes it on cancellation, and "Ask where to save" prompts stay cancellable (`cancelDuringCreatePartDeletesThePart`, RED→GREEN). A late progress callback can't bring back a finished transfer's speed. Platform fixes:
- **Task 10 (file transfer on the Mac):**
- **Task 11 (connection core and hardening):**
- **Task 12 (UI leftovers):** the Mac's pairing window closes when the pairing view goes away (window closed, page left). Unpaired phones then can't reach `/v1/pair` with no code on screen, and coming back opens a fresh code. The popover's Settings button has ⌘,. Android setup keeps "welcome seen" and "battery step done" in the saved state, so a killed process resumes at the same step. Verified: Mac app build; `:app:testDebugUnitTest :app:assembleDebug`, no warnings.
- **Task 13 (final gates):** `swift test` 363 passed; `xcodegen generate` and the Mac app build succeeded with no code warnings; `:core:test :app:testDebugUnitTest :app:assembleDebug` passed with no warnings; cross-platform test passed. Handoff updated (STATUS, ROADMAP, README, ARCHITECTURE, DEV-GUIDE). Next: the final whole-branch review, then the owner's 7-step check (plan Task 13), then merge on the owner's word.
- **Final review fixes** (fresh reviewer on Opus: no Critical; two Important, plus one Minor re-graded to Important):
  1. **Now Playing art is pruned only when a session starts.** Pruning after every save deleted covers the phone sends only once per connection, so a playlist with more than 8 covers lost its art (`artFromThisSessionIsNeverPruned`, RED→GREEN).
  2. **Open/Reveal always look at the file again,** and the rows then follow. The popover rechecks when it opens, so a file deleted in Finder, or restored from the Trash, is reported correctly (`ReceivedFileChecks`; `actionsLookAgainAndRowsFollow`, `clearingRechecksEveryRow`).
  3. **The pairing window closes only when no pairing view is left.** A view that is replaced (disappears and reappears at once) kept getting its code closed under it and was stuck on the spinner (visible-view count; verified by the Mac app build).

  Verified: `swift test` 366; Mac app build, no code warnings; cross-platform test passed.
  - **Reconnect after sleep (Plan 1 Ruling 8):** the phone keeps one long-lived NSD discovery for as long as it wants the Mac, and every sighting wakes the retry, even at the same address. A Mac waking from sleep is reconnected in seconds, not after up to 30 s of backoff. Discovery restarts after 30 s if it ends (`MacLocator` contract updated; `sameAddressReappearanceWakesTheRetry`; `survivesStoreSaveFailure` now uses repeated sightings).
  - **Stale wake-ups:** nudges and sightings from before a session are drained on hello (`staleNudgeIsDrainedOnHello`). The phone's hello is sent before its socket is published to callers.
  - **Pairing:** pins compare case-insensitively (`fingerprintPinIsCaseInsensitive`). The pairing reply is capped at 64 KiB (`pairingResponseBodyIsBounded`). Typed codes keep only base32 characters (`normalizeCodeKeepsOnlyBase32`).
  - **Mac:** keychain writes use `SecItemUpdate` and add only when missing, so there's no delete-then-add window (`keychainOverwriteKeepsTheItem`, a regression test). Bonjour failures after start become the existing warning, and the `DNSServiceSetDispatchQueue` result is checked. TXT entries are cut on a character boundary (`txtEntryCutsOnACharacterBoundary`).
  - **Android hardening:** the Gradle wrapper pins `distributionSha256Sum` (taken from Gradle's published `.sha256`) with `validateDistributionUrl=true`. Backup and device transfer exclude all app data (pairing is tied to the Keystore key, which never travels). After an app update, `MY_PACKAGE_REPLACED` restarts the connection.

  Verified: tests RED→GREEN; `swift test` 363; `:core:test :app:testDebugUnitTest :app:assembleDebug`, no warnings; Mac app build; cross-platform test passed.
  - **Core fixes:**
    - A forgotten incoming record (its part became unreadable) deletes its `.macdroid-part` (`forgetRemovesThePartFile`).
    - A re-offer that arrives while the file is being verified is ignored, so a HEAD can't recreate an empty part.
    - A PUT whose `Content-Range` total differs from the offered size gets 416 (`putRejectsARangeBeyondTheOfferedSize`).
    - A GET's security-scoped access is released even when the phone disconnects before the response body starts (`AccessLease`; `leaseReleasesOnceWhenDroppedUnused`, `leaseReleasesOnceWhenEndedThenDropped`).
  - **App fixes:**
    - History rows cache whether the received file still exists, re-checked when the Files page appears.
    - The "Received" notification's Open/Show says "The file was moved or deleted" when it's gone.
    - Notification permission is read each time instead of being cached for the session.

  Verified: tests RED→GREEN, `swift test` 361; Mac app build, no code warnings; cross-platform test passed.
  - A MediaStore item still pending after `finish` is a failure, not Done.
  - A stale "Save … from your Mac?" notification says "That transfer is no longer waiting" instead of creating an empty document.
  - Home's Send says "Connect to your Mac first" while disconnected (it was silent).
  - Tapping a received file uses the off-main-thread existence check.
  - The SAF copy fallback creates its target as `application/octet-stream` when the name has an extension, so no second extension is added.

  Verified: `:core:test :app:testDebugUnitTest :app:assembleDebug`, no warnings.

## 2026-10-15 — Merged the calls minors to main
- **What:** `fix/calls-minors` merged into `main` locally as `73fb277` (`--no-ff`) at the owner's request. Not pushed.
- **Verified on `main`:** `swift test` 341; Mac app build (no code warnings); `:core:test :app:testDebugUnitTest :app:assembleDebug` (no warnings); cross-platform test passed.

## 2026-10-15 — Calls: the 8 deferred minors fixed (fix/calls-minors)
- **Owner:** calls from the Mac work (Answer, Decline, Hang up confirmed). The 8 deferred minors from the Plan 10 final review are now fixed:
  1. **The notice names the right action** when a call ends as Decline or Hang up is pressed (`theNoticeNamesTheActionEvenWhenTheCallEnded`).
  2. **A ringing call shows over a notice** and its sound plays at once; the 3 s notice timer restarts only when the notice changes (`aRingingCallShowsOverANotice`).
  3. **A phone link that launches MacDroid** waits up to 5 s for the phone to connect (`CallCenter.waitUntilSupported`, `waitsForThePhoneToConnect`).
  4. **Vanity numbers in links** are spelled on the keypad (`tel:1-800-FLOWERS` → `18003569377`); pasting still drops words (`telLinksSpellVanityNumbers`).
  5. **No crash from an unexpected error** in `CallBridge` or `NotificationBridge`; the Mac hears "not supported" or "failed".
  6. **Call panel hardening:** the panel can become key without activating MacDroid, and its view is set once.
  7. **No race on reconnect:** `ConnectionHub.events` gives status changes and messages in one ordered stream, and `CallCenter` reads it (`eventsKeepStatusAndMessagesInOrder`).
  8. **A notification that turns into a call** leaves the Mac's notification list, and a call that turns back into a notification ends as a call.
- **Verified:** `swift test` 341; Mac app and Android builds with no warnings; `:core:test :app:testDebugUnitTest`; cross-platform test passed twice.

## 2026-10-15 — Merged calls on the Mac (Plan 10) to main
- **What:** `feat/calls` merged into `main` locally as `c9ae68f` (`--no-ff`) at the owner's request, after they tried the dialer, phone links and the Settings fixes. Not pushed.
- **Verified on `main`:** `swift test` 336; Mac app build (no code warnings); `:core:test :app:testDebugUnitTest :app:assembleDebug` (no warnings); cross-platform test passed.
- **Open:**
  - the owner hasn't yet confirmed Answer / Decline / Hang up from the Mac (checklist items 3–7, 10–12)
  - 8 deferred minors in `docs/superpowers/plans/2026-10-15-macdroid-calls-followups.md`

## 2026-10-15 — Plan 10: calls on the Mac (built on feat/calls)
- **Task 1:** on-device probe skipped (owner). The fallbacks in the plan cover it (label-matched buttons, error notices); background answer and dialing are checked in the owner checklist. Notes in `docs/superpowers/plans/2026-10-15-macdroid-calls-followups.md`.
- **Task 2:** `call.state` / `call.action` / `call.dial` / `call.error` in both codecs, 5 fixtures, `calls` feature on both sides, PROTOCOL.md 'Calls rules'. Verified: `swift test` 318, `:core:test`, Mac app build.
- **Task 3:** Android core `CallTracker` (changes only, ended on removal, re-send on reconnect, actions → the notification's intents or `callGone`/`notSupported`), `CallNumbers`, `CallLabels`. Verified: `:core:test` (CallTrackerTest 14).
- **Task 4:** Mac core `CallCenter` (panel: notice → newest ringing → newest active; errors → notices; disconnect clears; dialing gated on `calls`), `PhoneNumbers` (clean, `tel:` links), `CallPresentation`. Verified: `swift test` 327.
- **Task 5:** Android call notifications → `CallTracker` (kept out of notification mirroring); Answer/Decline/Hang up fire the phone app's own intents; `call.dial` via `TelecomManager.placeCall` (`CALL_PHONE`); Settings → Calls. Verified: `:core:test :app:testDebugUnitTest :app:assembleDebug`, no warnings.
- **Task 6:** Mac call panel (non-activating, top right, sound on ring, timer, notices for 3 s), number pad on the Phone page, `tel:` links with confirmation, active call in the popover, Settings → Calls. Verified: Mac app build, no warnings.
- **Task 7:** cross-platform test: the phone's ringing call reaches the Mac, the Mac answers and dials, and the end arrives. Verified: `scripts/cross-platform-test.sh` passed twice; all gates green.
- **Task 8:** handoff updated (DECISIONS, STATUS, ROADMAP, README); owner checklist in the follow-ups file. Final gates: `swift test` 327 passed; Mac app build succeeded, no warnings; `:core:test :app:testDebugUnitTest :app:assembleDebug` passed, no warnings; cross-platform test passed. Not merged.
- **Final review fixes** (fresh reviewer; 4 Important fixed, each with a test that failed first):
  - **A stale action no longer loses the live call.** After a refused or failed action the phone sends the call's state again, and the Mac drops a call only for `callGone` (`aStaleActionResendsTheLiveCall`, `notSupportedKeepsTheCall`).
  - **Missed-call notifications** with only the call category stay in notification mirroring. Older call notifications count as calls only with Answer, Hang up or the ongoing flag (`olderCallNotificationsNeedAFlagOrAButton`).
  - **`tel:` links can't run phone codes.** Links containing `*` or `#` (call forwarding, USSD) are refused with "That doesn't look like a phone number"; the number pad still allows codes (`phoneCodesInLinksAreRefused`).
  - **No leftover calls after the notification listener rebinds** (`CallTracker.sync`, `syncDropsCallsThatWentAway`).
  - Verified: `swift test` 329; CallTrackerTest 17; Mac and Android builds with no warnings; cross-platform test passed.
- **Owner check, step 9:** "Use MacDroid for phone links" failed with "The file couldn't be opened".
  - **Cause:** macOS doesn't let a sandboxed app make itself the `tel:` handler. The same call from outside the app succeeded, and it made MacDroid the owner's handler.
  - **Fix:** the button is replaced by a line in Settings → Calls that says which app opens phone links, and how to choose MacDroid (`phoneLinksLine`, test RED→GREEN; `swift test` 330).
- **Owner feedback: a better dialer.** The cramped number pad on the Phone page is replaced by its own small **"Call"** window, opened from **Call…** on the Phone page or the phone icon in the popover:
  - a large centred number, with ⌫ (hold it to clear)
  - round 1–9 / `*` / 0 / `#` keys; hold 0 for `+`
  - a big green call button; dialing closes the window, and the call panel takes over
  - keyboard: digits, ⌘V paste (number only), Delete, Return to call, Esc to close
  - typing rules live in the tested `DialInput` (`swift test` 336)
- **Owner feedback: no "…" on buttons.** Removed the trailing ellipsis from all button labels (Call, Pair a Different Phone, Forget This Phone, Pair a Phone, Send Files, Muted Apps, Choose). The "Settings…" menu item keeps it, as macOS menus do. Verified: Mac app build.

## 2026-10-15 — Calls plan (Plan 10)
- **What:** wrote `docs/superpowers/plans/2026-10-15-macdroid-calls-10.md`, with 8 tasks:
  1. an on-device probe with the owner
  2. `call.*` protocol
  3. Android core `CallTracker`
  4. Mac core `CallCenter`
  5. Android call notifications, actions and dialing
  6. the Mac panel, number pad, links and settings
  7. the cross-platform test
  8. the handoff and checklist
- **Branch:** `main` (plan only); the work goes on `feat/calls`.

## 2026-10-15 — Spec: calls on the Mac (Plan 10)
- **What:** wrote `docs/superpowers/specs/2026-10-15-macdroid-calls-design.md` after brainstorming with the owner:
  - **Incoming:** a call panel on the Mac (name/number, Answer, Decline; Hang up during a call), driven by the phone app's call-style notification, which the notification listener already sees.
  - **Outgoing:** a number pad on the Phone page, and `tel:` links (with confirmation) via `TelecomManager.placeCall` (`CALL_PHONE`).
  - **Protocol:** a `calls` feature with `call.state` / `call.action` / `call.dial` / `call.error`.
  - **Audio** stays on the phone (Android doesn't allow otherwise); no auto-speaker (owner's choice A).
  - Task 1 is an on-device probe.
- **Branch:** `main` (spec only); the work goes on `feat/calls`.

## 2026-10-15 — Webcam parked
- **What:** brainstormed "phone as a Mac webcam" and parked it before a spec.
  - A system-wide camera needs a camera extension, which needs a paid Apple Developer Team ID (the owner plans to enrol later).
  - The owner's phone has no USB webcam mode.
  - The OBS bridge route is noted for later. Recorded in ROADMAP.md.
- **Branch:** `main` (docs only).

## 2026-10-15 — Plan 9 (automatic phone → Mac clipboard) dropped
- **What:** ran Plan 9's on-device probe with the owner. The control service saw System UI's copy preview (`clipboard_ui`, which shows `minimized_preview`, then `clipboard_preview`/`text_preview`) and could open the invisible reader from the background and read the clipboard (28–219 ms).
- **The problem:** every read shows Android's clipboard-access message and refreshes the screen twice (the reader opening and closing).
- **What we tried and dropped:** a floating one-tap "Send to Mac" button; the owner didn't like it either.
- **Outcome:** Plan 9 dropped. Phone → Mac stays manual (tile, notification button, Share). The spec and plan are kept with a "Dropped" note. No product code changed; `feat/auto-clipboard` (no commits) deleted; the normal build is reinstalled on the phone.

## 2026-10-15 — Automatic clipboard plan (Plan 9)
- **What:** wrote `docs/superpowers/plans/2026-10-15-macdroid-auto-clipboard-9.md`, with 7 tasks:
  1. an on-device probe with the owner
  2. `clipboard.set` `auto`
  3. Android core `CopyDetector` / `AutoClipboardPolicy`
  4. a silent Mac apply
  5. the service trigger, reader and Clipboard-tab switch
  6. the cross-platform test
  7. the handoff and checklist
- **Rulings in the plan:** the switch lives on the Clipboard tab, next to "Get Mac clipboard" (the phone's Settings has no Clipboard section); a copy is the preview appearing or showing different text, so two quick copies both count.
- **Branch:** `main` (plan only); the work goes on `feat/auto-clipboard`.

## 2026-10-15 — Spec: automatic phone → Mac clipboard (Plan 9)
- **What:** wrote `docs/superpowers/specs/2026-10-15-macdroid-auto-clipboard-design.md` after brainstorming with the owner. Copying text on the phone goes to the Mac by itself:
  - The "MacDroid control" service sees System UI's "copied" preview and briefly opens the invisible `ClipboardSendActivity` to read and send.
  - Text only; never sensitive items; no echo.
  - Silent on success, a toast on failure.
  - `clipboard.set` gets an optional `auto` field so the Mac skips its notification.
  - Task 1 is an on-device probe.
- **Constraint (owner):** the app must work with no developer options, debugging, adb grants or Shizuku.
- **Branch:** `main` (spec only); the work goes on `feat/auto-clipboard`.

## 2026-10-15 — Merged mirroring and remote control (Plans 7 and 8) to main
- **What:** `feat/mirroring` merged into `main` locally as `75ac85b` (`--no-ff`) at the owner's request, after they tried mirroring and control on their phone and Mac. Not pushed.
- **Verified on `main`:** `swift test` 317; Mac app build (no code warnings); `:core:test :app:testDebugUnitTest :app:assembleDebug` (no warnings); cross-platform test passed.
- **Open:** the owner checklists, the deferred minors and the volume ruling in `docs/superpowers/plans/2026-10-14-macdroid-mirroring-followups.md`.

## 2026-10-15 — Decision: no locked or screen-off mirroring
- **What:** the owner asked about iPhone-style mirroring (phone locked, showing "in use"). On Android a normal app can't do that: capture ends on lock, and a cover on the phone would be captured too. Screen-off mirroring through Shizuku (as scrcpy does) was offered and declined. Mirroring stays as built, with the phone unlocked and its screen on. Recorded in DECISIONS.md.
- **Branch:** `feat/mirroring` (docs only). Also installed the current build on the owner's phone (`installDebug` over Wireless debugging) and Mac.

## 2026-10-15 — Plan 8: remote control (built on feat/mirroring)
- **Task 1:** `input.pointer/scroll/key/text` and `input.notice` (a ruling: carries "Click a text field on the phone first") in both codecs, 5 fixtures, `control` feature on both sides, PROTOCOL.md "Remote control rules".
- **Task 2:** Android core control rules: `GestureTracker` (tap, long-press, continued drag strokes), `SegmentQueue` (coalescing), `ScrollGesture`, `TextEdit` (cursor, selection, whole-emoji delete), `ConsentMatcher` (only MacDroid's screen-share consent), `MirrorPhoneSession.awaitingConsent` and `controlChanged`. Verified: `:core:test` (ControlRulesTest 11, MirrorRulesTest 10).
- **Task 3:** Mac core input: `InputMapper` (aspect-fit fractions, nothing in the black bars, scroll fractions), `MoveThrottle` (≤ 120 Hz), `MirrorKeys`, `MirrorSession.sendInput` gated on streaming + `control` + the phone's service, and the control/text-field notices. Verified: `swift test` 316, Mac app build with no warnings.
- **Task 4:** Android 'MacDroid control' accessibility service: gestures with continued strokes and coalescing, Back/Home/Recents/lock, volume, text into the focused field (or `input.notice`), auto-Start of the screen-share consent while a session waits; `ScreenSize`; Settings → Remote control (service status, auto-Start switch, microphone); `STORE_BUILD` flag; `control` reported in `mirror.state` and on changes. Verified: `:core:test :app:testDebugUnitTest :app:assembleDebug` with no warnings; on-device check is in the owner checklist.
- **Task 5:** Mac input over the mirror picture: click/drag as pointer events (≤ 120 Hz, nothing in the black bars, lift when leaving), right-click Back, scroll batched every 33 ms, typing in 30 ms batches, ⌘V paste, Delete/Return/Esc; Back/Home/Recents/Volume/Lock bar buttons; control and text-field notices; ordered sending through one stream. Verified: `swift test` 316, Mac app build with no code warnings.
- **Task 6:** cross-platform test covers remote control: the Mac sends pointer, scroll, key and text only once the phone reports control on; the phone's gesture rules turn the click into a tap; the phone's `input.notice` reaches the Mac. Verified: `scripts/cross-platform-test.sh` passed twice; all gates green.
- **Task 7:** handoff updated (ARCHITECTURE, DECISIONS, DEV-GUIDE, STATUS, ROADMAP, README); owner checklist added to `docs/superpowers/plans/2026-10-14-macdroid-mirroring-followups.md`. Final gates: `swift test` 316 passed; Mac app build succeeded with no code warnings; `:core:test :app:testDebugUnitTest :app:assembleDebug` passed with no warnings; cross-platform test passed. Not merged: the owner checks Plans 7 and 8 together.
- **Final review fixes** (fresh reviewer; one Critical, five Important fixed, each with a test that failed first):
  - **Scrolling could tap:** a wheel notch or slow scroll made a swipe under Android's touch slop (a click), and every 33 ms batch queued its own 120 ms swipe. Now the phone's `ScrollBuffer` adds batches up while a swipe plays and never sends one under 3 % of the screen; the Mac scales wheel lines to 40 points (`tinyScrollsNeverBecomeATap`, `scrollBatchesMerge`, `aStaleScrollRemainderIsForgotten`, `wheelLinesScaleToPoints`).
  - **Stuck finger:** a session ending mid-drag or mid-long-press now lifts the finger (`MirrorPhoneSession` `onInputEnd` → `MacDroidControlService.reset()`; the long-press timer re-checks the session) (`leavingStreamingEndsInput`).
  - **Auto-Start:** the consent container must name MacDroid (System UI reuses it for its recorder and Cast), and the fallback needs "… with MacDroid", so the shade can't match (`consentNeedsMacDroidNamedInTheDialog`).
  - **Passwords:** password fields read back as bullets; typing now edits what MacDroid typed there (`SecretShadow`), and leaves a field with unknown contents alone (`passwordsAreEditedFromWhatWasTyped`).
  - **Return** in a single-line field presses the keyboard action (search, send) instead of adding a newline (`returnSubmitsSingleLineFields`).
  - **Tap position:** `ScreenSize` uses logical pixels (`maximumWindowMetrics`), so a lowered screen-resolution setting doesn't shift taps.
  - Verified: `swift test` 317; Mac app build; Android gates with no warnings; cross-platform test passed.

## 2026-10-14 — Remote control plan (Plan 8)
- **What:** wrote `docs/superpowers/plans/2026-10-14-macdroid-remote-control-8.md` (7 tasks): `input.*` protocol (+ `input.notice`, a ruling), Android core gesture/text/consent rules, Mac core input mapping and gating, the "MacDroid control" accessibility service with auto-Start and Settings → Remote control, the Mac input view and bar buttons, cross-platform, final checklist. Auto-Start also answers the owner's "it asks for Share screen every time".
- **Branch:** `feat/mirroring` (plan only).

## 2026-10-14 — Mirroring: lower audio delay (owner report)
- **What:** the owner heard the Mac's sound lag. Diagnostics showed the Mac's audio queue sitting near 100 ms instead of the 40 ms target, plus an 80 ms capture buffer on the phone. Now:
  - Past 80 ms queued, the Mac drops chunks until it is back at 40 ms (test `aFullQueueCatchesUpToTheTarget`).
  - The phone's playback-capture buffer is Android's minimum (at least two 10 ms chunks).
- **Also found:** the earlier "sound only on the phone" was Bluetooth earbuds plus the volume being raised again. Sound plays on the Mac once the phone is on its speaker with mirroring running. The owner's Wi-Fi is 2.4 GHz (channel 6, 802.11n) and was congested during testing: Mac → router ping averaged 339 ms. Retest on a calm network or 5 GHz.
- **Branch:** `feat/mirroring`. Verified: `swift test` 306, Mac app build, Android build; installed on both devices.

## 2026-10-14 — Plan 7: mirroring (in progress on feat/mirroring)
- **Task 1:** on-device probe with the owner (debug source set only); results in `docs/superpowers/plans/2026-10-14-macdroid-mirroring-followups.md`:
  - background start needs the accessibility service
  - auto-Start presses "Share screen" (`android:id/button1`) on an unlocked phone
  - capture ends when the phone locks, and the lock screen can't be captured
  - playback capture works with the phone muted
- **Task 2:** `mirror.*` control messages (start, state, stop, keyframe, ping, pong) in both codecs, 7 fixtures, `mirror` feature on both sides. Verified: `swift test` 275, `:core:test`, `assembleDebug`.
- **Task 3:** media frame header (`MirrorFrame`) on both sides with the shared `mirror-frames.json` fixture; PROTOCOL.md "Mirroring media stream".
- **Task 4:** Mac core `H264` (Annex-B split, SPS/PPS → format, AVCC sample buffers marked display-immediately) and the shared `h264/sample.h264` fixture (ffmpeg, 320×240 then 240×320, parameter sets once per half like MediaCodec), made by `scripts/make-h264-fixture.sh`.
- **Task 5:** Mac core mirroring timing (monotonic clock, clock-offset median of 5, latency meter over 30 frames), `VideoBacklog` (drop to the next key frame past 3 waiting) and `AudioJitter` (start at 40 ms, skip over 100 ms, rebuild after running dry).
- **Task 6:** Mac core `MirrorSession` (start/stop, 20 s consent hint, 60 s timeout, ping/pong offset, end reasons, disconnect) and the `/v1/mirror` route gated by `X-MacDroid-Session`; the WebSocket max frame is now 4 MiB with control messages still capped at 1 MiB; `swift-http-types` declared explicitly in `Package.swift` (already resolved through Hummingbird).
- **Task 7:** Android core `MirrorSize` (fit to maxSize, multiples of 16, bitrate), `SendPolicy` (drop video to a key frame past 300 ms queued, audio past 200 ms; ruling: time at the bitrate instead of the spec's 1 MB, which is a second of lag) and `MirrorPhoneSession` (states, replace, 60 s consent timeout, Mac stop, lost connection).
- **Task 8:** Android mirroring:
  - the consent notification and activity (wakes the screen, microphone permission, entire screen only)
  - the `mediaProjection` foreground service holding a screen wake lock (capture ends on lock, from the probe)
  - the H.264 surface encoder (CBR, no B-frames, key frame on request, rebuilt on rotation)
  - playback-capture audio with the phone's speaker muted meanwhile (restored at the end)
  - the pinned `/v1/mirror` stream with one reconnect and the send policy
  - Verified: Android gates; capture is checked on device in the owner checklist.
- **Task 9:** Mac mirror window (aspect-locked to the phone, remembered frame, Keep on top, latency readout, Stop), `MirrorRenderer` (hardware decode, display immediately, drop to key frame, resync on a new format), `MirrorAudioPlayer` (40 ms cushion, skip ahead), `MirrorPresentation` copy, Mirror buttons on the Phone page and popover, the "Update MacDroid on your phone" line, and Settings → Mirroring (Quality, Frame rate, Phone audio, Show latency).
- **Task 10:** cross-platform test covers mirroring: the Mac starts a session, a wrong session id is refused, the H.264 fixture is decoded on the Mac (20 frames, 4 key frames), 3 audio chunks arrive, a key-frame request reaches the phone, and the phone's stop is seen. Passed twice.
- **Task 11:** probe removed (debug source set); handoff updated (ARCHITECTURE mirror components, DECISIONS, DEV-GUIDE, STATUS, ROADMAP, README) and the owner checklist in the follow-ups file. Gates: `swift test` 301, Mac app build with no warnings, Android gates with no warnings, cross-platform test passed.
- **Final review (Opus), 6 Important fixed:**
  - I1: clicking Mirror while mirroring brings the window forward instead of restarting (which silenced audio).
  - I2: the Mac stops reading a media stream as soon as its session ends, and clears the picture on stop.
  - I3: a lost key-frame request is repeated: the phone asks once more when its queue drains, and the Mac asks again every 30 dropped frames.
  - I4: the media socket uses a 128 KB send buffer and TCP_NODELAY, so a backlog stays visible to the send policy.
  - I5: no frame for over a second shows "Reconnecting…" and hides the latency.
  - I6: capture setup failures end the session instead of crashing the app; `onDestroy` cleans up; the muted volume is persisted and restored at the next app start if the app was killed.
  - Verified: `swift test` 305, Android gates, Mac app build with no warnings, cross-platform test passed.
  - 9 minors deferred in `docs/superpowers/plans/2026-10-14-macdroid-mirroring-followups.md`.

## 2026-10-14 — Mirroring plan (Plan 7)
- **What:** wrote `docs/superpowers/plans/2026-10-14-macdroid-mirroring-7.md` (11 tasks):
  1. an on-device probe with the owner
  2. protocol
  3. the media frame header
  4. H.264 packaging with an ffmpeg-made fixture
  5. Mac timing, backlog and audio jitter
  6. `MirrorSession` and the `/v1/mirror` route
  7. Android size, send policy and phone session
  8. Android capture service, encoder, audio and stream
  9. the Mac window, video and audio
  10. cross-platform
  11. probe removal and checklist
- **Rulings the plan makes:**
  - consent via a "Tap to start" notification until Plan 8's accessibility service lifts Android's background-start block
  - entire screen only on API 34+
  - sender thresholds in time (300 ms video, 200 ms audio) instead of 1 MB
  - latency measured with the built readout
- **Branch:** `main` (docs only). Execution goes on `feat/mirroring`; Plan 8 (remote control) follows.

## 2026-10-14 — Screen mirroring and remote control spec (Plans 7 and 8)
- **What:** brainstormed with the owner and wrote `docs/superpowers/specs/2026-10-14-macdroid-mirroring-control-design.md`:
  - mirroring with phone audio (choice B: use apps and watch videos) in its own Mac window (A)
  - a dedicated mutual-TLS media WebSocket (H.264 hardware codecs, no B-frames, drop to key frame, PCM audio); input on the control WebSocket
  - remote control through an accessibility service (A: no debugging), including auto-Start of Android's capture consent so the phone can be reached asleep or locked (B)
  - latency targets: 50–80 ms screen to Mac, under 50 ms click to phone, with a readout
  - an on-device test first on the owner's phone
- **Why:** the owner's agreed next round; remote control depends on the mirror, so mirroring is Plan 7 and control is Plan 8 on one branch.
- **Branch:** `main` (docs only). Self-reviewed (Delete key folded into the protocol, accessibility scope stated, Mac-side catch-up drops to key frames, monotonic clocks for latency).

## 2026-10-14 — Photos follow-ups merged to main
- **What:** merged `fix/photos-minors` into `main` (`2807ce9`) at the owner's request: the 9 deferred photos minors (M1–M9, below).
- **Verified:** the merged tree is identical to the branch, where `swift test` (274), the Mac app build, the Android gates and the cross-platform test passed; both apps are installed on the owner's devices.
- **Next (agreed order):** screen mirroring (low latency), view-only first; then remote control.

## 2026-10-14 — Photos follow-ups (the 9 deferred minors, on fix/photos-minors)
- **Verified (whole branch):** `swift test` 274, Mac app build with no warnings, Android `:core:test :app:testDebugUnitTest :app:assembleDebug` with no warnings, `./scripts/cross-platform-test.sh` passed. Installed on the owner's phone and Mac.
- **M9:** the Mac keeps only thumbnails it asked for (and hasn't given up on); unrequested ones are dropped. Test `unrequestedThumbnailsAreDropped`.
- **M2:** concurrent cache fetches of the same photo (double-click plus Space, a drag during a preview) share one transfer. Test `concurrentCacheFetchesOfOnePhotoShareATransfer`.
- **M1:** a photo fetch whose bytes stop moving for 30 s (not while verifying a finished file) now fails instead of spinning; forgetting a fetch (timeout, stall) also cancels a transfer that slipped in meanwhile. `PhotoTransfers.isActive` became `progress` (done, size); `TransferManager.photoProgress`, async `forgetPhoto`. Tests `aStalledTransferFailsAndIsForgotten`, `forgettingAPhotoCancelsItsTransfer`; `aStartedTransferDoesNotTimeOut` now moves its bytes.
- **M6:** Forget now stops every photo transfer, clears expected photo ids and deletes the cached originals (`TransferManager.forgetAllPhotos`); `PhotosClient.reset` also answers pending fetches instead of leaving them to time out. Tests `forgettingAllPhotosEmptiesTheCache`, `resetAnswersPendingFetches`.
- **M8:** on the phone, photos the Mac fetches have their own 3 upload slots, so a phone busy sending files still answers within the Mac's 30 s. PROTOCOL.md transfer rules updated. Test `photosHaveTheirOwnSlots`.
- **M7:** `enqueueClipboard` got its KDoc back from `enqueueWithId` (comment only).
- **M4:** after a photos permission prompt (setup step or Settings), a limited-access user who picked a different set now makes the Mac reload, even though the level stays "Selected". Core `PhotoAccessWatcher` (tested) replaces the bridge's inline check. Tests `PhotoAccessWatcherTest`.
- **M5:** Settings → Photos sends you to the app's settings only when nothing was granted and Android won't show the prompt again (`shouldShowRequestPermissionRationale`), not after a first "Don't allow". Test `settingsOnlyWhenAndroidStopsAsking`.
- **M3:** the phone watches only the Images and Video MediaStore collections for `photos.changed`, so downloads and files received from the Mac no longer reload the Mac's Photos page. Glue (no JVM test); verified by the build and on the device.

## 2026-10-14 — Photos merged to main
- **What:** merged `feat/photos` into `main` (`37b425c`) at the owner's request: Plan 6 photo browsing and transfer with the final-review fixes.
- **Verified:** the merged tree is identical to `feat/photos`, where `swift test` (268), the Mac app build, the Android gates and the cross-platform test passed; both apps were installed on the owner's devices.
- **Next:** the 9 deferred minors from `docs/superpowers/plans/2026-10-13-macdroid-photos-followups.md`, on `fix/photos-minors`.

## 2026-10-14 — Plan 6: photos (in progress on feat/photos)
- **Task 1:** photos messages (`photos.albums/albumList/query/page/thumbs/thumb/fetch/fetchFailed/changed`) and `purpose: photo` in both codecs, 10 fixtures, `photos` feature on both sides, PROTOCOL.md "Photos rules". Verified: `swift test` 234, `:core:test`, Mac app and `assembleDebug` build.
- **Task 2:** Android core `PhotoQueries` (cursor, SQL selection by `date_added`/`_id`, limits, id checks, access level) and `TransferEngine.enqueueWithId`; photo transfers are hidden like clipboard ones (`isHidden`). Verified: `:core:test`.
- **Task 3:** Mac `TransferManager` photo destinations: only expected transfer ids are accepted (others rejected `invalid`); the cache is hidden and cancelled on disconnect; the save folder is visible and never asks; `photoReceived` / `photoFailed` events; `hidden`/`isHidden` generalises clipboard hiding. Verified: `swift test` 240, Mac app build.
- **Task 4:** Mac core `ThumbnailCache` (digits-only ids, 200 MB LRU), `PhotosPresentation` (day groups, copy), `PhotoSelection` (click / ⌘ / ⇧) and the `PhotosClient` actor (paging with a stale-response guard, merge on change, thumbnail de-dup with 20 s expiry, fetches three at a time with previews first and a 30 s no-offer timeout). Verified: `swift test` 265 (timing tests ×5), Mac app build.
- **Task 5:** Android core `PhotoService` answers albums, pages, thumbnails and fetches from a `PhotoSource`; nothing is read without access; invalid photo and transfer ids are refused. Verified: `:core:test`.
- **Task 6:** Android `PhotoLibrary` (MediaStore paging by `date_added`/`_id`, albums by bucket, 256 px JPEG thumbnails via `loadThumbnail`) and `PhotosBridge` (requests queued to one worker, `ContentObserver` debounced to `photos.changed`); media read permissions in the manifest; `AppGraph.photosBridge`. Verified: Android gates.
- **Task 7:** Android setup step "See your photos on your Mac" (first run only; setup is now 7 steps), Settings → Photos (All photos / Selected photos / Off; tapping asks again or opens app settings), access re-checked on resume. Verified: Android gates.
- **Task 8:** Mac Photos page (album column, day-grouped 96 pt grid, click / ⌘ / ⇧ / ⌘A selection, selection bar, Space or double-click Quick Look, single-item drag-out, Save to Mac, dimmed while disconnected), the Phone page "Photos" line, and the photo cache emptied at launch. Verified: `swift test`, Mac app build with no warnings.
- **Task 9:** cross-platform test covers photos: page, thumbnail, save to the receive folder over the transfer engine, and `gone`. Verified: `./scripts/cross-platform-test.sh` passed twice.
- **Task 10:** handoff updated (ARCHITECTURE photos components and fetch flow, DECISIONS, DEV-GUIDE photos access, STATUS, ROADMAP, README round table) and the owner checklist in `docs/superpowers/plans/2026-10-13-macdroid-photos-followups.md`. Gates: `swift test` 265, Mac app build with no warnings, Android `:core:test :app:testDebugUnitTest :app:assembleDebug` with no warnings, cross-platform test passed.
- **Final review (Opus), 5 Important fixed:**
  - I1: a change with more than a page of new photos no longer leaves a hole before the old items (start over instead of merging).
  - I2: the phone runs thumbnails in their own lane (`PhotoLanes`), so a fetch never waits behind a thumbnail backlog.
  - I3: page queries are capped in the loop too (older MediaProviders may ignore `QUERY_ARG_LIMIT`).
  - I4: photo saves are cancelled on disconnect like previews; the phone drops them on restart anyway.
  - I5: day groups are computed only when items change, thumbnail arrivals are batched every 100 ms, and the main thread no longer writes cache mtimes.
  - Verified: `swift test` 268, Android gates, Mac app build with no warnings, cross-platform test passed.
  - 9 minors deferred in `docs/superpowers/plans/2026-10-13-macdroid-photos-followups.md`.

## 2026-10-13 — Photos plan (Plan 6)
- **What:** self-reviewed the photos spec (§9, `06c1f71`) and wrote the implementation plan `docs/superpowers/plans/2026-10-13-macdroid-photos-6.md`. It has 10 tasks:
  1. protocol
  2. Android core queries and engine
  3. Mac transfer destinations
  4. Mac `PhotosClient`, cache and presentation
  5. Android `PhotoService`
  6. MediaStore library and bridge
  7. Android setup and settings
  8. the Mac Photos page
  9. the cross-platform test
  10. gates and checklist
- **Rulings the plan makes against the spec:**
  - Ordering and paging use `DATE_ADDED`, then `_ID`, instead of `DATE_TAKEN`. `DATE_TAKEN` can be null, and MediaProvider rejects `COALESCE` in sort orders.
  - The Mac asks for at most 3 originals at a time, with previews first. The phone offers at most 3 uploads at once, so more would trip the 30 s timeout.
  - The spec's `PhotoCursor` / `PhotoRequests` / `PhotoFetches` are named `PhotoQueries`, `PhotoService` and `TransferManager.expectPhoto`.
- **Branch:** `main` (docs only). Execution goes on `feat/photos`.

## 2026-10-13 — Photos spec (Plan 6)
- **What:** brainstormed and wrote `docs/superpowers/specs/2026-10-13-macdroid-photos-design.md`: browse the phone's photos and videos on the Mac and transfer them. It covers:
  - full or limited Android access, with the Mac showing what's granted
  - an album column and a day-grouped grid (layout B)
  - thumbnails over the WebSocket; originals over the transfer engine (`purpose: photo`, the Mac chooses the transfer id, unasked offers rejected)
  - cursor paging; Save to Mac, Quick Look, drag-out with file promises; live updates
- **Branch:** `main` (no code). Implementation goes on `feat/photos`.

## 2026-10-13 — Small wins merged to main
- **What:** merged `feat/small-wins` into `main` (`c9d202d`): ring my phone, links both ways, media controls, the final-review fixes and the owner's play/pause and previous fixes.
- **Verified on the merged `main`:** `swift test` 233, Mac app build with no warnings, Android gates. The owner tested on device.
- **Deferred:** 11 minors in `docs/superpowers/plans/2026-10-13-macdroid-small-wins-followups.md`.
- **Next (agreed order):** photo browsing and transfer.

## 2026-10-13 — Plan 5: small wins (done on feat/small-wins)
- **Plan:** `docs/superpowers/plans/2026-10-13-macdroid-small-wins-5.md` (executed inline).
- Task 1: `device.ring`, `device.ringState`, `link.open`, `media.state`, `media.art` and `media.command` in both codecs (7 fixtures); features `ring`, `links`, `media`. Verified: `swift test` 218, Android gates.
- Task 2: mirrored link rules, Swift `LinkRules` and Kotlin `LinkExtractor` (first http/https link, trailing punctuation trimmed, ≤ 8 KB). Verified: 4 tests on each side.
- Task 3: Android core `RingSession` (one ring, 30 s timeout) and `MediaTracker` (session choice, change detection, art once per connection, commands to the shown app). Verified: 11 tests.
- Task 4: Mac core `PhoneExtras` (ring state, media state + art cache, incoming links validated, Open on Phone results) and `MediaPresentation` (position projected from the Mac's receive time). Verified: `swift test` 232.
- Task 5: Android `Ringer`: alarm tone at full alarm volume (restored after), torch flash, volume keys caught by a temporary MediaSession, a Stop notification, 30 s, and it stops on a disconnect. Runs in `ConnectionService`. Verified: Android gates.
- Task 6: Android "Open on Mac" share target (`OpenOnMacActivity` + pure `OpenOnMacDecision`) and tap-to-open "Link from your Mac" notifications. Verified: `OpenOnMacDecisionTest`, Android gates.
- Task 7: Android `MediaWatcher` (media sessions via the notification listener; artwork encoded off the main thread; Mac commands applied to the shown app). Verified: Android gates.
- Task 8: Mac Services "Open on Phone" (`ServicesProvider` + `NSServices` in project.yml), ring button (popover + Phone page), Now Playing card with seek, incoming links open in the default browser. Verified: Mac app build; NSServices present in the built Info.plist.
- Task 9: the cross-platform run covers a ring round trip, a link each way, and media state → a pause command. Verified: `./scripts/cross-platform-test.sh` passed.
- Task 10: all gates pass from scratch (`swift test` 232, Mac app build, Android with `--rerun-tasks`, cross-platform). Owner checklist: `docs/superpowers/plans/2026-10-13-macdroid-small-wins-followups.md`.
- Final review fixes:
  - Links keep a closing bracket they opened (Wikipedia `Mercury_(planet)`). Verified: `balancedBracketsStay` RED→GREEN on both sides.
  - A paused media session is hidden after 5 minutes (`MediaTracker.tick` every 60 s). Verified: `aLongPausedSessionIsHiddenOnTheNextTick` RED→GREEN.
  - Media updates go through one ordered lane, and the artwork cache keeps 8 tracks. Verified: build.
  - 11 minors deferred to the follow-ups file.
- Owner feedback fixes:
  - **Play/pause icon was stale on the Mac.** Logs showed the Mac received every play/pause change, but the popover's Now Playing card never redrew from the shared model. It now gets the state passed in as a value, so every change redraws it.
  - **⏮ restarted the song instead of going back** (Media3 apps treat "previous" after 3 s as a restart). Past 3 s the phone now seeks to 0, then skips to previous (`PreviousTrack`). Verified: `rewindsFirstOnlyPastTheRestartWindow` RED→GREEN, all gates.

## 2026-10-13 — Plan 5 (small wins) written
- **What:** `docs/superpowers/plans/2026-10-13-macdroid-small-wins-5.md`, 10 tasks:
  - protocol; link rules on both sides
  - Android core ring/media logic; Mac core `PhoneExtras`
  - Android ringer, links, media watcher
  - Mac Services/popover/Now Playing
  - the cross-platform run; final
- **Ruling recorded in the plan:** the Mac projects the media position from its own receive time (clock skew between devices).
- **Branch:** `main` (docs only).

## 2026-10-13 — Small wins spec (Plan 5): ring, links, media controls
- **What:** brainstormed and wrote `docs/superpowers/specs/2026-10-13-macdroid-small-wins-design.md`:
  - ring my phone (loud on silent plus flashing torch, stopped many ways)
  - open links both ways (share sheet "Open on Mac"; Mac Services → "Open on Phone"; incoming links on the phone become a tap-to-open notification)
  - a Now Playing card with controls and seek in the Mac popover, using media sessions through the existing notification access
- **Why:** step 2 of the agreed order.
- **Branch:** `main` (no code). Implementation goes on `feat/small-wins`.

## 2026-10-13 — Deferred minors round (fix/review-minors)
The 9 minors from the Plans 3–4 final review, fixed one by one on `fix/review-minors`.
All 9 fixed. All gates pass from scratch, plus the cross-platform run.
Merged to `main` (`bd6c661`), and the new builds are installed on the owner's phone and Mac.
- Minor 1: clipboard bounce: the Mac records its own pasteboard writes in the watcher at write time (`PasteboardChangeTracker`), so the watcher never reports them as a copy. Verified: `ownWritesAreNeverReported` RED→GREEN, `swift test` 214, Mac app build.
- Minor 2: clipboard images are sent from a copy in `Clipboard/outgoing/` (`ClipboardHistory.outgoingCopy`; only the newest is kept), so Clear History or a trim no longer breaks a transfer in flight. Verified: `sentImagesAreCopiesThatSurviveClearingHistory` RED→GREEN, `swift test` 215.
- Minor 6: history Send applies the same 1 MB frame check and note as a fresh copy. Verified: `oversizedHistoryTextIsNotResent` RED→GREEN.
- Minor 9: a Mac image that couldn't be queued is removed from the history instead of showing "→ phone"; the empty Clipboard page now says "Items you sync between your Mac and phone appear here." Verified: `failedImageSendIsNotRecorded` RED→GREEN, `swift test` 217, Mac app build.
- Minor 4: a copy that includes plain text sends the text (Office/iWork tables, rich text); image-only copies and "Copy Image" (image + link) still send the image. Verified: updated `filesAreIgnoredImagesBeatTextAndUnknownIsIgnored` RED→GREEN, `swift test` 217.
- Minor 5: the first banner in a new notification category waits (≤ 0.5 s) until macOS has registered the category, so its buttons and reply field show. Verified: Mac app build (no harness for UserNotifications).
- Minor 7: an update held back by the flood gate quietly refreshes a banner that is still in Notification Center (passive, no sound), so it never shows stale text. Verified: Mac app build.
- Minor 8: the Mac converts copied TIFF images to PNG off the main thread (PNG copies are used as they are). Verified: Mac app build.
- Minor 3: Android: notification access checks, the "Show on your Mac" switch and per-app switches now run on the bridge worker (they can render app icons), and clipboard image cleanup runs on IO, so none of it touches the main thread. Verified: Android gates.

## 2026-10-13 — Owner's feature list and agreed order
- **What:** recorded the owner's planned features (iPad file transfer, photo browsing, low-latency mirroring, remote control, contact sync, webcam and mic over Wi-Fi and USB) and the agreed order in ROADMAP. The order: the 9 deferred minors one by one, small wins, photo browsing, mirroring then remote control.
- **Branch:** `main`. No code changed.

## 2026-10-13 — Finder Share extension parked
- **What:** brainstorming for the Finder Share extension started, then the owner parked it. The sandbox constraint, the three approaches and the open question ("where should Send to phone appear?") are recorded in ROADMAP so a later session can resume.
- **Branch:** `main`. No code changed.

## 2026-10-13 — Notifications and clipboard merged to main
- **What:** merged `feat/notifications-clipboard` into `main` (merge commit `db85323`): Plan 3 (notifications), Plan 4 (clipboard), the final-review fixes and the owner's UI feedback fixes.
- **Verified on the merged `main`:** `swift test` 212, Mac app build with no warnings, Android gates. The owner verified the hands-on checks and asked for the merge.
- **Deferred:** 9 minors, listed in `docs/superpowers/plans/2026-10-13-macdroid-notifications-clipboard-followups.md`.
- **Next:** the Finder Share extension (small round), or a short planning session to rank the later rounds.

## 2026-10-13 — Owner feedback: Mac window layout, notification cards, toolbar buttons
- **Fix: window content slid under the title bar** (the sidebar was behind the traffic lights and banners over the title) until a restart. Cause: the Dock icon was turned on (`setActivationPolicy(.regular)`) after the window was already showing, and AppKit's re-layout lost the split view's title-bar insets. Now `DockPolicy.prepareToShowWindow()` switches first, then opens the window.
- **Fix: clicking a notification banner opened the Phone page.** The click also sends a "reopen", which always showed Phone. Reopen now shows the page last asked for (`selectedSection`), so the Notifications page stays.
- **Notifications page redesign:**
  - cards with the app icon, title, time and text
  - bordered buttons for the app's actions
  - an inline reply composer (Return sends, Esc cancels, "Reply sent" confirmation)
  - ✕ on hover
  - group headers with a count badge and a hover "Clear" for one app
- **Toolbar buttons are icons with tooltips** (no more text pills): Notifications "Muted Apps…" and "Clear All"; the Clipboard page's "Sync to phone: On" is now a real "Send to Phone" toggle.
- **Verified:** Mac app build with no warnings; `swift test` 212. The UI is checked by the owner (no UI test harness).
- **Branch:** `feat/notifications-clipboard`.

## 2026-10-13 — Final review fixes (feat/notifications-clipboard)
- **Newer clipboard content always wins (both directions).** A clipboard image still queued or in flight is cancelled when newer content is sent (text or image), when the connection drops, and on relaunch (never restored). Before, an old screenshot could land after a newer copy and overwrite it.
  - Mac: `TransferManager.cancelClipboardTransfers`, `ClipboardSync(cancelImages:)`.
  - Android: `TransferEngine.cancelClipboard`, `ClipboardHub(cancelImages:)`.
  - Verified: RED→GREEN `aNewClipboardImageCancelsTheOlderOne`, `cancellingClipboardTransfersLeavesFilesAlone`, `disconnectingCancelsOutgoingClipboardTransfers`, `clipboardTransfersAreNotRestoredAfterARelaunch`/`…Restart` (both sides) and `sendingTextCancelsPendingImages` (both sides). All gates pass.
- **"Copy to Mac" only reads images other apps shared with it.** The share target is exported, so it now refuses `file:` URIs and MacDroid's own FileProvider (which serves its private clipboard files). Verified: `SharedImageSourceTest` RED→GREEN.
- **Styled shared text works.** "Copy to Mac" reads `EXTRA_TEXT` as a `CharSequence`; before, styled text arrived as "Clipboard is empty". Verified: Android build only (no instrumentation harness).
- **Deferred:** 9 minor findings, listed in `docs/superpowers/plans/2026-10-13-macdroid-notifications-clipboard-followups.md`. All gates and the cross-platform run pass (`swift test` 212).

## 2026-10-13 — Plan 4: clipboard (done on feat/notifications-clipboard)
- **Plan:** `docs/superpowers/plans/2026-10-13-macdroid-clipboard-4.md` (executed inline).
- Task 1: `clipboard.set`, optional `transfer.offer.purpose`, `ClipboardLimits`; both sides now announce `clipboard`. Verified: `swift test` 181, Android gates.
- Task 2: Mac `TransferManager` handles `purpose: clipboard` (fixed clipboard folder, never asks, hidden from snapshots, dropped not archived, `clipboardImageReceived` event, `sendClipboardImage`). Also commits the regenerated `Info.plist` (0.4.0 / 4). Verified: `swift test` 186, Mac app build.
- Task 3: Android `TransferEngine` handles `purpose: clipboard` (clipboard target, never archived, `ClipboardReceived` event, `enqueueClipboard`, `TransferSnapshot.files()`). Verified: Android core tests.
- Task 4: Mac core `ClipboardRules` (private/transient/file types never sent, frame-size limit), `ClipboardHistory` (10/20/50, JSON + image files), `ClipboardSync` actor (echo prevention by change count), `ClipboardPresentation`. Verified: `swift test` 207.
- Task 5: Android core `ClipboardHub` (send results, frame-size limit, received items, recent 10). Verified: 8 new tests.
- Task 6: Mac `PasteboardWatcher` (0.5 s change-count poll, PNG/TIFF → PNG), `ClipboardNotifier`, `ClipboardSync` wired to the hub, transfers (clipboard folder `ClipboardIncoming`) and settings. Verified: Mac app build.
- Task 7: Mac Clipboard page (search, direction, Copy/Send on hover) and Settings → General → Clipboard (send, receive, history size, Clear History). No "coming soon" sections left on the Mac. Verified: Mac app build.
- Task 8: Android clipboard: receive into `ClipboardManager` (images via a FileProvider), invisible `ClipboardSendActivity`, Quick Settings tile, "Send clipboard" notification action, "Copy to Mac" share target; clipboard transfers hidden from Files and the progress notification. Verified: Android gates (`ClipboardPresentationTest`).
- Task 9: Android Clipboard tab (Send now, "Get Mac clipboard", Recent with tap to copy again). Verified: Android gates.
- Task 10: the cross-platform run covers clipboard text both ways and a clipboard image to the Mac. Verified: `./scripts/cross-platform-test.sh` passed.
- Task 11: all gates pass from scratch (`swift test` 207, Mac app build, Android with `--rerun-tasks`, the cross-platform run); the clipboard checklist is appended to the follow-ups file.

## 2026-10-13 — Plan 3: notifications (done on feat/notifications-clipboard)
- **Plan:** `docs/superpowers/plans/2026-10-13-macdroid-notifications-3.md` (spec: `docs/superpowers/specs/2026-10-13-macdroid-notifications-clipboard-design.md`). Executed inline (the owner chose "native").
- Task 1:
  - `notification.*` messages (10 fixtures) in both codecs; `hello` without `features` decodes as none; `ProtocolInfo.features` / `Features.SUPPORTED` = files, notifications.
  - Also fixed a flaky Android test: `pausedUploadIsRetriedWhileConnected` raced its 300 ms periodic resume. That interval is now 1 s; the test failed 1 in 5 on `main`.
  - Verified: `swift test`, `./gradlew :core:test`.
- Task 2: both sides announce `files`, `notifications`; the Mac hub forwards every feature message; Android `Connected` carries the Mac's features (`macSupports`). Verified: `swift test` 150, Android gates.
- Task 3: Android core `NotificationForwarder`: exclusions, update de-dupe, mutes owned by the phone, apps seen with daily counts, sync of still-active keys, icons once per connection. Verified: 18 new tests.
- Task 4: Mac core `NotificationStore` (50, grouped by app), `FloodGate` (10 per 5 s per app), `NotificationCategories`. Verified: `swift test` 158.
- Task 5: Mac core `PhoneNotifications` actor (entries, apps, banners via the flood gate, sync, errors, mute requests), `IconCache` (hash-validated file names), `NotificationPresentation`. Verified: `swift test` 179.
- Task 6: Mac `NotificationRouter` (the only notification delegate; received-file and phone categories together), `PhoneNotifier` (banners with reply/buttons/dismiss, icon attachment), `AppModel` wiring and the `showPhoneNotifications` setting. Verified: Mac app build, no compiler warnings.
- Task 7: Mac Notifications page (grouped by app, hover Reply/buttons/✕, Clear all), Muted apps sheet, Settings → General → Notifications, Phone page line "Notifications off on phone". Verified: Mac app build.
- Task 8: Android `MacDroidNotificationListener` + `NotificationBridge` (reads notifications, carries out reply/action/dismiss, reports `gone`/`failed`), icons, settings persistence, launcher `<queries>` for app names and icons. Verified: Android gates, `NotificationTextTest`.
- Task 9: Android Notifications tab (master switch, apps with switches and daily counts, access card), and the setup Notifications step now also asks for notification access (still 6 steps). Verified: Android gates (`NotificationsPresentationTest`, `SetupFlowTest`).
- Task 10: the cross-platform script now forwards a notification, gets a reply from the Swift server, and removes it. Verified: `./scripts/cross-platform-test.sh` passed.
- Task 11: versions 0.4.0 / 4 on both sides; all gates and the cross-platform run pass (`swift test` 179). The owner's notification checklist is in `docs/superpowers/plans/2026-10-13-macdroid-notifications-clipboard-followups.md`.

## 2026-10-13 — Spec self-review and Plans 3 and 4 written
- **What:**
  - Self-reviewed the notifications + clipboard spec against the code and added §8 with 11 fixes, among them:
    - the clipboard text limit is the 1 MiB WebSocket frame
    - echo prevention runs only on the Mac, by pasteboard change count
    - a single macOS notification delegate
    - icon hashes are validated as file names
    - `transfer.offer.purpose` is optional on the wire
  - Wrote Plan 3 (`docs/superpowers/plans/2026-10-13-macdroid-notifications-3.md`, 11 tasks) and Plan 4 (`docs/superpowers/plans/2026-10-13-macdroid-clipboard-4.md`, 11 tasks).
- **Why:** the owner asked for a self-review and then the plans.
- **Updated:** README (picking-up note, round table), STATUS, ROADMAP.
- **Verified:** plan self-review (spec coverage, placeholder scan, type consistency, review focus). No code changed.
- **Branch:** `main`.

## 2026-10-13 — Notifications + clipboard spec (Plans 3 and 4)
- **What:** brainstormed and wrote `docs/superpowers/specs/2026-10-13-macdroid-notifications-clipboard-design.md`: one spec for notification mirroring (Plan 3) and clipboard sync (Plan 4), delivered as two plans on `feat/notifications-clipboard`. Covers the new `notification.*` and `clipboard.set` messages, `transfer.offer.purpose`, behaviour on both sides, UI (Mac page layout A grouped by app; Android Notifications tab as a control panel; Clipboard page/tab), errors and testing.
- **Why:** next rounds on the roadmap; the owner asked to do them together.
- **Updated:** README (round table, picking-up note), STATUS (in flight), ROADMAP (Next), DECISIONS (7 rows).
- **Verified:** spec self-review (no placeholders; consistent with the round-1 and file-transfer specs). No code changed.
- **Branch:** `main`.

## 2026-10-13 — File transfer hands-on checklist passed
- **What:** the owner ran the file-transfer hands-on checklist and everything passed except one item they haven't run yet: a 2 GB+ file in each direction, which they'll check later. The checklist is ticked in `docs/superpowers/plans/2026-10-13-macdroid-file-transfer-followups.md`; STATUS and README are updated.
- **Next:** Plan 3 (notifications).
- **Branch:** `main`.

## 2026-10-13 — Handoff check after the file-transfer merge
- **What:** re-checked `main` against the handoff and fixed stale lines left from before the merge:
  - README: the spec and Plan 2a were still marked "next up", and Plan 2b "will be" written. They now link the 2a and 2b plans and the follow-ups file.
  - ROADMAP: 2b was marked "not written yet", the step numbers skipped 2, the groundwork read as still to do, and Plan 3 said the hub hook "arrives in Plan 2".
  - STATUS: added the file-transfer follow-ups file to the follow-up lists.
- **Verified:** `swift test` (144 tests), the Mac app build and the Android gates all pass on `main`.
- **Branch:** `main`.

## 2026-10-13 — Repository README
- **What:** added a root `README.md` for the GitHub repo. It covers:
  - what MacDroid is and its feature status
  - file-transfer behaviour
  - how it works (topology and protocol) and the security and privacy model
  - requirements, building, running and pairing
  - tests and the project layout
  - links into `docs/handoff/` and the specs, plus the roadmap
- **Why:** the repo had no README; the owner asked for a detailed one before pushing.
- **Verified:** every relative link in the README points to an existing file.
- **Branch:** `main`.

## 2026-10-13 — File transfer merged to main
- **What:** merged `feat/file-transfer` into `main`: Plan 2a (engine), Plan 2b (UI), the owner-found fixes (MediaStore part file, Mac drag-and-drop in the sandbox) and the final-review fixes.
- **Verified on the merged `main`:**
  - `swift test`: 144 tests.
  - The Mac app build succeeds with no compiler warnings.
  - The Android gates pass with no warnings.
  - `./scripts/cross-platform-test.sh` passes.
- **Owner-verified:** phone → Mac, and Mac → phone via Send Files…, the Files page and the popover.
- **Still open:** the rest of the hands-on checklist, in `docs/superpowers/plans/2026-10-13-macdroid-file-transfer-followups.md`.
- **Next:** Plan 3 (notifications).

## 2026-10-13 — Plan 2b final-review fixes
- **Mac (critical):** with "Ask where to save each time", the file is now written straight into the file chosen in the save panel. The sandbox grants access to that exact file only, so the old sibling `.macdroid-part` failed anywhere outside Downloads. The Mac also keeps earlier save folders accessible for the session.
- **Android:**
  - Only completed sends are tidied up: the cache copy is deleted and the read grant is released. Retry of a failed share works again, and grants no longer pile up (choosing a new folder releases the old one).
  - Undecided incoming rows offer "Choose where to save", and the prompt notification stays until answered.
  - A deleted chosen folder counts as unreachable (asks, shows the banner).
  - Only a missing file shows as "Deleted from this phone".
- **Verified:**
  - Regression tests RED→GREEN: `savePanelChoiceIsWrittenInPlaceWithoutAPartFile`, `FinishedSendsTest`, `ReceivedFilesTest`, `undecidedIncomingRowOffersChoosingWhereToSave`.
  - All gates pass.
  - The deferred minors are listed in `docs/superpowers/plans/2026-10-13-macdroid-file-transfer-followups.md`.
- **Branch:** `feat/file-transfer`.

## 2026-10-13 — Fix: drag and drop onto the Mac app did nothing
- **Symptom:** the owner dragged files onto MacDroid to send them to the phone, and nothing happened.
- **Evidence:** the unified log showed `CFPasteboard … Sandbox extension data required immediately for flavor public.file-url, but failed to obtain`. The popover read dragged file URLs while hovering (to add up their sizes), and the sandbox grants access only at drop.
- **Fix:**
  - Both drop targets read file URLs from `NSPasteboard(name: .drag)` at drop time (`Files/DroppedFiles.swift`).
  - The popover overlay shows only the count while hovering.
  - The Files page uses `onDrop(of: [.fileURL])` instead of `dropDestination(for: URL.self)`.
- **Verified:** `dropSummaryWithoutSizesShowsTheCount` (RED→GREEN) and the Mac app build. The owner's retest is pending.
- **Branch:** `feat/file-transfer`.

## 2026-10-13 — Mac: never drop a file silently; transfer logs in Console
- **What:**
  - `TransferManager.sendReporting(files:)` reports files it couldn't queue, with the reason. The Mac shows them in a banner ("Couldn't send “name”: reason") instead of silently doing nothing.
  - The engine's and server's logs now reach the unified log (subsystem `dev.macdroid.mac`), including why a source file couldn't be reopened for the phone.
- **Why:** the owner's Mac → phone sends showed nothing at all, and there was no log to diagnose it.
- **Verified:** `unreadableFilesAreReportedNotDropped` (RED→GREEN), `swift test` 142, Mac app build with no compiler warnings.
- **Branch:** `feat/file-transfer`.

## 2026-10-13 — Received files that were deleted say so
- **What (owner's request):** if a received file is deleted after it arrives, its row says so instead of offering to open it.
  - **Mac:** the row reads "Deleted from this Mac" and has no Show/Open. Show in Finder or Open on a file removed meanwhile shows the banner "“name” is no longer on this Mac — it was deleted or moved".
  - **Android:** the row reads "Deleted from this phone" (checked off the main thread, and again whenever Files or Home comes back). Tapping a missing file shows the toast "“name” was deleted from this phone".
- **Where:**
  - `TransferPresentation.row(…, savedFileExists:)` on both sides.
  - Mac: `AppModel.receivedFileExists`.
  - Android: `platform/ReceivedFiles`, `FilesUi.deleted`.
- **Verified:**
  - New presentation tests on both sides (RED→GREEN).
  - The Mac app and Android gates pass with no warnings.
- **Branch:** `feat/file-transfer`.

## 2026-10-13 — Fix: Mac → phone transfers failed at 0 bytes
- **Symptom:** the owner's testing showed every Mac → phone transfer ending "Transfer failed". Phone → Mac worked.
- **Root cause:**
  - Both sides recorded `Io` at 0 bytes, with a MediaStore part created on the phone.
  - A new MediaStore item has no file until it's opened for writing.
  - The engine re-hashes the part before downloading, by opening it for reading, which threw `ENOENT`.
- **Fix:** `MediaStoreSaveTarget.createPart` creates the empty file (opens it once with `"w"`), and deletes the row if that fails.
- **Verified:**
  - The new on-device test `MediaStoreSaveTargetTest` covers create → read → append → reopen → resume → finish. It failed with `ENOENT` before the fix and passes after.
  - Installed on the phone.
- **Branch:** `feat/file-transfer`.

## 2026-10-13 — Plan 2b: file transfer UI (done on feat/file-transfer; waiting for the owner's check)
- **Plan:** `docs/superpowers/plans/2026-10-13-macdroid-file-transfer-2b-ui.md`.
- **Verified:**
  - `swift test`: 140 tests.
  - The Mac app build succeeds with no compiler warnings.
  - The Android gates pass with no warnings.
  - `./scripts/cross-platform-test.sh` passes.
  - Version 0.3.0 is installed on the Nothing Phone (3).
  - The owner's hands-on checklist is `docs/superpowers/plans/2026-10-13-macdroid-file-transfer-followups.md`.
- Task 1: Mac `TransferManager` shows undecided incoming offers as `.offered` rows, passes `IncomingOffer` (id, name, size, mime) to the save-location provider, and cancels the question when either side cancels; undecided offers are forgotten at relaunch. Verified: `swift test`.
- Task 2: `TransferPresentation` (row text, popover items, drop summary) in `MacDroidCore`. Verified: `TransferPresentationTests`.
- Task 3: Android `TransferEngine` shows undecided offers as `Offered`, cancels the save question on either side's cancel, creates parts on IO, forgets undecided offers on restart, and retries paused transfers every 30 s while connected. Verified: `TransferEngineDecisionTest` (stable over 3 reruns).
- Task 4: the Mac app runs `TransferManager` (security-scoped source bookmarks, Received-files settings with a folder bookmark and a cancellable save panel, notifications with Show in Finder/Open); entitlements for user-selected files, Downloads and app-scope bookmarks; version 0.3.0. Verified: app build with no compiler warnings, and `codesign` shows the three entitlements.
- Task 5: Mac Files page (drop zone, Send Files…, In progress, Recent with Show in Finder/Open/Retry/cancel) and a Received-files section in Settings → General. Verified: app build with no compiler warnings.
- Task 6: Mac popover in design A: device card with battery ring, Send Files and Open MacDroid tiles, up to two transfer rows, Settings/Quit icons, and the whole popover as a drop target with a "Drop to send" overlay (count and size). Verified: app build with no compiler warnings.
- Task 7: Android pure helpers (`TransferPresentation`, `SaveMode`, `ShareSource`, `ShareDecision`, `FolderLabel`) with unit tests. Verified: `:app:testDebugUnitTest` (21 new tests).
- Task 8: Android save targets (MediaStore Download/MacDroid by default, a chosen SAF folder, or ask each time via a notification and CreateDocument), content-URI sources, and the `TransferEngine` running in `AppGraph`; version 0.3.0. Verified: Android gates.
- Task 9: Android `SendFiles` (persistable grant, or a cache copy up to 100 MB), a progress notification with Cancel, a "Received <name> from Mac" notification with Open, and `ConnectionService` actions for sending and cancelling. Verified: Android gates.
- Task 10: Android Files tab (Send to Mac card with Photos/Files, In progress with cancel, Recent with open/retry, folder-problem banner) and Home's Send FAB plus Recent activity (last 3). Verified: Android gates.
- Task 11: Android share target ("Send to Mac" for one or many files of any type): queues silently with a toast when connected, otherwise "Connect to your Mac first" and opens the app. Verified: Android gates.
- Task 12: Android Settings → Files (save folder with "Use default", ask-each-time switch, problem text) and an optional first-run setup step "Where should files from your Mac go?". Verified: `SetupFlowTest` (10) and the Android gates.

## 2026-10-13 — Plan 2b written (file transfer UI and platform glue)
- **What:** wrote `docs/superpowers/plans/2026-10-13-macdroid-file-transfer-2b-ui.md`. It has 13 tasks:
  - **Engine changes, both sides:** pending incoming offers become visible, cancellable rows, and the save-location question gets the offer's details. Android also retries paused transfers while connected.
  - **Mac:** app wiring with entitlements, the Files page, the Received-files settings and the design-A popover.
  - **Android:** pure helpers, the MediaStore/SAF/ask save targets, notifications, the Files tab with the Home Send button, the share target, Settings → Files and a setup step.
  - **Wrap-up:** a final task with the owner's hands-on checklist.
- **Why:** this is the second half of Plan 2. It also folds in the 2a review minors that 2b needed (save-location API gaps, transfers stuck "Paused" while connected).
- **Branch:** `feat/file-transfer`.
- **Verified:** docs only.

## 2026-10-13 — Plan 2a: file transfer engine (done on feat/file-transfer)
- **Plan:** `docs/superpowers/plans/2026-10-13-macdroid-file-transfer-2a-engine.md` (engine); Plan 2b (UI and platform glue) follows.
- **Verified:**
  - `swift test`: 127 tests.
  - The Mac app build succeeds.
  - `./gradlew :core:test :app:testDebugUnitTest :app:assembleDebug` passes.
  - `./scripts/cross-platform-test.sh` passed twice in a row.
  - No warnings anywhere.
- **Execution:** Tasks 1–2 were run subagent-driven with per-task reviews. At the owner's request, Tasks 3–14 were run natively, with one whole-branch review at the end.
- Task 1: `TrustedPeerMiddleware` is global; every route except `POST /v1/pair` (and the not-found responder) requires the paired phone. Verified: `swift test`, including `strangerIsForbiddenEverywhereExceptPair`.
- Task 2: `transfer.*` messages in both codecs with 7 fixtures; `PROTOCOL.md` documents them and the `/v1/files` routes. Verified: both suites.
- Task 3: `Broadcast` fan-out; `ConnectionHub.statusUpdates` is multi-subscriber (replays the current status), and the new `ConnectionHub.messages` forwards control messages. Verified: `swift test` and the app build.
- Task 4: Swift `FileNaming`, `ByteRanges`, `TransferText`; shared vectors `file-naming.json` and `transfer-text.json`. Verified: `swift test`.
- Task 5: transfer model, JSON stores, rate smoothing, and checksummed `PartFileWriter`/`SourceReader` (resume re-hash, session supersede, disk-full detection). Verified: `swift test`.
- Task 6: `TransferManager` receiving: offer → part file → verify → rename; re-offer resume; outcome replay; 24 h cleanup; history 100; queued cancels. Verified: `TransferReceiveTests`.
- Task 7: `TransferManager` sending: FIFO queue with 3 slots, offer/accept/reject/result, re-offer on reconnect, source bookmarks, retry. Verified: `TransferSendTests`.
- Task 8: `HEAD`/`PUT`/`GET /v1/files/:id` with Upload-Offset resume, 409 on offset mismatch, Range/206, empty 206 at the end, 404 for wrong direction. Verified: `FileRouteTests`, `swift test`, app build.
- Task 9: Kotlin `FileNaming`, `TransferText`, `TransferRate`, passing the same shared vectors as Swift. Verified: `:core:test`.
- Task 10: Kotlin `TransferClient` (HEAD/PUT/GET with resume headers, running SHA-256, cancel → CancellationException, local vs network errors) and `FileEndpoint`; `MockMac` now speaks HTTP/1.1 like the real Mac. Verified: `TransferClientTest` against the mTLS MockWebServer.
- Task 11: `TransferEngine` receiving (offer → part → GET with resume → verify in either order → finish), replay, cancel, 24 h cleanup; `JsonFileTransferStore`, `FolderSaveTarget`. Verified: `TransferEngineReceiveTest`, `TransferStoreTest` (stable over 3 reruns).
- Task 12: `TransferEngine` sending: FIFO with 3 slots, HEAD-offset resume with prefix re-hash, straight-to-finish when the Mac has everything, re-offer on reconnect and on 404, retry, queued cancels. Verified: `TransferEngineSendTest` (stable over 3 reruns).
- Task 13: cross-platform test sends 24 MiB each way, drops the connection mid-file, and checks both resumed and match byte for byte; the file part runs inside the existing pairing test. Verified: `./scripts/cross-platform-test.sh`.
- Final review fixes: Mac claims incoming names case-insensitively (APFS), including two save panels picking the same file; Android `TransferEngine.load()` merges with files queued meanwhile; a resumed transfer waits for its cancelled predecessor to stop. Verified: new regression tests RED→GREEN, `swift test` 129, Android gates, cross-platform script.

## 2026-10-13 — File transfer review points resolved; Plan 2a (engine) written
- **What:**
  - The owner accepted the suggested answer for all 8 review points. They're folded into the spec, which gains a §8 list of rulings, and recorded in DECISIONS.md.
  - Three refinements came up while planning: an unknown re-offered id starts over instead of being rejected; downloads always make a `GET`, so `finish` is always sent; OkHttp uses 60 s read/write timeouts. They're in the spec (§2.2, §4.2, §8) and DECISIONS.md.
  - Split the plan, at the owner's request. Wrote Plan 2a, the engine (`docs/superpowers/plans/2026-10-13-macdroid-file-transfer-2a-engine.md`, 14 tasks); Plan 2b (UI and platform glue) comes next.
  - Updated the README, ROADMAP and STATUS with the next steps.
- **Branch:** `main` (docs only).
- **Verified:** docs only; nothing to build.

## 2026-10-13 — File transfer spec reviewed; handoff made usable from Claude Desktop
- **What:**
  - Reviewed the Plan 2 spec against the code (`MacDroidServer`, `ConnectionHub`, `TlsClientFactory`, entitlements).
  - Recorded 8 open points, each with a suggested answer, in ROADMAP.md "Next": the Android default save folder (MediaStore vs SAF), share-target URI grants, Mac source bookmarks for resume after a relaunch, the resume handshake, the scope of the 3-transfer limit, the offer timeout, HTTP and naming edge cases, and plan-level details.
  - README: added a "Rules for whoever picks this up" section that repeats the key `CLAUDE.md` rules, because Claude Desktop doesn't load `CLAUDE.md` automatically. Updated the next action and the round table.
  - STATUS: "In flight" now points to the open points.
- **Why:** to settle these gaps before planning, and so any Claude session (Code or Desktop) can pick up from this folder alone.
- **Branch:** `main` (docs only).
- **Verified:** docs only; nothing to build.

## 2026-10-13 — File transfer spec (Plan 2) approved; roadmap reordered
- **What:**
  - Wrote `docs/superpowers/specs/2026-10-13-macdroid-file-transfer-design.md`.
  - File transfer is now Plan 2, notifications Plan 3 and clipboard Plan 4.
  - Updated the handoff (README round table, ROADMAP "Next" with exact next steps, STATUS "In flight", DECISIONS).
- **Key choices:**
  - auto-save on receive
  - full resumable transfers
  - drag-drop and picker on the Mac, with the Finder Share extension deferred
  - Control Center-style popover
  - Android share target, Files tab, Photo Picker and SAF
- **Next:** write the implementation plan (writing-plans skill), then execute it subagent-driven.

## 2026-10-13 — App icons merged to main
- **What:** merged `feat/app-icons` into `main`.
- **Verified:** the owner checked the icon on the Mac and the phone. It shows normally in the Dock, with no grey tile.

## 2026-10-13 — App icons: the peeking droid
- **What:** the app icon for both apps is a minimal, flat green droid peeking over a MacBook lid, gripping the edge with two little hands, on a peach background. It is the name *Mac + Droid* as a character, chosen by the owner over generic sync or device glyphs.
  - **Source art:** `design/icon/` (`macdroid-icon-mac.svg`, `macdroid-icon-monochrome.svg`).
  - **Mac:**
    - `mac/MacDroid/Assets.xcassets/AppIcon.appiconset`: 10 PNGs, 16 to 1024 px on Apple's 824/1024 grid.
    - The PNGs are rendered by `scripts/render-icons.sh`, which uses `scripts/render-icon.swift` and AppKit's built-in SVG support.
    - `project.yml` sets `ASSETCATALOG_COMPILER_APPICON_NAME`.
  - **Android:**
    - An adaptive vector icon: background colour, a foreground scaled into the 66dp safe zone, and a monochrome layer for themed icons.
    - Manifest `icon`/`roundIcon`.
    - The status-bar icon `ic_stat_macdroid` is now the droid silhouette.
  - The menu-bar status icons are unchanged (they are SF Symbols that follow connection state).
- **Branch:** `feat/app-icons` (now merged).
- **Verified:**
  - Both apps build with no warnings, and the Android unit tests pass.
  - The icons render correctly (checked circle, squircle and themed masks).
  - Installed on the phone, and the Mac app relaunched. The owner confirmed it looks right.
- **Watch:** macOS 26 may put legacy (non-Icon-Composer) icons inside a grey tile. If so, add an Icon Composer `.icon` version.

## 2026-10-13 — UI/UX redesign merged to main
- **What:** merged `feat/ui-ux-redesign` into `main` (merge commit 1428d95).
- **Verified:** the owner ran the hands-on checklist on the Mac and the Nothing Phone (3), and everything passed.

## 2026-10-13 — Handoff folder and the keep-it-current rule
- **What:**
  - Added `CLAUDE.md` and `docs/handoff/` (README, ARCHITECTURE, STATUS, DEV-GUIDE, ROADMAP, DECISIONS, CHANGELOG).
  - Added the rule that every change updates the handoff in the same commit.
- **Why:** so any person or Claude Code session can see what has been built and why.
- **Branch:** `feat/ui-ux-redesign`.

## 2026-10-13 — UI/UX redesign (both apps)
- **Mac:**
  - Menu-bar popover plus a sidebar window (Phone, coming-soon Notifications/Clipboard/Files, Settings General/Security/About).
  - Relaunching the app opens the window. The Dock icon shows only while the window is open.
  - Pairing screen with a QR code, countdown, New code, an expired state and retry; "Pair a Phone" button after Forget.
  - Persistent warning banners.
- **Android:**
  - Material You theme.
  - Pairing-centred setup wizard (Welcome → Local network → Pair → Notifications → Battery).
  - 5-tab bottom navigation. Home shows a live status card: countdown, Retry now, Pair again, Connect.
  - Settings: keep-connected switch, permissions and battery rows, forget with confirmation.
- **Core changes:**
  - Additive only: `StatusPresentation.swift` (Mac) and `ConnectionState.Waiting.retryAtNanos` (Android).
  - Connection behaviour is unchanged.
- **Branch:** `feat/ui-ux-redesign`, commits 74d5cc1..ccf88a7. Every task was reviewed, the final review was clean, and all build gates are green.
- **Pending:** the owner's hands-on checklist, then merge to `main`.

## 2026-10-12 — Plan 1: protocol and connection core
- **Protocol:** shared protocol and fixtures; Swift and Kotlin codecs.
- **Mac:**
  - TLS identity in the Keychain.
  - Pairing manager: 120 s window, 128-bit code.
  - Bonjour.
  - Hummingbird mutual-TLS HTTPS/WS server and session hub.
  - Dev server.
- **Android:**
  - Pinned mutual-TLS OkHttp client.
  - Pairing client.
  - Connection manager with backoff, nudges and NSD locator.
  - Keystore identity, foreground service and boot receiver.
  - Basic UI.
- **Cross-platform test script:** the Swift server against the Kotlin client.
- **Merged to `main`** (merge commit 04a48a4). The owner verified pairing, reconnect, battery and forget/re-pair on the Nothing Phone (3).
