# Android TV Remote App

A Flutter-based Android TV Remote application that allows users to control their Android TV over a local Wi-Fi network. The mobile device and Android TV must be connected to the same Wi-Fi network for successful communication.

## Features

* 📺 Android TV remote control
* 📶 P2P communication over local Wi-Fi
* 🔗 Automatic device discovery on the same network
* 🎮 Navigation controls (Up, Down, Left, Right, OK)
* 🔊 Volume control
* 🏠 Home button support
* ⬅️ Back button support
* ⌨️ Text input support
* 🌍 Multi-language localization
* ⚪ Clean White Theme UI
* 📱 Cross-platform Flutter application

## Project Structure

```text
lib/
│
├── Controller/
│   ├── Device Controller
│   ├── Remote Controller
│   └── Network Controller
│
├── Routes/
│   └── App Routes
│
├── core/
│   ├── Constants
│   ├── Utilities
│   └── Theme Configuration
│
├── localization/
│   ├── Language Files
│   └── Translation Management
│
├── model/
│   └── Device Models
│
├── view/
│   ├── Home Screen
│   ├── Device Discovery Screen
│   ├── Remote Screen
│   └── Settings Screen
│
└── main.dart

android/
ios/
assets/
```

## Requirements

* Flutter SDK 3.22.x
* Dart SDK
* Android TV device
* Mobile phone and TV connected to the same Wi-Fi network




### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Run Application

Check Flutter version:

```bash
flutter --version
```

Expected Flutter version:

```bash
Flutter 3.22.x
```

Run the app:

```bash
flutter run
```

## How It Works

1. Connect your Android TV and mobile device to the same Wi-Fi network.
2. Launch the application.
3. Scan for available Android TV devices.
4. Select your TV from the discovered devices.
5. Pair the device if required.
6. Use the remote interface to control your TV.

## Supported Features

* Device Discovery
* Remote Navigation
* Volume Control
* Text Input
* Language Switching
* Network-Based Pairing
* White Theme Interface

## Technologies Used

* Flutter 3.22
* Dart
* Android TV Remote Protocol
* Local Network Communication (Wi-Fi)
* Localization Support

## Developer

Developed using Flutter as a complete Android TV Remote solution with multilingual support and local network connectivity.

## License

This project is intended for educational and personal use.

## Getting Started
<p align="center">
  <img src="https://github.com/user-attachments/assets/f1a0e0c5-90c6-4324-b5f8-4b07c9cafe55" width="30%">
  <img src="https://github.com/user-attachments/assets/741d9b41-8f49-4ce3-bea8-5330a14a1d11" width="30%">
  <img src="https://github.com/user-attachments/assets/847b3128-1a2f-49b6-96e7-edc2c6ba09d6" width="30%">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/fbc7955e-fcba-4618-8072-a18839c538c3" width="30%">
  <img src="https://github.com/user-attachments/assets/dda277a4-fb2e-4bd8-a2f8-ed2ed599e79c" width="30%">
</p>

 <table>
        <tr>
            <td><img src="https://github.com/user-attachments/assets/060309e4-cd62-441f-800b-6a16ee2c586f" alt="Image 1"></td>
            <td><img src="https://github.com/user-attachments/assets/611ba310-f9f2-45c4-83b2-1fa553a5acfe" alt="Image 2"></td>
            <td><img src="https://github.com/user-attachments/assets/17448a17-f88f-4524-a184-3ba7ef5ded31" alt="Image 3"></td>
        </tr>
        <tr>
            <td><img src="https://github.com/user-attachments/assets/28cc8718-cc09-436f-b9d6-91c20f3aae4f" alt="Image 4"></td>
            <td><img src="https://github.com/user-attachments/assets/3fac7622-e9eb-460d-96d7-27ff2d12656b" alt="Image 5"></td>
            <td><img src="https://github.com/user-attachments/assets/2c19297d-8091-4986-b8a6-801169ff46bb" alt="Image 6"></td>
        </tr>
    </table>
