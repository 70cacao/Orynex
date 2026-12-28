# Was Orynex kann, und was geplant ist

[English](../en/capabilities.md) · [Übersicht](../README.md) · [Rohtext für andere KIs](https://raw.githubusercontent.com/70cacao/Orynex/main/docs/de/faehigkeiten.md)

*Stand: Orynex 1.2.0 vom 11. November 2026, dazu das Neue aus 1.18.0 und 1.20.0. Was dazwischen kam, steht auf den [Hilfe-Seiten](../README.md). Ein Desktop-Assistent für Windows 11, nativ (Rust, Tauri v2, React), kostenlos nutzbar, ohne Konto und ohne einen Server von uns dazwischen.*

**So liest du den Stand:**

| Zeichen | Heißt |
|---|---|
| **In 1.0** | Veröffentlicht und getestet; das meiste beim Entwickler täglich im Einsatz |
| **In 1.0, nur Tests** | Veröffentlicht und getestet, an echten Diensten noch nicht gesehen |
| **In 1.18**, **In 1.20** | Neu in dieser Version |
| **Experimentell** | Veröffentlicht, wenig echt benutzt, kann sich ändern |
| **Kommt als Nächstes** | Im Bau oder als Nächstes dran, nicht veröffentlicht |
| **Idee** | Irgendwann gewollt, nichts angefangen, kein Versprechen |

## Neu in 1.20

Alles hier ist frei, außer wo eine Pro-Lizenz dabeisteht.

| | Stand |
|---|---|
| **[In einem Ordner arbeiten](ordner.md):** einen Ordner freigeben und sagen, was du willst: sortieren, umbenennen, Texte ändern, Neues anlegen. Du siehst jede Änderung vorher, hakst an, was du willst, und holst sieben Tage lang alles zurück. Vorschläge brauchen eine Pro-Lizenz | In 1.20 |
| **[Aufgaben sehen erst nach](aufgaben.md)** und sagen vorher, wie viele Anfragen es meist werden, und danach, wie viele es waren. Braucht eine Pro-Lizenz | In 1.20 |
| **[Beschlüsse für deine Workbench](workbench.md#beschlüsse-einmal-sagen-immer-so):** einmal gesagt, gilt es für jede neue Arbeit dort. Braucht eine Pro-Lizenz | In 1.20 |
| **[Sag Bescheid](terminal.md#sag-bescheid):** Dein Terminal meldet sich, wenn etwas wartet, fertig ist oder klingelt, ohne zu sagen, was darin steht. Braucht eine Pro-Lizenz | In 1.20 |
| **[Nur Ton](browser.md):** im Browser von Orynex das Bild ausblenden und weiterhören | In 1.20 |
| **[Verbindungen in einer Liste](verbindungen.md),** mit einer Suche in deinen Worten. Fremde Dienste fragen auch fürs Nachsehen, bis du es abstellst | In 1.20 |
| **[Einkreisen und fragen](helfer.md#was-ist-das):** *Erklären*, *Übersetzen* oder *Was kostet das?*, auch über das Rad | In 1.20 |
| **[Letzte 7 Tage](rueckgaengig.md#letzte-7-tage)** nennt deine letzten Aufgaben beim Namen | In 1.20 |
| **[Die ersten fünf Minuten](einrichten.md):** fünf kurze Schritte, zuerst mit einer kostenlosen KI auf deinem PC, und drei Dinge, die sofort ganz ohne KI klappen | In 1.20 |
| **Hilfe mit Suche,** und ein Fehler, der dich an die Stelle führt, wo du ihn behebst | In 1.20 |
| **Uhrzeit, Datum und Rechnen** sofort, ohne KI. *„Kannst du drucken?“* und ähnliche Fragen bekommen eine klare Antwort, auch wenn sie Nein heißt | In 1.20 |

## Neu in 1.18

Alles hier ist frei, außer wo eine Pro-Lizenz dabeisteht.

| | Stand |
|---|---|
| **[Modi](modi.md):** ein Druck stellt Hintergrund, Glas, Widgets, Ruhe und Musik zusammen um, der nächste stellt alles zurück. *Arbeit*, *Freizeit*, *Spielen* oder eigene | In 1.18 |
| **[Ohne Internet sprechen](hoeren.md):** Orynex versteht dich auf deinem PC. Einmal 425 MB laden, danach ohne Key und mit Full Privacy. Die Aufnahme bleibt dann auf dem PC | In 1.18 |
| **[Live gehen oder aufnehmen](live.md)** mit OBS auf diesem PC: Orynex fragt jedes Mal, räumt sich weg und kommt danach zurück | In 1.18 |
| **[Mein Spiel ruckelt](spiele.md#mein-spiel-ruckelt):** zehn Sekunden messen und sagen, was bremst. Programme schließen lassen braucht eine Pro-Lizenz | In 1.18 |
| **[Leiste links oder rechts](bildschirme.md#die-leiste-links-oder-rechts),** große Fenster enden neben ihr | In 1.18 |
| **[Vier Gläser zum Anklicken](sparsam.md#vier-gläser-zum-anklicken):** *Klar*, *Milchig*, *Dunkel*, *Ruhig*, und dein *Eigenes* | In 1.18 |
| **[Sechs bewegte Hintergründe](hintergruende.md#bewegt-von-orynex-gezeichnet),** von Orynex gezeichnet, ohne Video | In 1.18 |
| **[Rad je Programm](rad.md#eigene-knöpfe-je-programm):** eigene Knöpfe im Browser, im Editor und in Ordnern | In 1.18 |

## Womit es denkt

| | Stand |
|---|---|
| Dein eigener Key: Groq, xAI, OpenRouter | In 1.0 |
| OpenAI (dieselbe Anbindung wie Groq und xAI) | In 1.0 |
| Anthropic, Google Gemini (eigene Anbindungen) | In 1.0, nur Tests |
| Cloudflare Workers AI | In 1.0, nur Tests |
| Lokales Modell über Ollama: kein Key, nichts verlässt den PC | In 1.0 |
| llama.cpp, LM Studio | Experimentell |
| Wechsel zum nächsten Anbieter am Limit | In 1.0 |
| Full Privacy: gar keine Cloud | In 1.0 |

## Was es an deinem PC tut

Über sechzig Werkzeuge. Was etwas ändert, fragt vorher oder lässt sich zurücknehmen, und alles, was lief, steht in einer Liste.

| Bereich | Was | Stand |
|---|---|---|
| Programme | Starten, nach vorne holen, schließen, Ordner öffnen | In 1.0 |
| Dateien | Ordner und Textdateien lesen, mit Sperrliste für Geheimnisse | In 1.0 |
| Dateien schreiben | PDF, Word, PowerPoint, Markdown, Text, CSV, JSON, HTML. Überschreibt nie | In 1.0 (PowerPoint sieht schlicht aus) |
| Web | Suchen, Seite ohne Browser lesen, Seite öffnen, Nachrichten und RSS, Wetter | In 1.0 |
| Mail | Lesen, schreiben mit Karte vor jedem Senden (Outlook.com und Hotmail gehen nicht) | In 1.0 |
| Kalender | Lesen über einen Link, eintragen und ändern mit deinem Google-Projekt | In 1.0 |
| Bildschirm | Lesen, klicken und tippen, nur auf deine Bitte | In 1.0 |
| Bilder | Freie Fotos aus Wikimedia Commons samt Nachweis, neue Bilder mit deinem Cloudflare-Key, auf Folien, als Hintergrundbild mit Rückweg | In 1.0.4 |
| Sperren, Schlaf, Herunterfahren, Screenshot an dein Telegram | Auf dein Wort; Herunterfahren fragt vorher | In 1.0.4 |
| Musik und Ton | Spotify spielt, was du wolltest, Medientasten, Lautstärke | In 1.0 (ein Spotify-Update kann es brechen) |
| System | Zustand des PCs, Energieplan, Einstellungen, Zwischenablage, Checkup | In 1.0 |
| Windows-Benachrichtigungen | Lesen, im Messenger antworten | In 1.0 |
| GitHub | Issues, Pull Requests, CI, nur lesend | In 1.0 |
| [Verbindungen](verbindungen.md) | Über 50 fremde Dienste, dazu eigene Server (MCP) und APIs (OpenAPI), jede Fähigkeit von dir freigegeben | Experimentell |
| Dienst neu starten, Prozess-Priorität setzen | Über einen kleinen Helfer mit Admin-Rechten, braucht eine Pro-Lizenz | In 1.0 |

## Größere Arbeit, ohne dich

| | Stand |
|---|---|
| **Aufgaben:** du gibst Ziel und Plan frei, Orynex arbeitet im Hintergrund, prüft das Ergebnis und gibt dir einen Bericht, mit Knöpfen für Kopieren, PDF und Schicken. Braucht eine Pro-Lizenz | In 1.0 |
| **Regeln:** nach Uhrzeit, beim Start eines Programms, bei neuer Mail und mehr, jede mit einer Grenze, wie weit sie allein gehen darf. Drei Regeln und Wächter zusammen sind frei, mehr braucht eine Pro-Lizenz | In 1.0 |
| **Wächter:** Preise, Verfügbarkeit, Nachrichten | In 1.0, nur Tests |
| **Szenen:** den Desktop mit einem Satz einrichten | In 1.0 |
| **Abläufe:** mehrere Schritte auf einmal geplant, über Programme hinweg. Braucht eine Pro-Lizenz | Experimentell (das Modell wählt sie nicht immer) |
| Bietet wiederholte Gewohnheiten als Regel an, bereitet einen Morgenbericht vor | In 1.0 |
| **Agenten:** Grundregeln, Agenten mit eigenen Vorgaben, an Ordner gebunden. Orynex wählt, wer arbeitet, am PC, über Telegram und am Telefon. Dateien über Telegram landen im Ordner des Agenten. Braucht eine Pro-Lizenz | In 1.0.1 |
| **Workbenches:** mehrere Arbeiten auf einmal, eine nach der anderen, Pause am Limit. Fertige Mails warten auf dein Ja. Braucht eine Pro-Lizenz | In 1.0.4 |
| **Rezepte:** Eine Regel legt deine eigenen Text-Bausteine auf eine Workbench; Speichern gibt genau diesen Text frei. Braucht eine Pro-Lizenz | In 1.0.4 |
| **Werkstatt:** Orynex schreibt Code und führt ihn in einem Käfig aus, der nur seinen Ordner sieht. Internet nur, wenn du es erlaubst, Installieren fragt immer. Braucht eine Pro-Lizenz | In 1.0.4 |
| **Vom Handy aus:** Chat, Aufgaben, Agenten, Workbench und Schnellbefehle auf Handy, Tablet oder einem anderen PC im Heimnetz. Anmelden nur per QR-Code, der jede Minute wechselt, plus Ja am PC; höchstens sieben Tage. Braucht eine Pro-Lizenz | In 1.1 |
| **Der Begleiter redet:** ein Spruch beim Klick, ein Chatfeld beim Doppelklick, Sprüche wenn ein Spiel startet oder du zurück bist, auf Wunsch laut; KI-Sprüche nur, wenn du sie einschaltest | In 1.1 |
| **Über dich:** Gelerntes bestätigen oder berichtigen; Bestätigtes gilt als Tatsache, und der Begleiter fragt ab und zu nach | In 1.1 |
| **Fokus:** *Mach mich produktiver* startet eine Szene mit Timer, ruhiger Musik, Orynex still und einer Karte je ablenkendem Programm; Szenen starten auch über Sätze | In 1.1.1 |
| **Die Insel:** die vier Stufen als Glas-Insel oben in der Mitte, Milchglas oder getönt, Momente von selbst, eigene Kacheln, Strich im Spiel, alles einstellbar; der Kreis bleibt wählbar | In 1.2 |

## Von unterwegs

| | Stand |
|---|---|
| Telegram: Text und Sprachnachrichten, Karten mit Ja und Nein, schickt dir Nachrichten und Dateien | In 1.0 (eine Datei per Mail ist noch nicht echt gelaufen) |
| Anruf: Orynex ruft dich an und du rufst Orynex an, über die Linphone-App und zwei Gratis-Konten, auch bei gesperrtem PC | In 1.0 |
| Meldet sich von selbst, wenn etwas wichtig ist, mit Ruhezeit und Tageslimit | In 1.0 |

Dein PC muss an und wach sein. Orynex hat keinen Server.

## Gedächtnis und du

| | Stand |
|---|---|
| Merkt sich, was du sagst und was es aus Mails lernt, zeigt alles, vergisst auf Wunsch | In 1.0 |
| Räumt Doppeltes auf, hält Adressen und Telefonnummern aus Mails aus deinen Anfragen heraus | In 1.0 |
| Persönlichkeit: Voreinstellungen, Regler oder eigene Worte | In 1.0 |
| Tracker: Essen, Wasser, Schlaf, Training, Gewohnheiten, alles auf dem PC | In 1.0 |
| Begleiter auf dem Desktop, mit Garderobe | In 1.0 |
| Deutsch und Englisch, Sprechtaste, Stimmen, die auf deinem PC laufen | In 1.0 (das Verstehen auf deinem PC: in 1.18) |

## Sicherheit

| | Stand |
|---|---|
| Keys nur in der Windows-Anmeldeinformationsverwaltung | In 1.0 |
| Fünf Risiko-Ringe und Karten vor allem Ernsten | In 1.0 |
| Not-Aus per Tastenkürzel und mit `/stop` | In 1.0 |
| Aktivitäts-Seite mit Rückgängig für das, was Orynex angelegt hat | In 1.0 |
| Ein Dialog, der Orynex beendet, wenn das Fenster einfriert | In 1.0 |
| Alles löschen, samt Keys | In 1.0 (im Testprofil ausprobiert) |
| Lokales Protokoll und ein Fehlerbericht, den du selbst verschickst. Keine Telemetrie | In 1.0 |

## Bekannte Grenzen

Nicht signiert, Windows warnt deshalb beim ersten Start. Updates brauchen ein Admin-Passwort. Mehr: [Grenzen](grenzen.md).

## Kommt als Nächstes

In dieser Reihenfolge. Nichts davon ist veröffentlicht, und die Reihenfolge kann sich ändern.

1. **Workbench.** Alle Arbeit reinwerfen, Orynex arbeitet sie ab.
2. **Eigene Workbenches.** Beliebige MCP-Server verbinden, eigene Bench bauen; Orynex sieht, was zusammenpasst, und schlägt vor, wie es damit arbeitet.
3. **Orynex lernt deine Welt kennen.** Es stellt ab und zu eine gute Frage, wählt den richtigen Moment, trennt Fakt von Vermutung. Du kannst alles einsehen, korrigieren und löschen.
4. **Orynex Anywhere.** Deine eigene Website, gehostet von deinem PC: eine vollständige, frei anpassbare Oberfläche für jedes Feature, auf jedem Gerät wie eine App, mit Konten und Rechten für andere Leute. Damit zusammen die Kamera im Anruf: *„was ist das?“*.
5. **Linux und Tails.** Die lokalen Funktionen unter Linux, und ein ganzer Assistent auf einem Tails-Stick, mit einem Befehl installiert.

## Ideen, kein Versprechen

Ein Begleiter, der auf das reagiert, was du tust, und auf Bitte handelt. Smart Home. Ein Auto, nur lesend. Eine Uhr.

*Frei ist, worum du bittest und was du mitbekommst: Chat, alle Anbieter, Sprache, Telegram, Anrufe, einzelne Dateien, Verbindungen. Was allein in mehreren Schritten durcharbeitet, braucht eine Pro-Lizenz: Aufgaben, Agenten, Abläufe, mehr als drei Regeln und Wächter, Skins. Was du angelegt hast, bleibt erhalten, wenn eine Lizenz endet. Du kannst [eine Pro-Lizenz für begrenzte Zeit anfragen](https://github.com/70cacao/Orynex/issues/new?title=Pro%20licence%20request) und auf der Seite Konto eintragen.*
