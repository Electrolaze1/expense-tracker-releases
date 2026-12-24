# Privacy Policy — MileVantage

**Effective Date:** December 24, 2026
**Developer:** Electrolaze
**Android Package:** `com.electrolaze.expensetracker`
**iOS Bundle ID:** `com.electrolaze.mileledger`

*Disclaimer: MileVantage is an independent business mileage and expense tracking application. It is not affiliated with, endorsed by, or connected to the Internal Revenue Service (IRS) or any government agency.*

---

## 1. Overview & Local-First Storage

MileVantage is designed to keep your financial and location records private and under your direct control.

- **Local-first by default:** All trips, stops, legs, business expenses, receipt photos/PDFs, vehicles, odometer snapshots, saved locations, and preferences are stored locally on your device in an on-device database and app-private storage.
- **Optional Cloud Sync account:** If you choose to create a MileVantage account (via Google Sign-In, Sign in with Apple, or email and password), your account credentials, subscription/trial status, and — when on an active 7-day trial, Pro plan, or complimentary access — your synced trips, expenses, vehicles, odometer readings, job profiles, and receipt images are stored privately in Supabase (encrypted in transit via TLS and protected by per-user Row-Level Security) solely to sync across your Android and iOS devices.
- **No ads, ad tracking, or data selling:** We do not display advertisements, integrate third-party advertising or cross-app tracking SDKs, or sell or share your personal data with third parties.
- **Optional anonymized crash & reliability diagnostics:** To quickly detect crashes, ANRs, and sync or routing errors, MileVantage collects scrubbed, anonymized crash reports (via Sentry) and coarse product-reliability counts (such as onboarding completion or which Pro upgrade screen was opened). **Zero GPS coordinates, street addresses, receipt text, dollar amounts, emails, or device identifiers are ever included**, and you can opt out anytime in-app via **Settings → Share Anonymous Crash & Diagnostics**.

---

## 2. Permissions & How Data Is Used

### Location (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `ACCESS_BACKGROUND_LOCATION`, `FOREGROUND_SERVICE_LOCATION`, and iOS CoreLocation)
- Used solely to measure business mileage, detect driving stops, resolve street addresses for your trip log, and — if you enable **Track Every Drive** or **Home Base** reminders — passively detect drive starts/stops and Home departures or arrivals in the background.
- **Background location** is used while actively tracking a drive and, when opted in, for automatic drive detection and Home Base geofencing.

### Camera & Photos / Storage (via System Pickers)
- Used only when you choose to take a photo of a receipt or import a receipt image/PDF.
- **On-device OCR:** Receipt text recognition runs **100% offline on your device**. Receipt photos are uploaded to your private cloud storage bucket only if you sign in and use MileVantage Pro cloud sync.

### Microphone & Speech Recognition (Optional)
- Optional and used only when you tap the microphone button for **1-Tap Voice Logging** of business expenses or drive purposes.
- Speech-to-text transcription is processed using your device's built-in speech recognizer; MileVantage never records, stores, or uploads audio recordings to any server.

### Bluetooth (Android Optional)
- Optional and used only if you enable the **Car Bluetooth Auto-Trigger / Boost** feature to detect when your phone connects to or disconnects from a car stereo you select.

### Motion & Activity Recognition (Optional)
- Optional and used strictly on-device (Android `ACTIVITY_RECOGNITION` and iOS Motion & Fitness) to distinguish driving (`IN_VEHICLE`) from walking transitions so GPS can wake when you start driving, lock your parked-vehicle location when you walk away, and conserve battery while parked. MileVantage has no health or fitness features, and no step counts, workouts, biometric readings, or physical activity records are stored, logged, or transmitted off your device.

### Notifications
- Used to display active foreground trip tracking controls (Pause, Log Stop, Stop) and optional trip/reminder alerts you configure.

---

## 3. External Network Requests

When your device has internet connectivity, MileVantage makes limited requests solely to provide core utility features:

1. **Supabase Cloud Sync, Auth & Backend Gateway (`*.supabase.co`):** When you sign in, Supabase authenticates your account, verifies your trial or subscription status, and syncs your mileage, expenses, and private receipt photos across your own devices. Even when signed out, MileVantage uses Supabase Edge Functions as its backend gateway for: (a) anonymous road-snapping and toll routing (`route-match`), (b) verifying anonymous Offline Pro subscriptions and fair-use Automatic Toll lookup quotas, and (c) optional, opt-out product-reliability telemetry (`app_telemetry_events`) tagged only with a random, non-identifying per-install hash (`install_hash`, reset on uninstall) and automatically pruned after 90 days (disable anytime via **Settings → Share Anonymous Crash & Diagnostics**).
2. **Google Play Billing, Apple StoreKit & RevenueCat:** Connects when the app launches to load localized MileVantage Pro plan pricing and verify subscription entitlements, and handles purchases or restores. Payment details are processed exclusively by Google Play or Apple; MileVantage never sees your payment card number. When signed in to Cloud Sync, your account identifier is linked with RevenueCat to synchronize Pro status across devices. If you subscribe without creating a cloud account (Offline Pro), an anonymous RevenueCat subscription identifier is stored on MileVantage's server solely to verify your active Pro status and enforce fair-use Automatic Toll lookup quotas.
3. **MileVantage Routing Service:** Sends anonymous GPS waypoint coordinates (no name, account, or device identifier) to MileVantage's self-hosted routing server (with public OpenStreetMap fallback) to snap logged trip legs to road distances, detect toll roads, and calculate road routes.
4. **Google Routes API & HERE Routing API (Pro Automatic Toll Estimation, optional):** Used only if you are on MileVantage Pro/Trial (Online or Offline Pro), keep Automatic Toll Cost Tracking enabled, and a business drive uses a toll road. Sends anonymous snapped road coordinates, departure time, and selected toll pass / vehicle axle class (no name, email, or personal identifiers) to estimate the toll cost.
5. **Google Maps SDK for Android, OpenStreetMap Tiles & Apple MapKit:** Renders interactive trip route maps and mileage log mini-map previews on Android (via Google Maps SDK and OpenStreetMap standard map tiles at `tile.openstreetmap.org`) and iOS (via Apple MapKit).
6. **IRS Public Guidance (`irs.gov`), Live Tax Feed (`milevantage.com/tax-rates.json`) & App Update Checks:** Periodically fetches publicly published standard mileage rates, federal/state tax brackets, and business expense deduction thresholds, and on iOS checks Apple's iTunes Lookup API (`itunes.apple.com/lookup`) for new app versions. No user data is sent in these requests.
7. **Device Geocoder & Address Autocomplete:** Uses your device's built-in geocoding service to convert GPS coordinates into street addresses for your mileage log. When typing addresses in Android autocomplete search, your typed query and coarse area coordinates (~1 km precision, no account or device identifier) are sent to Komoot Photon (`photon.komoot.io`).
8. **Sentry Crash Diagnostics (`*.ingest.sentry.io`, opt-out in Settings):** Receives strictly scrubbed, non-personal crash stack traces and app/OS version metadata with all GPS coordinates, street addresses, emails, amounts, and tokens removed before leaving your device.
9. **Optional Cancellation Feedback:** If you choose to submit a note when canceling Pro, that message (along with your plan, store, platform, and app version) is stored in Supabase with your account and emailed directly to the MileVantage team (`support@milevantage.com`) to improve the app. Cancellation feedback text is not forwarded to third-party chat webhooks.

---

## 4. Exports, Backups & Sharing

- You may choose to export CSV logs, Schedule C PDF reports, Tax ZIP bundles, or Full App Backup archives using your device's system file picker or share sheet.
- Any exported or shared file goes only to the storage location or app you explicitly choose.

---

## 5. Data & Account Deletion

- **Local data:** You can delete individual trips, stops, expenses, receipt photos, vehicles, or job profiles at any time inside the app, or uninstall the app to permanently delete all locally stored data.
- **Cloud account & synced data:** Permanently delete your cloud account, authentication profile, synced database records, and stored receipt photos at any time in-app via **Settings → Account & Cloud Sync → Delete Cloud Account**, or request off-device deletion by emailing **support@milevantage.com** from your account email address. In-app deletion also clears local app data on that signed-in device (export a local backup ZIP first if you want to keep a copy). Active Google Play or Apple App Store subscriptions are **not** canceled automatically when you delete your account and must be canceled separately in your store's Subscriptions settings. To prevent repeated free-trial abuse, we retain only an irreversible salted SHA-256 hash of the canonicalized email address (never the raw email address or any personal/trip data).
- **Retention:** Cloud-synced trips, expenses, vehicles, and receipts are retained until you delete them or delete your cloud account. Anonymized product-reliability telemetry (`app_telemetry_events`), payment webhook idempotency logs, and expired offline toll quota records are automatically pruned after **90 days**.

---

## 6. Children's Privacy

MileVantage is a business tax and mileage tool intended for adults (18+) and is not directed to children under 13.

---

## 7. Contact

Questions about this Privacy Policy? Email **support@milevantage.com** or visit our [Support page](https://milevantage.com/support.html).
