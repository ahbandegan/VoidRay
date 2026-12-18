# VoidRay

**VoidRay** is a modern, privacy-focused multi-protocol VPN client for Android built with **Kotlin**, **Jetpack Compose**, **Navigation 3**, and **Jetpack Glance**, supporting both **sing-box** (`libbox 1.14.0`) and **Xray-core** (`libXray` API v3 / Xray `26.11.9`) as dedicated build flavors.

> **Status:** Active development — Android client (`singbox` & `xray` flavors) implemented, verified on physical Android hardware, and release-ready with R8 shrinking enabled (not yet publicly released).

---

## Features

### Dual Native VPN Cores (Product Flavors)
VoidRay builds two side-by-side installable flavors from a shared Clean Architecture codebase:

| Flavor | Application ID | Core Engine | Protocols Supported |
| :--- | :--- | :--- | :--- |
| **`singbox`** | `ir.amirhesambandegan.voidray.singbox` | `libbox 1.14.0` (userspace `gvisor` TUN stack) | VLESS (TLS / Reality), VMess, Trojan, Shadowsocks, Hysteria2, TUIC, WireGuard (`endpoints` + PSK), SOCKS5, HTTP, Raw sing-box JSON |
| **`xray`** | `ir.amirhesambandegan.voidray.xray` | `libXray.aar` API v3 / Xray `26.11.9` (native TUN) | VLESS (TLS / Reality), VMess, Trojan, Shadowsocks, WireGuard (+ PSK), SOCKS5, HTTP, Raw Xray JSON |

### Profiles & Subscription Management
- **V2Ray-style bring-your-own-config workflow** (no hardcoded built-in servers).
- **1-tap Smart Clipboard Import** — auto-detects remote subscription URLs (`http://` / `https://`), single or multi-line share links, Base64 payloads, and raw sing-box / Xray JSON.
- **Multi-link Subscription Optimization** — splits panel bundles into individual profiles, surfaces panel info/quota notices separately, tracks traffic usage & expiration progress bars, and skips non-connectable notice entries (`1.1.1.1` / `127.0.0.1`) during auto-selection.
- **Search, Filter & Sort** — NFKD Unicode-aware search (matches stylized server names), subscription/manual filter chips, favorites pinning, and **Default / Fastest Ping** sorting.
- **File Import & Export** — SAF file picker import, profile editing, and 1-tap config copy/export.

### Accurate Real-Delay Ping (Warm 1-RTT)
- Measures **true end-to-end proxy latency** through the actual proxy protocol against `https://www.gstatic.com/generate_204` (customizable).
- Uses a **2-request Keep-Alive warm `HEAD` probe** (matching `XTLS/libXray`'s `warm = true` and `v2rayNG` real-delay behavior): request #1 opens and verifies the real tunnel + TLS handshake, and request #2 times only a single steady-state round-trip (eliminating cold 4–5× handshake inflation while still failing dead/blocked nodes with `Timeout`).
- Implemented natively for both **`singbox`** (`SingBoxRealDelayTester`) and **`xray`** (`XrayRealDelayTester` via chunked `libXray.pingBatch`).

### Android System Integrations
- **Jetpack Glance Home-Screen Widget (`androidx.glance 1.2.0`)** — responsive StarRay Dark widget (2×1 to 4×2) with live VPN status, active server, real-time session traffic (`↓ / ↑`), and 1-tap connect/disconnect toggle.
- **Quick Settings Status-Bar Tile (`TileService`)** — 1-tap VPN toggle directly from the Android notification shade with live active-server subtitle (Android 10+).
- **Split Tunneling & Routing** — per-app Exclude / Include modes, LAN & local-domain bypass, customizable DNS presets (Cloudflare, Google, Quad9, AdGuard), MTU, IPv6 leak protection, sniffing, FakeDNS, auto-reconnect on network change, and boot auto-connect.
- **Traffic Statistics & Redacting Logs** — live upload/download speeds, 7-day / 30-day / all-time Room 3 traffic history with charts, and an in-app log viewer that redacts UUIDs, credentials, proxy URIs, and subscription tokens.

---

## Tech Stack

- **Language & Build:** Kotlin `2.5.0`, Android Gradle Plugin `9.3.3`, JDK 21 (`compileSdk 37`, `minSdk 24`, `targetSdk 37`)
- **UI:** Jetpack Compose Material 3 (StarRay Dark System), **Navigation 3** (`androidx.navigation3`), **Jetpack Glance `1.2.0`**
- **DI & Persistence:** Koin `4.2.2`, Room 3 (`3.0.3` + KSP), Jetpack DataStore Preferences `1.3.0`, Android Keystore AES-256-GCM encryption
- **Serialization:** `kotlinx.serialization.json`
- **Release Hardening:** R8 code minification & resource shrinking (`isMinifyEnabled = true`, `isShrinkResources = true`) with dedicated keep rules for Go/JNI bindings (`libbox`, `libXray`), Room 3, Navigation 3, Kotlinx Serialization, Glance, and `TileService`.

---

## Project Structure

```text
VoidRay/
├── README.md
└── android/
    ├── gradle/libs.versions.toml
    └── app/
        ├── build.gradle.kts
        └── src/
            ├── main/
            │   ├── AndroidManifest.xml
            │   ├── keepRules/rules.keep
            │   └── java/ir/amirhesambandegan/voidray/
            │       ├── core/           # Common Result/Error, Constants, NetworkUtils, Redacting Logger
            │       ├── data/           # Room 3 DB, DataStore, Parsers, UniversalConfigBuilder, Repositories, ViewModels
            │       ├── di/             # Koin modules
            │       ├── domain/         # Models, Repository contracts, UseCases
            │       ├── engine/api/     # Engine & RealDelayTester abstractions
            │       ├── navigation/     # Navigation 3 routes, bottom bar (Home/Profiles/Settings) + Statistics
            │       ├── platform/       # Android UID/package lookup & TrafficStats
            │       ├── receiver/       # BootReceiver
            │       ├── services/       # VoidRayVpnService, VoidRayTileService, VoidRaySystemUiSync, Notifications
            │       ├── ui/             # StarRay theme, reusable components, Home/Profiles/Settings/Statistics screens
            │       └── widget/         # Jetpack Glance AppWidget, Receiver & Toggle ActionCallback
            ├── singbox/                # libbox 1.14.0 engine, PlatformInterface, SingBoxRealDelayTester
            ├── xray/                   # libXray API v3 bridge, XrayEngine, XrayRealDelayTester
            └── test/                   # Unit tests for parsers, config builders, navigation & use cases
```

---

## Building & Testing

All Gradle commands run inside the `android/` directory with **JDK 21**:

```bash
cd android

# Run unit tests for both flavors
./gradlew testSingboxDebugUnitTest testXrayDebugUnitTest

# Build & install Debug APKs on a connected device
./gradlew installSingboxDebug
./gradlew installXrayDebug

# Build R8-optimized Release APKs
./gradlew assembleSingboxRelease
./gradlew assembleXrayRelease
```

---

## Roadmap (Pre-Release)
- [ ] Configure release signing & ABI splits / Play Store AAB packaging
- [ ] Optional multi-language UI strings (English / Persian)
- [ ] Automated CI workflow & first tagged release
