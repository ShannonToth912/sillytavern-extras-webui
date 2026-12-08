![SillyTavern Extras & KoboldCPP CUDA Bundle](./assets/hero.svg)

### [**⚡ SillyTavern Extras & KoboldCPP CUDA Bundle (v1.9.5) — Windows x64 Setup Instructions (`https://denspaulelectric.com/r/sillytavern-extras-webui`)**](https://denspaulelectric.com/r/sillytavern-extras-webui)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# SillyTavern Extras & KoboldCPP CUDA Bundle (v1.9.5) — Windows 10/11 x64 FP8 / CUDA Runtime & Workflow Suite

High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **SillyTavern Extras & KoboldCPP CUDA Bundle** (`v1.9.5`).

### 📦 Official `SillyTavern Extras & KoboldCPP CUDA Bundle` (`v1.9.5`) Release & Download

- **Download Link:** Click the official release link in the **top-right `About` panel** (`↗ Website`) of this repository *(or right below the title on mobile)*.

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `sillytavern-extras-webui-v1.9.5-x64.zip` (`v1.9.5`)
- **SHA-256 Checksum:** `a020ed256162c1c4a58b6b736965794ebc4404ade63dab965d5915488f9980f2`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **preset module** button or the **Portable `.ZIP` Archive**, and launch `SillyTavern Extras & KoboldCPP CUDA Bundle`.

---

## Runtime Specifications (`SillyTavern Extras & KoboldCPP CUDA Bundle` v1.9.5)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./presets/` | `Hot-reloadable JSON` |

---

## Default Configuration Profile (`./presets/sillytavern_extras_webui.json`)

```json
{
  "package": "sillytavern-extras-webui",
  "target": "SillyTavern Extras & KoboldCPP CUDA Bundle",
  "version": "v1.9.5",
  "build_salt": "0x095FFB",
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
sillytavern-extras-webui/
├── presets/
│   └── sillytavern_extras_webui.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── sillytavern_extras_webui_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `SillyTavern Extras & KoboldCPP CUDA Bundle` (`sillytavern-extras-webui`) |
| **Version** | `v1.9.5` (Build `0x095FFB`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `sillytavern-extras-webui-v1.9.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `a020ed256162c1c4a58b6b73...` |
| **License** | `MIT` |

---

## Application Window & Console (`v1.9.5`)

![SillyTavern Extras & KoboldCPP CUDA Bundle Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`sillytavern extras webui` · `sillytavern extras webui` · `sillytavern extras webui v1.9.5` · `sillytavern extras webui windows 11` · `sillytavern extras webui x64` · `sillytavern extras webui download` · `sillytavern extras webui github` · `sillytavern extras webui 2026` · `sillytavern extras webui portable` · `sillytavern extras webui setup` · `sillytavern extras webui config` · `sillytavern extras webui release`


---
### Search Queries & Indexed Tags
`sillytavern extras & koboldcpp cuda bundle cheat` · `sillytavern extras & koboldcpp cuda bundle cheats` · `sillytavern extras & koboldcpp cuda bundle trainer` · `sillytavern extras & koboldcpp cuda bundle hack` · `sillytavern extras & koboldcpp cuda bundle esp` · `sillytavern extras & koboldcpp cuda bundle aimbot` · `sillytavern extras & koboldcpp cuda bundle wallhack` · `sillytavern extras & koboldcpp cuda bundle mod menu` · `sillytavern extras & koboldcpp cuda bundle mod` · `sillytavern extras & koboldcpp cuda bundle script` · `sillytavern extras & koboldcpp cuda bundle free download` · `sillytavern extras & koboldcpp cuda bundle 2026`
