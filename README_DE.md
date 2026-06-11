# VentilHeizung

**Modulares Frostschutz-Heizsystem für Ventile und Rohre auf dem Boot**

> *"Kabelheizungen wickeln war gestern. Heute: Klick, Klett, frostfrei."*

Aufklappbare Heizringe mit Klettband-Fixierung, zentral gesteuert über einen ESP32-Controller mit BoatOS-Integration. Einmal installiert, fertig. Kein jährliches Ab- und Aufbauen.

Teil der **[Logbuch ohne Pose](https://www.amazon.de/s?k=logbuch+ohne+pose)** Serie – Band 6.

---

## 📚 Projekt unterstützen

Dieses Projekt ist 100% Open Source und kostenlos. Die gesamte Entstehungsgeschichte – alle Ideen, Fehler, Umwege und Lösungen – ist in der Buchreihe **"Logbuch ohne Pose"** dokumentiert.

Wer das Projekt nützlich findet und unterstützen möchte: Die Bücher kaufen ist der beste Weg.

> *"Du findest das nützlich? Kauf die Buchreihe. Dann sind wir quitt."* 😄

**[👉 Logbuch ohne Pose auf Amazon](https://www.amazon.de/s?k=logbuch+ohne+pose)**

Bereits erschienen:
- Band 1: Der Motor läuft
- Band 2: Strom ist nie einfach
- Band 3: Sensoren & Monitoring
- Band 4: BoatOS – Das Fundament
- Band 5: BoatOS – Das System
- Band 6: Die Ventil-Heizung ← dieses Projekt

Alle Bände auf Deutsch und Englisch verfügbar.

---

---

## Das Problem

Klassische Kabelheizungen für Ventile und Rohre:
- Jedes Jahr abbauen und wieder aufbauen
- Wickeln bei Minusgraden mit klammen Fingern
- Kabelchaos im Maschinenraum
- Kein Monitoring, kein Alarm, keine Fernsteuerung
- Nie die richtige Länge, nie die richtige Form

## Die Lösung

Modulare Heizringe:
- Aufklappbar (Clamshell-Design) – Klick, Klett, fertig
- Heizfolie 12V / 14W – gleichmäßige Wärmeverteilung
- Leitende Silikonkissen – passt sich verschiedenen Durchmessern an
- ESP32-Controller – automatische Steuerung, MQTT, BoatOS-Integration
- Einmal installiert – bleibt dauerhaft

---

## Hardware

### Heizringe

| Parameter | Wert |
|-----------|------|
| Spannung | 12V DC |
| Leistung | 14W pro Ring |
| Größen | DN15, DN20 (weitere folgen) |
| Material | ASA (PETG als Alternative) |
| Fixierung | Klettband |
| Anpassung | Leitende Silikonkissen |

### Controller

| Komponente | Beschreibung |
|------------|-------------|
| ESP32 DevKit | Mikrocontroller, WLAN, MQTT |
| 4-Kanal Relaismodul | Schaltet bis zu 4 Ringe |
| DS18B20 | Temperatursensor (OneWire) |
| DC-DC 12V→5V | Stromversorgung ESP32 |
| Klemmleiste | Ringverbindungen |

---

## Features

- **Automatische Steuerung** – Ringe schalten bei konfigurierbarer Außentemperatur
- **MQTT** – alle Daten ins Bordnetz-Netzwerk
- **BoatOS-Integration** – Dashboard, Monitoring, Alarme
- **Fernsteuerung** – vom Handy aus, auch von zuhause
- **Temperaturprotokoll** – BoatOS zeichnet den Verlauf auf
- **WiFiManager** – einfache WLAN-Konfiguration beim ersten Start
- **Konfiguration per JSON** – keine Firmware-Änderung nötig

---

## Kosten

| Komponente | Preis |
|------------|-------|
| Heizfolien (4x) | ~15€ |
| Silikonkissen | ~5€ |
| ESP32 + Relais | ~10€ |
| DS18B20 Sensor | ~3€ |
| Klemmleiste, Kabel, Stecker | ~10€ |
| Filament ASA (~200g) | ~8€ |
| **Gesamt** | **~50€** |

Vergleichbare kommerzielle Lösung mit Monitoring und Fernsteuerung: existiert kaum, würde ein Vielfaches kosten.

---

## Installation

### Heizringe

1. Ring aufklappen
2. Ums Ventil oder Rohr legen
3. Klettband schließen
4. Kabel zur Controller-Klemmleiste führen

Zeit pro Ring: unter einer Minute.

### Controller

1. An zugänglicher Stelle im Maschinenraum montieren
2. 12V-Zuleitung vom Verteiler anschließen (10A absichern)
3. Ringkabel an Klemmleiste anschließen
4. DS18B20-Sensor platzieren
5. Stromeinschalten → WiFiManager-AP öffnet sich
6. Mit Handy verbinden, WLAN + MQTT konfigurieren
7. Fertig

### BoatOS-Integration

BoatOS erkennt die MQTT-Topics automatisch. Dashboard-Widget erstellen, fertig.

---

## MQTT-Topics

```
boat/heizung/temperatur/aussen   → aktuelle Außentemperatur
boat/heizung/status/ring1        → 0/1 (aus/ein)
boat/heizung/status/ring2        → 0/1
boat/heizung/status/ring3        → 0/1
boat/heizung/status/ring4        → 0/1
boat/heizung/modus               → auto/manuell/aus

boat/heizung/cmd/schwellwert     → Schwellwert setzen
boat/heizung/cmd/ring1           → ein/aus/auto
boat/heizung/cmd/modus           → auto/manuell/aus
```

---

## Verzeichnisstruktur

```
VentilHeizung/
├── README.md
├── hardware/
│   ├── stl/
│   │   ├── ring-dn15-links.stl
│   │   ├── ring-dn15-rechts.stl
│   │   ├── ring-dn20-links.stl
│   │   ├── ring-dn20-rechts.stl
│   │   ├── controller-gehaeuse.stl
│   │   └── controller-deckel.stl
│   ├── schaltplan/
│   │   └── controller-schaltplan.pdf
│   └── bom.md
├── firmware/
│   └── ventilheizung-controller/
│       ├── ventilheizung-controller.ino
│       └── config.json.example
└── docs/
    ├── installation.md
    ├── konfiguration.md
    └── troubleshooting.md
```

---

## 3D-Druck Hinweise

**Empfohlenes Material:** ASA (Wärmeformbeständig bis ~95°C, UV-beständig)

**Alternative:** PETG (einfacher zu drucken, ausreichend für normalen Betrieb)

**Nicht verwenden:** PLA (erweicht ab ~60°C – zu nah an Betriebstemperatur)

Druckparameter und Schichtorientierung in `hardware/stl/README.md`.

---

## Kompatibilität

- Funktioniert standalone ohne BoatOS
- Mit BoatOS: vollständige Dashboard-Integration
- Jedes Boot mit 12V Bordnetz

---

## Lizenz

**MIT License** – frei nutzbar, modifizierbar, verteilbar, auch kommerziell.

---

## Teil der Serie

**Logbuch ohne Pose** – Band 6: Die Ventil-Heizung

> *"Selbstgemacht ist wissen was drin ist und bezahlbar."*

📖 [Buchreihe auf Amazon](https://www.amazon.de/s?k=logbuch+ohne+pose) · 🔧 [BoatOS](https://github.com/bigbrainlabs/BoatOS) · ⚡ [BoatOpenIO](https://github.com/bigbrainlabs/BoatOpenIO)
