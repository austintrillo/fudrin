# Fudrin Android App

## About
Native Android app wrapping the Fudrin AI platform.
Powered by the Anthropic Claude API for real food, drinks and agriculture intelligence.

---

## Features
- Full Fudrin AI chat (real Claude AI when online, smart fallback when offline)
- Make Money — Cook4Cash, Sell Drinks, Deliver
- Place Order — live seller video feed
- Native voice input (Android Speech Recognition)
- Native gallery and file picker
- Works on Android 5.0+ (API 21 and above)
- Green status bar, portrait lock, hardware-accelerated WebView

---

## Build Options

### Option A — Android Studio (Recommended)
1. Download Android Studio: https://developer.android.com/studio
2. Open this project folder in Android Studio
3. Wait for Gradle sync to finish (2-3 minutes)
4. Click **Build → Build Bundle(s)/APK(s) → Build APK(s)**
5. Click **locate** in the popup to find your APK
6. APK is at: `app/build/outputs/apk/debug/app-debug.apk`

### Option B — GitHub Actions (No software needed)
1. Push this entire folder to a GitHub repository
2. Go to the **Actions** tab in your repository
3. The build runs automatically — takes about 5 minutes
4. Download the APK from the **Artifacts** section when done

### Option C — Command Line
```bash
chmod +x gradlew
./gradlew assembleDebug
```

---

## Install on Android Phone
1. Copy `app-debug.apk` to your phone (WhatsApp, email, USB, or Google Drive)
2. On phone: **Settings → Security → Install Unknown Apps** → Allow
3. Tap the APK file and install
4. Find **Fudrin** in your app drawer (green icon with gold F)

---

## Add Your API Key
To activate real AI responses, open `app/src/main/assets/index.html`,
find the fetch call to `api.anthropic.com` and add your API key:
```javascript
headers: {
    "Content-Type": "application/json",
    "x-api-key": "YOUR_ANTHROPIC_API_KEY_HERE",
    "anthropic-version": "2023-06-01"
}
```
Get a free API key at: https://console.anthropic.com

---

## iOS Note
This project is Android only.
For iOS, the same `index.html` in the assets folder can be:
- Opened directly in Safari (send the HTML file to iPhone, open in Safari)
- Wrapped in a React Native or Capacitor project for App Store submission
- Hosted online and opened as a Progressive Web App (PWA) on iPhone

---

Built for Fudrin | fudrinltd@gmail.com | www.fudrin.com | 2026
