# mornix-privacy

Public pages for the iOS app **简醒 Mornix** — the privacy policy, and later the support page.
Served by GitHub Pages at `https://chen-kaiyuan.github.io/mornix-privacy/`.
Linked from the app's Settings screen and from App Store Connect.

## Status

`index.html` is the live policy (effective 2026-12-25, M11). It is a single self-contained page:
Simplified Chinese and English, no scripts, no analytics.

- The developer, contact email and effective date are written into the page. Changing the
  developer or the email means editing six places (zh: 3, en: 3) plus the footer.
- A new effective date goes with any change to what the page says about data.

## Rule before changing the text

The page must describe what the shipped app actually does. As of M11 that includes the
Google Mobile Ads SDK and the UMP consent SDK (sections 1, 2, 5, 6, 9). If the app's data
handling changes — a new SDK, a new permission, ads on another page — the page changes in the
same milestone, not later.

Facts the page rests on, and where they come from:

| Fact | Source |
|---|---|
| What the ad SDKs collect | Each SDK's own `PrivacyInfo.xcprivacy` inside the built app, and Google's `developers.google.com/admob/ios/privacy/data-disclosure` |
| The app collects nothing itself | No `URLSession`, no account, no analytics SDK in the app target |
| Permissions requested | `Info.plist`: `NSAlarmKitUsageDescription` only |
| What a share card contains | `Mornix/Features/Share/ShareCards.swift`: city names, times, stopwatch laps |

Check after editing:

    grep -c '{{' index.html     # must print 0
