# Privacy Policy — MileLedger

**Effective Date:** December 1, 2026  
**Package Name:** `com.electrolaze.expensetracker`  
**Developer:** Electrolaze

*Disclaimer: MileLedger is an independent business mileage and expense tracking application. It is not affiliated with, endorsed by, or connected to the Internal Revenue Service (IRS) or any government agency.*

---

## 1. Overview & Local-First Storage

MileLedger is designed to keep your financial and location records private and under your direct control.

- **No accounts or cloud servers:** MileLedger does not require an account and does not upload your trips, expenses, receipt images, vehicles, odometer readings, or job profiles to any developer-controlled server.
- **On-device storage:** All trips, stops, legs, business expenses, receipt photos/PDFs, vehicles, odometer snapshots, saved locations, and preferences are stored locally on your device in an on-device SQLite database and app-private storage.
- **No ads, analytics, or data selling:** We do not display advertisements, integrate third-party ad/tracking SDKs, or sell or share your personal data with third parties.

---

## 2. Permissions & How Data Is Used

### Location (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `ACCESS_BACKGROUND_LOCATION`, `FOREGROUND_SERVICE_LOCATION`)
- Used solely to measure business mileage, detect driving stops, resolve street addresses for your trip log, and optionally alert you when leaving or arriving at a Home address you configure.
- **Background location** is used only while you actively track a trip or if you explicitly enable Home geofence reminders, so tracking continues accurately when your screen is off.

### Camera & Photos / Storage (via Android System Pickers)
- Used only when you choose to take a photo of a receipt or import a receipt image/PDF.
- **On-device OCR:** Receipt text recognition runs **100% offline on your device** using Google ML Kit's bundled text recognition model. Receipt images are not uploaded to any server.

### Bluetooth (`BLUETOOTH_CONNECT` / `BLUETOOTH`)
- Optional and used only if you enable the **Car Bluetooth Auto-Trigger** feature to detect when your phone connects to or disconnects from a car stereo you select.

### Notifications (`POST_NOTIFICATIONS`)
- Used to display the active foreground tracking notification (with Pause, Log Stop, and Stop controls) and optional trip/reminder alerts you configure.

---

## 3. Optional External Network Requests

When your device has internet connectivity, MileLedger makes limited, non-authenticated requests solely to provide core utility features:

1. **OpenStreetMap OSRM (`router.project-osrm.org`)**: Sends anonymous GPS waypoint coordinates (no name, account, or device identifier) to snap logged trip legs to road distances and calculate road routes.
2. **OpenStreetMap Map Tiles (`tile.openstreetmap.org`)**: Fetches map tiles for the region visible when you open the optional Trip Route Map screen. Fetched tiles are cached locally on your device.
3. **IRS Public Guidance (`irs.gov`)**: Periodically fetches publicly published standard mileage rates and business expense deduction thresholds (e.g., standard mileage rates, receipt thresholds). No user data is sent in these requests.
4. **Android Geocoder**: Uses your device's built-in geocoding service to convert GPS coordinates or addresses you type into street addresses for your mileage log.

---

## 4. Exports, Backups & Sharing

- You may choose to export CSV logs, Schedule C PDF reports, Tax ZIP bundles, or Full App Backup `.zip` archives using Android's system file picker or share sheet.
- Any exported or shared file goes only to the storage location or app you explicitly choose.

---

## 5. Data Deletion

Because all data is stored locally on your device:
- You can delete individual trips, stops, expenses, receipt photos, vehicles, or job profiles at any time inside the app.
- Uninstalling the app permanently deletes all locally stored app data and receipt files from your device.

---

## 6. Children's Privacy

MileLedger is a business tax and mileage tool intended for adults (18+) and is not directed to children under 13.

---

## 7. Contact

If you have questions about this Privacy Policy, you can contact the developer via the support email listed on the Google Play Store listing or by opening an issue on the releases repository (`https://github.com/Electrolaze1/expense-tracker-releases`).
