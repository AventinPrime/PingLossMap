# PingLossMap 📡

**Real-time TCP network quality heatmap with GPS tracking**

PingLossMap is an Android app for network administrators and engineers who need to visualize network performance across physical locations. Walk around a building, campus, or city — and see exactly where your network drops, lags, or excels.

---

## Features

- 🗺️ **Live GPS Heatmap** — every measurement is tagged with your exact GPS coordinates and plotted on an interactive OpenStreetMap
- 📶 **TCP Ping & Packet Loss** — measures real TCP latency and packet loss to any IP address or domain
- 📍 **Real-time Location Marker** — bright blue position indicator so you always know where you are on the map
- 💾 **Export to CSV & GeoJSON** — save your sessions and open them in QGIS, Excel, or any GIS tool
- 📂 **Load & Compare Sessions** — overlay multiple measurement sessions on the same map
- 🔒 **Map Lock Mode** — keep the map centered on your position while you move
- 📊 **Statistics Panel** — min/max/avg ping, packet loss %, jitter, and stability score

---

## FREE vs PRO

| Feature | FREE | PRO |
|---|---|---|
| Measurement points | 100 | 500 |
| Files to load at once | 2 | 5 |
| Jitter & stability stats | ❌ | ✅ |
| One-time price | Free | $2.99 |

---

## How It Works

1. Enter a target IP address or domain (e.g. `8.8.8.8`)
2. Tap **START** — the app begins sending TCP probes while tracking your GPS position
3. Each measurement appears as a colored dot on the map:
   - 🟢 Green — excellent (< 100ms)
   - 🟡 Yellow — good (100–300ms)
   - 🟠 Orange — degraded (300–700ms)
   - 🔴 Red — timeout / packet loss
4. Tap **SAVE** to export your session as CSV and GeoJSON

---

## Use Cases

- Wi-Fi coverage audits in offices and warehouses
- Cellular signal quality mapping
- Campus network troubleshooting
- ISP performance verification
- Field network diagnostics

---

## Tech Stack

- Kotlin, Android SDK 35
- OSMDroid for map rendering
- Google Play Billing 7.0.0
- FusedLocationProvider for GPS/WiFi/cellular positioning

---

## Download

> 🔗 [*Google Play link*](https://play.google.com/store/apps/details?id=com.nurgozhin.pinglossmap&pcampaignid=web_share)

---

## Privacy

PingLossMap does not collect or transmit any personal data. Location data stays on your device. [Privacy Policy](https://aventinprime.github.io/PingLossMap/Privacy_Policy_PLM.html)

---

## Author

**Nurgozhin** — [github.com/aventinprime](https://github.com/aventinprime)
