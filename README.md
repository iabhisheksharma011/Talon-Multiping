# ⬡ TALON MULTIPING — NETWORK MONITOR

A professional-grade, military-aesthetic network monitoring application.
Real-time ping monitoring, live graphs, bandwidth testing, historical analytics, and export.

---

## 🚀 QUICK START

### 1. Install dependencies

```bash
pip install -r requirements.txt
```
### for oflline dependices installation use 

pip install --no-index --find-links=./packages -r requirements.txt

### 2. Run the app

```bash
python app.py
```

### 3. Open browser

```
http://localhost:5000
```

> **Windows Note:** Run as Administrator for proper ICMP ping access.
> **Linux/macOS Note:** May need `sudo` for raw socket pings.

---

## 📁 PROJECT STRUCTURE

```
multiping/
├── app.py                  # Flask main app + SocketIO
├── requirements.txt
├── multiping.db            # SQLite database (auto-created)
├── modules/
│   ├── database.py         # All DB operations
│   ├── pinger.py           # Multi-threaded ping engine
│   ├── bandwidth.py        # Bandwidth test module
│   └── exporter.py         # CSV / Excel / PDF export
└── static/
    └── index.html          # Single-page frontend (military UI)
```

---

## 🎯 FEATURES

### Dashboard
- Live status of all monitored IPs
- Real-time latency graph (Chart.js)
- Per-host mini graphs
- Color-coded status: 🟢 Green <50ms | 🟡 Yellow <150ms | 🔴 Red >150ms | ⚫ Down
- Alert banner on host downtime

### Analytics Page
- Historical latency trends
- Uptime %, packet loss stats
- Filter by host and time range (1h to 30d)
- Detailed ping log table

### Bandwidth Page
- TCP bandwidth test against any host:port
- Download / Upload / Jitter metrics
- Historical bandwidth results
- Bar chart of past tests

### Reports Page
- Export as CSV, Excel (.xlsx), or PDF
- Multi-sheet Excel with per-host tabs
- Per-host stats: min/avg/max latency, uptime %, total pings

### Settings Page
- Ping interval (1–60s)
- Timeout per ping
- Data retention (days)
- Graph data points

---

## ⌨️ KEYBOARD SHORTCUTS

| Key | Action |
|-----|--------|
| `1` | Dashboard |
| `2` | Analytics |
| `3` | Bandwidth |
| `4` | Reports |
| `5` | Settings |
| `Enter` | Add target (when host field focused) |

---

## 🛠 CONFIGURATION

All settings are stored in SQLite and editable via the Settings page.
Default targets: `8.8.8.8` (Google DNS), `1.1.1.1` (Cloudflare), `8.8.4.4`

To pre-seed your own targets, edit `app.py` → `defaults` list.

---

## 📦 TECH STACK

| Layer | Technology |
|-------|-----------|
| Backend | Python + Flask |
| Real-time | Flask-SocketIO (WebSocket) |
| Database | SQLite3 |
| Ping engine | subprocess (system ping) |
| Frontend | Vanilla JS + Chart.js |
| Fonts | Orbitron + Share Tech Mono + Rajdhani |
| Export | openpyxl (Excel) + reportlab (PDF) |

---

## 🔧 EXTENDING

**Add PostgreSQL:** Replace `sqlite3` in `modules/database.py` with `psycopg2`.

**Add iperf3 bandwidth:** In `modules/bandwidth.py`, replace TCP socket test with `subprocess.run(['iperf3', '-c', host, '-J'])`.

**Add email alerts:** In `modules/pinger.py`, add SMTP call in `_ping_worker` when status changes to 'down'.

**50–100 IP scale:** Each IP runs in its own daemon thread. Tested up to 100 targets.

---

*TALON MULTIPING v2.5 — Built for network operators.*
