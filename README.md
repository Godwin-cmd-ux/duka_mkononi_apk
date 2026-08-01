# Duka Mkononi Mobile 📱

**Duka Mkononi** ("Handheld Shop" in Swahili) is an Android application built with **Expo / React Native**. This repository distributes the release APK of the app, ready for direct installation on Android devices.

## 📦 About the App

Duka Mkononi ("Handheld Shop") is a mobile application for shop owners and vendors, letting them run parts of their business from their phone. The exact feature set is defined by the source project; this repository only ships the compiled release APK.

## 🚀 Installation

### On an Android device

1. Download the APK file: [`duka_mkononi_mobile.apk`](./duka_mkononi_mobile.apk)
2. Transfer the file to your Android phone (USB, email, or cloud storage).
3. Open the file on your device and allow installation from unknown sources when prompted.
4. Follow the on-screen instructions to complete the installation.

> **Note:** The APK is a release build (~88 MB). It includes native libraries for `arm64-v8a`; check compatibility with your device before installing.

## 🛠️ Tech Stack

- **Framework:** React Native (via Expo)
- **Runtime:** Hermes (optimized JavaScript engine for Android)
- **Navigation:** React Navigation
- **Media:** Expo AV (audio/video support)
- **Modules:** Expo Modules Core, Gesture Handler, Reanimated, Image pipeline

## 🏗️ Building from Source

> ⚠️ **This repository does not contain the source code** — only the compiled APK and this README. The steps below are for reference and require the original source project.

```bash
# 1. Install dependencies
npm install

# 2. Start the Expo development server
npx expo start

# 3. Build a release APK (requires EAS or a local Android toolchain)
npx eas build --platform android --profile production
```

## ✨ Highlights

- Mobile-first interface
- Optimized release build with the Hermes engine for fast startup
- Bundled as a single, self-contained APK for direct installation

## 📄 License

No license is specified for this repository. See the repository owner for licensing questions.

---

*Made with ❤️ by Godwin-cmd-ux*
