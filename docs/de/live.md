# Live gehen oder aufnehmen, mit OBS

[English](../en/live.md) · [Übersicht](../README.md)

Du streamst mit OBS oder nimmst damit auf? Dann räumt sich Orynex vorher weg, damit nichts von dir im Bild landet, und OBS fängt an. Ist es vorbei, ist alles wieder da.

## Einmal verbinden

Du brauchst OBS 28 oder neuer, auf diesem PC.

1. In OBS: *Werkzeuge → WebSocket-Servereinstellungen*. *WebSocket-Server aktivieren* anhaken, dann auf *Verbindungsinformationen anzeigen* klicken. Dort steht das Passwort.
2. In Orynex: *Automationen → Szenen*, unten bei *Live gehen mit OBS* das Passwort einfügen.
3. *Verbinden*. Steht in OBS ein anderer Port als 4455, trag ihn mit ein.

Das Passwort liegt nur in der Windows-Anmeldeinformationsverwaltung. Deinen Stream-Schlüssel fragt Orynex nie ab.

## Anfangen

Drück *Live gehen* oder *Aufnehmen*, oder sag *„Ich gehe live“* oder *„Starte die Aufnahme“*. Dann kommt jedes Mal eine Karte: *Wirklich anfangen?* Sie nennt die Szene und das Profil, die in OBS eingestellt sind.

- **Nur ein Klick an diesem PC beantwortet sie.** Nicht das Handy, nicht deine Stimme, keine Regel und nie die KI von sich aus.
- **Ohne Antwort heißt es nach einer Minute Nein.** In OBS ist dann nichts passiert.
- **Stellst du in OBS vor deinem Ja noch etwas um,** also Szene oder Profil, fängt nichts an. Drück einfach noch einmal.

## Was verschwindet, was bleibt

| Weg ist | Zu sehen bleibt |
| --- | --- |
| die Insel, das große Fenster, Widgets, Mini-Fenster, das Rad, die Figur und deine Terminals | die Leiste und dein Hintergrund |

Bevor OBS anfängt, sieht Orynex nach, ob wirklich alles weg ist. Ist noch ein Fenster zu sehen, fängt es nicht an und sagt es dir.

**Meldungen von Orynex warten**, auch dringende. Ein Timer klingelt, sein Text wartet. **Meldungen anderer Programme** kann nur Windows abstellen: Das Menü auf der Karte *Live gehen mit OBS* hat dafür *„Nicht stören“ in Windows öffnen*.

## Aufhören

- Beende den Stream oder die Aufnahme in OBS, wie immer.
- Oder halte die Sprechtaste und sag *„Beende den Stream“* oder *„Beende die Aufnahme“*.
- Oder öffne Orynex noch einmal. Oben steht dann *Stream beenden* oder *Aufnahme beenden*.

Zum Beenden fragt Orynex nicht. Laufen Stream und Aufnahme zugleich, kommt alles erst zurück, wenn beide zu Ende sind. Hattest du vorher selbst [alles versteckt](helfer.md#alles-verstecken), bleibt es versteckt.

Hast du es dir anders überlegt, während OBS noch verbindet? Beenden geht auch da. Orynex merkt es sich und beendet den Stream, sobald er läuft.

## Wenn etwas nicht klappt

| Was du siehst | Was hilft |
| --- | --- |
| *„OBS antwortet nicht …“* | OBS starten und nachsehen, ob der WebSocket-Server dort eingeschaltet ist |
| *„Das Passwort stimmt nicht“* | in OBS neu kopieren und noch einmal einfügen. War schon alles verbunden, steht im Menü der Karte *Verbindung ändern* |
| *„OBS hat nicht angefangen …“* | in OBS nachsehen: Vielleicht fehlt der Stream-Schlüssel, oder ein Fenster wartet dort auf dich. Orynex ist wieder da |
| *„OBS ist schon live …“* | Dann ändert Orynex nichts, auch nicht am Bildschirm |
| *„Ich erreiche OBS nicht, darum bleibt alles versteckt“* | Der Stream läuft vielleicht weiter. Alles kommt zurück, sobald OBS wieder antwortet oder zu ist. Willst du nicht warten: Orynex öffnen, *Trotzdem zeigen* |

Startet Orynex, während in OBS schon etwas läuft, startet es versteckt. Den Weg zurück findest du oben, wenn du es noch einmal öffnest.

## Gut zu wissen

- **Drück in Orynex, nicht in OBS.** Fängst du direkt in OBS an, merkt Orynex das nicht und räumt sich nicht weg.
- **Zeigt dein Glas gerade, was dahinter liegt,** fehlt auch die Leiste in der Aufnahme ([warum](sparsam.md#glas-das-zeigt-was-dahinter-liegt)).
- Orynex spricht nur mit dem OBS auf diesem PC. Szenen umschalten, den Ton oder den Chat steuern kann es dort nicht.
- Vom Handy aus kannst du weder anfangen noch beenden: Von dort siehst du nicht, was auf dem Bildschirm ist.
- *OBS vergessen* löscht das Passwort. Das geht, sobald in OBS nichts mehr läuft.
