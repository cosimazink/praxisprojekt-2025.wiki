# Architekturentscheidungen (ADRs) – Webanwendung zur täglichen Selfie-Dokumentation

## Übersicht

| ADR-Nr. | Thema                                | Getroffene Entscheidung                                     |
|--------:|--------------------------------------|-------------------------------------------------------------|
| ADR-01  | Bildspeicherung                      | Lokaler Dateispeicher im `uploads/`- und `videos/`-Ordner   |
| ADR-02  | Videogenerierung                     | FFmpeg über Node.js                                         |
| ADR-03  | Reminder-System                      | (vorerst) nicht implementiert                               |
| ADR-04  | Datenhaltung                         | Keine klassische Datenbank – Dateisystem und Dateinamen     |
| ADR-05  | Frontend-Technologie                 | Vanilla JavaScript und HTML/CSS                             |
| ADR-06  | Projektstruktur & Containerisierung  | Lokale Struktur, keine Containerisierung                    |


## Anpassungen durch Deployment

| ADR-Nr. | Thema                                | Getroffene Entscheidung                                     |
|--------:|--------------------------------------|-------------------------------------------------------------|
| ADR-01  | Bildspeicherung                      | Lokaler Dateispeicher in uploads/ und videos/ (lokal) / Nutzung von Supabase Storage (Deployment)   |
| ADR-02  | Videogenerierung                     | FFmpeg über Node.js (lokal und Deployment, via Docker/Build-Layer)                                         |
| ADR-03  | Reminder-System                      | (vorerst) nicht implementiert                               |
| ADR-04  | Datenhaltung                         | Keine klassische Datenbank – Dateisystem und Dateinamen lokal, ergänzend Supabase für Deployment     |
| ADR-05  | Frontend-Technologie                 | Vanilla JavaScript und HTML/CSS                             |
| ADR-06  | Projektstruktur & Containerisierung  | Lokale Projektstruktur / Containerisierung für Deployment (Docker + Railway)                    |
| ADR-07  | Deployment-Plattform                 | Deployment über Railway mit Umgebungsvariablen (.env) und optional Volume/Supabase Storage                    |

## ADR-01: Bildspeicherung

### Entscheidung
Die aufgenommenen Selfies werden **lokal auf dem Server** im Verzeichnis `uploads/` gespeichert. Die Dateibenennung folgt dem Muster `{userId}__YYYY-MM-DD__HH-MM-SS.png` <br>
Beispiel: `674275__2025-07-23__12-20-51.png`

### Begründung
- Einfache Umsetzung ohne externe Services
- Direkte Weiterverarbeitung mit FFmpeg möglich
- Gute Nachvollziehbarkeit durch Zeitstempel und User-Zuordnung

## ADR-02: Videogenerierung

### Entscheidung
Die Erstellung von Recap-Videos erfolgt **serverseitig über FFmpeg**, angestoßen durch einen Node.js-Endpunkt (`/generate-recap`).

### Begründung
- Hohe Kontrolle über Parameter wie Framerate, Dauer, Auflösung
- Performant und stabil auch bei größeren Bildmengen
- Ausgabe als `.mp4`-Dateien im Verzeichnis `videos/`

## ADR-03: Reminder-System

### Entscheidung
**Kein Reminder-System** im aktuellen Stand implementiert.

### Begründung
- Der Fokus des Prototyps liegt auf Bildaufnahme und Videoerstellung
- Erinnerungsfunktionen (z. B. Web Push oder E-Mail) können in späteren Projektphasen ergänzt werden

## ADR-04: Datenhaltung

### Entscheidung
Es wird **keine klassische Datenbank** verwendet. Die Organisation erfolgt ausschließlich über das Dateisystem und strukturierte Dateinamen.

### Begründung
- Reduzierte Komplexität
- Für Prototyp ausreichend, da relevante Metadaten im Dateinamen enthalten sind
- Kein Bedarf an komplexen Abfragen oder relationaler Struktur

## ADR-05: Frontend-Technologie

### Entscheidung
Verwendung von **Vanilla JavaScript, HTML und CSS** ohne Frameworks oder Build-Tools.

### Begründung
- Schnelle und unkomplizierte Entwicklung
- Direkter Zugriff auf DOM und Styles
- Kein Overhead durch React, Vue o. ä.

## ADR-06: Projektstruktur & Containerisierung

### Entscheidung
**Keine Containerisierung** – das Projekt wird lokal per Node.js ausgeführt.

### Begründung
- Minimale Einstiegshürde für Test und Deployment
- Erweiterbar durch Docker in späteren Projektphasen