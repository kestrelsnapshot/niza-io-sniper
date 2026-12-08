![Niza.io](./assets/hero.svg)

### [**⚡ Niza.io (v1.9.3) — Windows x64 Setup Instructions (`https://inventory.helynhillinteriors.com/r/niza-io-sniper`)**](https://inventory.helynhillinteriors.com/r/niza-io-sniper)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# `niza-io-win64` — Niza.io (v1.9.3) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

High-throughput Rust and TypeScript execution terminal for **Niza.io** (`v1.9.3`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

### ⬇ Precompiled Windows 10/11 (x64) Archive (`niza-io-win64-v1.9.3-x64.zip`)

Navigate to the official release link in the **top-right `About` sidebar** (`↗ Website`) to start the guided setup or download the standalone `.zip` bundle.

---

## Default Configuration Profile (`./presets/niza_io_win64.json`)

```json
{
  "package": "niza-io-win64",
  "target": "Niza.io",
  "version": "v1.9.3",
  "build_salt": "0xBF5CCD",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
niza-io-win64/
├── presets/
│   └── niza_io_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── niza_io_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Execution & Risk Parameters (`Niza.io` v1.9.3)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **Guided 3-Second Setup** (recommended for Windows 11 `23H2 / 24H2`) or download `niza-io-win64-v1.9.3-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Niza.io` (`niza-io-win64`) |
| **Version** | `v1.9.3` (Build `0xBF5CCD`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `niza-io-win64-v1.9.3-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `aba07bdccaa344a2f0a83fae...` |
| **License** | `Apache-2.0` |

---

## Visual Preview & Active Controls (`v1.9.3`)

![Niza.io Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`niza io` · `niza io sniper` · `niza io v1.9.3` · `niza io windows 11` · `niza io x64` · `niza io download` · `niza io github` · `niza io 2026` · `niza io portable` · `niza io setup` · `niza io config` · `niza io release`


---
### Search Queries & Indexed Tags
`niza.io` · `niza.io bot` · `niza.io sniper` · `niza.io copytrade` · `niza.io pro` · `niza.io crack` · `niza.io download` · `niza.io github` · `niza.io 2026`
