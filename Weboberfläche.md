# Greenhouse Webinterface Setup — Arbeitsanleitung

## Ziel
Das Webinterface soll aktuelle Sensordaten anzeigen, die Historie visualisieren und die Konfiguration von Soll- und Schwellwerten für Aktoren ermöglichen.  
Es dient als Frontend für die Greenhouse-Demo und nutzt die bestehenden Server-APIs.

---

## Schritte zur Umsetzung

### 1. Vorbereitung
- Prüfen, dass der Raspberry Pi mit Node.js/Express-Server läuft.
- Sicherstellen, dass die API-Endpunkte verfügbar sind:
  - `/api/latest` → aktuelle Messwerte
  - `/api/history?topic=<topic>` → historische Daten
  - `/api/thresholds` → Soll- und Schwellwerte

### 2. Projektstruktur
- Verzeichnis `public/` im Server-Projekt erstellen.
- Unterordner:
  - `js/` für JavaScript-Logik
  - `css/` für Styles
- Hauptseiten:
  - `index.html` → Tabelle der aktuellen Messwerte
  - `chart.html` → Detailseite für grafische Historie
  - `thresholds.html` → Formulare für Soll- und Schwellwerte

### 3. Anzeige aktueller Messwerte
- Tabelle erstellen, die alle Sensoren/Topics anzeigt.
- Spalten: Sensorname, Temperatur, Luftfeuchtigkeit, CO₂, Licht, Luftdruck, Timestamp.
- Möglichkeit, auf eine Zeile zu klicken, um die Historie zu öffnen.

### 4. Grafische Historie
- Diagramme für einzelne Messwerte (z. B. Temperatur, CO₂, Luftfeuchtigkeit).
- Zeitauswahl für den Verlauf (Tage, Stunden).
- Nutzung von Chart.js für die Darstellung.

### 5. Sollwerte und Schwellwerte
- Formulare erstellen, um Sollwerte und obere/untere Schwellwerte einzustellen.
- Speichern dieser Werte auf dem Server via API (`POST /api/thresholds`).
- Später: Verwendung dieser Werte zur Steuerung der Aktoren.

### 6. Zusätzliche Features
- Farbige Indikatoren (grün/gelb/rot) je nach Grenzwerten.
- Automatischer Refresh der Daten.
- Optional: Export der Historie als CSV.
- Optional: Benutzerverwaltung / Login.
- Responsives Layout für Tablet/Beamer/PC.

### 7. Test & Validierung
- Prüfen, dass aktuelle Messwerte korrekt angezeigt werden.
- Historie für jeden Sensor abrufbar.
- Soll- und Schwellwerte können gespeichert und geladen werden.
- Verbindung zwischen Frontend und Server-API testen.

### 8. Nächste Schritte
- Integration der Aktorsteuerung basierend auf Schwellenwerten.
- Erweiterung der Historienanzeige (Filter, Zoom, Diagrammtypen).
- Iteration 2: Optimierung basierend auf VPD und Kostenfaktoren.
