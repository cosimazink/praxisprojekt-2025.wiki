# Architekturentscheidungen (ADRs) – Webanwendung zur täglichen Selfie-Dokumentation

## Übersicht

| ADR-Nr. | Thema                                | Mögliche Optionen                                                       |
|---------|--------------------------------------|--------------------------------------------------------------------------|
| ADR-01  | Bildspeicherung                      | Lokaler Dateispeicher, SQLite mit Pfad, Firebase Storage                |
| ADR-02  | Videogenerierung                     | FFmpeg (Node.js), ffmpeg.wasm (Browser), externe Tools (z. B. API)      |
| ADR-03  | Reminder-System                      | Web Push API, E-Mail mit Nodemailer, lokale Browser-Erinnerung          |
| ADR-04  | Datenbank                            | SQLite, JSON-Datei, MongoDB                                             |
| ADR-05  | Frontend-Technologie                 | Vanilla JavaScript, React, Vue                                          |
| ADR-06  | Projektstruktur & Containerisierung  | Ohne Container, Docker (lokal), Docker (für Deployment)                 |

---

## ADR-01: Bildspeicherung

### Optionen
- Lokaler Dateispeicher (z. B. `public/images/`)
- SQLite mit Pfadangaben
- Firebase Storage (nicht genutzt, aber als Vergleichsoption betrachtet)

### Vorteile / Nachteile
- **Lokaler Speicher:** einfach, schnell, keine Abhängigkeiten – aber unstrukturiert bei vielen Nutzer:innen
- **SQLite mit Pfad:** strukturiert, mit Zeitstempeln und Nutzerbezug verknüpfbar – benötigt aber Dateimanagement
- **Firebase Storage:** sehr skalierbar, jedoch komplexer und unnötig für einen Prototyp

### Empfehlung
**SQLite mit Pfadangaben** – bietet saubere Struktur, klare Zuordnung und ist leicht exportierbar.

---

## ADR-02: Videogenerierung

### Optionen
- FFmpeg über Node.js (Server)
- ffmpeg.wasm (im Browser)
- Externer API-Dienst (z. B. Cloudinary, Shotstack)

### Vorteile / Nachteile
- **FFmpeg (Node.js):** stabil, flexibel, serverseitig steuerbar – benötigt Setup
- **ffmpeg.wasm:** läuft clientseitig – aber rechenintensiv und teilweise instabil
- **Externe APIs:** einfache Nutzung – aber datenschutzkritisch und oft kostenpflichtig

### Empfehlung
**FFmpeg über Node.js** – performant, kontrollierbar, datenschutzkonform.

---

## ADR-03: Reminder-System

### Optionen
- Web Push API
- E-Mail mit Nodemailer
- Lokale Browser-Benachrichtigung (z. B. Notification API)

### Vorteile / Nachteile
- **Web Push:** direkt und effektiv – aber zustimmungspflichtig und komplexer im Setup
- **E-Mail:** unabhängig vom Gerät, zuverlässig – aber nicht unmittelbar
- **Lokal:** einfach – aber nicht persistent oder zeitgesteuert

### Empfehlung
**E-Mail via Nodemailer** – praktikabel für den Prototyp, erweiterbar um Web Push im späteren Projektverlauf.

---

## ADR-04: Datenbank

### Optionen
- SQLite
- JSON-Datei
- MongoDB

### Vorteile / Nachteile
- **SQLite:** leichtgewichtig, relational, gut in Docker integrierbar
- **JSON-Datei:** sehr einfach – aber nicht geeignet für parallelen Zugriff oder strukturierte Daten
- **MongoDB:** mächtig – aber unnötig komplex für den Projektumfang

### Empfehlung
**SQLite** – ideal für strukturierte, leichtgewichtige Datenspeicherung im Prototyp.

---

## ADR-05: Frontend-Technologie

### Optionen
- Vanilla JavaScript
- React
- Vue

### Vorteile / Nachteile
- **Vanilla JS:** leicht, direkt im Browser nutzbar – manuelle Strukturierung notwendig
- **React/Vue:** effizient für komplexere Anwendungen – aber schwergewichtig und buildabhängig

### Empfehlung
**Vanilla JavaScript** – optimal für eine schlanke Webanwendung ohne zusätzliche Abhängigkeiten.

---

## ADR-06: Projektstruktur & Containerisierung

### Optionen
- Keine Containerisierung (lokale Installation)
- Docker für lokale Entwicklung
- Docker für Deployment (z. B. Docker Hub, Render)

### Vorteile / Nachteile
- **Ohne Docker:** schnell, aber unportabel
- **Docker lokal:** konsistente Entwicklungsumgebung, leichter teilbar
- **Docker Deployment:** ideal für Live-Betrieb – aber komplexer

### Empfehlung
**Docker für lokale Entwicklung und Testing**, mit Blick auf späteres Deployment vorbereitbar.
