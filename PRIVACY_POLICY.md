# Privacy Policy â€” MileVantage

**Effective Date:** December 1, 2026
**Package Name:** `com.electrolaze.expensetracker`
**Developer:** Electrolaze

*Disclaimer: MileVantage is an independent business mileage and expense tracking application. It is not affiliated with, endorsed by, or connected to the Internal Revenue Service (IRS) or any government agency.*

---

## 1. Overview & Local-First Storage

MileVantage is designed to keep your financial and location records private and under your direct control.

- **Local-first by default:** All trips, stops, legs, business expenses, receipt photos/PDFs, vehicles, odometer snapshots, saved locations, and preferences are stored locally on your device in an on-device database and app-private storage.
- **Optional Cloud Sync account:** If you choose to create a MileVantage account (email and password), your account credentials, subscription/trial status, and â€” when on an active 7-day trial, Pro plan, or complimentary access â€” your synced trips, expenses, vehicles, odometer readings, job profiles, and receipt images are stored privately in Supabase (encrypted in transit via TLS and protected by per-user Row-Level Security) solely to sync across your Android and iOS devices.
- **No ads, analytics, or data selling:** We do not display advertisements, integrate third-party ad/tracking SDKs, or sell or share your personal data with third parties.

---

## 2. Permissions & How Data Is Used

### Location (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `ACCESS_BACKGROUND_LOCATION`, `FOREGROUND_SERVICE_LOCATION`, and iOS CoreLocation)
- Used solely to measure business mileage, detect driving stops, resolve street addresses for your trip log, and optionally alert you when leaving or arriving at a Home address you configure.
- **Background location** is used only while you actively track a trip or if you explicitly enable Home geofence reminders, so tracking continues accurately when your screen is off.

### Camera & Photos / Storage (via System Pickers)
- Used only when you choose to take a photo of a receipt or import a receipt image/PDF.
- **On-device OCR:** Receipt text recognition runs **100% offline on your device**. Receipt photos are uploaded to your private cloud storage bucket only if you sign in and use MileVantage Pro cloud sync.

### Bluetooth (`BLUETOOTH_CONNECT` / `BLUETOOTH`)
- Optional and used only if you enable the **Car Bluetooth Auto-Trigger** feature to detect when your phone connects to or disconnects from a car stereo you select.

### Notifications (`POST_NOTIFICATIONS`)
- Used to display the active foreground tracking notification (with Pause, Log Stop, and Stop controls) and optional trip/reminder alerts you configure.

---

## 3. External Network Requests

When your device has internet connectivity, MileVantage makes limited requests solely to provide core utility features:

1. **Supabase Cloud Sync & Auth (`*.supabase.co`, optional)**: Used only if you sign in to authenticate your email/password, check your 7-day trial or subscription status, and sync your mileage, expenses, and private receipt photos across your own devices.
2. **Google Play Billing & Apple StoreKit**: Used only if you choose to subscribe to MileVantage Pro or restore a prior subscription. Payment details are processed exclusively by Google Play or Apple; MileVantage never sees your credit card number.
3. **OpenStreetMap OSRM (`router.project-osrm.org`)**: Sends anonymous GPS waypoint coordinates (no name, account, or device identifier) to snap logged trip legs to road distances and calculate road routes.
4. **Google Maps SDK for Android & Apple MapKit**: Renders interactive trip route maps and mileage log mini-map previews on Android (via Google Maps SDK) and iOS (via Apple MapKit).
5. **IRS Public Guidance (`irs.gov`)**: Periodically fetches publicly published standard mileage rates and business expense deduction thresholds. No user data is sent in these requests.
6. **Device Geocoder**: Uses your device's built-in geocoding service to convert GPS coordinates or addresses you type into street addresses for your mileage log.

---

## 4. Exports, Backups & Sharing

- You may choose to export CSV logs, Schedule C PDF reports, Tax ZIP bundles, or Full App Backup `.zip` archives using your device's system file picker or share sheet.
- Any exported or shared file goes only to the storage location or app you explicitly choose.

---

## 5. Data & Account Deletion

- **Local data:** You can delete individual trips, stops, expenses, receipt photos, vehicles, or job profiles at any time inside the app, or uninstall the app to permanently delete all locally stored data.
- **Cloud account & synced data:** If you created a MileVantage account, you can permanently delete your cloud account, authentication profile, synced database records, and stored receipt photos at any time from **Settings â†’ MileVantage Account â†’ Delete**, or request off-device deletion of your account and cloud data by emailing **support@milevantage.com** from your account email address.

---

## 6. Children's Privacy

MileVantage is a business tax and mileage tool intended for adults (18+) and is not directed to children under 13.

---

## 7. Contact

If you have questions about this Privacy Policy, you can contact the developer by emailing **support@milevantage.com** or by opening an issue on the releases repository (`https://github.com/Electrolaze1/expense-tracker-releases`).
