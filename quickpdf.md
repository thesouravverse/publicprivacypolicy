---
title: Quick PDF — Privacy Policy
description: Privacy policy for the Quick PDF Android app
permalink: /quickpdf/
---

# Privacy Policy — Quick PDF

**Effective date:** June 8, 2026
**Last updated:** June 8, 2026
**Developer:** Sourav (thesouravverse)
**Contact:** thesouravverse@gmail.com
**App package:** `com.thesouravverse.pdftoolbox`

---

## TL;DR

Quick PDF runs **entirely on your phone**. It does not collect, store, transmit, sell, or share any personal data. There is no server, no account, no login, no analytics, no ads, no tracking, and no third-party SDK that phones home. The app does not even request the `INTERNET` permission.

---

## 1. What data the app accesses

| Data | Why | Where it goes |
|---|---|---|
| **Images you pick** (via Android's system file picker, or via the Share Sheet) | Only to convert them into the PDF you asked for | Read into memory, drawn onto a PDF page, then discarded the moment the PDF is saved. Never copied anywhere else. |
| **Output PDF location** (a file URI you pick via the Save dialog) | To write the finished PDF where you told it to | The app uses Android's Storage Access Framework to write that one file. It cannot access any other file. |

The app **does not** access: contacts, photos library at large (only the specific images you hand it), location, microphone, camera, call logs, SMS, calendar, accounts, account passwords, account PINs, biometric data, device identifiers, or your network.

---

## 2. What data the app stores

Quick PDF stores **nothing** that you can call personal data. It has no database, no preferences file with user content, no history list, no recent files list, no account, no profile.

When you close the app, it forgets every image and every PDF you ever made. The only thing on disk is the PDF file you yourself chose to save to your own storage.

---

## 3. Permissions declared

The app's `AndroidManifest.xml` declares **zero** runtime permissions.

There is no `INTERNET` permission — the app cannot make a network request even if it wanted to. There is no `READ_EXTERNAL_STORAGE`, no `WRITE_EXTERNAL_STORAGE`, no `READ_MEDIA_IMAGES` — the app uses the Storage Access Framework, which lets you hand it specific files without granting it blanket storage access.

You can verify this yourself: install the app, then open Android Settings → Apps → Quick PDF → Permissions. The list will be empty.

---

## 4. Third-party services

There are none. The app does not embed any of the following:

- Analytics SDK (no Firebase Analytics, no Google Analytics, no Amplitude, no Mixpanel, no PostHog, none).
- Crash reporter SDK (no Crashlytics, no Sentry, no Bugsnag).
- Advertising network (no AdMob, no Facebook Audience Network, no Unity Ads, none).
- Push messaging service (no FCM, no OneSignal).
- Authentication SDK (no Google Sign-In, no Firebase Auth).
- Cloud storage SDK (no Google Drive, no Dropbox).
- Any other third-party SDK that transmits data.

The app is built with the standard Android SDK and Jetpack Compose. That is the entire dependency surface.

---

## 5. Sharing data with others

The app shares nothing with anyone. The developer never receives any data from the app — not even crash reports — because the app has no mechanism to send anything anywhere.

---

## 6. Children

The app is suitable for general audiences. It has no content directed at children, but it also collects nothing from anyone, so there is no special children's data concern.

---

## 7. Your rights

Because nothing is collected or stored, there is nothing to access, correct, or delete. To remove the app, uninstall it from your phone — that is the complete data deletion procedure.

---

## 8. Changes to this policy

If this policy ever changes, the updated version will be posted at the same URL with a new "Last updated" date. Material changes will also be noted in the Play Store listing's "What's new" section.

---

## 9. Contact

For any privacy question, email **thesouravverse@gmail.com**.
