# LEYECO IV — Substation Daily Monitoring System

Progressive Web App (PWA) for daily substation monitoring.

**Leyte IV Electric Cooperative, Inc.**

## Substations
| Code | Name | Feeders |
|------|------|---------|
| SS01 | Baybay Substation | F11, F12, F13 |
| SS02 | Hilongos Substation | F21, F22, F23 |
| SS03 | San Agustin Substation | F31, F32, F33 |
| SS04 | Bato Substation | F41, F42, F43, F44 |
| SS05 | Candadam Substation | F51, F52, F53, F54 |

## Features
- Hourly data entry per shift (Day / Evening / Night)
- Power transformer readings (oil temp, winding temp, OLTC tap, secondary voltage)
- Oil tank levels — Main Tank & OLTC Tank
- PCB SF6 gas pressure monitoring
- Surge arrester counter — Phase A, B & C
- NGCP Revenue Meter readings
- Feeder metering with automatic unbalance detection
- Daily dashboard with demand chart & feeder loading bars
- Feeder tripping, supply tripping & general observation remarks
- Works offline (PWA — installable on Android/iOS)
- Data stored locally on device

## Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages → Source → GitHub Actions**
3. The `deploy.yml` workflow builds and deploys automatically on every push to `main`
4. Access at: `https://<your-username>.github.io/<repo-name>/`

## Local development
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```
