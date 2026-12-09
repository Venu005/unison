# Status (updated 2026-11-13, Android 0.5.2 for the Play Accessibility rejection)

## Branches
- `codex/intel-mac-support` (created 2026-10-26): merged into `main` and pushed as `8df0f52`; universal Mac 0.4.3 is published. Physical Intel testing remains pending.
- `main` also has universal Mac Release tooling (`db84c61`) and Mac 0.4.3 build 7 / website 0.4.3 (`8df0f52`). Release `v0.4.3` is latest; website download verified against the local signed universal artifact.
- `main`: Plan 1 (connection core), the UI/UX redesign, the app icons and file transfer (Plan 2, merged 2026-10-13). All gates pass on `main`. The file-transfer hands-on checklist passed except the 2 GB+ file.
- `main` also has notifications and clipboard (Plans 3 and 4, merged 2026-10-13 as `db85323`), version 0.4.0. All gates pass on `main`.

- `main` also has the 9 deferred-minor fixes (merged 2026-10-13 as `bd6c661`; `swift test` 217).
- `main` also has the small wins (Plan 5: ring, links, media controls), merged 2026-10-13 as `c9d202d`; `swift test` 233.
- `main` also has calls on the Mac (Plan 10), merged 2026-10-15 as `c9ae68f`; `swift test` 336.
- `main` also has screen mirroring and remote control (Plans 7 and 8), merged 2026-10-15 as `75ac85b`; `swift test` 317.
- `main` also has stable self-signed code signing (`scripts/make-signing-cert.sh`), merged 2026-10-21 as `7afb438`.
- `main` also has the memory pass (images decoded at drawn size, photo thumbnails capped), merged 2026-10-21 as `bf9adf8`; `swift test` 370.
- `main` also has photos (Plan 6: browse the phone's photos and videos, Quick Look, Save to Mac, drag out), merged 2026-10-14 as `37b425c`; its 9 follow-up minors merged as `2807ce9`; `swift test` 274.
## In flight
- **Mac 0.4.5 (2026-11-17): released and on `main`.** https://github.com/Venu005/unison/releases/tag/v0.4.5 (SHA-256 `7bdffc70…5e51`); the website serves it. It works around the title-bar strip over the QR code that users on 0.4.4 still saw on every unpaired launch (not reproduced here). The window is re-laid out after it shows, and its title-bar position is logged (`MainWindowLayoutRepair`). Pending: ask a reporter whether the bar is gone and for the `dev.macdroid.window` log line (DEV-GUIDE, Gotchas).
- **Play listing search fix (2026-11-20):** new title and descriptions from `docs/play/listing.md` pushed with `gplay` and committed (in Play review). The pairing screen's Share button for the Mac link is on `main`, unreleased.
- **Play rejection (2026-11-13), fixed in Android 0.5.2 (versionCode 8), not uploaded yet.** Play rejected 0.5.1 for "Accessibility API policy: missing description in Play Listing" and "missing prominent disclosure". The listing text (`docs/play/listing.md`) now names the AccessibilityService API, and a fresh install opens on the Accessibility disclosure before pairing. All Android gates pass. The signed `.aab` is built and verified (`jar verified`). Installed on the owner's Nothing Phone (3) over wireless adb (fresh install, replacing the Play copy): the disclosure is the first screen and Agree stays greyed out until the box is ticked. The new Accessibility video is recorded and edited: `docs/play/videos/0.5.2/unison-accessibility-0.5.2.mp4`. Pending: upload it to YouTube (unlisted), paste its link under App content → Accessibility API and App access, paste the listing section, upload the `.aab`, then send for review.
- **Mac 0.4.4 (2026-11-09): released and on `main`.** https://github.com/Venu005/unison/releases/tag/v0.4.4 (SHA-256 `cacad307…1ddb2`); the website serves it. The whole "Can't scan?" row is clickable now, and mirrored notifications have a "Mute <app>" button (plus right-click and hover Mute on the Notifications page). All gates pass. Pending: the owner's hands-on check. The tester's dark bar across every screen (covering the QR code, gone after a force-quit) is traced to the window opening at launch before Unison switched to a Dock app. Fixed by making Unison the only thing that opens the window, plus a QR code that tolerates more damage. Not reproduced by hand yet.
- **Play production (2026-11-09):** the closed test met every requirement (12+ testers for 14 days). Next: the owner fills in "Apply for production" with `docs/play/production-application.md`.
- **Universal Mac 0.4.3 release (2026-10-26): published.** https://github.com/Venu005/unison/releases/tag/v0.4.3 is latest. Website deployment succeeded for `8df0f52`; live HTML reports 0.4.3, and its exact download URL returns a byte-for-byte match with the verified universal DMG (SHA-256 `22edd53f…7563f`).
- **Intel Mac support (2026-10-26):** Release builds explicitly request `arm64` and `x86_64`, and packaging stops if either slice is absent. Published and local `Unison.dmg` (0.4.3 build 7) contain both slices, pass signature verification, and match the built executable; macOS minimum remains 14.0. Native Swift tests (371), Mac Debug, universal Release, Android gates and website checks passed on merged main. Intel core compilation succeeded, but Intel test execution is blocked by this Xcode's arm64-only SwiftPM testing helper (including with the native build-system fallback). An Intel tester must run the core tests and DEV-GUIDE hands-on checklist.
- **Closed-test fixes (2026-10-24, on `main`):** Android 0.5.1 (versionCode 7): bottom-tab labels stay on one line (the "Notifications" wrap on a Xiaomi 14). Mac 0.4.2: files can be dropped on the menu-bar icon, because the popover closes when a drag starts in Finder. All gates pass. Mac `v0.4.2` is published on GitHub (the website serves it); the 0.5.1 `.aab` is built. Pending: the owner's hands-on check and the closed-track upload.
- **Google Play release (Plan 14): merged to `main`** (2026-10-22, `554cdcb`; not pushed yet). It was verified on the owner's phone.
  - The signed 0.5.0 (versionCode 6) is installed from the release bundle.
  - The owner confirmed "everything works fine": the tour from a fresh install (connect, photo, notifications, clipboard, control), the disclosures, mirroring with a manual Start, and remote control.
  - The upload key is `~/Keystores/unison-upload.jks`; the owner backs it up.
  - The whole-branch review is done and its fixes are verified on the device.
  - Next: the owner's Play Console setup and closed test (`docs/play/`).
- **Support Unison (Plan 13): merged to `main`** (2026-10-22, `c6cb7bd`; it includes `docs/support-spec`). GitHub Sponsors was approved on 2026-10-22, and the Support section (Sponsors and UPI) was merged to `main` as `9bdf207` and pushed, so the site deploy publishes it.
  - Website section and scene, Mac About button and Android website row are done, and all gates pass.
  - The section stays hidden until `sponsorUrl` is set.
  - Waiting on the owner: the hands-on check, GitHub Sponsors approval and the UPI ID.
- **Website (Plan 12): live** at https://venu005.github.io/unison/ (merged to `main` 2026-10-21 as `d232e89`, deployed by GitHub Actions). **Mac release `v0.4.0` published** (`Unison.dmg`, unsigned DMG with the signed app inside, SHA-256 `cab7af95…fedf`); the Download buttons work. Android links to the Play listing (since 2026-11-17). The demo video is on the page (merged `5527121`). Deferred minors: see the Plan 12 CHANGELOG entry.
- **Rename to Unison:** merged to `main` 2026-10-21 as `b67246c`; both devices run the renamed builds. MIT licence added.
- **Stable signing (`fix/stable-signing`, 2026-10-21):** builds are signed with the self-signed "MacDroid Self-Signed" identity, so keychain "Always Allow" should survive rebuilds and updates. Merged to `main` on 2026-10-21 as `7afb438`. Release build installed in /Applications and running. Pending: the owner's check that a rebuild no longer prompts.
- **Memory pass (`perf/image-decoding`, 2026-10-21):** rows and cards decode images at the drawn size off the main thread (`DownscaledImages`); photo thumbnails in memory capped at 600. Merged to `main` on 2026-10-21 as `bf9adf8`. All gates pass (`swift test` 370, Mac app build, Android gates). Not yet measured on the running app.
- **Backlog clean-up (Plan 11):** merged to `main` on 2026-10-16 as `d11b73f`; new builds installed on both devices. All gates pass (`swift test` 366, Mac app build, Android gates, cross-platform). Still open: the owner's 7-step check (plan Task 13) and 8 deferred minors from the final review: Return right after a dead key loses the newline; the 4,096 text cap can split a flag/ZWJ emoji; every NSD sighting resets backoff (and discovery runs while connected); NsdMacLocator relies on NsdManager's found-once behaviour; BonjourAdvertiser.deinit deallocates off its queue; mirror shrink-to-screen can overshoot by the bar height; the "moved or deleted" alert may open behind other apps; typed pairing codes drop 0/1/8/9. Every owner checklist has passed (2026-10-16), including the 2 GB+ file both ways.
- **Calls on the Mac (Plan 10):** merged to `main` on 2026-10-15 as `c9ae68f`, after the owner tried dialing from the Mac (dialer window), phone links and the panel. All gates pass on `main` (`swift test` 336, Mac app build, Android gates, cross-platform). The owner confirmed Answer, Decline and Hang up from the Mac. The 8 deferred minors are fixed and merged (`73fb277`; `swift test` 341).
- **Mirroring and remote control (Plans 7 and 8):** merged to `main` on 2026-10-15 as `75ac85b`, after the owner tried both on their devices ("it works well"). All gates pass on `main` (`swift test` 317, Mac app build, Android gates, cross-platform). Still open: the full owner checklists, 9 Plan 7 minors, 10 Plan 8 minors and one volume ruling, all in `docs/superpowers/plans/2026-10-14-macdroid-mirroring-followups.md`.
- **Photos (Plan 6):** merged to `main` 2026-10-14 (`37b425c`). The 9 deferred minors are fixed and merged too (`2807ce9`; `swift test` 274, Mac build, Android gates, cross-platform all pass); the owner checklist is in `docs/superpowers/plans/2026-10-13-macdroid-photos-followups.md`.
- **Small wins (Plan 5):** merged to `main` 2026-10-13. Deferred minors: `docs/superpowers/plans/2026-10-13-macdroid-small-wins-followups.md`.
- **Notifications + clipboard (Plans 3 and 4):** merged to `main` on 2026-10-13 after the owner's hands-on check. Deferred minors: `docs/superpowers/plans/2026-10-13-macdroid-notifications-clipboard-followups.md`.
- **File transfer (Plan 2):** merged to `main` on 2026-10-13. The remaining hands-on checks are in `docs/superpowers/plans/2026-10-13-macdroid-file-transfer-followups.md`; fix anything they turn up on a new branch.
  - Spec: `docs/superpowers/specs/2026-10-13-macdroid-file-transfer-design.md`.
  - Android 0.3.0 is installed on the phone. Build and open the Mac app with the commands in DEV-GUIDE.md.
  - **Owner-verified (2026-10-13):** the whole hands-on checklist except a 2 GB+ file in each direction, which the owner will check later.

## Working and verified
- Pairing by QR code and by manual entry, with a fingerprint check.
- Mutual TLS 1.3 with pinning, and auto-reconnect across Wi-Fi toggles, Mac quit/relaunch, sleep/wake and phone reboot. The owner verified these by hand on Plan 1.
- Battery level and charging state sent to the Mac and shown in the popover and on the Phone page.
- Forget and re-pair on either side.
- Android 17 `ACCESS_LOCAL_NETWORK` flow.
- Keystore-backed TLS client authentication on the real phone (instrumented test).
- Automated tests:
  - Swift: 144 tests.
  - Android core: protocol, TLS, pairing, connection manager.
  - Android app: status/setup logic.
  - Cross-platform script (Swift server ↔ Kotlin client).
  - Cross-platform file transfer both ways (24 MiB each), with resume after a dropped connection.

## Pending or unverified
- **Login-item launch.** With a phone paired, Unison should start quietly with no window. Not verified. If macOS restores the window at login, disable window restoration.
- Real login items need a properly signed build. Builds are self-signed ("MacDroid Self-Signed"), so keychain access survives rebuilds.

## Known limitations (by design for now)
- **Mac sidebar glitch (cosmetic, 2026-10-22):** with the Notifications page empty, the window's sidebar shows only General, Security and About, sitting under the traffic lights; clicking another section fixes it. A bare SwiftUI copy of the window reproduces it, so it's in the layout, not the data. Top-aligning the detail didn't fix it. The owner chose to leave it for now.
- One paired phone per Mac.
- IPv4 only for NSD rediscovery. After Mac sleep/wake the phone reconnects as soon as NSD sees the Mac again (Plan 11; was up to about 30 s).
- The Mac has no "reconnecting" state; it shows "Not connected — waiting for your phone".
- No placeholder pages or tabs are left on either side. Files, Notifications and Clipboard are live (Plan 3, in progress on `feat/notifications-clipboard`).

## Follow-up lists
- [Plan 1 follow-ups](../superpowers/plans/2026-10-12-macdroid-plan1-followups.md)
- [UI/UX redesign follow-ups](../superpowers/plans/2026-10-13-macdroid-ui-ux-redesign-followups.md)
- [File transfer follow-ups](../superpowers/plans/2026-10-13-macdroid-file-transfer-followups.md) (includes the open hands-on checklist)
