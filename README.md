# Lite Radio: Android app (Capacitor)

Needs: Node.js 20+, Android Studio (with its SDK), Java 17+ (Android Studio bundles it).

## 1. Build
```
npm init -y
npm install @capacitor/core @capacitor/android
npm install -D @capacitor/cli
npx cap add android
```

## 2. Allow http streams (this is what makes MBC Radio 1 & 2 play)
Open `android/app/src/main/AndroidManifest.xml` and change `<application` to:
```
<application android:usesCleartextTraffic="true"
```
(keep the rest of the tag's attributes as they are). `allowMixedContent` is already set in capacitor.config.json.

## 3. Sync and run
```
npx cap sync android
npx cap open android
```
In Android Studio press Run (phone plugged in with USB debugging, or an emulator).

## 4. Release APK/AAB
Android Studio > Build > Generate Signed Bundle / APK. Keep the keystore file and password safe.
Play Store needs an AAB, a privacy policy URL (your privacy.html hosted online) and a unique appId.

## After you edit the web files
Copy changed files into `www/`, then `npx cap sync android`.

## Notes
- Change `appId` in capacitor.config.json to your own (e.g. com.yourname.literadio) BEFORE `npx cap add android`.
- App icon: put a 1024x1024 `assets/icon-only.png`, then `npm i -D @capacitor/assets && npx capacitor-assets generate --android`.
- Replace www/icons/* and the privacy/terms pages with your own versions from GitHub.
