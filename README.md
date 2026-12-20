# VoidRay

**VoidRay** is a modern, privacy-focused multi-protocol VPN client for **Android** (Kotlin, Jetpack Compose, Navigation 3, Jetpack Glance) and **Desktop** (C++20, Qt 6 / QML), supporting both **sing-box** and **Xray-core**.

> **Status:** `v1.0.0` released for **Android** (`singbox` & `xray` flavors with R8 shrinking + per-ABI splits), **Windows Desktop** (x64 Installer & Portable ZIP), and **Linux Desktop** (**[Arch AUR `voidray`](https://aur.archlinux.org/packages/voidray)**, Arch `.pkg.tar.zst`, AppImage, `.deb`, and portable `.tar.gz`).

## Repository Architecture

This repository is the umbrella superproject linking the standalone platform repositories via **Git Submodules**:

```text
VoidRay-desktop ──▶ VoidRay ◀── VoidRay-android
```

| Path | Standalone Repository | Platform |
| :--- | :--- | :--- |
| `android/` | [ahbandegan/VoidRay-android](https://github.com/ahbandegan/VoidRay-android) | Android (Kotlin, Jetpack Compose, Glance) |
| `desktop/` | [ahbandegan/VoidRay-desktop](https://github.com/ahbandegan/VoidRay-desktop) | Desktop (C++20, Qt 6 / QML) |

### Cloning with Submodules

```bash
# Clone VoidRay together with Android & Desktop submodules
git clone --recursive https://github.com/ahbandegan/VoidRay.git

# Or if already cloned without --recursive:
git submodule update --init --recursive

# Pull latest commits from both sub-repositories:
git submodule update --remote --merge
```

---

## Features

### Android — Dual Native VPN Cores (Product Flavors)
VoidRay Android builds two side-by-side installable flavors from a shared Clean Architecture codebase:

| Flavor | Application ID | Core Engine | Protocols Supported |
| :--- | :--- | :--- | :--- |
| **`singbox`** | `ir.amirhesambandegan.voidray.singbox` | `libbox 1.14.0` (userspace `gvisor` TUN stack) | VLESS (TLS / Reality), VMess, Trojan, Shadowsocks, Hysteria2, TUIC, WireGuard (`endpoints` + PSK), SOCKS5, HTTP, Raw sing-box JSON |
| **`xray`** | `ir.amirhesambandegan.voidray.xray` | `libXray.aar` API v3 / Xray `26.11.9` (native TUN) | VLESS (TLS / Reality), VMess, Trojan, Shadowsocks, WireGuard (+ PSK), SOCKS5, HTTP, Raw Xray JSON |

### Desktop (Windows & Linux Qt 6)
- **Faithful StarRay Dark UI**: Matching obsidian palette (`#090D16` / `#111827`), bundled fonts (`Afacad Flux`, `Instrument Sans`, `Spline Sans Mono`), crisp `QSvgRenderer` Material icons, country flag avatars, animated central power button, 7-day traffic bar chart, and bottom navigation (`Home`, `Profiles`, `Settings`) + `Statistics`.
- **Live Dual Core Switching**: Switch directly between **`sing-box`** and **`Xray-core`** in Settings (auto-detects binaries in `PATH`, `<app>/cores/`, or downloads official core binaries from inside VoidRay).
- **Desktop Proxy Modes**: **System Proxy** (GNOME / KDE / Windows / macOS), **Local Proxy Only** (SOCKS5 + HTTP), or **TUN Mode** (one-time `CAP_NET_ADMIN` on Linux, UAC elevation on Windows).
- **Arch Linux AUR**: Install directly from the AUR ([`voidray`](https://aur.archlinux.org/packages/voidray)): `yay -S voidray` or `paru -S voidray`.
- **System Tray & Persistence**: Tray quick-toggle, minimize-to-tray, live speed & duration tracking, SQLite profile & traffic history, and credential-redacting logs.

### Shared Capabilities (Android & Desktop)
- **Profiles & Subscription Management**: Bring-your-own-config workflow with 1-tap Smart Clipboard Import (remote subscription URLs, share links, Base64 lists, raw sing-box / Xray JSON), multi-link subscription splitting, panel notice separation, traffic quota & expiration progress bars, NFKD Unicode-aware search, favorites pinning, and **Default / Fastest Ping** sorting.
- **Accurate Real-Delay Ping (Warm 1-RTT)**: Measures true end-to-end proxy latency via a 2-request keep-alive warm `HEAD` probe against `https://www.gstatic.com/generate_204` (customizable), eliminating cold handshake inflation while failing dead/blocked nodes with `Timeout`.
- **Traffic Statistics & Redacting Logs**: Live upload/download speeds, 7-day / 30-day / all-time traffic history charts, and an in-app log viewer that redacts UUIDs, credentials, proxy URIs, and subscription tokens.

### Android System Integrations
- **Jetpack Glance Home-Screen Widget (`androidx.glance 1.2.0`)**: Responsive StarRay Dark widget (2×1 to 4×2) with live VPN status, active server, real-time session traffic (`↓ / ↑`), and 1-tap connect/disconnect toggle.
- **Quick Settings Status-Bar Tile (`TileService`)**: 1-tap VPN toggle directly from the Android notification shade with live active-server subtitle (Android 10+).
- **Split Tunneling & Routing**: Per-app Exclude / Include modes, LAN & local-domain bypass, customizable DNS presets (Cloudflare, Google, Quad9, AdGuard), MTU, IPv6 leak protection, sniffing, FakeDNS, auto-reconnect on network change, and boot auto-connect.

---

## Tech Stack

- **Android:** Kotlin `2.5.0`, AGP `9.3.3`, JDK 21 (`compileSdk 37`, `minSdk 24`, `targetSdk 37`), Jetpack Compose Material 3, Navigation 3, Jetpack Glance `1.2.0`, Koin `4.2.2`, Room 3 (`3.0.3` + KSP), DataStore Preferences, Keystore AES-256-GCM, R8 minification & ABI splits.
- **Desktop:** C++20, Qt 6.5+ (`Qt Quick / QML`, `Qt Widgets` system tray, `Qt Network`, `Qt Sql`, `Qt Svg`), CMake `3.24+`, Ninja, SQLite, Linux packaging (`AppImage`, portable `.tar.gz`, Arch `PKGBUILD`).

---

## Project Structure

```text
VoidRay/
├── .gitmodules
├── README.md
├── android/                    # Git submodule -> ahbandegan/VoidRay-android
│   ├── gradle/libs.versions.toml
│   └── app/src/
│       ├── main/               # Shared Clean Architecture, StarRay Compose UI, Glance widget, TileService
│       ├── singbox/            # libbox 1.14.0 engine, PlatformInterface, SingBoxRealDelayTester
│       ├── xray/               # libXray API v3 bridge, XrayEngine, XrayRealDelayTester
│       └── test/               # Unit tests for parsers, config builders, navigation & use cases
└── desktop/                    # Git submodule -> ahbandegan/VoidRay-desktop
    ├── CMakeLists.txt
    ├── README.md
    ├── qml/                    # StarRay Dark QML theme, reusable components, Home/Profiles/Settings/Statistics
    ├── resources/              # Bundled fonts, app icon, Qt resource collection
    ├── src/
    │   ├── core/               # Models, Formatters, Constants, Redacting Logger
    │   ├── data/               # SQLite DatabaseManager, SettingsStore, Parsers, UniversalConfigBuilder
    │   ├── engine/             # CoreProcessManager (sing-box / xray), CoreInstaller, SystemProxyManager, RealDelayTester
    │   └── controller/         # VoidRayController QML bridge & TrayManager
    ├── packaging/linux/        # AppImage, .deb, portable tarball, install/uninstall scripts & Arch PKGBUILD
    └── tests/                  # Qt Test suite (voidray_core_tests)
```

---

## Building & Testing

### Android (JDK 21)
```bash
cd android

# Run unit tests for both flavors
./gradlew testSingboxDebugUnitTest testXrayDebugUnitTest

# Build R8-optimized Release APKs
./gradlew assembleSingboxRelease
./gradlew assembleXrayRelease
```

### Desktop (Qt 6.5+, CMake 3.24+, Ninja, C++20)
```bash
cd desktop

cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build

# Run unit tests
ctest --test-dir build --output-on-failure

# Build Linux release packages (tar.gz, Arch pkg.tar.zst, AppImage)
./packaging/linux/build_linux_release.sh
./packaging/linux/build_appimage.sh
```

---

## Roadmap
- [x] Windows x64 desktop installer & portable ZIP (GitHub Actions CI)
- [x] Official Arch Linux AUR package ([`voidray`](https://aur.archlinux.org/packages/voidray))
- [ ] macOS desktop builds & code signing
- [ ] Optional multi-language UI strings (English / Persian)

---

## Repository Access & Contributions

This repository (along with the `VoidRay-android` and `VoidRay-desktop` submodules) is **public read-only** for transparency, security auditing, and building from source. Direct pushes and write access are locked to the repository owner; external contributions/pushes are not accepted directly on this repository. You are free to clone, build, or fork the codebase under the terms of the MIT License.

---

## Support

If you find this project helpful, this is another way to say thanks.

<a href="https://nowpayments.io/donation/ahbandegan" target="_blank" rel="noreferrer noopener">
  <img src="https://nowpayments.io/images/embeds/donation-button-black.svg" alt="Crypto donation button by NOWPayments">
</a>

---

## License

VoidRay is released under the [MIT License](LICENSE).
