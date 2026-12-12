<div align="center">

# ⚡ EnergyPulse

### Real-time campus energy monitoring on Firebase

**Live dashboards, alerts and carbon tracking for campus buildings, fed by a Python IoT telemetry simulator.**

[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore%20%7C%20Hosting-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Apache ECharts](https://img.shields.io/badge/Apache%20ECharts-5.5-AA344D?logo=apacheecharts&logoColor=white)](https://echarts.apache.org/)

</div>

<!-- Tip: add a dashboard screenshot here, e.g. ![Dashboard](docs/dashboard.png) -->

## The problem

Most campuses have no real-time view of their electricity use. Facilities teams can't see which building is drawing the most power, when the peaks happen, or what that means in CO₂, so waste goes unnoticed until the bill arrives.

## What EnergyPulse does

- **Collects** readings from smart meters across campus buildings (simulated here by a Python IoT service)
- **Streams** them into Cloud Firestore; device status and alerts reach every open dashboard instantly via real-time listeners
- **Visualises** load, cost, device mix and carbon footprint with interactive charts
- **Alerts** admins when a device spikes or goes offline

## Features

| Area | Highlights |
|---|---|
| 🔐 Auth | Email/password and Google sign-in (Firebase Auth); per-user data isolation enforced by Firestore Security Rules |
| 📊 Live monitoring | Real-time power chart, KPI cards, device breakdown donut (HVAC / IT / Lighting) |
| 🟩 Patterns | 24 h × 7-day usage heatmap, this-week-vs-last-week comparison, 12-month history |
| 💰 Cost & carbon | 30-day cost trend; CO₂ gauge with tree/car equivalents |
| 🔧 Devices | Add, edit and remove meters, synced to Firestore |
| 🔔 Alerts | Overcurrent and anomaly-spike alerts written by the telemetry service, shown live via Firestore listeners |
| 💡 Tips & export | Usage-based energy-saving suggestions; CSV export |
| 🎨 UX | Dark/light theme, responsive layout, animated landing page |

## Architecture

```mermaid
flowchart TB
    U[Campus admin<br/>browser] -->|HTTPS| H[Firebase Hosting<br/>index · login · dashboard]
    H --> A[Firebase Auth<br/>Email + Google]
    H <-->|onSnapshot: devices & alerts| F[(Cloud Firestore<br/>users · devices · readings · alerts)]
    R[Firestore Security Rules<br/>owner-only access] --- F
    S[Python IoT simulator<br/>firebase-admin SDK] -->|readings every 5 s<br/>+ anomaly alerts| F
```

**Cloud concepts demonstrated:** PaaS / serverless backend, managed NoSQL with real-time sync, identity & access control via security rules, CDN-hosted static frontend, IoT-to-cloud data ingestion.

## IoT simulator

`simulator/sensor_simulator.py` models **15 meters across 5 buildings** (Science Block, Admin Block, Library, Hostel, Sports Complex) with:

- time-of-day and weekday demand curves (busier 8 AM–6 PM on weekdays)
- a 2 % chance per reading of a power-spike anomaly, which also writes an alert
- graceful shutdown and a `--dry-run` mode that prints readings without touching Firebase

```bash
cd simulator
pip install -r requirements.txt

# Try it without Firebase
python sensor_simulator.py --dry-run

# Real run: create devices first, then stream readings for your user
python sensor_simulator.py --key serviceAccountKey.json --setup --user_id <your-firebase-uid>
```

| Flag | Default | Purpose |
|---|---|---|
| `--key` | `serviceAccountKey.json` | Firebase service-account key (Console → Project Settings → Service Accounts) |
| `--interval` | `5` | Seconds between readings |
| `--devices` | `15` | Number of simulated meters |
| `--setup` | off | Create the device documents in Firestore before streaming |
| `--user_id` | `demo-user` | Owner UID written on readings/alerts. Must match your signed-in user, or the security rules will hide the data |
| `--dry-run` | off | Console only, no Firebase connection |

> Never commit `serviceAccountKey.json`; it's already in `.gitignore`.

> **Note:** device cards and alerts are live from Firestore. The chart panels currently render generated demo series; wiring them to the `readings` collection is next on the roadmap.

## Getting started

**Prerequisites:** a Firebase project (free Spark plan), Python 3, and Node.js for the Firebase CLI.

1. **Clone**
   ```bash
   git clone https://github.com/aviral2429/energypulse.git
   cd energypulse
   ```
2. **Create a Firebase project** at [console.firebase.google.com](https://console.firebase.google.com): enable Authentication (Email/Password + Google), create a Firestore database, and register a web app.
3. **Configure:** paste your web app config into `js/firebase-config.js`.
4. **Deploy security rules:** `firebase deploy --only firestore:rules`
5. **Run locally:**
   ```bash
   python -m http.server 3000
   ```
   Open <http://localhost:3000>, sign up, then start the simulator with your user's UID.

### Deploy

```bash
npm install -g firebase-tools
firebase login
firebase use --add      # select your project
firebase deploy
```

## Project structure

```
energypulse/
├── index.html · login.html · dashboard.html
├── css/        variables · base · landing · auth · dashboard
├── js/
│   ├── firebase-config.js   # Firebase init
│   ├── auth.js              # Sign-up / sign-in / Google OAuth
│   ├── dashboard.js         # Controller, auth guard, navigation, alerts listener
│   ├── charts.js            # ECharts instances
│   ├── devices.js           # Device CRUD
│   ├── alerts.js · analytics.js · theme.js · utils.js · landing.js
├── simulator/
│   ├── sensor_simulator.py  # IoT telemetry generator
│   └── requirements.txt
├── firestore.rules          # Owner-only access rules
├── firebase.json · .firebaserc
└── EnergyPulse_Project_Report.docx
```

## Tech stack

**Frontend:** HTML5, CSS3, vanilla JavaScript, Apache ECharts
**Backend (PaaS):** Firebase Authentication, Cloud Firestore, Firebase Hosting
**Data ingestion:** Python 3, firebase-admin SDK

## Roadmap

- [ ] Drive all charts from the `readings` collection (aggregated per hour/day)
- [ ] Offline detection when a meter stops reporting
- [ ] Cloud Function for threshold alerts and email notifications
- [ ] Add screenshots and a recorded demo

## Author

**Aviral Pandey** — B.Tech CSE (Cloud Computing), SRM IST · AWS Certified Cloud Practitioner
[LinkedIn](https://www.linkedin.com/in/aviral-pandey-b9b846177/) · [GitHub](https://github.com/aviral2429)

Built for the Cloud Computing course at SRM IST. Full write-up in [`EnergyPulse_Project_Report.docx`](./EnergyPulse_Project_Report.docx).

## License

MIT — see [LICENSE](LICENSE).
