## 1. Komprimierte Speicherung der aufgenommenen Bilder

### Beschreibung
Die aufgenommenen Selfies sollen vor der dauerhaften Speicherung komprimiert und skaliert werden, um Speicherplatz zu sparen und die spätere Verarbeitung zu beschleunigen. Ziel ist es, eine Komponente zu integrieren, die clientseitig Bilder automatisch reduziert, ohne dabei merklich an Qualität zu verlieren. Die Komponente wird in den Selfie-Aufnahmeprozess eingebunden und speichert die optimierten Bilder lokal und optional serverseitig mit Zeitstempel und Nutzer-ID.

### Exit-Kriterien
- Bilder werden um mindestens 50 % reduziert
- Qualität bleibt visuell akzeptabel (SSIM > 0.95)
- Speicherung erfolgt lokal und mit korrektem Pfadnamen

### Fehlerkriterien
- Komprimierung scheitert oder führt zu defekten Dateien
- Datei bleibt zu groß (>2 MB)
- Reihenfolge oder Zuordnung geht verloren

### Fallbacks
- Nur temporäre Speicherung im localStorage
- Bildgrößenbeschränkung
- Manuelles Reduzieren mit `canvas.toBlob()`

### Technologien
- HTML5 <canvas> zur Reduktion und Konvertierung
- `canvas.toDataURL()` / `canvas.toBlob()` mit Quality-Parameter
- Speicherung in IndexedDB oder localStorage
- Backend-Speicherung in SQLite mit Bildpfad

### Mengengerüst

| Faktor                     | Annahme                        |
|----------------------------|--------------------------------|
| Bildformat                 | JPEG                           |
| Auflösung                  | 640 × 480 px (nach Skalierung) |
| Komprimierung              | ca. 60 % JPEG-Qualität         |
| Bildgröße nach Kompression | ca. 50–100 KB pro Bild         |
| Selfies pro Nutzer/Tag     | 1                              |
| Nutzeranzahl               | z. B. 100                      |
| Zeitraum                   | 1 Jahr (365 Tage)              |

Beim Speichern der Selfies wird jedes Bild vor dem Upload auf eine reduzierte Auflösung (z. B. 640 × 480 px) skaliert und mit moderater JPEG-Kompression (Qualität ca. 60 %) gespeichert. Daraus ergibt sich ein durchschnittlicher Speicherbedarf von ca. 75 KB pro Bild. Bei einem Bild pro Tag und Nutzer ergeben sich bei 100 aktiven Nutzern etwa 2,7 GB pro Jahr.

## 2. Automatische Erstellung eines Videos mit konfigurierbaren Parametern

### Beschreibung
Aus einer chronologischen Serie von Bildern soll ein Video erzeugt werden, das den Verlauf der Selfies visuell darstellt. Nutzer können konfigurieren, wie lange jedes Bild angezeigt wird und welche Auflösung das Video haben soll (und ob Übergänge oder eine Hintergrundmusik enthalten sein sollen). Die Umsetzung erfolgt serverseitig über Node.js mit FFmpeg. Ziel ist ein vollautomatischer Prozess, der auch bei großer Bildanzahl (z. B. 30–60 Bilder) stabil läuft.

### Exit-Kriterien
- Video wird erfolgreich aus allen übergebenen Bildern erstellt
- Konfigurationen (z. B. Bilddauer, Videoauflösung) werden berücksichtigt
- Das Ergebnis ist ein browserkompatibles MP4
- Video kann unter 30 MB bleiben (für 30 Bilder)

### Fehlerkriterien
- Video wird nicht erstellt
- Falsche Reihenfolge oder fehlende Bilder
- Konfiguration wird nicht übernommen oder ignoriert
- Video zu groß (>50 MB) oder nicht kompatibel mit gängigen Playern

### Fallbacks
- Fixe Standardparameter
- Clientseitiger Hinweis auf zu große Bilder
- Teilung des Videos in mehrere Abschnitte

### Technologien
- Node.js + fluent-ffmpeg zur Videogenerierung
- Bildordner-Struktur mit Zeitstempeln für Reihenfolge
- Konfigurierbares JSON-Interface zur Parameterübergabe
- Export als MP4 (H.264), optional mit Vorschau-Link
