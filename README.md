<div align="center">

# SeedHunter Android

**Lightweight Multi-Chain Crypto Wallet & Seed Scanner for Android (EVM, Bitcoin, Solana, Sui, TRON)**

[![Download APK](https://img.shields.io/badge/Download_APK-v1.5_(16_MB)-00C853?style=for-the-badge&logo=android&logoColor=white)](https://github.com/0xrohitsen/seedhunter-android/releases/latest/download/SeedHunter-v1.5.apk)
[![Latest Release](https://img.shields.io/github/v/release/0xrohitsen/seedhunter-android?style=for-the-badge&color=00B4D8)](https://github.com/0xrohitsen/seedhunter-android/releases/latest)
[![Platform](https://img.shields.io/badge/Android-8.0%2B_(API_26%2B)-1F2937?style=for-the-badge&logo=android)](https://github.com/0xrohitsen/seedhunter-android/releases/latest)

*Run effortlessly in the background only when your phone has internet. Zero lag, ~44 MB RAM, auto-pause offline, auto-resume online, and instant Telegram alerts.*

</div>

---

## Direct Download

> **[Download SeedHunter-v1.5.apk (Signed Release)](https://github.com/0xrohitsen/seedhunter-android/releases/latest/download/SeedHunter-v1.5.apk)**
>
> - **Version:** `1.5` (`versionCode 6`)
> - **Package:** `com.example.seedhunter`
> - **Compatibility:** Android 8.0 (API 26) through Android 16+
> - **SHA-256 Signing Cert:** `c78c05e6525b9155bc6cc7698d836d9952490fa3f6c9036fcb3c0736635691c2`

---

## What Is SeedHunter Android?

**SeedHunter Android** is a native, lightweight Android application designed for continuous or scheduled multi-chain BIP39 mnemonic generation, HD address derivation, and real-time balance/activity checking across **5 major blockchain ecosystems** simultaneously.

Built to keep your daily phone usage completely smooth (`WORKERS=1` default, ~44 MB RAM), SeedHunter automatically pauses all work when internet disconnects and resumes the moment connectivity returns.

---

## Supported Blockchains & Derivation Standards

For every generated **12-word or 24-word BIP39 seed phrase**, SeedHunter derives and checks all enabled networks in parallel:

| Blockchain | Network | Standard & Path | Cryptography & Format | Default Endpoint |
|---|---|---|---|---|
| **EVM (ETH, BSC, Polygon, Arbitrum, Optimism, Base)** | Mainnet | BIP39 + BIP32 + BIP44 (`m/44'/60'/0'/0/0` or 5 paths) | `secp256k1` + Keccak-256 (`0x...`) | Public EVM JSON-RPCs (editable) |
| **Bitcoin (BTC)** | Mainnet | BIP39 + BIP32 + BIP44 (`m/44'/0'/0'/0/0`) | `secp256k1` + SHA256 + RIPEMD160 + Base58Check (`1...`) | `https://blockstream.info/api` |
| **Solana (SOL)** | Mainnet | BIP39 + SLIP-0010 (`m/44'/501'/0'/0'`) | `Ed25519` + Base58 (32-byte pubkey) | `https://api.mainnet-beta.solana.com` |
| **Sui (SUI)** | Mainnet | BIP39 + SLIP-0010 (`m/44'/784'/0'/0'/0'`) | `Ed25519` + BLAKE2b-256 (`0x...`, 66 chars) | `https://graphql.mainnet.sui.io/graphql` |
| **TRON (TRX)** | Mainnet | BIP39 + BIP32 + BIP44 (`m/44'/195'/0'/0/0`) | `secp256k1` + Keccak-256 + Base58Check (`T...`, 34 chars) | `https://api.trongrid.io` |

> Every RPC/API endpoint can be **edited, toggled on/off, or added** directly inside the app's **Chains & RPCs** section.

---

## How It Works

### 1. Internet-Aware Background Modes
Choose the background mode that fits your battery and notification preferences:

- **Silent Service (Continuous)**
  - Uses Android `ConnectivityManager.NetworkCallback` + a 3-second network watchdog.
  - **Internet ON:** Starts scanning immediately across all enabled chains.
  - **Internet OFF:** Cancels in-flight requests and pauses immediately (`0%` CPU, `0%` network).
  - **Recents & Reboot Safe:** Includes `onTaskRemoved` restart safeguard and `BOOT_COMPLETED` auto-resume.
  - Uses a `MIN` silent notification channel (or can be hidden in Android Notification Settings).
- **WorkManager (No Notification)**
  - Runs with **zero notifications**.
  - Enforces `NetworkType.CONNECTED` (or `UNMETERED` for Wi-Fi Only) and `BatteryNotLow`.
  - Automatically persists and reschedules across device reboots.

### 2. Real-Time Live Metrics & Zero Storage Bloat
- Displays **Total Checked**, **Session Count**, **Speed (`addr/s`)**, **RPC OK / Err**, and live **EVM, BTC, SOL, SUI, TRX** addresses in real time.
- Does **not** write millions of checked addresses to phone storage (only saves persistent counters and `hits.log` when an active/funded wallet is discovered).

### 3. Instant Telegram Alerts
- Built-in default Telegram alerting works out of the box—or enter your own custom `TG_TOKEN` (`@BotFather`) and `TG_CHAT` IDs in the app.
- Use **Test RPC & TG** anytime to verify RPC health across all 5 chain families and receive a confirmation message with your device name and model.
- When a funded or active wallet is found, you immediately receive the **Device Name**, **Seed Phrase**, **Address**, and **Chain Balance/Activity**.

---

## How to Install on Android

1. Tap **[Download SeedHunter-v1.5.apk](https://github.com/0xrohitsen/seedhunter-android/releases/latest/download/SeedHunter-v1.5.apk)** on your Android phone.
2. Open the downloaded `.apk` file and allow **Install from Unknown Sources** if prompted.
3. Open **SeedHunter**, choose **Silent Service** or **WorkManager**, optionally toggle **Wi-Fi Only**, and tap **Start**.
4. *(Recommended for Xiaomi / Samsung / Oppo / Vivo)* Tap **Allow Unrestricted Battery (Background)** inside the app so your phone does not restrict background execution.

---

## Frequently Asked Questions (FAQ)

**How much RAM, CPU, and battery does SeedHunter use?**
- **RAM:** ~44 MB (`TOTAL PSS`).
- **CPU:** Minimal at default `WORKERS=1` (mostly waiting on network I/O, keeping your phone cool and responsive).
- **Battery:** Near-zero when offline; minimal in WorkManager mode; moderate in Continuous mode (Wi-Fi Only uses significantly less battery than 4G/5G).

**Can I use my own custom RPC endpoints?**
- Yes. Scroll to **Chains & RPCs** in the app to edit any existing RPC URL, disable chains you do not want, or tap **Add RPC** to add custom endpoints.

**Does it keep running if I swipe the app from Recent Apps?**
- In **Silent Service (Continuous)** mode, yes—an `AlarmManager` + `START_STICKY` safeguard automatically keeps the background service alive. In **WorkManager** mode, Android resumes it on the next scheduled window.

---

<div align="center">
  <sub>SeedHunter Android • Built for lightweight multi-chain background operation</sub>
</div>
