## 1. Zugriff auf die Kamera im Browser

### Herausforderung und Lösung:
Web-Anwendungen greifen per `getUserMedia()`-API auf die Kamera zu, was je nach Gerät, Browser und Sicherheitseinstellungen problematisch sein kann. Es muss sichergestellt werden, dass der Zugriff sicher, kompatibel und stabil funktioniert.
Durch den Einsatz von Feature-Erkennung, browserabhängigem Fallback und angepasstem Error-Handling wird ein robuster Kamerazugriff ermöglicht.

### Technologien:
- `navigator.mediaDevices.getUserMedia()`
- Geräte- & Rechteprüfung mit `MediaDeviceInfo`
- Error-Handling für blockierte oder fehlende Kamera
- Fallback-Strategie (z. B. Hinweis bei Safari-Mobilbeschränkungen)

### Erfolgskriterien:
- Kamera wird in 90 % der getesteten Geräte und Browser fehlerfrei geöffnet
- Benutzer:innen erhalten verständliche Rückmeldung bei Fehlern (z. B. „Zugriff verweigert“)
- Video-Feed wird innerhalb eines definierten Zeitraums angezeigt

### Fehlerkriterien:
- Kamerazugriff scheitert ohne sichtbare Fehlermeldung
- Kamera bleibt schwarz oder „hängt“ nach dem Start

## 2. Aufnahme eines Bildes aus dem Live-Stream

### Herausforderung und Lösung:
Nach erfolgreichem Kamerazugriff muss ein Einzelbild als Selfie aufgenommen, zwischengespeichert und in der Vorschau angezeigt werden. Die Qualität soll ausreichend hoch sein, dabei aber performancefreundlich bleiben.
Durch die Verwendung eines `<canvas>`-Elements kann der aktuelle Frame des Kamera-Feeds als Bild gespeichert werden. Dieser wird im JPEG-Format weiterverarbeitet.

### Technologien:
- `<video>` + `<canvas>` zur Bildaufnahme
- `canvas.toDataURL("image/jpeg", 0.9)` für die Konvertierung
- Clientseitige Komprimierung
- Optional: `URL.createObjectURL()` für Vorschau

### Erfolgskriterien:
- Bildaufnahme dauert unter 2 Sekunden
- Bild wird korrekt angezeigt (ohne Drehfehler)
- Nutzer:in kann entscheiden: „verwenden“ oder „neu aufnehmen“

### Fehlerkriterien:
- Bild erscheint nicht in Vorschau
- Dateigröße ist unnötig groß (>2 MB)
- Bild ist unscharf oder fehlerhaft beschnitten

## 3. Timeline-Darstellung mit Miniaturbildern

### Herausforderung und Lösung:
Aufgenommene Selfies sollen in einer Timeline angezeigt werden, die chronologisch sortiert und optisch verständlich ist.
Ein flexibles Grid oder horizontales Scroll-Element wird verwendet.

### Technologien:
- HTML/CSS Grid oder horizontaler Scrollbereich
- JavaScript-Sortierung nach Zeitstempel
- Lazy Loading bei großen Bildmengen

### Erfolgskriterien:
- Selfies erscheinen sofort in der richtigen Reihenfolge
- Keine sichtbaren Verzögerungen

### Fehlerkriterien:
- Bildlücken oder falsche Reihenfolge
- Überlastung bei vielen Bildern
- UI überfüllt oder unübersichtlich

## 4. Fortschrittsanzeige für Tages-Check-Ins

### Herausforderung und Lösung:
Nutzer:innen sollen motiviert bleiben, indem sie ihren Fortschritt sehen (z. B. „12 von 30 Tagen erfüllt“).
Ein Fortschrittsbalken oder Ring visualisiert den aktuellen Stand.

### Technologien:
- Vanilla JS Fortschrittskomponente
- Prozentberechnung aus gespeicherten Bildern
- Visuelle Animationen (CSS oder JS)

### Erfolgskriterien:
- Fortschritt wird direkt nach jedem Check-In aktualisiert
- Anzeige ist lesbar und verständlich
- Motivation durch visuelle Rückmeldung

### Fehlerkriterien:
- Fortschritt wird falsch berechnet
- Anzeige wirkt verwirrend oder überladen
- Reagiert nicht auf neue Daten

## 5. Reminder-System

### Herausforderung und Lösung:
Nutzer:innen sollen täglich erinnert werden, ein Selfie aufzunehmen. Erinnerungen sollen per Mail verschickt werden.

### Technologien:
- Node.js
- Nodemailer zum E-Mail-Versand (SMTP)
- node-cron oder ein eigener Zeitplaner mit `setInterval`
- Datenbank-Abfrage zur Ermittlung des Selfie-Status

### Erfolgskriterien:
- Erinnerung wird zur gewählten Zeit zuverlässig gesendet
- Nutzer kann Reminder ein-/ausschalten
- Keine Duplikate oder Ausfälle

### Fehlerkriterien:
- E-Mail wird nicht verschickt
- Erinnerung kommt zu früh oder zu spät

## 6. Automatische Erstellung eines animierten Videos

### Herausforderung und Lösung:
Aus einer chronologischen Reihe von Selfies soll ein Video erstellt werden, das den persönlichen Wandel über Zeit visuell darstellt. Dabei muss die Reihenfolge korrekt sein, die Bilder gleichmäßig dargestellt werden und das Video ein gängiges Format (z. B. MP4) aufweisen.
Die Erstellung erfolgt serverseitig über einen automatisierten Renderingprozess mit der Möglichkeit für Nutzer:innen, bestimmte Parameter, wie die Anzeigedauer der Bilder oder die Gesamtlänge des Videos, individuell anzupassen.

### Technologien:
- Serverseitige Videogenerierung mit FFmpeg
- Integration über Node.js (z. B. `fluent-ffmpeg`)
- Speicherung der Bilder auf dem Server
- Konfigurierbare Parameter (z. B. Bilddauer)
- Standardisierung der Auflösung und Codierung

### Erfolgskriterien:
- Alle Bilder werden in der korrekten Reihenfolge verarbeitet
- Das Video wird fehlerfrei im MP4-Format erstellt
- Anzeigedauer pro Bild kann vom Nutzer gewählt werden
- Die Gesamtdauer ist konsistent, Übergänge gleichmäßig
- Die Dateigröße bleibt im erwarteten Rahmen (z. B. < 30 MB für 30 Bilder)

### Fehlerkriterien:
- Das Video kann nicht generiert werden
- Einzelne Bilder fehlen, erscheinen doppelt oder in falscher Reihenfolge
- Die benutzerdefinierte Anzeigedauer wird nicht korrekt übernommen
- Das Format ist nicht mit gängigen Browsern kompatibel

