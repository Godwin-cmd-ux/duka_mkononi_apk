# Duka Mkononi Mobile 📱

**Duka Mkononi** ("Handheld Shop" in Swahili) is an Android application built with **Expo / React Native**. This repository contains the release APK of the app, ready for direct installation on Android devices.

## 📦 About the App

Duka Mkononi is a mobile shop management application designed to help small businesses and vendors run their day-to-day operations right from their phone. Whether you're managing products, tracking sales, or keeping an eye on your inventory, Duka Mkononi puts your shop in your hand.

## 🚀 Installation

### On an Android device

1. Download the APK file: [`duka_mkononi_mobile.apk`](./duka_mkononi_mobile.apk)
2. Transfer the file to your Android phone (USB, email, or cloud storage).
3. Open the file on your device and allow installation from unknown sources when prompted.
4. Follow the on-screen instructions to complete the installation.

> **Note:** The APK is a release build (roughly 88 MB) and targets modern Android devices with `arm64-v8a` architecture.

## 🛠️ Tech Stack

- **Framework:** React Native (via Expo)
- **Runtime:** Hermes (optimized JavaScript engine for Android)
- **Navigation:** React Navigation
- **Media:** Expo AV (audio/video support)
- **Modules:** Expo Modules Core, Gesture Handler, Reanimated, Image pipeline

## 🏗️ Building from Source

This repository currently distributes the compiled APK. To build from source:

```bash
# 1. Install dependencies
npm install

# 2. Start the Expo development server
npx expo start

# 3. Build a release APK (requires EAS or local Android toolchain)
npx eas build --platform android --profile production
```

## ✨ Features

- Lightweight, mobile-first interface
- Optimized release build with the Hermes engine for fast startup
- Modern Android target with broad device support

## 📄 License

This project is distributed for personal and commercial use by the repository owner. See the repository owner for licensing questions.

---

*Made with ❤️ by Godwin-cmd-ux*
