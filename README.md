<h1 align="center">🏢 Building Management App</h1>

<p align="center">
  Android app for residents of a smart building — track electricity &amp; water usage from IoT meters, view statistics, and pay monthly bills online via <b>PayOS</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-2.0-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
  <img src="https://img.shields.io/badge/Firebase-Auth%20%7C%20RTDB%20%7C%20FCM-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/Payment-PayOS-00B14F" alt="PayOS">
  <img src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white" alt="Android 7.0+">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7f115fa2-6e12-43fc-901e-39df0efe7539" width="85%" alt="App screens: Login, OTP, Dashboard, Statistics, Payment, Settings">
</p>

---

## Table of contents

- [About](#about)
- [Features](#features)
- [System overview](#system-overview)
- [Payment flow](#payment-flow)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Firebase data structure](#firebase-data-structure)
- [Project structure](#project-structure)
- [Production checklist](#production-checklist)
- [License](#license)

## About

Part of a smart building management system developed at **HCMC University of Technology and Education (HCMUTE)**, 2025.
IoT nodes in each room measure electricity and water consumption and push the data to Firebase; this app is the **resident side**, while building managers use the web dashboard [Building-Management-Web](https://github.com/Shuzukochan/Building-Management-Web).

## Features

### 🔐 Sign-in
- Phone number + **OTP** login with Firebase Authentication (Vietnamese numbers, auto-converted `0xxxxxxxxx` → `+84xxxxxxxxx`)
- The phone number is matched to a tenant to find the resident's **building and room** automatically

### 🏠 Dashboard
- Electricity (kWh) and water (m³) used this month
- **Live meter readings** from the room's IoT nodes
- Notification history (read / unread) and a daily energy-saving tip

### 📊 Statistics
- Separate charts for electricity and water
- **Day** or **Month** view with a custom from–to range
- Native Jetpack Compose charts

### 💳 Payment
- Monthly bill calculated from usage × the building's electricity / water price
- Shows paid / unpaid status for each month
- **Pay online via PayOS** — VietQR or open a banking app directly
- Payment history

### 🔔 Notifications
- Push notifications with Firebase Cloud Messaging
- Subscribed automatically to topics for the **building**, **floor** and **room**
- Can be turned on / off in Settings (Android 13+ permission handled)

### 👤 Account & settings
- Resident name, room and phone number
- Send feedback to the building manager (with an **anonymous** option)
- Contact support, app info, sign out

## System overview

```mermaid
flowchart LR
    N[IoT nodes<br/>electric &amp; water meters] -->|readings| DB[(Firebase<br/>Realtime Database)]
    W[Building-Management-Web<br/>manager dashboard] <--> DB
    W -->|push| FCM[Firebase Cloud Messaging]
    DB <--> A[📱 This app]
    FCM --> A
    A <-->|create payment link| P[PayOS]
```

## Payment flow

```mermaid
sequenceDiagram
    participant U as Resident
    participant A as App
    participant P as PayOS
    participant B as Banking app
    participant DB as Firebase

    U->>A: Tap "Thanh toán ngay"
    A->>P: POST /v2/payment-requests (signed HMAC-SHA256)
    P-->>A: checkoutUrl
    A->>A: Open checkout page in WebView
    U->>B: Scan VietQR / open banking app
    B-->>P: Transfer
    P-->>A: Redirect myapp://payment-success
    A->>DB: payments/{month} = PAID
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/1e6d10d9-4c9c-4e7b-bb21-058e96635f0f" width="85%" alt="Payment flow: bill review, VietQR payment, success, bill paid">
</p>

## Tech stack

| Layer | Technology |
|---|---|
| Language | Kotlin 2.0 |
| UI | Jetpack Compose, Material 3, Navigation Compose |
| Auth | Firebase Authentication (Phone / OTP) |
| Database | Firebase Realtime Database |
| Notifications | Firebase Cloud Messaging (topics) |
| App integrity | Firebase App Check |
| Payment | PayOS API + WebView checkout |
| Networking | OkHttp 4, Kotlin Coroutines |
| Build | Gradle (Kotlin DSL), AGP 8.8, version catalog |

## Getting started

### Requirements

- Android Studio (recent version, with bundled JDK 17)
- Android SDK 36 (compile) — the app targets SDK 35, runs on **Android 7.0 (API 24)+**
- A Firebase project
- A [PayOS](https://payos.vn) merchant account (for payments)

### 1. Clone

```bash
git clone https://github.com/Shuzukochan/Building-Management-App.git
```

### 2. Firebase

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Add an Android app with package name `com.app.buildingmanagement`.
3. Download `google-services.json` into the `app/` folder.
4. Enable:
   - **Authentication → Sign-in method → Phone** (add test phone numbers for development)
   - **Realtime Database** — see [Firebase data structure](#firebase-data-structure)
   - **Cloud Messaging**
   - **App Check** (debug provider for development)

### 3. API keys

Add these lines to `local.properties` in the project root:

```properties
# PayOS (required — the build fails if missing)
API_KEY=your_payos_api_key
CLIENT_ID=your_payos_client_id
SIGNATURE=your_payos_checksum_key

# Firebase App Check debug token (optional)
FIREBASE_APPCHECK_DEBUG_TOKEN=your_debug_token
```

They are exposed to the app through `BuildConfig`. `local.properties` is git-ignored.

### 4. Build & run

Open the project in Android Studio and press **Run**, or:

```bash
./gradlew assembleDebug
```

## Firebase data structure

Main paths read and written by the app:

```
phone_to_room/
  {phone}/            buildingId, roomId, name

buildings/
  {buildingId}/
    price_electric    # VND per kWh
    price_water       # VND per m³
    service_feedbacks/
    rooms/
      {roomId}/
        tenants/{id}/       name, phone
        nodes/{nodeId}/
          lastData/         electric, water     # latest meter reading
        history/
          {yyyy-MM-dd}/     electric, water     # daily reading
        payments/
          {yyyy-MM}/        amount, status ("PAID"), timestamp
        notifications/{id}/ message, timestamp, sentBy, isRead
```

FCM topics: `{buildingId}`, `floor_{n}`, `room_{roomNumber}`.

## Project structure

```
app/src/main/java/com/app/buildingmanagement/
├── SignInActivity.kt / OtpActivity.kt     # phone + OTP login
├── MainActivity.kt                        # hosts bottom navigation
├── WebPayActivity.kt                      # PayOS checkout WebView + deep links
├── data/FirebaseDataState.kt              # loads room, usage, prices from Firebase
├── firebase/                              # FCM service & topic helper
├── fragment/                              # Home, Chart, Pay, Settings screens
│   └── ui/                                # Compose components for each screen
├── navigation/                            # Navigation Compose + bottom bar
└── ui/theme/                              # Material 3 theme
```

## Production checklist

Recommended hardening before a real deployment:

- **Create PayOS payment links on a server.** The checksum key is currently built into the app (`BuildConfig.SIGNATURE`), so it can be extracted from the APK.
- **Confirm payments with the PayOS webhook on the server**, instead of the app writing `PAID` after the redirect.
- **Lock down Firebase Realtime Database rules** so each resident can only read and write their own room.
- Release builds already use R8 minification and resource shrinking.

## Contact

- Email: shuzukochan@gmail.com
- Issues: [GitHub Issues](https://github.com/Shuzukochan/Building-Management-App/issues)

## License

Released under the [MIT License](LICENSE) · © 2024 Shuzukochan
