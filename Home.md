Welcome to the Cyber-Tactical-Defence-Console wiki!

# 🛡️ Cyber Tactical Defence Console (CTIE) - Official Documentation

Welcome to the official documentation for the **Cyber Tactical Defence Console (v2.0)**. This system is a real-time Command & Control (C2) Terminal User Interface (TUI) designed for threat intelligence analysts and SOC teams.

---

## 📐 System Architecture

The console operates on a 6-pane grid layout designed with Python's `Textual` framework:

1. **Pane 1: Global Airspace Recon:** Tracks military transponder telemetry via ADS-B API.
2. **Pane 2: SIGINT & Leaks Stream:** Scrapes live ransomware victims and CISA Known Exploited Vulnerabilities.
3. **Pane 3: India Regional Intel:** Filters and displays threat data specific to the Indian subcontinent.
4. **Pane 4: CTI & SCADA Recon:** Monitors active C2 Botnet nodes and exposed SCADA infrastructure.
5. **Pane 5: Threat Correlation Matrix:** Cross-analyzes multi-source events to issue priority tactical alerts.
6. **Pane 6: Pakistan Regional Intel:** Dedicated regional monitoring panel for Pakistani telemetry.

---

## ⚡ Interactive Shell Commands (`CTIE-SHELL`)

At the bottom of the console, you can execute interactive CLI commands:

- `help`: Displays all available shell commands.
- `lookup <IP>`: Performs an OSINT reconnaissance check on a target IP address.
- `track <CALLSIGN>`: Filters military flight radar locks for specific callsigns.
- `report`: Automatically compiles active event memory and exports a structured Markdown Intelligence Briefing (`threat_briefing_report.md`).
- `clear`: Clears the shell log display.

---

## 🔑 Configuration & APIs

Update your API credentials inside `config.py`:
- **Telegram API:** `TELEGRAM_API_ID` & `TELEGRAM_API_HASH` (via `my.telegram.org`)
- **Shodan API:** `SHODAN_API_KEY` (via `shodan.io`)
- **ADS-B Endpoint:** `ADSB_API_URL`
