# Expense Tracker - Hybrid SMS & Notification Listener

An automated Android expense tracker that logs payment transactions from both SMS and push notifications.

## Features

- **SMS Listener**: Captures payment confirmations from banks and UPI apps
- **Notification Listener**: Catches real-time payment notifications
- **Floating Overlay**: Quick-action UI that appears on top of other apps
- **Categories**: Tea, Travel, Grocery (easily customizable)
- **Local Database**: SQLite database stores all transactions
- **De-duplication**: Prevents double-logging when both SMS and notifications fire for the same transaction

## Supported Payment Apps

- GPay (Google Pay)
- PhonePe
- Paytm
- ICICI iMobile
- SBI YONO
- HDFC
- Axis Bank
- Kotak Bank
- And other Indian banks that send SMS confirmations

## Installation

1. Clone this repository
2. Open with Android Studio or build via CLI
3. Install the APK on your Android device
4. Grant permissions:
   - SMS Access
   - Notification Listener
   - Overlay Permission

## Permissions Required

- `READ_SMS` - To read SMS messages
- `RECEIVE_SMS` - To intercept incoming SMS
- `BIND_NOTIFICATION_LISTENER_SERVICE` - To listen to notifications
- `SYSTEM_ALERT_WINDOW` - To show floating overlay
- `FOREGROUND_SERVICE` - To run as foreground service

## How It Works

1. When you receive a payment SMS or notification, the app detects it
2. Extracts the transaction amount and source
3. Shows a floating overlay with category buttons
4. You tap a category (Tea, Travel, Grocery)
5. The transaction is logged to SQLite database
6. Overlay disappears

## Building

### Option 1: GitHub Actions (Automatic)
Push to GitHub → Actions automatically builds APK → Download from artifacts

### Option 2: Codemagic (Free Cloud Build)
Connect this repo to Codemagic → Builds automatically → Download APK

### Option 3: Local Build
```bash
./gradlew assembleDebug
```

## Database Schema

Table: `expenses`
- `id` (INTEGER) - Primary key
- `category` (TEXT) - Category chosen by user
- `amount` (REAL) - Transaction amount
- `source` (TEXT) - Bank/app name or phone number
- `channel` (TEXT) - "sms" or "notification"
- `timestamp` (INTEGER) - Unix timestamp

## Architecture

```
Payment Transaction
    ↓
    ├─→ SMS → SmsReceiver → De-duplication → OverlayService
    │
    └─→ Notification → PaymentNotificationListener → De-duplication → OverlayService
            ↓
        User selects category
            ↓
        ExpenseDbHelper saves to SQLite
```

## Customization

### Add More Categories
Edit `overlay_layout.xml` and add more buttons:
```xml
<Button
    android:id="@+id/btnDining"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="🍽️ Dining"
    android:textColor="#FFFFFF"
    android:background="#8B4513"
    ... />
```

Then add click listener in `OverlayService.kt`:
```kotlin
overlayView?.findViewById<Button>(R.id.btnDining)?.setOnClickListener { logExpense("Dining") }
```

### Add More Payment Apps
Edit `PaymentNotificationListener.kt` and add package names to `PAYMENT_PACKAGES` set:
```kotlin
private val PAYMENT_PACKAGES = setOf(
    "com.google.android.apps.nbu.paisa.user",
    "com.your.app.package"
)
```

## Privacy & Security

- All data is stored locally on your device
- No data is sent to external servers
- Transactions are only logged if you explicitly choose a category

## License

MIT License

## Support

For issues or questions, please open a GitHub issue.
