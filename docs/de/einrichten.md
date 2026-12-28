# Einrichten: womit Orynex denkt

[English](../en/setup.md) · [Übersicht](../README.md)

Orynex selbst ist kostenlos und hat keinen eigenen Server. Die Antworten schreibt ein Sprachmodell, und das kommt von dir: **entweder ein API-Key eines Anbieters (Cloud) oder ein Modell auf deinem PC (lokal).** Eingestellt wird beides unter *Konto*.

## Der erste Start

Startest du Orynex zum allerersten Mal, geht das große Fenster einmal von selbst auf und führt dich in fünf Schritten durch. Jeden kannst du überspringen.

1. **Hallo, ich bin Orynex.** Was neu auf deinem Bildschirm ist: die Insel, die Leiste und die kleine Figur. Leiste und Figur schaltest du hier aus, dann ist auch die Taskleiste von Windows wieder da. Darunter steht der Schalter für das [Glas, das zeigt, was dahinter liegt](sparsam.md), oder auf einem schwachen PC der Grund, warum Orynex sparsam zeichnet.
2. **Womit soll ich denken?** Zuerst die kostenlose KI auf deinem PC, darunter die stärkere aus dem Internet. Schafft dein PC die eigene nicht, steht es dabei. Geladen wird erst, wenn du drückst.
3. **Was darf ich?** Drei Stufen, keine ist vorgewählt. Darunter steht, was ohne Wahl gilt und was die KI mit jeder Frage erfährt. Jeden Schalter kannst du später einzeln ändern: [Was Orynex darf](rechte-und-daten.md).
4. **Probier mich aus.** Drei Dinge zum Drücken: den PC prüfen, ein Timer, eine Frage. Sie gehen auch ohne KI und ohne Internet.
5. **Das war es schon.** Wie du Orynex holst, weglegst und beendest, und ob es mit Windows startet. Mail, Kalender und Handy verbindest du, wenn du sie brauchst.

Du kannst zwischendurch aufhören, Orynex macht dort weiter. Noch einmal von vorn: *Hilfe*, ganz unten, *Einführung starten*.

Hattest du Orynex schon vor 1.20, geht nach dem Update nichts von selbst auf.

**Eine Frage gestellt, bevor etwas eingerichtet ist?** Dann stehen die Wege direkt darunter, und deine Frage liegt wieder im Eingabefeld.

## Mit Windows starten

*Einstellungen → Verhalten → Mit Windows starten.* Der Schalter gilt für dein Windows-Konto, und ein Update lässt ihn, wie er ist.

- **Ist er gesperrt,** hast du Orynex in Windows selbst ausgeschaltet. Nur dort geht es wieder an: *Windows-Einstellungen → Apps → Autostart*.
- **Hat jemand anderes mit seinem Admin-Passwort installiert,** steht der Schalter bei dir auf aus. Ein Klick schaltet Orynex für dich ein.

## Mit Gratis-Key: der schnellste Weg zu einer großen KI

Im ersten Start heißt dieser Weg *Stärkere KI aus dem Internet*. Ein Key ist ein kostenloser Zugangscode. Unter *Konto → KI-Anbieter (Cloud)* stehen die Schritte über dem Feld:

1. *Groq im Browser öffnen* und anmelden. Das kostet nichts.
2. Dort auf *Create API Key* klicken und den langen Code kopieren. Er beginnt mit `gsk_`.
3. In Orynex einfügen und **Verbinden** drücken.

Orynex erkennt den Anbieter am Key selbst und wählt das Modell. Der Key wird einmal beim Anbieter geprüft und liegt danach in der **Windows-Anmeldeinformationsverwaltung**, nie in einer Datei und nie im Protokoll. Orynex schickt ihn nur an diesen Anbieter.

**Was dabei rausgeht:** Mit einer Cloud-KI gehen deine Nachrichten, der Gesprächsverlauf und was Orynex an Kontext mitschickt an den Anbieter. Zum Kontext gehört mit jeder Frage, welches Programm vorne ist und welche du in der letzten Stunde benutzt hast, nie, was darin steht. Das schaltest du unter *Einstellungen → Privatsphäre → Weiß, woran du gerade arbeitest* aus. Was der Anbieter damit tut, regeln seine Bedingungen, nicht Orynex.

## Andere Anbieter

| Anbieter | Key beginnt mit | Hinweis |
| --- | --- | --- |
| Groq | `gsk_` | kostenloser Tarif, damit wurde Orynex gebaut |
| OpenRouter | `sk-or-` | viele Modelle, auch kostenlose |
| Anthropic | `sk-ant-` | eigene Anbindung an die offizielle API |
| OpenAI | `sk-` | dieselbe Anbindung wie Groq und xAI |
| xAI | `xai-` | |
| Google Gemini | `AIza` | eigene Anbindung an die offizielle API, kostenloser Tarif |
| Cloudflare Workers AI | — | eigener Knopf *Cloudflare Workers AI verbinden* |

Mit mehreren Keys schaltest du per Auswahlliste um; jeder Anbieter merkt sich sein Modell. NVIDIA nimmt keinen neuen Key mehr an (ein schon gespeicherter läuft weiter).

**Kostenlose Tarife haben Limits.** Erreichst du eins, steht im Chat *„Das Limit des Anbieters ist erreicht“*. Mit *Konto → Bei Limit wechseln* macht Orynex dann mit deinem nächsten Anbieter weiter, statt abzubrechen. Jeder Wechsel wird angesagt, denn der Anbieter, der übernimmt, sieht das Gespräch.

## Ohne Key: eine kleine KI mit einem Klick

*KI laden* holt eine kleine KI (1,3 GB) auf deinen PC und startet sie. Du findest den Knopf im ersten Start unter *KI auf deinem PC* und im Chat unter einer Frage, solange noch keine KI da ist. Deine Gespräche bleiben hier. Sie läuft auch ohne Grafikkarte und reicht für einfache Wünsche: Apps, Timer, Fragen. Für größere Aufgaben nimmst du später einen Gratis-Key dazu.

- **Du kannst weitermachen,** der Download läuft im Hintergrund. *Anhalten* stoppt ihn, *Weiter laden (62 %)* setzt ihn fort, auch nach einem Neustart. Von selbst fängt nichts an zu laden.
- **Vorher schaut Orynex nach,** ob Arbeitsspeicher und Platz reichen, und sagt es, bevor du drückst. Geht etwas schief, steht dabei, was du tun kannst.
- **Ist sie da,** meldet sich Orynex auf der Insel: *„Deine KI ist da. Frag mich etwas.“*
- **Mit dem Klick** nimmst du die Lizenzen von llama.cpp (MIT) und Qwen (Apache 2.0) und die Bedingungen von winget an.
- **Die erste Antwort dauert ein paar Minuten,** weil sich die KI zuerst einliest. Danach geht es schneller.
- **Trägst du währenddessen einen Key ein,** bleibt der in Gebrauch. Die kleine KI steht dann bereit, falls du sie willst.

## Lokal mit Ollama: mehr Auswahl

Auch hier verlässt kein Gespräch deinen Rechner.

1. [Ollama](https://ollama.com/download) installieren (kostenlos).
2. In Orynex *Konto → KI: Cloud oder Lokal → Lokal*.
3. Ein Modell wählen. Orynex zeigt, was dein PC schafft: *Minimum* ab 4 GB Grafikspeicher, *Empfohlen* ab 12 GB, *Fortgeschritten* ab 32 GB. Ein Klick lädt es herunter.

Lokale Modelle sind langsamer und ungenauer als große Cloud-Modelle und belasten Grafikkarte, Prozessor und Arbeitsspeicher, solange sie rechnen. llama.cpp und LM Studio gehen auch, sind aber experimentell; gemessen ist der Weg über Ollama.

## Ohne Internet

Fällt das Internet aus, sagt Orynex es und nennt, was trotzdem geht:

- Programme über die Leiste öffnen,
- Timer stellen und Notizen schreiben, unter *Übersicht*,
- den PC-Checkup starten, unter *Einstellungen*.

Versteht Orynex dich [auf diesem PC](hoeren.md), kannst du auch ohne Internet diktieren.

Hast du ein Modell auf deinem PC, fragt Orynex, ob es antworten soll. *Ja, bis das Netz zurück ist* gilt nur so lange und nur für den Chat; an deinen Einstellungen ändert sich nichts. Eine Frage, die keine Antwort bekam, liegt wieder im Eingabefeld. Abschicken kannst du immer, denn manchmal irrt sich Windows, zum Beispiel mit einem VPN.

## Full Privacy

*Konto → Full Privacy.* Ist der Schalter an, schickt Orynex nichts an externe Dienste: keine Cloud-KI, keine Websuche, kein Wetter, keine News, keine Mail, kein Kalender, kein GitHub, keine Aufnahme deiner Stimme. Sprechen geht trotzdem, wenn du das [Verstehen auf diesem PC](hoeren.md) geladen hast; lade es, bevor du Full Privacy einschaltest. Dafür braucht es ein lokales Modell, deshalb bietet dir der erste Start dann keinen Key an. Eine Ausnahme gibt es, und die Karte sagt sie dir vorher: Updates deiner anderen Programme holt winget, ein Programm von Windows, und das geht trotzdem ins Internet. Unter *Einstellungen → Privatsphäre* zählt Orynex jede Verbindung seit dem Start; mit Full Privacy steht dort *„Keine Verbindung hat dein Heimnetz verlassen.“*

## Was man sonst noch verbinden kann

Fast alles davon steht in einer Liste auf der Seite *Verbindungen* ([mehr dazu](verbindungen.md)), und alles ist freiwillig:

| | wofür | was du brauchst |
| --- | --- | --- |
| **Websuche** | Nachschlagen, was sich ändert | einen Tavily-Key (kostenloser Tarif) |
| **Mail** | Postfach lesen, auf Wunsch senden | ein IMAP-Konto mit App-Passwort, z. B. Gmail; Outlook.com/Hotmail gehen nicht (Microsoft hat die Anmeldung per Passwort abgeschaltet) |
| **Kalender** | Termine lesen (einfach) oder auch eintragen | einen geheimen iCal-Link, oder ein eigenes Google-Projekt |
| **Telegram** | Orynex vom Handy aus | einen eigenen Bot von @BotFather |
| **Anruf** | Orynex ruft dich an, du rufst Orynex an | die Linphone-App und zwei Gratis-Konten |
| **GitHub** | Issues, Pull Requests, CI lesen | ein Token mit Leserechten |
| **OBS** | [live gehen oder aufnehmen](live.md), und Orynex räumt sich vorher weg | OBS 28 oder neuer auf diesem PC |
| **Fremde Dienste** | zum Beispiel Home Assistant, Notion oder Dropbox, insgesamt über 50 | je nach Dienst eine Anmeldung im Browser oder einen Schlüssel |

## Dateien und Schicken

Dafür gibt es nichts einzurichten. Orynex schreibt PDF, Word, PowerPoint, Markdown, Text, CSV, JSON und HTML nach `Dokumente\Orynex` und überschreibt dabei nie eine Datei. Text und Dateien schickt es **an dich selbst**, an deinen gekoppelten Telegram-Chat oder an die Adresse deines Mail-Kontos (dafür muss *Senden erlauben* an sein). An dich selbst geht das ohne Karte; alle anderen Empfänger gehen über eine Mail mit Karte. Unter Full Privacy wird nichts geschickt, geschützte Dateien nie, und eine Datei darf höchstens 45 MB groß sein.

Was man im Alltag damit tut, erklärt die Seite *Hilfe* in der App, jede Funktion in ein, zwei Sätzen.
