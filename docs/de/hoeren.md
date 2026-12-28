# Ohne Internet sprechen

[English](../en/hearing.md) · [Übersicht](../README.md)

Orynex kann dich ganz auf deinem PC verstehen. Du lädst einmal 425 MB, danach gehen Sprechen und [Diktieren](diktieren.md) ohne Key, ohne Internet und mit Full Privacy. **Deine Aufnahme verlässt den PC dann nicht.**

## Laden

1. *Einstellungen → Privatsphäre* öffnen, bis zu *Wo Orynex dich versteht*.
2. Bei *Auf diesem PC* auf *Laden · 425 MB* drücken.
3. Warten. Am Ende macht Orynex eine Probe, ohne dein Mikrofon, und sagt, wie lange sie gebraucht hat.

Mit *Abbrechen* hältst du das Laden an. Beim nächsten Mal macht *Weiter laden* dort weiter. Ist Full Privacy an, schalte es zum Laden kurz aus.

**Was da kommt:** das Programm whisper.cpp von GitHub (MIT) und das Modell Parakeet v3 von NVIDIA (CC BY 4.0, umgewandelt von ggml-org) von Hugging Face. Orynex prüft jede Datei, bevor es sie benutzt. Von selbst lädt es nichts.

## Was dann wo bleibt

| | wohin |
| --- | --- |
| **Deine Aufnahme** | bleibt auf diesem PC, auch wenn etwas nicht klappt |
| **Was du diktierst** | in das Programm, in dem du schreibst |
| **Was du Orynex sagst** | als Text an deine KI, wie alles, was du tippst. Bei einer Cloud-KI also an deinen Anbieter |
| **Sprachnachrichten aus Telegram und Anrufe** | kommen über fremde Server bei dir an. Verstanden werden sie dann auf deinem PC |

Soll auch der Text auf deinem PC bleiben, nimm dazu eine [KI auf deinem PC](einrichten.md#ohne-key-eine-kleine-ki-mit-einem-klick). Die brauchst du auch, wenn Orynex ohne Internet antworten soll.

## Beides da? Du wählst

| Du wählst | Das passiert |
| --- | --- |
| *Auf diesem PC* | Keine Aufnahme geht hinaus. Das gilt ab dem Klick, auch wenn noch nichts geladen ist. Bis dahin versteht Orynex dich nicht und sagt es |
| *Im Internet (Groq)* | Die Aufnahme geht zu Groq. Ist Groq nicht erreichbar, dein Limit erreicht, kein Key da oder Full Privacy an, springt dein PC ein, wenn du geladen hast |

## Ein Ja am Telefon

Telefonierst du mit Orynex und es versteht dich auf deinem PC, braucht ein Ja dort etwas mehr. Geht etwas hinaus, etwa eine Mail, reicht ein einzelnes Wort nicht: *„Sag bitte: Ja, abschicken.“* So wird aus einem Husten oder einem *„Naja“* kein Ja. Für ein Nein reicht ein Wort.

## Gut zu wissen

- **Auf einem schwachen PC dauert es länger.** Die Insel sagt dann, dass sie noch dabei ist.
- **Solange niemand spricht, läuft dafür nichts.**
- **Lange Aufnahmen** versteht Orynex in Stücken. Fehlt eins, sagt es das. Eine Sprachnachricht darf höchstens fünf Minuten lang sein.
- **Welche Sprache du sprichst,** erkennt es hier von selbst.

## Wenn es nicht startet

| Was du siehst | Was hilft |
| --- | --- |
| *„Dafür fehlt auf diesem PC noch die Visual-C++-Laufzeit von Microsoft“*, oder sie ist zu alt | *Bei Microsoft holen* drücken, installieren, dann noch einmal *Laden* |
| *„… sind nur … GB frei“* | Platz schaffen ([so geht es](platz.md)). Danach soll noch 1 GB frei bleiben |
| *„Abgebrochen bei … MB“* | Internet prüfen, dann *Weiter laden* |
| *„Die Datei ist nicht die, die Orynex kennt“* | noch einmal laden. Die falsche Datei hat Orynex gelöscht |
| *„Windows lässt das Programm nicht starten“* | Dann bleibt der Weg über Groq: *Im Internet* wählen |
| *„Dieser PC hat dafür zu lange gebraucht“* | andere Programme schließen und noch einmal versuchen, oder *Im Internet* wählen |

*Probe machen* zeigt dir jederzeit, ob es läuft.

## Entfernen

*Entfernen* macht den Platz wieder frei. Deine Wahl bleibt dabei stehen: Orynex versteht dich erst wieder, wenn du neu lädst oder *Im Internet* wählst.
