# Mein Gehirn in 3D (Demo)

Das ist die Vorführversion von meinem lokalen Wissensspeicher. Zu Hause läuft er auf meinem eigenen NAS, hier siehst du die gleiche Ansicht mit Beispielnotizen.

**Demo öffnen: https://dness5304.github.io/gehirn-3d-demo/**

Am besten am PC oder Tablet. Am Handy geht es auch, der Aufbau dauert ein paar Sekunden.

Stand: 24.12.2026, in Arbeit

## Was man sieht

Jeder Punkt ist eine Notiz, jede Linie eine Verknüpfung. Die Farben stehen für die Bereiche: Gedächtnis, Suche & Sprache, Nachtprüfung, Haus, Server, Regeln & Ampel, Lernen und Ziele.

- Bereich oder Punkt anklicken: hinfliegen und lesen
- Volltextsuche und Notiz-Chat (in der Demo eine einfache Suche mit Quellenangabe, kein Sprachmodell)
- Rundflug, Live-Test, Fehler-Test und Solo-Gehirn
- Leertaste hält die Drehung an, Esc zeigt alles, R springt zurück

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

Alle Notizen hier sind für die Demo geschrieben. Private Notizen, Adressen und Zugangsdaten sind nicht enthalten. Die Seite lädt nichts von fremden Servern nach und hat keine Verbindung zu meinem System. Nur die drei Zahlen unten links stammen vom echten Gehirn, Stand 24.12.2026.

## Selbst ansehen

Repository herunterladen, im Ordner einen kleinen Webserver starten und die Seite öffnen:

```
python -m http.server 8000
```

Danach `http://localhost:8000` aufrufen.

## Technik

Three.js r147 mit Bloom-Effekt, sonst reines HTML, CSS und JavaScript. Die Lizenz der Bibliothek steht in `THIRD-PARTY-NOTICES.txt`.

Ideen und Kritik gern als Issue.
