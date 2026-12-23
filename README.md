# Sole & Co. POS (Android)

Jetpack Compose app for a shoe shop. Local storage only (SharedPreferences, JSON).

## Build
1. Open the `soleco` folder in Android Studio (Ladybug or newer).
2. Let Gradle sync. Android Studio creates the Gradle wrapper automatically.
3. Run on a device or emulator (API 26+).

## Features
- Sell by product code or name. A barcode scanner (code + Enter) adds the first in-stock size.
- Cart with quantity changes, discount %, Cash / KBZPay / WavePay, change calculation.
- Stock in (add) or set exact count, with optional cost update, and a movement log.
- Add product with automatic code (SC-###).
- Reports for today, last 7 days, last 30 days: revenue, profit, chart, payment split, top products, low stock, recent receipts.

## Not included yet
- Cloud sync / multiple devices (Firebase or a server would be the next step).
- Bluetooth receipt printing.
- Login and staff roles.
- Burmese resource file (`values-my`); strings are in Burmese inside the code.
