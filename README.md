# Mein Gehirn in 3D (Demo)

Das ist die Vorführversion von meinem lokalen Wissensspeicher. Zu Hause läuft er auf meinem eigenen NAS, hier siehst du die gleiche Ansicht mit Beispielnotizen.

**Demo öffnen: https://dness5304.github.io/gehirn-3d-demo/**

Am besten am PC oder Tablet. Am Handy geht es auch, der Aufbau dauert ein paar Sekunden.

Stand: 29.12.2026, in Arbeit

## Was man sieht

Jeder Punkt ist eine Notiz, jede Linie eine Verknüpfung. Die Farben stehen für die Bereiche: Gedächtnis, Suche & Sprache, Nachtprüfung, Haus, Server, Regeln & Ampel, Lernen, Ziele, Recht und Pflege.

- Bereich oder Punkt anklicken: hinfliegen und lesen
- Volltextsuche
- Notiz-Chat mit den Bereichen Gehirn, Recht, Pflege und Privat, mit Quellenangabe, Mikrofon und Vorlesen
- Privat-Tresor: In der Demo öffnet ihn jede PIN ab 6 Zeichen, die Einträge sind erfunden
- Rundflug, Live-Test, Fehler-Test, Solo-Gehirn und Kosmos-Modus
- Leertaste hält die Drehung an, Esc zeigt alles, R springt zurück

Die Antworten im Chat sind in der Demo vorbereitet, hier läuft kein Sprachmodell. Im Original schreibt Whisper das Gesprochene mit und Gemma 3 formuliert die Antwort, beides auf dem eigenen Server. Vorgelesen wird mit der Stimme des Browsers.

Mehr zum Aufbau steht im Repo [KI-Gehirn auf dem NAS](https://github.com/Dness5304/ki-gehirn-nas). Alle Projekte auf einen Blick: [PROJEKTE.md](https://github.com/Dness5304/ki-gehirn-nas/blob/main/PROJEKTE.md)

## Was das echte Gehirn heute macht

- Notizen als Markdown-Dateien, gepflegt mit Obsidian
- Suche nach Bedeutung statt nur nach Wörtern (Embeddings mit bge-m3)
- Antworten aus den eigenen Notizen über lokale Modelle in Ollama
- Jede Nacht ein Prüflauf: Das ganze Netz wird auf Ähnlichkeit verglichen, die ähnlichsten Paare prüft ein Modell auf Dopplungen und Widersprüche
- Neue Verknüpfungen setzt es selbst, begrenzt pro Nacht
- Home Assistant meldet Ereignisse aus dem Haus. Geschaltet wird dort, nicht im Gehirn

## Regeln

Es gibt ein Grundgesetz mit drei Stufen:

| Stufe | Bedeutung |
|---|---|
| Grün | lesen, recherchieren, prüfen, vorschlagen |
| Gelb | Wissen pflegen, kleine sichere Korrekturen, danach berichten |
| Rot | nur nach meinem Ja, jedes Mal neu |

## Wo es hin soll

Irgendwann soll es ohne Cloud-KI auskommen: lokal, mit eigenem Wissen, das es selbst ergänzt. Fehlt ihm etwas, soll es nachschlagen, die Quelle prüfen und das Ergebnis bei mir speichern. So weit ist es noch nicht. Was heute läuft und was geplant ist, steht in der Demo in den Notizen dabei.

## Daten

Alle Notizen hier sind für die Demo geschrieben. Private Notizen, Adressen und Zugangsdaten sind nicht enthalten. Die Seite lädt nichts von fremden Servern nach und hat keine Verbindung zu meinem System. Auch die angezeigten Zahlen sind erfunden.

## Selbst ansehen

Repository herunterladen, im Ordner einen kleinen Webserver starten und die Seite öffnen:

```
python -m http.server 8000
```

Danach `http://localhost:8000` aufrufen.

## Technik

Three.js r147 mit Bloom-Effekt, sonst reines HTML, CSS und JavaScript. Die Lizenz der Bibliothek steht in `THIRD-PARTY-NOTICES.txt`.

Wer es nachbaut oder eine bessere Lösung kennt: Ideen und Kritik gern als Issue.
