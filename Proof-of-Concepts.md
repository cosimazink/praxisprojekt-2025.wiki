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


