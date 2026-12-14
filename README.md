# IRON / EASY – Kettlebell PWA

Eine mobile-first Trainings-App für Einsteiger mit 8-kg-Kettlebell. Keine Anmeldung, keine externen APIs, lokale Speicherung im Browser.

## Schnellstart (am Computer)
1. ZIP entpacken.
2. Im Ordner ein Terminal öffnen.
3. `python -m http.server 8000` ausführen.
4. Im Browser `http://localhost:8000` öffnen.

Für die PWA-Installation auf dem Smartphone muss die App über HTTPS bereitgestellt werden (oder lokal auf `localhost` laufen). Du kannst den Ordner z. B. auf einem eigenen Webspace mit HTTPS hochladen. Es wird kein kostenpflichtiger Dienst benötigt.

## Smartphone
- Android/Chrome: HTTPS-Adresse öffnen → Menü ⋮ → „App installieren“ oder „Zum Startbildschirm hinzufügen“.
- iPhone/Safari: Teilen → „Zum Home-Bildschirm“.
- Nach dem ersten Laden werden die App-Dateien für Offline-Nutzung zwischengespeichert.

## Trainingsdaten
Trainingsdaten und Favoriten liegen im lokalen Browser-Speicher dieses Geräts. Unter Einstellungen kannst du ein JSON-Backup exportieren. Beim Löschen von Browserdaten oder Wechsel des Geräts kann der lokale Speicher verloren gehen. Import ist in dieser ersten Version nicht enthalten; bewahre das Backup auf.

## Übungen erweitern
In `app.js` das Array `exercises` ergänzen. Jede Übung braucht mindestens `id`, `name`, `kind`, `symbol`, `muscles`, `dose`, `time`, `level`, `gear`, `steps`, `breath`, `errors`, `safety` und `easy`. Bei neuen Bewegungen zuerst die Eignung für Anfänger fachlich prüfen.

## Hinweise
- Die Workout-Dauer wird auf die gewählte Gesamtdauer abgestimmt; einzelne Zeitblöcke sind Richtwerte, keine Wiederholungs-Automatik.
- Timer läuft als Intervall während die App geöffnet ist. Bei Browser-/Geräteunterbrechung kann die Zeitmessung pausieren; Bildschirm während des Trainings möglichst aktiv lassen.
- Kein Video wurde erfunden oder eingebettet. Übungsdetails enthalten Textanleitungen, häufige Fehler und Sicherheits-Hinweise.
- Die App ist kein Ersatz für medizinische Beratung oder eine persönliche Technikschulung.


## Übungsillustrationen
Die 15 Übungsillustrationen liegen im Ordner `images/`. Beim Veröffentlichen müssen der Ordner `images` und alle darin enthaltenen JPG-Dateien mit hochgeladen werden. Die Illustrationen werden zusammen mit der App offline zwischengespeichert.
