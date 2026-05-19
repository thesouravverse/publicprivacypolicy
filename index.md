# Privacy Policy — Balance Widget

**Effective date:** May 19, 2026
**Last updated:** May 19, 2026
**Developer:** Sourav (thesouravverse)
**Contact:** thesouravverse@gmail.com

---

## TL;DR

Balance Widget reads your bank SMS messages **on your phone** to extract your balance and transactions, and shows them on a home-screen widget. **No data ever leaves your device.** There are no servers, no analytics, no ads, no tracking, and no account or login. The only data the app stores lives in your phone's private storage and (if you have backup enabled) your personal Google Drive backup.

---

## 1. What data the app accesses

| Data | Why | Where it goes |
|------|-----|---------------|
| **Incoming SMS messages** (`RECEIVE_SMS`) | To detect a fresh bank SMS the moment it arrives and update your widget | Read in-memory, then discarded. Only the parsed numbers (amount, last 4 digits of account, balance) are saved locally. |
| **SMS inbox** (`READ_SMS`) | Optional. Used only if you manually use a feature that scans past messages. | Same as above — only parsed numbers are saved locally. |
| **Notifications** (`NotificationListener` access) | To detect bank notification posts even if SMS isn't available | Read in-memory, parsed numbers saved locally. |
| **App data you enter** (account label, last 4 digits, starting balance) | To know which account is which | Stored in your phone's private app storage. |

The app **does not** access: contacts, photos, location, microphone, camera, call logs, full account numbers, card numbers, CVV, OTPs, passwords, or PINs.

The app **never** sends any of this data anywhere. There is no server, no cloud, no analytics SDK, no crash reporter SDK that uploads data, and no advertising network.

---

## 2. What data the app stores

Stored locally in the app's private storage (not readable by other apps):

- The account labels you typed in
- The last 4 digits of each account
- Each transaction's amount, direction (credit/debit), timestamp, and the running balance after that transaction
- The widget opacity preference

That's the entire list.

---

## 3. Backups

If you have Google's "Back up to Google Drive" feature enabled on your phone (Settings → Google → Backup), Android may automatically include this app's data in your personal Google Drive backup, encrypted by Google. This backup is between you and Google — the developer of this app has no access to it.

You can disable this for this app specifically in your phone's Settings → System → Backup.

---

## 4. Permissions explained

- **RECEIVE_SMS** — required so the widget can update the moment a bank SMS arrives.
- **READ_SMS** — required only if you want the app to read SMS at all (Android groups these). The app does **not** read non-bank SMS, does not store the original SMS text after parsing, and does not transmit anything.
- **POST_NOTIFICATIONS** — only used to optionally show a small "balance updated" notification on your phone. Not required for the widget to work.
- **Notification Listener access** — optional. Lets the app catch bank notifications when the SMS path isn't available.

You can revoke any permission at any time in Android Settings → Apps → Balance Widget → Permissions.

---

## 5. Third-party services

There are none. The app does not use any analytics service, crash reporter, advertising network, push messaging service, or backend service.

---

## 6. Children

The app is intended for users 18+ (or the local minimum age to operate a bank account). It is not directed at children.

---

## 7. Your rights

Because nothing is transmitted off your device, the developer has no copy of your data. To delete your data, simply uninstall the app or use the in-app "Reset everything" button.

---

## 8. Changes

If this policy ever changes, the updated version will be posted at the same URL with a new "Last updated" date. Material changes will also be noted in the Play Store listing's "What's new" section.

---

## 9. Contact

For any privacy question, email **thesouravverse@gmail.com**.
