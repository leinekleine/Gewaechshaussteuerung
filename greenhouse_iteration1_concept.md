# Gewächshaus-Demo / Wetterstation – Iteration 1 (Erweiterte Funktionen)

## 1. Ziel der Iteration
Diese Iteration erweitert das MVP-System (Iteration 0) um eine intelligente Steuerlogik und erweiterte Visualisierung.  
Das System kann nun:
- Sensordaten historisch speichern und grafisch darstellen
- Schwellenwerte und Sollwerte definieren
- Aktoren (simuliert oder real) über einen zweiten ESP32 steuern
- Pflanzenprofile und Kostenparameter berücksichtigen
- Einen optimalen **VPD-Wert (Vapor Pressure Deficit)** berechnen und durch Aktorsteuerung anstreben

Ziel ist eine flexible, aber verständliche Demo eines automatisierten Gewächshaussteuerungssystems.

---

## 2. Systemübersicht (Erweiterung)

### Neue / erweiterte Komponenten
| Komponente | Beschreibung |
|-------------|---------------|
| **ESP32 (Aktor-Node)** | Empfängt Steuerbefehle per MQTT und simuliert Aktoren durch LEDs (oder schaltet reale Relais). |
| **Node.js Backend (Server)** | Führt Regelalgorithmus aus: bewertet aktuelle Sensorwerte, Sollbereiche und Kosten, publiziert Steuerbefehle an den Aktor-ESP. |
| **SQLite-Datenbank** | Speichert historische Sensordaten, Aktionslogs, Regeln, Pflanzenprofile und Kostenparameter. |
| **Webinterface (erweitert)** | Anzeige von Sensorverläufen, Aktorstatus, Regelparametern und manueller Override. |
| **MQTT-Broker (Mosquitto)** | Vermittelt alle Daten zwischen Sensor, Server und Aktor. |

---

## 3. Erweiterte Datenflüsse

```text
 ┌────────────────────┐
 │  Sensor-ESP32      │
 │  (Messwerte)        │
 └─────────┬──────────┘
           │ MQTT publish
           ▼
 ┌────────────────────┐
 │   MQTT-Broker       │
 └─────────┬──────────┘
           │
           ▼
 ┌──────────────────────────────────────────┐
 │ Node.js Server (Backend + Logic)         │
 │ ─ empfängt Messwerte                     │
 │ ─ speichert in SQLite                    │
 │ ─ berechnet VPD & Steuerentscheidungen   │
 │ ─ sendet Befehle per MQTT an Aktor-ESP   │
 └─────────┬──────────┬─────────────────────┘
           │          │
     REST / WS   MQTT publish
           │          ▼
           │    ┌──────────────┐
           │    │ Aktor-ESP32  │
           │    │ (Steuerung)  │
           │    └──────────────┘
           │
           ▼
     Webinterface (Liveanzeige, Steuerung)
```

---

## 4. MQTT-Themenstruktur (erweitert)

| Zweck | Topic | Publisher | Beispiel-Payload |
|-------|--------|------------|------------------|
| Sensordaten | `sensors/<site>/<node>/state` | Sensor-ESP | `{ "temperature_c":24.3,"rh":58.4,... }` |
| Aktorsteuerung | `actuators/<site>/<node>/<actuator>/set` | Server | `{ "actuator":"heater","command":"ON" }` |
| Aktorzustand | `actuators/<site>/<node>/<actuator>/state` | Aktor-ESP | `{ "actuator":"heater","state":"ON" }` |
| Systemstatus | `status/<node>/health` | ESPs | `{ "uptime":12345,"rssi":-65 }` |

---

## 5. Datenbankdesign (SQLite)

### Tabellenübersicht
| Tabelle | Beschreibung |
|----------|---------------|
| `sensor_readings` | Historische Messwerte (T, RH, CO₂, Licht, Druck, Timestamp) |
| `actuator_commands` | Alle ausgeführten Steuerbefehle mit Zeit, Begründung, Quelle |
| `actuator_states` | Letzter bekannter Zustand jedes Aktors |
| `rules` | Schwellwerte & Regeldefinitionen |
| `plant_profiles` | VPD-Zielbereiche und Kostenparameter |
| `cost_profiles` | Gewichtung der Aktionskosten (Kühlen, Heizen usw.) |

---

## 6. Steuerungslogik

### 6.1 Berechnung des VPD
1. **Sättigungsdampfdruck (es)**:  
   `es = 0.6108 * exp(17.27 * T / (T + 237.3))`
2. **Tatsächlicher Dampfdruck (ea)**:  
   `ea = es * RH / 100`
3. **VPD [kPa]** = `es - ea`

Zielwertbereiche je Pflanze (Beispiel):  
| Pflanze | Optimaler VPD-Bereich (kPa) |
|----------|------------------------------|
| Tomate | 0.8 – 1.2 |
| Basilikum | 0.6 – 0.9 |
| Chili | 1.0 – 1.5 |

### 6.2 Regelstrategie
- Der Server vergleicht aktuellen VPD mit Zielbereich.  
- Weicht der Wert ab, wird eine passende Aktion mit Kostenbewertung ausgewählt:
  - Heizung: ↑T → ↑VPD  
  - Kühlung: ↓T → ↓VPD  
  - Luftbefeuchtung: ↑RH → ↓VPD  
  - Luftentfeuchtung: ↓RH → ↑VPD  
  - Lüftung: ändert T/RH moderat  
- Aktionen werden nach einer **Kostenfunktion** bewertet:
  ```
  Score = (VPD_improvement * weight_vpd) - (action_cost * cost_factor)
  ```
- Beste Aktion wird ausgeführt (publish auf MQTT).

---

## 7. Aktor-ESP32 (Simulation)

### Funktionsweise
- Abonniert alle Topics unter `actuators/<site>/<node>/+/set`
- Schaltet GPIOs (oder LEDs) entsprechend ON/OFF/PWM
- Meldet Zustand zurück:
  ```json
  { "actuator": "heater", "state": "ON", "ts": "..." }
  ```

### Beispiel-Aktoren
| Aktor | GPIO | Simuliert |
|--------|------|------------|
| Heizung | 2 | Rote LED |
| Kühlung | 4 | Blaue LED |
| Befeuchtung | 5 | Grüne LED |
| Entfeuchtung | 18 | Gelbe LED |
| Lüftung | 19 | Weiße LED |
| CO₂-Zufuhr | 21 | Orange LED |
| Zuleuchtung | 22 | Violette LED |

---

## 8. Webinterface (Erweiterte Version)

### Funktionen
- Liveanzeige aktueller Sensordaten  
- Verlaufsdiagramme (Temperatur, RH, VPD, CO₂, Licht)  
- Aktorstatus-Panel (z. B. farbige Indikatoren)  
- Einstellseite für Schwellwerte & Pflanzenprofile  
- Manuelle Steuerung („Override“)  
- Ereignisprotokoll (wann welcher Aktor aktiv war)

### Technologien
- Frontend: Vanilla JS mit Chart.js für Diagramme  
- Backend: Node + Express + `socket.io` (für Liveupdates)  
- API:
  - `GET /api/history?from=...&to=...`
  - `GET /api/actuators/state`
  - `POST /api/settings/rules`
  - `POST /api/control/manual`

---

## 9. Beispielprozess (Ablaufdiagramm)
```text
[Sensor misst Daten]
      ↓
[MQTT → Server]
      ↓
[Server speichert Daten + berechnet VPD]
      ↓
[VPD außerhalb Zielbereich?]
      ↓
[Ja] ─→ [Aktion wählen (mit Kostenbewertung)]
          ↓
          [MQTT → Aktor]
          ↓
          [Aktor schaltet LED]
          ↓
          [Server aktualisiert Status + Log]
```

---

## 10. Erweiterte Sicherheits- und Stabilitätsfunktionen
- **Watchdog** auf ESP32 (Sensor & Aktor)
- **Heartbeat-Topics** für Monitoring
- **Failsafe:** Bei Verbindungsverlust → alle Aktoren OFF
- **Auth:** MQTT mit Benutzer/Passwort
- **Backup:** SQLite-Autodumps alle 24 h
- **Logging:** Aktionen, Fehler, Kommunikationsstatus

---

## 11. Zukunft & Optionen
- Machine-Learning-basierte Regelung (VPD-Vorhersage)
- Integration mit HomeAssistant über MQTT
- Mehrere Sensor-Nodes (z. B. pro Raum oder Zone)
- PV-/Energiepreisabhängige Steuerung
- Mobile App / Telegram-Alerts

---

## 12. Zusammenfassung
**Iteration 1** erweitert das Grundsystem aus *Iteration 0* um:
- Historische Speicherung  
- Aktorsteuerung über zweiten ESP32  
- VPD-basierte, kostengewichtete Regelung  
- Pflanzenprofile & UI für Konfiguration  
- Logging & Visualisierung  

Damit bildet das System eine modulare, erweiterbare Grundlage für ein reales IoT-Gewächshaussteuerungssystem.

---

© 2025 – Gewächshaus-Demo / IoT-Projekt – Iteration 1 (Erweiterte Funktionen)
