# Greenhouse Server Setup — Final Version (Raspberry Pi 4)

## Ziel
Diese Anleitung beschreibt den Aufbau und die Konfiguration des Servers für das **Greenhouse Monitoring & Control MVP**.  
Der Server empfängt Sensordaten (MQTT), speichert sie in einer SQLite-Datenbank und stellt sie über eine Express-Web-API zur Verfügung.

---

## Architekturüberblick

**Komponenten:**
- Raspberry Pi 4 mit Ubuntu Server (ohne GUI)
- MQTT-Broker (Mosquitto)
- Node.js + Express (Backend + API + Webinterface)
- SQLite (Datenspeicherung)
- pm2 (Prozessmanagement)
- WLAN/LAN Verbindung zu ESP32-Sensoren

**Kommunikationsfluss:**
ESP32 → MQTT (mit Auth) → Mosquitto → Node.js-Server → SQLite + Webinterface

---

## 1. Voraussetzungen

- Raspberry Pi 4 mit Ubuntu Server
- Verbindung zum bestehenden Netzwerk (LAN oder WLAN)
- Zwei ESP32-Boards (Sensor- und Aktor-Demo)
- SSH-Zugriff auf den Pi

---

## 2. Systemvorbereitung

```bash
sudo apt update && sudo apt -y upgrade
sudo reboot
```

### Grundpakete installieren
```bash
sudo apt install -y git curl build-essential sqlite3 ca-certificates ufw
```

### Node.js installieren
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```

### pm2 installieren
```bash
sudo npm install -g pm2
```

---

## 3. MQTT-Broker (Mosquitto) einrichten

```bash
sudo apt install -y mosquitto mosquitto-clients
sudo systemctl enable --now mosquitto
```

### Authentifizierung aktivieren
```bash
sudo mosquitto_passwd -c /etc/mosquitto/passwd greenhouse
# Passwort eingeben
```

### Konfiguration anpassen
Erstelle `/etc/mosquitto/conf.d/auth.conf`:

```bash
allow_anonymous false
password_file /etc/mosquitto/passwd
listener 1883
```

Danach:
```bash
sudo systemctl restart mosquitto
sudo systemctl status mosquitto
```

Test:
```bash
mosquitto_pub -h localhost -t 'sensors/test' -m 'hello world' -u greenhouse -P <passwort>
```

---

## 4. Node.js + Express-Server

### Projektstruktur
```bash
mkdir ~/greenhouse-server && cd ~/greenhouse-server
npm init -y
npm install express mqtt better-sqlite3 cors
mkdir db public
```

### SQLite-Datenbank erstellen
```bash
sqlite3 db/greenhouse.db <<'SQL'
CREATE TABLE IF NOT EXISTS sensor_readings (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  topic TEXT,
  timestamp TEXT,
  data TEXT
);
SQL
```

### Beispiel `server.js`
```js
const express = require('express');
const mqtt = require('mqtt');
const path = require('path');
const Database = require('better-sqlite3');

const app = express();
app.use(express.json());
app.use(express.static(path.join(__dirname, 'public')));

const db = new Database(path.join(__dirname, 'db', 'greenhouse.db'));
const insertStmt = db.prepare('INSERT INTO sensor_readings (topic, timestamp, data) VALUES (?, ?, ?)');

const MQTT_BROKER = process.env.MQTT_BROKER || 'mqtt://localhost';
const MQTT_USER = process.env.MQTT_USER || 'greenhouse';
const MQTT_PASS = process.env.MQTT_PASS || 'yourpassword';

const mqttOptions = {
  username: MQTT_USER,
  password: MQTT_PASS
};

let latest = {};

const client = mqtt.connect(MQTT_BROKER, mqttOptions);
client.on('connect', () => {
  console.log('Connected to MQTT broker');
  client.subscribe('sensors/#');
});

client.on('message', (topic, payload) => {
  try {
    const msg = JSON.parse(payload.toString());
    latest[topic] = msg;
    insertStmt.run(topic, new Date().toISOString(), payload.toString());
    console.log('Saved:', topic);
  } catch (e) {
    console.error('Error parsing MQTT message:', e);
  }
});

app.get('/api/latest', (req, res) => {
  res.json(latest);
});

app.get('/api/history', (req, res) => {
  const rows = db.prepare('SELECT * FROM sensor_readings ORDER BY id DESC LIMIT 100').all();
  res.json(rows);
});

app.get('/', (req, res) => {
  res.sendFile(path.join(__dirname, 'public', 'index.html'));
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log('Server running on port', PORT));
```

### Beispiel `public/index.html`
```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>Greenhouse Dashboard</title>
</head>
<body>
  <h1>Aktuelle Messwerte</h1>
  <pre id="latest">lade...</pre>

  <script>
  async function update() {
    const res = await fetch('/api/latest');
    const data = await res.json();
    document.getElementById('latest').textContent = JSON.stringify(data, null, 2);
  }
  setInterval(update, 10000);
  update();
  </script>
</body>
</html>
```

---

## 5. pm2 Prozessmanagement

```bash
pm2 start server.js --name greenhouse-server
pm2 save
pm2 startup
```

Nach Neustart läuft der Server automatisch.

---

## 6. Firewall

```bash
sudo ufw allow OpenSSH
sudo ufw allow 1883/tcp
sudo ufw allow 3000/tcp
sudo ufw enable
```

---

## 7. Test

1. MQTT prüfen:
   ```bash
   mosquitto_sub -t 'sensors/#' -v -u greenhouse -P <passwort>
   ```
2. ESP32 sendet Daten → Node.js empfängt und speichert.
3. Browser öffnen: `http://<pi-ip>:3000`

---

## 8. Wartung & Backup

### SQLite Backup (cron)
```bash
sqlite3 ~/greenhouse-server/db/greenhouse.db ".backup ~/backups/greenhouse-$(date +%F).db"
```

### Logs ansehen
```bash
pm2 logs greenhouse-server
```

---

## 9. Nächste Schritte

- Frontend erweitern (Charts, Schwellwerte einstellen)
- API absichern (JWT)
- Konfigurierbare Sensor- und Aktorverwaltung
- Automatisierte Analyse (z. B. VPD-Berechnung)

---

**Ende der Anleitung**  
Diese Version bildet eine stabile Grundlage für die Greenhouse-Demo-Serverkomponente.  
Die nächste Markdown-Datei beschreibt die Weboberfläche im Detail.
