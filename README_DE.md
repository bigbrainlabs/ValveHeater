# VentilHeizung

[![GitHub Sponsors](https://img.shields.io/github/sponsors/bigbrainlabs?style=flat&logo=github&label=Sponsor&color=pink)](https://github.com/sponsors/bigbrainlabs)
[![Patreon](https://img.shields.io/badge/Patreon-Support-orange?style=flat&logo=patreon)](https://www.patreon.com/cw/logbook_without_posing)

**Modulares Frostschutz-Heizsystem für Ventile und Rohre auf dem Boot**

> *"Klick, Klett, frostfrei – modulare Heizringe, beliebig erweiterbar."*

Snap-in Heizringe mit Klick-Montage, zentral gesteuert über BoatOpenIO Erweiterungsplatine mit MQTT und BoatOS-Integration. Einmal installiert, dauerhaft im Boot. Beliebig viele Ringe kombinierbar, unabhängig ansteuerbar.

Teil der **[Logbuch ohne Pose](https://www.amazon.de/s?k=logbuch+ohne+pose)** Serie – Band 6.

---

## 📚 Projekt unterstützen

Dieses Projekt ist 100% Open Source und kostenlos. Die gesamte Entstehungsgeschichte – alle Ideen, Fehler, Umwege und Lösungen – ist in der Buchreihe **"Logbuch ohne Pose"** dokumentiert.

Wer das Projekt nützlich findet und die aktive Weiterentwicklung unterstützen möchte: Durch den Kauf der Buchreihe hilft man direkt, dass solche Projekte weiterentwickelt werden können – damit jeder es out-of-the-box nutzen kann, ohne spezielle Kenntnisse zu brauchen.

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

Modulare Heizringe mit Snap-in Montage:
- **Klick-Montage** (einfach aufs Rohr aufsnappen) – 2 Sekunden pro Ring
- **Heizfolie 12V / 14W** – gleichmäßige Wärmeverteilung
- **5/8-Schale aus ASA** – robust, UV-beständig, beliebig positionierbar
- **Beliebig kombinierbar** – 1 Ring vor Ventil, 1 hinter Ventil, oder die ganze Rohrleitung entlang
- **Zentral gesteuert** – BoatOpenIO + BoatOS Dashboard mit MQTT
- **Unabhängige Kanäle** – bis zu 8 Ringe pro Erweiterungsplatine
- **Einmal installiert** – bleibt dauerhaft im Boot

---

## Hardware

### Heizringe

| Parameter | Wert |
|-----------|------|
| Spannung | 12V DC |
| Leistung | 14W pro Ring |
| Heizelement | Selbstklebende Heizfolie 50x100mm |
| Größen | 1" Rohr, 2" Rohr (weitere auf Anfrage) |
| Material | ASA (UV-beständig, witterungsfest) |
| Montage | Snap-in (einfach aufs Rohr aufsnappen) |
| Breite | 55mm |
| Öffnung | ~130° (für Klick-Montage) |

### Controller (BoatOpenIO Erweiterung)

| Komponente | Beschreibung |
|------------|-------------|
| BoatOpenIO Platine | Bestehendes BoatOS-System erweitern |
| Schieberegister 74HC595 | 8-Kanal Ausgangssteuerung (I/O-Erweiterung) |
| Relais (8x) | Schalten 12V für die Heizringe |
| DS18B20 | Temperatursensor (OneWire) optional |
| Sammelschiene | 12V Stromverteilung für alle Ringe |

---

## Features

- **Snap-in Montage** – 2 Sekunden pro Ring, kein Werkzeug
- **Modulares System** – beliebig viele Ringe kombinierbar (Ventile, Rohre, T-Stücke, etc.)
- **8 unabhängige Kanäle** – jeder Ring einzeln steuerbar
- **Automatische Steuerung** – Ringe schalten bei konfigurierbarer Außentemperatur
- **MQTT Integration** – volle Anbindung ins BoatOS Netzwerk
- **BoatOS Dashboard** – Monitoring, Alarme, Fernsteuerung
- **Konfiguration per JSON** – keine Firmware-Änderung nötig
- **Schieberegister-Architektur** – skalierbar, kompakt, zuverlässig

---

## Installation

### Heizringe

1. Heizfolie auf die innere ASA-Schale aufkleben (selbstklebend)
2. Ring übers Rohr/Ventil aufsnappen (1 Sekunde)
3. Optional: Kabelbinder durch Ösen für zusätzliche Sicherung
4. Armaflex Isolierung außen anbringen
5. Kabel zur Sammelschiene führen

Zeit pro Ring: ca. 2 Minuten (inklusive Isolierung)

### BoatOpenIO Erweiterung

1. Schieberegister + Relais auf der Erweiterungsplatine löten
2. Platine ins BoatOS-System integrieren
3. Sammelschiene mit 12V und GND versorgen
4. Heizring-Kabel an Relais anschließen
5. MQTT konfigurieren (automatische Erkennung durch BoatOS)
6. Dashboard-Widget erstellen
7. Schwellwerte für automatische Steuerung setzen

### BoatOS-Integration

BoatOS erkennt die MQTT-Topics automatisch. Dashboard erstellen, Alarme konfigurieren, fertig.

---

## MQTT-Topics

```
boat/heizung/temperatur/aussen       → aktuelle Außentemperatur
boat/heizung/status/ring1-8          → 0/1 (aus/ein) für jeden Ring
boat/heizung/modus                   → auto/manuell/aus

boat/heizung/cmd/ring1-8             → ein/aus/auto für jeden Ring
boat/heizung/cmd/schwellwert         → Schwellwert setzen (z.B. -5°C)
boat/heizung/cmd/modus               → auto/manuell/aus

Beispiel:
boat/heizung/status/ring5            → "1" (Ring 5 ist angeschaltet)
boat/heizung/temperatur/aussen       → "-8" (Außentemperatur)
```

---

## Verzeichnisstruktur

```
VentilHeizung/
├── README.md (EN/DE)
├── hardware/
│   ├── stl/
│   │   ├── heizring-1inch.scad
│   │   ├── heizring-2inch.scad
│   │   ├── heizring-1inch.stl
│   │   ├── heizring-2inch.stl
│   ├── elektronik/
│   │   ├── boatopenio-erweiterung-schaltplan.pdf
│   │   └── boatopenio-heizring-modul.kicad
│   └── bom.md
├── firmware/
│   ├── arduino/
│   │   └── boatopenio-heizring-firmware.ino
│   └── mqtt-config.json.example
├── docs/
│   ├── installation.md
│   ├── konfiguration.md
│   ├── mqtt-topics.md
│   └── troubleshooting.md
└── beispiele/
    └── boatos-dashboard-widget.json
```

---

## 3D-Druck Hinweise

**Empfohlenes Material:** ASA (Wärmeformbeständig bis ~95-100°C, UV-beständig, witterungsfest)

**Alternative:** PETG (einfacher zu drucken, ausreichend für normalen Betrieb)

**Nicht verwenden:** PLA (erweicht ab ~60°C – zu nah an Betriebstemperatur)

**Druckparameter für Snap-Ring:**
- Layer Height: 0.2mm
- Infill: 20-30%
- Support: nicht nötig
- Orientierung: Ring liegt flach (Breite = Z-Achse)

**Wichtig:** Die Snap-Öffnung muss präzise sein - ggf. mit Schleifpapier feinjustieren, damit der Ring leicht aufs Rohr geht aber bombenfest sitzt.

---

## Kompatibilität

- Funktioniert standalone ohne BoatOS
- Mit BoatOS: vollständige Dashboard-Integration
- Jedes Boot mit 12V Bordnetz

---

## Lizenz

**GNU General Public License v3 (GPL-3.0)** – frei nutzbar, modifizierbar, verteilbar. Abgeleitete Werke müssen ebenfalls unter GPL-3.0 stehen.

---

## Teil der Serie

**Logbuch ohne Pose** – Band 6: Die Ventil-Heizung

> *"Selbstgemacht ist wissen was drin ist und bezahlbar."*

📖 [Buchreihe auf Amazon](https://www.amazon.de/s?k=logbuch+ohne+pose) · 🔧 [BoatOS](https://github.com/bigbrainlabs/BoatOS) · ⚡ [BoatOpenIO](https://github.com/bigbrainlabs/BoatOpenIO)
