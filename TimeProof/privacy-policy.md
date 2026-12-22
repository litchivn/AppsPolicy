# TimeProof Privacy Policy

Effective date: 23 December 2026

**TimeProof** is a timestamp and GPS camera application that allows users to capture photos and videos with verified location (GPS coordinates and street address) and timestamp watermarks embedded directly onto the media.

This Privacy Policy explains how TimeProof handles your information. If you use TimeProof, you agree to the practices described below.

## Core Privacy Principle

TimeProof is an **offline-first** application. All photos, videos, notes, projects, and captured location watermarks are stored exclusively on your device. We do not operate servers to store your media, we do not require an account or registration, and we do not collect or transmit your personal photos, videos, or location history.

## Data Stored Locally on Your Device

TimeProof stores the following data locally on your device only:

- **Captured media**: Photos and videos saved to the app's private storage directory, and optionally duplicated to your device's photo library if you enable "Save to Gallery".
- **Verification metadata**: GPS coordinates, compass heading, altitude, timestamp, and reverse-geocoded street address embedded as watermarks and stored in a local SQLite database.
- **Verification sidecar files**: Cryptographic signatures and SHA-256 hashes stored alongside media files to verify authenticity.
- **Notes and projects**: Titles, notes, and project organization stored in a local database.
- **App preferences**: Settings such as coordinate format, image quality, and watermark layout stored locally on your device.

We have no access to this local data. Uninstalling the app removes all app data from private storage.

## Device Permissions

TimeProof requests the following device permissions strictly for core app functionality:

- **Camera**: Used to capture photos and videos while the camera screen is open.
- **Microphone**: Used for recording audio in videos and for voice-to-text note input.
- **Location (Precise / Fine & Approximate / Coarse)**: Used in the **foreground only** while you actively use the camera to obtain real-time GPS coordinates (latitude, longitude, altitude) and street address to display on the camera preview and embed into captured media watermarks. TimeProof does **not** access or track your location in the background.
- **Photos / Media Library**: Used only if you enable "Save to Gallery" or choose media to import/export.

## Third-Party Services & Data Collected

While TimeProof does not collect your media or location history on our own servers, the app integrates the following third-party services from Google, which may collect technical and diagnostic information when your device is online:

- **Google AdMob** (Advertising): Displays ads to support app development. AdMob may collect device advertising identifiers (GAID on Android, IDFA on iOS), IP address, approximate location derived from IP, device/OS/app version, and ad interaction data (impressions, clicks).
  - On iOS 14.5+, we request permission via Apple's App Tracking Transparency (ATT) framework before allowing personalized ads.
  - On Android, you can opt out of personalized ads in **Google Settings > Ads**.
- **Firebase Crashlytics**: Collects crash reports (stack traces, app version, device model, OS version, available memory/storage, and a Crashlytics installation identifier) to diagnose and fix crashes.
- **Google Analytics for Firebase**: Collects aggregated app usage metrics (app opens, screens viewed, feature usage, session duration, device model, OS version, app version, language, approximate country, and an app instance identifier) to improve the app. These events never include your photos, videos, notes, or precise GPS coordinates.
- **OS Reverse Geocoding**: When converting GPS coordinates to a street address, your device's operating system geocoding service (Google or Apple) receives the coordinates solely to return the address.

See the [Google Privacy Policy](https://policies.google.com/privacy), [AdMob Data Practices](https://support.google.com/admob/answer/6128543), and [Privacy and Security in Firebase](https://firebase.google.com/support/privacy).

## Security

- Encryption keys are stored in your device's secure system keystore (Android Keystore / iOS Keychain).
- Captured media can include a cryptographic signature and SHA-256 hash to verify integrity.

## Data Sharing and Export

TimeProof does not share your photos, videos, notes, or location data with any third party. Your captured content only leaves your device when you explicitly choose to share or export it using the system share or export features.

## Retention and Deletion

- **Local data**: Use the in-app **Delete All** option in settings to erase local app data, or uninstall the app.
- **Crashlytics & Analytics data**: Crash reports are retained by Firebase for 90 days; analytics data linked to an app instance identifier is retained according to Firebase's standard retention period. To request deletion or ask questions about diagnostic data, contact us by email.

## Children's Privacy

TimeProof is not directed to children under the age of 13 and does not knowingly collect personal information from children under 13. If you are a parent or guardian and have concerns, please contact us at [lichitech.vn@gmail.com](mailto:lichitech.vn@gmail.com).

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Updates will be posted on this page with a revised effective date.

## Contact Us

If you have any questions or requests regarding this Privacy Policy, please contact us at [lichitech.vn@gmail.com](mailto:lichitech.vn@gmail.com).
