# Karj-E-Hasanah (কর্জ-ই-হাসানা)

An offline Bengali personal debt & loan tracker (`দেনা-পাওনা`) packaged for Android via Capacitor and automated GitHub Actions APK builds.

## Database & Backup Schema
Backups are UTF-8 Base64-encoded JSON strings with the following structure:
```json
{
  "transactions": [
    {
      "id": "1788266617105",
      "name": "MP",
      "amount": 8820.0,
      "isReceivable": true,
      "date": "2026-09-01T18:43:37.105",
      "isPaid": false
    }
  ],
  "due_dates": {
    "1793012310747": "2026-11-01T00:00:00.000"
  },
  "partial_payments": {
    "1788266617105": -5330.0
  }
}
```
- **Remaining Balance Formula:** `amount - (partial_payments[id] || 0)` (negative values in `partial_payments` represent additional credit added to the original entry).

## Building the APK on GitHub
1. Push all files in this folder to a GitHub repository (`main` branch).
2. Open the **Actions** tab in your repository and run **Build Karj-E-Hasanah Android APK** (or let it trigger automatically on push).
3. Download the compiled `Karj-E-Hasanah-APK` artifact once the workflow finishes.
4. Open the app, go to **সেটিংস -> ডাটা রিস্টোর করুন**, and paste your Base64 backup string.
