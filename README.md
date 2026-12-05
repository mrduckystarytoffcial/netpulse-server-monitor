Here is your updated **`README.md`** with your exact GitHub repository URL (`[https://github.com/mrduckystarytoffcial/netpulse-server-monitor](https://github.com/mrduckystarytoffcial/netpulse-server-monitor)`) already filled in so you can copy and paste it directly:

```markdown
# ⚡ NetPulse — Real-Time Server Telemetry & Discord Watchdog

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20VPS-emerald?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-cyan?style=for-the-badge)

**NetPulse** is a lightweight, zero-bloat infrastructure monitoring agent and live web dashboard engineered for VPS nodes, game servers (Minecraft/Pterodactyl), and cloud instances.

Developed by **Rana Abdullah Javaid**.

---

## ✨ Features
* **Zero-Config Web Dashboard:** Built-in responsive dark-mode UI accessible right from your browser (`http://localhost:8080`).
* **Real-Time Telemetry API:** Exposes live CPU, RAM, Disk, Network I/O, and Uptime metrics as clean JSON at `/api/metrics`.
* **Automated Discord Alerts:** Built-in webhook watchdog notifies your Discord server automatically when CPU or RAM spikes past 90%.
* **Ultra-Low Footprint:** Uses Python's native `http.server` + `psutil`—no heavy web frameworks or external databases required.

---

## 🚀 Quick Start

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/mrduckystarytoffcial/netpulse-server-monitor.git](https://github.com/mrduckystarytoffcial/netpulse-server-monitor.git)
   cd netpulse-server-monitor

```

2. **Install dependencies:**
```bash
pip install -r requirements.txt

```


3. **Run the monitor:**
```bash
python monitor.py

```


4. **Open the Dashboard:**
Visit `http://localhost:8080` in your browser.

---

## 🔔 Enabling Discord Webhook Alerts

Open `monitor.py` and paste your Discord channel webhook URL into line 24:

```python
DISCORD_WEBHOOK_URL = "[https://discord.com/api/webhooks/your-webhook-url](https://discord.com/api/webhooks/your-webhook-url)"

```

---

## 👨‍💻 Author

**Rana Abdullah Javaid** — Full-Stack Web Developer, Cloud Infrastructure Engineer & Bot Developer.

```

Once you commit that to your repository, don't forget to **pin `netpulse-server-monitor`** on your GitHub profile (`[github.com/mrduckystarytoffcial](https://github.com/mrduckystarytoffcial)`) so it appears right at the top when anyone visits your page.

```
