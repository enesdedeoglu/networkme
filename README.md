# 🤝 NetwokMe - Digital Networking & Business Card App

**NetworkMe** is a modern, web-based networking tool built with **Expo Web**. It streamlines the process of exchanging contact information at forums, meetings, and conferences.

Instead of carrying physical business cards, users simply scan a QR code to instantly exchange details and build a digital history of the people they've met.

## 🎥 App Preview (Demo)

See how fast the connection process is:

<div align="center">
  <img src="./assets/networkme.gif" width="600" alt="App Walkthrough">
</div>

👉 **Click here to try the App:** [https://networkme.vercel.app](https://networkme.vercel.app)
*(Tip: For the best experience, open the link on a mobile device or test the PWA feature by selecting "Add to Home Screen" from your browser menu.)*

## 💻 Interface Design

Clean, mobile-first web interface designed for speed:

| **1. Login Screen ** | **2. Home Screen ** | **3. My Digital Card (QR)** |
|:---:|:---:|:---:|
| <img src="./assets/login.png" width="250" alt="Profil ve QR Ekranı"> | <img src="./assets/board.png" width="250" alt="Kamera Tarama Ekranı"> | <img src="./assets/camera.png" width="250" alt="Kayıtlı Kişiler Listesi"> |
## ✨ Key Features

Designed for efficiency in fast-paced networking environments:

* ⚡ **Instant QR Exchange:** Generate a unique QR code for your profile and scan others' codes to connect instantly via the device camera.
* 📇 **Digital Business Card:** Display your Name, Title, Company, LinkedIn, and Email in a clean, professional format.
* 📂 **Connection History:** Automatically saves the profiles of everyone you scan. Never forget who you met at a conference again.
* 🌐 **No Install Required (Expo Web):** Works directly in the browser. Users don't need to download an app from the store; they just open the link.
* 📱 **PWA Support:** Can be installed to the home screen for a native-like experience.

## 🛠 Tech Stack

Built with modern web technologies for cross-platform compatibility:

* **Framework:** React Native for Web (Expo SDK 50+)
* **Routing:** Expo Router / React Navigation
* **QR Generation:** `react-native-qrcode-svg`
* **QR Scanning:** `expo-camera` (Web compatible)
* **Storage:** AsyncStorage (Local)


