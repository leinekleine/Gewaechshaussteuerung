# Gewächshaus-Demo / Wetterstation (MVP)

## 1. Ziel des Systems
Dieses System ist eine einfache Demonstrationsplattform für eine Gewächshaus- oder Wetterstationssteuerung.  
In der minimalen Ausbaustufe (**MVP**) werden Umweltdaten (Temperatur, Luftfeuchtigkeit, Luftdruck, Licht und CO₂) von einem ESP32 erfasst und per MQTT an einen Raspberry Pi übertragen.  
Ein Node.js-Webserver zeigt die aktuellen Messwerte über eine einfache Weboberfläche an.

Das System dient als Grundlage für spätere Erweiterungen (z. B. Aktorsteuerung, VPD-Optimierung, Pflanzenprofile usw.).

---

## 2. Systemübersicht

### Komponenten
| Komponente | Beschreibung |
|-------------|---------------|
| **ESP32 (Sensor-Node)** | Liest Sensorwerte (Temp., RH, Druck, Licht, CO₂) aus und sendet sie alle 10 s per MQTT an den Broker. |
| **Raspberry Pi 4** | Hostsystem für MQTT-Broker (Mosquitto) und Node.js-Webserver. Speichert und zeigt Daten an. |
| **Weboberfläche** | Anzeige der aktuellen Messwerte (Temperatur, Luftfeuchtigkeit usw.) im Browser. |

### Datenfluss
```
Sensor-ESP32  →  MQTT-Broker  →  Node.js Backend  →  Web-Frontend
```

1. Der ESP32 misst periodisch (alle 10 Sekunden) die Umgebungsdaten.  
2. Die Daten werden als JSON an den MQTT-Broker gesendet.  
3. Das Node.js-Backend empfängt die Daten, speichert sie optional in SQLite und stellt sie per REST-API oder WebSocket bereit.  
4. Das Web-Frontend ruft die aktuellen Werte ab und zeigt sie in einer einfachen Tabelle oder Live-Ansicht an.

---

## 3. Kommunikation & Datenstruktur

### MQTT-Setup
- **Broker:** Mosquitto auf dem Raspberry Pi  
- **Port:** 1883 (Standard)
- **Topic-Struktur:**  
  ```
  sensors/greenhouse1/sensor1/state
  ```
- **Nachrichtenformat (JSON):**
  ```json
  {
    "node_id": "sensor1",
    "ts": "2025-11-03T12:34:56Z",
    "temperature_c": 24.3,
    "humidity_percent": 58.4,
    "pressure_hpa": 1013.2,
    "light_lux": 12000,
    "co2_ppm": 420
  }
  ```

---

## 4. Systemarchitektur

```text
 ┌──────────────────────────┐
 │        ESP32             │
 │ ─ Sensors (Temp, RH, etc)│
 │ ─ JSON via MQTT (10 s)   │
 └────────────┬─────────────┘
              │
              ▼
 ┌──────────────────────────┐
 │  Raspberry Pi 4          │
 │ ─ Mosquitto (MQTT Broker)│
 │ ─ Node.js + Express API  │
 │ ─ Web-UI (HTML/JS)       │
 │ ─ SQLite (optional)      │
 └────────────┬─────────────┘
              │
              ▼
        Web-Browser (Client)
```

---

## 5. Backend (Node.js + Express)

### Aufgaben:
1. Verbindung zum MQTT-Broker (via `mqtt.js`)  
2. Subscriben auf Sensor-Topics (`sensors/#`)  
3. Aktuelle Messwerte speichern (in-memory oder SQLite)  
4. Bereitstellen einer REST-API:
   - `GET /api/latest` → liefert den letzten Datensatz als JSON  
5. Statisches Webfrontend ausliefern (`/public/index.html`)  

Beispiel für REST-Antwort:
```json
{
  "temperature_c": 24.3,
  "humidity_percent": 58.4,
  "pressure_hpa": 1013.2,
  "light_lux": 12000,
  "co2_ppm": 420,
  "ts": "2025-11-03T12:34:56Z"
}
```

---

## 6. Frontend (Webseite)

### Funktionen
- Anzeige der aktuellen Sensordaten (Live oder mit Aktualisierung alle 10 s)
- Optional: einfache Verlaufsanzeige (später erweiterbar)

### Einfacher Ablauf
- Bei Seitenaufruf → `fetch('/api/latest')`
- Werte werden als Tabelle oder Text dargestellt
- Automatische Aktualisierung mit `setInterval(...)`

---

## 7. Sensor-ESP32 (Firmware-Skizze)

### Hauptfunktionen
1. Sensordaten erfassen (z. B. BME280 + MH-Z19B)
2. MQTT-Verbindung aufbauen
3. Alle 10 Sekunden JSON-Daten veröffentlichen

---

## 8. Erweiterungsmöglichkeiten
Nach erfolgreichem MVP können folgende Features hinzugefügt werden:
- Historische Datenspeicherung (SQLite)
- Diagramm-Visualisierung im Web-Frontend
- Schwellenwerte und Aktorsteuerung
- Pflanzenprofile mit Sollwerten
- Automatische VPD-Regelung

---

## 9. Voraussetzungen & Installation (Kurz)
1. **Auf Raspberry Pi:**
   ```bash
   sudo apt install mosquitto
   git clone https://github.com/<repo>
   cd greenhouse-demo
   npm install
   npm start
   ```
2. **ESP32 konfigurieren:** WLAN + MQTT-Broker-IP + Topic + Sensorpins.
3. **Browser öffnen:**  
   http://<raspberry-ip>:3000 → Live-Daten ansehen.

---

## 10. Status
 MVP-Ziel: Sensorwerte → MQTT → Node-Server → Webanzeige  
 Nächste Stufe (optional): Speicherung + Graphen + Aktorsteuerung

---

© 2025 – Gewächshaus Demo / IoT-Projekt (ESP32 + Raspberry Pi + Node.js)
