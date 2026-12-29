# MyPunch — Android APK Download & Staff Install Guide

Official Android wrapper app (`com.bluesquareinfra.hrms`) for the Blue Square Infra Attendance & HRMS portal (`https://mypunch.infobluesquareinfra.workers.dev`).

Web updates deployed to Cloudflare automatically appear inside the app without reinstalling, unless native Android features change.

---

## Latest Release
- **APK File:** `MyPunch-latest.apk`
- **Version:** `1.0.6` (`versionCode: 7`)
- **Size:** `49,95,755` bytes (~4.8 MB)
- **Android Requirement:** Android 8.0+ (`minSdkVersion` 26, `targetSdkVersion` 37)
- **SHA-256 Checksum:**
  ```text
  C3D90A3B306557951A8358816011E319B8F5D27F2068F992BBF3F6ACD915DCEC
  ```

---

## How to Verify the Checksum (Optional)
Before installing, you can verify the downloaded APK file has not been modified:

- **Windows PowerShell:**
  ```powershell
  Get-FileHash .\MyPunch-latest.apk -Algorithm SHA256
  ```
- **macOS / Linux / Termux:**
  ```bash
  sha256sum MyPunch-latest.apk
  ```
Confirm the hash matches `C3D90A3B306557951A8358816011E319B8F5D27F2068F992BBF3F6ACD915DCEC`.

---

## Staff Installation Steps
1. **Download the APK:** Download `MyPunch-latest.apk` on your Android phone.
2. **Allow "Install unknown apps":**
   - Tap the downloaded file in Chrome or your Files app.
   - When Android prompts *"For your security, your phone isn't allowed to install unknown apps from this source"*, tap **Settings** and toggle **Allow from this source** ON.
   - Tap **Install**.
3. **Google Play Protect Notice:**
   - Because this internal company APK is distributed directly outside the Google Play Store, Google Play Protect may show a prompt such as *"Play Protect doesn't recognize this app's developer"* or ask to scan before installing.
   - Verify you downloaded `MyPunch-latest.apk` from this official Blue Square Infra repository (and optionally check the SHA-256 checksum above), then tap **More details → Install anyway** (or **Scan & Install** if prompted).
4. **Permissions on First Launch:**
   - Allow **Location** (used during attendance check-in/out).
   - Allow **Notifications** (for check-in/out reminders and HR push alerts).
   - *(Optional)* Allow **Camera** if HR enables selfie verification for remote punches.

---

## How to Sign In & Enable Fingerprint Quick Login
1. Open **MyPunch** and sign in once with your **Email Address** and **Mypunch Password**.
   - You can tick **Enable Fingerprint Quick Sign-In on this Android device** right on the login screen before tapping **Sign In to Mypunch**.
2. Or after logging in, open **Profile → Security & Fingerprint Login** and tap **Enable Fingerprint Login**.
3. Verify your fingerprint prompt once — your device securely stores a revocable refresh token inside **Android Keystore** (never your password).
4. Next time you open the app, tap **Sign In with Fingerprint**.
5. Logging out automatically revokes that device's mobile refresh session on the server.
