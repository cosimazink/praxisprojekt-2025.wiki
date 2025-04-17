## 1. Zugriff auf die Kamera im Browser

### Herausforderung und Lösung
Web-Anwendungen greifen per `getUserMedia()-API` auf die Kamera zu, was je nach Gerät, Browser und Sicherheitseinstellungen problematisch sein kann. Es muss sichergestellt werden, dass der Zugriff sicher, kompatibel und stabil funktioniert.
Durch den Einsatz von Feature-Erkennung, browserabhängigem Fallback und angepasstem Error-Handling wird ein robuster Kamerazugriff ermöglicht.
Technologien:
navigator.mediaDevices.getUserMedia()
Geräte- & Rechteprüfung mit MediaDeviceInfo
Error-Handling für blockierte oder fehlende Kamera
Fallback-Strategie (z. B. Hinweis bei Safari-Mobilbeschränkungen)
Erfolgskriterien
Kamera wird in 90 % der getesteten Geräte und Browser fehlerfrei geöffnet
Benutzer:innen erhalten verständliche Rückmeldung bei Fehlern (z. B. „Zugriff verweigert“)
Video-Feed wird innerhalb von 2 Sekunden angezeigt
Fehlerkriterien
Kamerazugriff scheitert ohne sichtbare Fehlermeldung
Kamera bleibt schwarz oder „hängt“ nach dem Start
Unterschiedliches Verhalten auf mobilen Geräten führt zu Frustration
