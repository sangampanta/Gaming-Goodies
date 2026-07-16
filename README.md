# 🎮 Gaming Goodies

> Helpful files for a smoother gaming experience — focused on flight simulation and beyond.

This repository is a collection of configuration files, flight plans, and other gaming utilities contributed and curated by the community. The primary focus is **Microsoft Flight Simulator 2024 (MSFS2024)**, but contributions for any simulation or gaming title are welcome.

---

## 📁 Repository Structure

```
Gaming-Goodies/
├── MSFS2024/
│   ├── Flight Controllers/
│   │   └── WingFlex-DAP500.xml              # Fully mapped WingFlex DAP500 autopilot panel config
│   └── Flight Plans/
│       ├── TIA TO INDIRA GANDHI INT.PLN     # Kathmandu → Delhi international route
│       ├── Nepal-Domestic/                  # 🇳🇵 Nepal domestic IFR, VFR & bush trip routes
│       │   ├── Bushtrip-Impossible East Nepal.pln
│       │   ├── Bushtrip-Impossible FarWest Nepal.pln
│       │   ├── Bushtrip-Impossible West Nepal.pln
│       │   ├── BushTrip-IFR Nepalgunj (VNNG)-4Stops-Surkhet-Nepalgunj (VNNG).pln
│       │   ├── BushTrip-IFR Nepalgunj (VNNG)-5Stops-Dolpa-Nepalgunj (VNNG).pln
│       │   ├── BushTrip-IFR Rajbiraj (VNRB) to Syangboche (VNSB).pln
│       │   ├── IFR Bhairahawa (VNBW) to Tribhuvan Intl (VNKT).pln
│       │   ├── IFR Bharatpur (VNBP) to Tribhuvan Intl (VNKT).pln
│       │   ├── IFR Biratnagar (VNVT) to Tribhuvan Intl (VNKT).pln
│       │   ├── IFR Dhangadhi (VNDH) to Nepalgunj (VNNG).pln
│       │   ├── IFR Dolpa (VNDP) to Nepalgunj (VNNG).pln
│       │   ├── IFR Gautam Buddha (VNBW) to Tribhuvan Intl (VNKT).pln
│       │   ├── IFR Gautam Buddha Intl (VNBW) to Pokhara Intl (VNPR).pln
│       │   ├── IFR Jomsom (VNJS) to Pokhara (VNPK).pln
│       │   ├── IFR Jumla (VNJL) to Nepalgunj (VNNG).pln
│       │   ├── IFR Nepalgunj (VNNG) to Dhangadhi (VNDH).pln
│       │   ├── IFR Nepalgunj (VNNG) to Dolpa (VNDP).pln
│       │   ├── IFR Nepalgunj (VNNG) to Jumla (VNJL).pln
│       │   ├── IFR Nepalgunj (VNNG) to Simikot (VNST).pln
│       │   ├── IFR Nepalgunj (VNNG) to Surkhet (VNSK).pln
│       │   ├── IFR Nepalgunj (VNNG) to Tribhuvan Intl (VNKT).pln
│       │   ├── IFR Pokhara (VNPK) to Jomsom (VNJS).pln
│       │   ├── IFR Pokhara (VNPK) to Tribhuvan Intl (VNKT).pln
│       │   ├── IFR Pokhara Domestic (VNPK) to Tribhuvan International Airport (VNKT).pln
│       │   ├── IFR Pokhara Intl (VNPR) to Gautam Buddha Intl (VNBW).pln
│       │   ├── IFR Pokhara Intl (VNPR) to Jomsom Airport (VNJS).pln
│       │   ├── IFR Pokhara Intl (VNPR) to Tribhuvan International Airport (VNKT).pln
│       │   ├── IFR Porto (LPPR) to Lisbon (LPPT).pln
│       │   ├── IFR Simara (VNSI) to Tribhuvan Intl (VNKT).pln
│       │   ├── IFR Simikot (VNST) to Nepalgunj (VNNG).pln
│       │   ├── IFR Simikot (VNST)-2Stops-Nepalgunj (VNNG).pln
│       │   ├── IFR Surkhet (VNSK) to Nepalgunj (VNNG).pln
│       │   ├── IFR Tribhuvan International Airport (VNKT) to Pokhara Intl (VNPR).pln
│       │   ├── IFR Tribhuvan Intl (VNKT) to Bhairahawa (VNBW).pln
│       │   ├── IFR Tribhuvan Intl (VNKT) to Bharatpur (VNBP).pln
│       │   ├── IFR Tribhuvan Intl (VNKT) to Biratnagar (VNVT).pln
│       │   ├── IFR Tribhuvan Intl (VNKT) to Gautam Buddha (VNBW).pln
│       │   ├── IFR Tribhuvan Intl (VNKT) to Nepalgunj (VNNG).pln
│       │   ├── IFR Tribhuvan Intl (VNKT) to Pokhara (VNPK).pln
│       │   ├── IFR Tribhuvan Intl (VNKT) to Rumjatar (VNRT).pln
│       │   ├── IFR Tribhuvan Intl (VNKT) to Simara (VNSI).pln
│       │   ├── IFR Tribhuvan Intl (VNKT) to Tumlingtar (VNTR).pln
│       │   ├── IFR Tumlingtar (VNTR) to Tribhuvan Intl (VNKT).pln
│       │   └── VFR Jomsom Airport (VNJS) to Pokhara Intl (VNPR).pln
│       └── Portugal-Domestic/               # 🇵🇹 Portugal domestic IFR routes
│           └── IFR Lisbon (LPPT) to Porto (LPPR).pln
└── README.md
```

---

## 🕹️ WingFlex DAP500 — Autopilot Panel Configuration

The **WingFlex DAP500** is a hardware autopilot panel for flight simulators. This repo includes a **fully mapped XML configuration file** that binds every button, knob, and axis on the DAP500 to the corresponding MSFS2024 controls.

### How to Use

1. Download `MSFS2024/Flight Controllers/WingFlex-DAP500.xml`.
2. Open **MSFS2024** and go to **Options → Controls**.
3. Select the **WingFlex DAP500** device from the controller list.
4. Click the **Preset Manager** (or load profile) option.
5. Import the downloaded `.xml` file.
6. All mappings will be applied automatically — no manual binding needed.

### Mapped Controls Include

- ADF radio controls (frequency, swap, volume)
- Autopilot master and modes (heading, altitude, vertical speed, approach, NAV, etc.)
- COM and NAV radio tuning
- Transponder settings
- And more — everything the DAP500 panel offers is pre-configured.

---

## ✈️ Flight Plans

All flight plans are created with **[Little Navmap](https://albar965.github.io/littlenavmap.html)** and exported in the standard MSFS `.pln` format. They are ready to load directly into MSFS2024.

### Flight Plan Categories

| Category | Description |
|---|---|
| **IFR** | Instrument Flight Rules routes between airports — ideal for airliner and IFR-capable GA flying. |
| **VFR** | Visual Flight Rules routes for scenic, low-altitude flying. |
| **Bush Trip** | Multi-leg adventurous routes through challenging terrain, perfect for bush flying enthusiasts. |

### Featured Regions

- 🇳🇵 **Nepal** — Extensive coverage of domestic routes connecting Kathmandu (VNKT), Pokhara (VNPR/VNPK), Nepalgunj (VNNG), and remote STOL airstrips like Lukla, Jomsom, Simikot, Dolpa, and Syangboche. Includes challenging Himalayan bush trips.
- 🇵🇹 **Portugal** — Lisbon (LPPT) ↔ Porto (LPPR) routes.
- 🇮🇳 **India** — Kathmandu (VNKT) to Indira Gandhi International (VIDP).

### How to Use Flight Plans

1. Copy the desired `.pln` file to your MSFS2024 flight plan folder:
   ```
   %LOCALAPPDATA%\Packages\Microsoft.Limitless_8wekyb3d8bbwe\LocalState\MISSIONS\Custom\CustomFlightPlans
   ```
2. In MSFS2024, go to **Free Flight → Load/Save** and select the flight plan.
3. Alternatively, load it from the World Map screen by clicking **"Load"** in the flight plan section.

---

## 🤝 Contributing

Contributions are what make the open-source community amazing. Any contributions you make are **greatly appreciated**!

### Ways to Contribute

- **Add new flight plans** — Share your favorite routes created with Little Navmap.
- **Improve existing flight plans** — Fix waypoints, add realistic procedures, or enhance routes.
- **Add controller configs** — Submit XML profiles for other flight sim hardware (Honeycomb, Logitech, Thrustmaster, etc.).
- **Add other gaming goodies** — Configs, scripts, or tools for any simulation or game.

### How to Contribute

1. **Fork** this repository.
2. **Create a branch** for your contribution (`git checkout -b feature/my-awesome-flight-plan`).
3. Place your files in the appropriate folder:
   - Flight plans → `MSFS2024/Flight Plans/`
   - Controller configs → `MSFS2024/Flight Controllers/`
   - Other games → create a new top-level folder (e.g., `DCS/`, `X-Plane/`, `ETS2/`)
4. **Commit** your changes (`git commit -m 'Add new IFR route: VNKT to VNLK'`).
5. **Push** to your branch (`git push origin feature/my-awesome-flight-plan`).
6. Open a **Pull Request**.

### File Naming Conventions

- Flight plans: `[Type] [Origin] to [Destination].pln` (e.g., `IFR Tribhuvan Intl (VNKT) to Pokhara (VNPK).pln`)
- Controller configs: `[Brand]-[Model].xml` (e.g., `WingFlex-DAP500.xml`)

---

## 📋 Requirements

- **Microsoft Flight Simulator 2024** (for flight plans and controller configs)
- **[Little Navmap](https://albar965.github.io/littlenavmap.html)** (to create or edit flight plans)

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE). Feel free to use, modify, and distribute as you see fit.

---

## ⭐ Support

If you find this repository helpful, please consider giving it a **star** ⭐ on GitHub — it helps others discover these resources!

---

*Happy flying! ✈️*
