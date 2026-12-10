# SwiftBill PDF Privacy Policy
n[Українською](uk.html) · [Terms of use](terms.html)

**Last updated:** December 10, 2026  
**App:** SwiftBill PDF (`com.swiftbill.pdf`) — offline invoice maker & receipt scanner for Android  
**In the app:** More → Legal → Privacy policy  

## Summary

SwiftBill PDF does **not send, sell, or share your business data**: invoices, clients, expenses and receipts stay on your phone. The app has **no internet permission** (`android.permission.INTERNET` and `ACCESS_NETWORK_STATE` are explicitly removed from the manifest): it cannot connect to any server, including the developer's. There are no accounts, ads, analytics SDKs, or trackers. The only exception is limited technical diagnostics of Google ML Kit, the receipt scanner provided by Google Play services; see [Google ML Kit diagnostics](#google-ml-kit-diagnostics).

## Stored on your device

All business and billing data stays strictly in private storage on your phone:

- **Business profile** — company name, tax ID, address, email, phone, payment link/instructions, logo, and drawn signature.
- **Clients, catalog items, invoices, estimates, and receipts** — stored in a local Room (SQLite) database and generated PDF files on your device.
- **Scanned receipts & expenses** — the photo and recognized text are processed on the device via Google ML Kit Document Scanner and on-device text recognition; they stay in local app storage.
- **Settings & quota** — app language, overdue reminder state, and local Pro entitlement cache.

### Android system backup

So that your documents survive a lost or replaced phone, the app allows Android's system backup — **only end-to-end encrypted**:

- The backup is made by Android itself to **your** Google account, if backup is turned on in your phone settings. The SwiftBill PDF developer has no access to it.
- It is encrypted on the phone with a key protected by your screen lock (PIN, pattern or password). Without a screen lock no cloud backup is made. On Android 8.0–8.1, where encryption cannot be required, cloud backup is off entirely.
- The cloud backup contains the document database (business profile, clients, catalog, invoices, expenses and recognized receipt text), logo and signature, app language and the free-PDF counter. Receipt photos and generated PDFs are not uploaded; they move only in a direct device-to-device transfer (cable or wireless) and in the ZIP backup. Only the app's own database file is included; service files of libraries in the same folder (such as the local diagnostics queue of Google ML Kit) are not.
- The Pro status cache is not backed up: Google Play confirms Pro on the new phone.

You can turn backup off in Android settings (Google → Backup).

## Google ML Kit diagnostics

Receipt scanning uses Google ML Kit, which is provided through Google Play services. According to [Google's ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure), ML Kit may send Google limited technical data for diagnostics and usage analytics: device information (manufacturer, model, Android version), app package name and version, per-installation identifiers, performance metrics, API configuration, input and output sizes, feature version, event types and error codes. It is encrypted in transit and, per Google, not transferred to third parties. **The content of your receipts, their images and your documents are not part of it.** The SwiftBill PDF developer does not receive this data. It is handled under the [Google Privacy Policy](https://policies.google.com/privacy). ML Kit is started only when you scan a receipt; if you never use receipt scanning, it does not run.

## Files you export or share

SwiftBill PDF writes or shares files only when **you** initiate the action:

- **Send PDF / Remind client** — hands the generated PDF or reminder text to the app you pick in the Android share sheet (email, messenger, etc.).
- **Tax CSV report & ZIP backup** — saved only to the location you choose through the standard Android system file picker (Storage Access Framework).

Where those files go next is governed by the app or storage provider you select.

## In-App Purchases (SwiftBill Pro)

Optional **SwiftBill Pro** subscriptions and one-time purchases are processed entirely by **Google Play** via the Google Play Billing Library over local IPC. Payment details are handled by Google under the [Google Privacy Policy](https://policies.google.com/privacy), never by SwiftBill PDF. The app receives only whether Pro is active and caches that status locally on your device for offline use.

## Permissions

- **Notifications (`POST_NOTIFICATIONS`)** — optional, to notify you on-device when a sent invoice becomes overdue.
- **Run at startup (`RECEIVE_BOOT_COMPLETED`)** — to reschedule local overdue check alarms after a reboot.
- **Google Play billing (`com.android.vending.BILLING`)** — added by the Google Play Billing Library so the app can ask the Play Store app on your phone to start a purchase and to check whether Pro is active. It gives no network access of its own.
- **`com.swiftbill.pdf.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`** — an internal permission Android libraries declare so that only this app can send messages to its own components. Nothing is shown to you and it grants no access to data.

The app does **not** request internet, broad storage, contacts, location, or microphone permissions. Camera/gallery access during receipt scanning or logo selection is handled by Google Play Services / Android's system Photo Picker without granting broad media access to the app.

## Children

SwiftBill PDF is a business productivity tool not directed at children under 13.

## Changes & Contact

Updates to this policy are published at the same address with an updated date.  
Privacy questions: w3ir@pm.me
