## Ziel und Zweck der Anwendung

Diese Webanwendung unterstützt Nutzer dabei, täglich ein Selfie aufzunehmen und die persönliche Entwicklung über einen längeren Zeitraum hinweg visuell nachvollziehen zu können. Im Zentrum steht die Kombination aus niedrigschwelliger Browserinteraktion (Kameraaufnahme) und automatisierter Erstellung von Rückblick-Videos, die eine kompakte Darstellung der eigenen Veränderung ermöglichen.

## Selfie aufnehmen

Über die Selfie-Seite kann ein tägliches Bild direkt im Browser aufgenommen werden. Nach Freigabe des Kamerazugriffs wird ein Livebild angezeigt. Durch Klicken auf den Aufnahmebutton wird ein Foto erstellt und im Hintergrund automatisch als PNG-Datei gespeichert. Die Dateibenennung enthält eine eindeutige Nutzerkennung sowie das Datum und die Uhrzeit der Aufnahme. Nach erfolgreicher Speicherung erfolgt eine automatische Weiterleitung zur Übersichtsseite, um die aktuelle Dokumentation fortzusetzen.

## Selfie-Übersicht und Kalenderdarstellung

Auf der Übersichtsseite erhalten Nutzer einen kompakten Überblick über alle bisher aufgenommenen Selfies. In der standardmäßigen Wochenansicht werden nur Tage mit bereits gespeicherten Selfies angezeigt. Durch Auswahl der Option „Mehr anzeigen“ kann der aktuelle Monat vollständig eingeblendet werden. Unterhalb dieser Monatsansicht werden alle vergangenen Monate eingeblendet, zu denen Selfies vorhanden sind. Diese Ansicht dient der langfristigen Rückverfolgung und Orientierung im Bildverlauf.

## Rückblick-Videos erstellen

Im Bereich zur Videogenerierung kann aus vorhandenen Selfies eines Monats ein Zeitraffervideo erzeugt werden. Der Nutzer wählt den gewünschten Monat aus, legt die gewünschte Bilddauer pro Foto und die Auflösung des Videos fest. Außerdem kann dieser noch entscheiden, ob Das Video mit Musik unterlegt werden soll. Nach Bestätigung werden die Bilder chronologisch sortiert und mit `FFmpeg` auf dem Server zu einem MP4-Video zusammengefügt. Das Ergebnis wird im Ordner `videos/` gespeichert und kann anschließend heruntergeladen werden oder in der Vorschau nach der Generierung oder über einen Link eingesehen werden. 

## Zeitraffervideos-Übersicht

In der Galerie sind alle bisher erstellten Recap-Videos aufgelistet. Jedes Video wird dabei durch ein Vorschaubild mit Monatsangabe dargestellt. Beim Anklicken eines Videos wird dieses heruntergeladen. So lassen sich die visuellen Veränderungen über einen bestimmten Zeitraum hinweg nachvollziehen.

## Technische Voraussetzungen

Die Anwendung setzt einen modernen Webbrowser voraus, der Kamerazugriff über die `getUserMedia()-API` unterstützt. Zudem muss der Node.js-Server lokal oder remote ausgeführt werden, da sowohl die Speicherung der Selfies als auch die Videoerstellung serverseitig erfolgt. Eine Registrierung oder Anmeldung ist für die Nutzung nicht erforderlich.

## Nutzungsszenarien

Die Anwendung eignet sich für unterschiedlichste Zwecke: Zur täglichen Selbstbeobachtung etwa im Rahmen von Fitness- oder Gesundheitsveränderungen, zur kreativen Verarbeitung persönlicher Erfahrungen oder als Tagebuchform im Rückblickformat. Auch längerfristige Entwicklungen, etwa Hautveränderungen, Gewichtsverläufe oder Stimmungsschwankungen, lassen sich visuell dokumentieren und rückblickend nachvollziehen.
