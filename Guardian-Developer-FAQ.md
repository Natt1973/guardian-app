# Guardian App — FAQ สำหรับ Developer

ถ้าถามอะไรมา copy คำตอบด้านล่างส่งให้เขาได้เลย

---

## ถาม: โปรเจกต์นี้คืออะไร?
**ตอบ:**
Guardian is a free, open-source Android security monitor app.
It checks battery drain, WiFi/Cellular signal anomalies, background apps, clipboard access, and screen overlays.
Target users: people in developing countries with low-end Android devices.
MIT License. No ads. No accounts. Works offline.

---

## ถาม: ต้องใช้อะไรในการ build?
**ตอบ:**
- Android Studio (latest stable)
- JDK 17
- Android SDK API 35
- Minimum SDK: API 29 (Android 10)
- Target SDK: API 35 (Android 15)

---

## ถาม: มี dependency อะไรบ้าง?
**ตอบ:**
- androidx.core:core-ktx:1.13.1
- androidx.appcompat:appcompat:1.7.0
- com.google.android.material:material:1.12.0
- androidx.cardview:cardview:1.0.0
- androidx.work:work-runtime-ktx:2.9.1
- com.google.code.gson:gson:2.11.0

---

## ถาม: วิธี build ยังไง?
**ตอบ:**
1. Unzip guardian-android.zip
2. Open Android Studio → Open folder guardian-android
3. Wait for Gradle sync
4. Build → Generate Signed APK (or just Run for testing)

---

## ถาม: โครงสร้างโค้ดเป็นยังไง?
**ตอบ:**
- MainActivity.kt — main screen
- GuardianScanner.kt — all detection logic
- GuardianStorage.kt — SharedPreferences storage
- GuardianService.kt — foreground service + notifications
- GuardianWorker.kt — WorkManager periodic scan (every 15 min)
- Models.kt — all data classes
- UiHelpers.kt — CardView2 + LogAdapter

---

## ถาม: ขอ permission อะไรบ้าง?
**ตอบ:**
- ACCESS_NETWORK_STATE — check WiFi/Cellular
- ACCESS_WIFI_STATE — read WiFi SSID and signal
- READ_PHONE_STATE — read network type (4G/5G)
- POST_NOTIFICATIONS — send alerts
- FOREGROUND_SERVICE — transparent background service
- No internet, no camera, no microphone, no location, no contacts.

---

## ถาม: Test device คืออะไร?
**ตอบ:**
Primary test device: Samsung Galaxy S9+ (SM-G965F), Android 10, API 29.
Secondary: Xiaomi Redmi 15 5G, Android 16, API 36.

---

## ถาม: มี GitHub repo ไหม?
**ตอบ:**
Not yet. Code is in the attached ZIP.
We are looking for a volunteer to set up the repo and do the first build.
If you're interested, please go ahead — MIT license, no restrictions.

---

## ถาม: มีเงินค่าตอบแทนไหม?
**ตอบ:**
No budget. This is a volunteer open-source project.
The goal is to give free security tools to people who can't afford paid apps.
If you believe in that — welcome aboard.

---

*Guardian Project · Open Source · MIT License · 2026*
