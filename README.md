# Server Monitor

**A lightweight, real-time dashboard for CPU, memory, disk and network usage on any machine running Python.**

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)

## Features

- **Live system stats** – CPU load, memory, disk and network traffic, refreshed every 5 seconds.
- **JSON API** – the same numbers are available at `/api/stats` for scripts or other dashboards.
- **Zero setup** – two dependencies, no database, one command to run.

## Quick start

```bash
git clone https://github.com/37FMurphy/server-monitor.git
cd server-monitor
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python app.py              # http://127.0.0.1:5000
```

Set `PORT` to use a different port, or `FLASK_DEBUG=1` for auto-reload while developing.

## API

`GET /api/stats`

```json
{
  "cpu": 12.5,
  "memory_percent": 48.1,
  "memory_used_gb": 7.7,
  "memory_total_gb": 16.0,
  "disk_percent": 61.3,
  "disk_used_gb": 285.4,
  "disk_total_gb": 465.6,
  "network_sent_mb": 1024.6,
  "network_recv_mb": 4096.2
}
```

## How it works

[Flask](https://flask.palletsprojects.com/) serves a single page and a JSON endpoint. The endpoint reads live metrics with [psutil](https://github.com/giampaolo/psutil), and the page polls it to update the dashboard.

## Author

Built by **Finn Murphy** · [GitHub](https://github.com/37FMurphy)
