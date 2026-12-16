# 📡 Bluetooth Tracker — BLE Device Detection & Location History

> **A native Kotlin Android application for discovering nearby Bluetooth Low Energy (BLE) devices, estimating proximity through signal strength, recording detection history, and visualizing where supported tracking tags were previously detected.**

<div align="center">

<img src="app/src/main/res/drawable/app_logo.png" width="96" alt="Bluetooth Tracker app icon"/>

</div>

[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com/)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Bluetooth LE](https://img.shields.io/badge/Bluetooth-Low%20Energy-0069D9?style=flat-square&logo=bluetooth&logoColor=white)](https://developer.android.com/develop/connectivity/bluetooth/ble/ble-overview)
[![Architecture](https://img.shields.io/badge/Architecture-MVVM-blue?style=flat-square)](https://developer.android.com/topic/architecture)
[![Hilt](https://img.shields.io/badge/DI-Hilt-34A853?style=flat-square)](https://dagger.dev/hilt/)

---

## 🎥 Live App Demo

> **Clients & Recruiters:** Watch a walkthrough demonstrating BLE scanning, tracker discovery, device details, signal-based proximity estimation, and scan history on a physical Android device.

<p align="center">
  <img src="docs/demo.gif" alt="Bluetooth Tracker Android application demo" width="280"/>
</p>

---

## 📸 App Screenshots

Explore the main screens and functionality of Bluetooth Tracker.

| Nearby Device Scanning | Detected Trackers | Device Details |
|:---:|:---:|:---:|
| <img src="Assets/Play Store/Screenshots/01-home.png" width="220" alt="Nearby BLE scanning screen"/> | <img src="Assets/Play Store/Screenshots/02-devices.png" width="220" alt="Detected Bluetooth devices"/> | <img src="Assets/Play Store/Screenshots/03-detail.png" width="220" alt="Tracker device details"/> |

| Scan History & Map | Tracking Settings | Tracker Guide |
|:---:|:---:|:---:|
| <img src="Assets/Play Store/Screenshots/04-history.png" width="220" alt="Detection history and map"/> | <img src="Assets/Play Store/Screenshots/05-settings.png" width="220" alt="Tracking settings"/> | <img src="Assets/Play Store/Screenshots/06-guide.png" width="220" alt="In-app tracker guide"/> |

<sub>Screenshots include fictional demonstration sightings and do not represent real-world tracking records.</sub>

---

## 💡 Business Use Case & Problem Solved

### The Problem

- **Difficulty Finding Nearby Devices:** Users need a convenient way to discover supported Bluetooth Low Energy devices in their surroundings.
- **Uncertain Device Proximity:** Bluetooth signal strength changes with distance, walls, interference, and device orientation, making it difficult to judge how close a device might be.
- **Missing Detection History:** Users may need to know when and where their phone previously detected a supported tracking tag.
- **Limited Background Monitoring:** Manual scanning does not provide continuous monitoring when users are performing other activities.

### The Solution

Bluetooth Tracker provides a native Android solution for BLE discovery, signal-based proximity estimation, local detection history, and optional background monitoring.

- **Real-Time BLE Discovery:** Scan for nearby Bluetooth devices and view their signal information.
- **Signal-Based Proximity Estimation:** Convert RSSI measurements into approximate distance indicators.
- **Location-Associated History:** Record detection times and optionally associate phone location with device sightings.
- **Background Monitoring:** Use an Android foreground service for periodic scanning and supported tracker notifications.
- **Local-First Data Management:** Keep BLE sightings and associated phone locations on the device.

**Target Users:** Android users, IoT enthusiasts, hardware developers, and individuals who want to monitor supported Bluetooth tracking devices.

---

## ✨ Key Features

### 📡 Real-Time Bluetooth Low Energy Scanning

- Discover nearby Bluetooth Low Energy devices.
- Display supported tracking tags and other BLE devices.
- Show signal strength indicators for discovered devices.
- View detailed information about detected devices.
- Handle Bluetooth availability and Android runtime permissions.

### 📍 RSSI-Based Proximity Estimation

- Estimate device proximity using received signal strength (RSSI).
- Display signal-based distance information.
- Help users identify whether a supported device may be getting closer or farther away.
- Account for the fact that environmental conditions can affect signal measurements.

> Proximity values are estimates, not precise physical measurements. Walls, interference, antennas, and phone orientation can significantly affect RSSI.

### 🗺️ Detection History & Location Mapping

- Record device detection timestamps.
- Associate available phone location with device sightings.
- Maintain local detection history.
- Display previous detection locations on a map.
- Review where your phone previously detected supported tracking devices.

### 🔔 Optional Background Tracking

- Use an Android foreground service for periodic BLE scanning.
- Monitor supported tracking tags across detection sessions.
- Generate notifications for repeated sightings across locations.
- Apply notification cooldown and detection-window controls.
- Allow users to ignore individual devices.

### ⚙️ Settings & Personalization

- Multiple language options.
- Multiple application themes.
- Configurable scan duration.
- Customizable distance units.
- Individual device ignore controls.

### 💎 Premium Subscription Integration

- Google Play Billing integration.
- Subscription purchase handling.
- Backend purchase verification.
- Google Play subscription status validation.
- Premium access granted only after successful server-side verification.

---

## 🛠️ Tech Stack & Architecture

### Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Kotlin |
| Platform | Native Android |
| Minimum Android Version | Android 8.0 (API 26) |
| Target SDK | Android SDK 36 |
| UI | XML Views, Fragments, View Binding, Material Components |
| Navigation | Jetpack Navigation |
| Architecture | MVVM |
| State Management | ViewModel, Kotlin Coroutines, Flow |
| Dependency Injection | Hilt |
| Local Database | Room Database |
| Preferences | Preferences DataStore |
| Bluetooth | Android Bluetooth Low Energy APIs |
| Location | Google Play Services Fused Location Provider |
| Maps | osmdroid, OpenStreetMap |
| Background Processing | Android Foreground Service |
| Subscriptions | Google Play Billing |
| Backend | Node.js |
| Purchase Verification | Android Publisher API |
| Unit Testing | JUnit |
| Instrumentation Testing | Room Instrumentation Tests |
| Performance Testing | Jetpack Macrobenchmark |
| Backend Testing | Node.js Test Runner |

### Architecture Overview

The application follows MVVM architecture with separate responsibilities for UI presentation, application state, data management, and Android platform integrations.

- **Presentation Layer:** Kotlin Fragments, XML layouts, View Binding, and ViewModels manage screens and user interactions.
- **State Management:** Kotlin Coroutines and Flow manage asynchronous operations and observable application state.
- **Dependency Injection:** Hilt manages dependency provisioning across application components.
- **Data Layer:** Room and Preferences DataStore provide local persistence.
- **Bluetooth Layer:** Android BLE APIs handle device discovery and signal information.
- **Location & Maps:** Fused Location Provider and osmdroid support location-associated detection history.
- **Background Layer:** Foreground services support optional background scanning.
- **Billing Layer:** Google Play Billing integrates subscriptions, while a Node.js backend verifies purchases with Google Play.

---

## 🏗️ Project Structure

```text
Bluetooth-Tracker-App/
│
├── app/
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   │   └── com/example/bluetoothtracker/
│       │   │       ├── data/
│       │   │       ├── domain/
│       │   │       ├── presentation/
│       │   │       ├── di/
│       │   │       └── service/
│       │   │
│       │   ├── res/
│       │   └── AndroidManifest.xml
│       │
│       ├── test/
│       └── androidTest/
│
├── benchmark/
│
├── billing-server/
│
├── docs/
│   └── privacy-policy.md
│
├── Assets/
│   └── Play Store/
│       ├── Icons/
│       ├── Feature Graphics/
│       └── Screenshots/
│
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

---

## 🧠 Technical Challenges Faced & Solutions

| # | Engineering Challenge | Technical Solution |
|---|---|---|
| 1 | **Modern Android Bluetooth Permissions** | Implemented Android-version-aware Bluetooth permission handling to support BLE scanning and device interaction on modern Android versions. |
| 2 | **Noisy RSSI Measurements** | Used signal-strength-based proximity estimation while accounting for environmental interference and the limitations of RSSI measurements. |
| 3 | **Background BLE Monitoring** | Implemented foreground-service-based periodic scanning to support background tracking while respecting Android service and permission requirements. |
| 4 | **Location-Associated Detection History** | Integrated phone location with local device sightings to help users review previous detection locations. |
| 5 | **Local Data Persistence** | Used Room and Preferences DataStore to maintain structured detection records and application preferences. |
| 6 | **Secure Subscription Verification** | Implemented a Node.js verification service that checks Google Play subscription purchases before granting premium access. |

---

## 🚀 How to Build & Run

### Prerequisites

- Android Studio with a compatible Gradle environment.
- JDK supported by the project's Gradle configuration.
- Android SDK Platform 36.
- Android device running Android 8.0 (API 26) or later.
- A physical Android device with Bluetooth Low Energy support is recommended.

### Clone the Repository

```bash
git clone https://github.com/malikawaisabbas7/Bluetooth-Tracker-App.git

cd Bluetooth-Tracker-App
```

### Build the Application

**Windows:**

```powershell
.\gradlew.bat :app:assembleDebug
```

**macOS / Linux:**

```bash
./gradlew :app:assembleDebug
```

### Run Tests & Lint

**Windows:**

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:lintDebug
```

**macOS / Linux:**

```bash
./gradlew :app:testDebugUnitTest :app:lintDebug
```

### Run Backend Verification Tests

From the repository root:

```bash
node --test billing-server/server.test.mjs
```

After building, the debug APK is generated at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

Install the application on a compatible Android device, enable Bluetooth, and grant the required permissions when prompted.

---

## 💳 Google Play Subscription & Backend Setup

The application uses a backend verification service to validate Google Play subscription purchases before granting premium access.

### Subscription Verification Workflow

1. The Android application initiates a subscription purchase through Google Play Billing.
2. The purchase token is sent securely to the backend verification endpoint over HTTPS.
3. The Node.js service verifies the subscription with the Google Play Android Publisher API.
4. Premium access is granted only after successful verification.
5. Subscription verification expires within 15 minutes or at the Play subscription expiry, whichever occurs first.

### Backend Configuration

1. Enable the Android Publisher API and IAM Service Account Credentials API in Google Cloud.
2. Configure a dedicated Google Play service account with the required Play Console permissions.
3. Deploy the container inside `billing-server/` to Google Cloud Run.
4. Configure the runtime service account and grant only the necessary service-account token creation permission.
5. Set `PLAY_SERVICE_ACCOUNT` to the dedicated Play service account email.
6. Configure `PLAY_PACKAGE_NAME` and `PLAY_PRODUCT_ID` when required.
7. Build the Android application with the deployed verification endpoint:

```bash
-PbillingVerificationUrl=https://YOUR-SERVICE.run.app/verify
```

The default subscription product identifier is `premium_weekly`. Ensure that the Android product identifier and the Google Play Console product and base plan match.

### Important Security Considerations

- Use HTTPS for purchase verification.
- Never expose service account credentials or purchase tokens in source control.
- Exclude request bodies from application logs and tracing.
- Configure rate limiting and bounded backend concurrency.
- Test pending purchases, successful payments, cancellation, expiry, and restoration through a Google Play internal testing track.

For subscription state details, see the [Google Play Subscriptions API](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2).

---

## 🔒 Privacy & Support

Bluetooth Tracker is designed to keep BLE sightings and their associated phone locations on the device.

- BLE detection history is stored locally.
- Location is associated with device sightings when available.
- Map functionality requests map tiles from OpenStreetMap.
- Subscription purchase tokens are sent to the verification service for Google Play validation.
- Avoid sharing Bluetooth addresses, location history, purchase tokens, or personal information in public GitHub issues.

**Privacy Policy:** [Read the Bluetooth Tracker Privacy Policy](https://github.com/malikawaisabbas7/Bluetooth-Tracker-App/blob/main/docs/privacy-policy.md)

**Bug Reports & Feature Requests:** [Open a GitHub Issue](https://github.com/malikawaisabbas7/Bluetooth-Tracker-App/issues)

---

## 🧪 Testing & Release Readiness

### Verified Testing

- Android 10 device testing confirmed a complete filtered BLE scan with the display off.
- Simulated tracker sightings triggered notifications.
- Notification cooldown behavior was tested.
- Out-of-window observations were excluded.
- The Ignore action was tested.

### Remaining Release Validation

- End-to-end detection with a physical supported tracking device.
- Live Google Play subscription purchase and verification.
- Subscription cancellation and restoration testing.
- Final signed release build validation.
- Google Play listing and policy declarations.

### Release Checklist

1. Confirm the application ID, version code, and Play Console listing.
2. Generate a signed release Android App Bundle using your upload key.
3. Configure Play App Signing.
4. Deploy and validate the subscription verification service if offering paid subscriptions.
5. Complete the Google Play Data Safety and applicable permission declarations.
6. Publish a public, non-editable privacy policy webpage for the Play Store listing.
7. Test the signed application through an internal testing track.
8. Complete the required Play Console testing and production review process.

See [Google Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756) and [Google Play production release guidance](https://support.google.com/googleplay/android-developer/answer/9859348).

---

## 🤝 Need a Custom Android App Built?

I help startups, businesses, and individuals build native Android applications using Kotlin and modern Android development practices.

Available for:

- Custom Android application development.
- Bluetooth and hardware integrations.
- API integration and backend connectivity.
- UI implementation and improvements.
- Bug fixing and application maintenance.

- 💼 **LinkedIn:** [Awais Abbas](https://www.linkedin.com/in/awaisabbas7/)
- 💻 **GitHub:** [malikawaisabbas7](https://github.com/malikawaisabbas7)
- 🌐 **Portfolio:** [awaisabbas.vercel.app](https://awaisabbas.vercel.app/)

---

<p align="center">
  <b>Built with Kotlin ❤️ for smarter Bluetooth device discovery and tracking.</b>
</p>
