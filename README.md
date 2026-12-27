# JT Multi-App

An iPhone utility suite for Calculator, Notes, Tasks, and Timers.

## Build and test

Open `MultiAppsApp.xcodeproj` in Xcode and select the MultiAppsApp scheme. Configure your signing team and use a simulator or iPhone that meets the project's deployment target.
Use Product > Test to run the existing unit and UI tests. For an in-place upgrade, use the same bundle identifier and signing team as the installed app; back up important data and do not uninstall the app.

## Project layout

- MultiAppsApp/ — application Swift sources, app icon catalog, and privacy manifest.
- MultiAppsAppTests/ — unit/regression tests, including procedural PCM verification and a check for absence of legacy WAV resources.
- MultiAppsAppUITests/ — end-to-end navigation and timer/UI checks.
- MultiAppsApp.xcodeproj/ — app and test targets.
- CHANGELOG.md — historical release summary.
- RELEASE_NOTES_v0.9.3.md — timer adjustment touch target correction.
- RELEASE_NOTES_v0.9.2.md — custom preset management.
- RELEASE_NOTES_v0.9.1.md — privacy URL integration and remaining submission gates.
- RELEASE_NOTES_v0.9.0.md — initial release candidate.
- AppStore/ — App Store metadata, screenshot plan, QA checklist and draft website pages (not bundled into the app).
- RELEASE_NOTES_v0.4.10.md — timer design refinement.
- RELEASE_NOTES_v0.4.9.md — main menu layout refinement.
- RELEASE_NOTES_v0.4.8.md — package cleanup audit and release validation checklist.

Notes and tasks use their original JSON UserDefaults keys via LocalDataStore; presets/settings use AppPreferenceKey. No database migration is included. Timer cues are synthesized in memory; optional iOS background completion alerts use a system notification, not bundled audio. The app deliberately uses its dark theme.

This archive is a source release candidate, not a signed App Store build. Run tests and validate a signed archive on a Mac before shipping.

**Submission gate:** review and align the existing public privacy policy (https://jersey-tea.github.io/JerseyTea/) with the app, publish and verify a support page, configure its URL in AppBrand (AppTheme.swift), then rebuild and retest before uploading the final App Store version. Do not submit the draft website or use placeholder URLs.
