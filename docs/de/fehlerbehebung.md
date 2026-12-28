# Wenn etwas nicht geht

[English](../en/troubleshooting.md) · [Übersicht](../README.md)

Zuerst lohnt ein Blick auf *Übersicht → Selbsttest*. Dort steht für KI, Speicher, Websuche, Not-Aus, Hilfsdienst und Sensoren, ob sie laufen, und seit 1.14, wie viel Arbeitsspeicher Orynex braucht. **Grau heißt „nicht eingerichtet“, nicht „kaputt“.**

## Orynex antwortet nicht

Unter einem Fehler steht oft ein Knopf, der dich gleich hinführt: *Anbieter ansehen*, *KI ansehen*, *Zweite KI nutzen* oder *Was hilft?*.

| Was du siehst | Was dahintersteckt | Was hilft |
| --- | --- | --- |
| *„Mir fehlt noch etwas zum Denken“* | kein Key und kein lokales Modell | einen der Wege darunter wählen; mehr dazu: [Einrichten](einrichten.md) |
| *„Volle Privatsphäre ist an. Dafür brauche ich eine KI auf deinem PC“* | ein Key hilft hier nicht | darunter *KI laden* drücken, oder Full Privacy ausschalten |
| *„Deine KI wird geladen, 62 %“* | der Download läuft noch | warten; du kannst inzwischen weitermachen |
| *„Gerade kein Internet“* | Windows sieht kein Netz | deine Frage liegt wieder im Eingabefeld; darunter steht, was ohne Internet geht ([mehr dazu](einrichten.md#ohne-internet)) |
| *„Der Anbieter war nicht erreichbar“* | der Anbieter hat eine Störung, oder die Verbindung ist kurz weg | noch einmal versuchen |
| *„Kein Internet, darum konnte ich den Schlüssel nicht prüfen“* | der Key ist noch nicht gespeichert | mit Internet noch einmal *Verbinden* drücken |
| *„Das Limit des Anbieters ist erreicht“* | der kostenlose Tarif ist gerade aufgebraucht | kurz warten, oder unter *Konto* einen zweiten Anbieter eintragen und *Bei Limit wechseln* einschalten |
| *„Der Anbieter hat den API-Key abgelehnt“* | Key falsch, abgelaufen oder widerrufen | beim Anbieter einen neuen Key anlegen, unter *Konto* ersetzen |
| *„Das sieht nicht nach einem Key aus“* | es wurde etwas anderes oder nur ein Teil kopiert | den ganzen Code beim Anbieter noch einmal kopieren; einer von Groq beginnt mit `gsk_` |
| *„Die lokale KI antwortet nicht“* | Ollama läuft nicht | Ollama starten, dann *Konto → Neu suchen* |
| *„Antwort abgebrochen“* | die Verbindung zum Anbieter ist mitten im Text gerissen | noch einmal fragen; der Teil, der schon da war, bleibt stehen |
| *„Full Privacy ist an — Cloud-KI ist gesperrt“* | Full Privacy erlaubt nur lokale KI | lokales Modell wählen oder Full Privacy aus |

## Die KI auf deinem PC lädt oder startet nicht

| Was du siehst | Was hilft |
| --- | --- |
| *„Der Download ist abgebrochen“* | Internet prüfen, dann *Weiter laden*. Was schon da ist, bleibt liegen |
| *„Zu wenig Platz“* | Platz schaffen und noch einmal klicken. Orynex lässt dabei etwas Reserve für Windows |
| *„Für eine eigene KI hat dieser PC zu wenig Arbeitsspeicher“* | nimm die stärkere KI aus dem Internet, mit einem kostenlosen Key: [Einrichten](einrichten.md). Ist Full Privacy an, geht das erst, wenn du es ausschaltest |
| *„Auf diesem PC fehlt der App-Installer von Windows“* | *App-Installer* aus dem Microsoft Store holen und noch einmal klicken |
| *„Die Datei kam beschädigt an“* | noch einmal laden. Löscht dein Virenschutz sie sofort wieder, hilft das nicht; dann ist die KI aus dem Internet der Weg |
| *„Die KI ist geladen, startet aber nicht“* | PC neu starten und noch einmal versuchen |
| *„Gerade kein Internet. Die KI holen wir später“* | später noch einmal drücken. *Trotzdem versuchen* geht auch, denn manchmal irrt sich Windows |

## Die Einrichtung ist weg

Hast du sie mit × geschlossen, findest du sie unter *Hilfe*, ganz unten: *Einführung starten*. Solange noch keine KI eingerichtet ist, steht auf der Insel auch *Einrichten*.

## Eine Funktion fehlt oder ist grau

- **Ihr Add-on ist aus.** Unter *Add-ons* einschalten. Was aus ist, läuft gar nicht und wird der KI nicht angeboten. Seit 1.13 gilt das für alles von Spotify: Ist es aus, startet Orynex dort auch keine Musik.
- **Sie braucht eine Einrichtung**, z. B. Mail, Kalender oder Websuche. Unter *Was Orynex darf → Geht gerade nicht* steht der Grund, mit dem Weg zum Einrichten.
- **Full Privacy ist an.** Dann sind Websuche, Wetter, News, Mail, Kalender und GitHub aus. Die Spracheingabe auch, außer du hast das [Verstehen auf diesem PC](hoeren.md) geladen.

## Sprache und Mikrofon

- *„Spracheingabe ist aus“*: unter *Einstellungen → Privatsphäre* einschalten.
- *„Der Zugriff auf das Mikrofon wurde abgelehnt“*: Zwei Stellen fragen getrennt, der Schalter in Orynex und Windows selbst. Unter *Windows-Einstellungen → Datenschutz und Sicherheit → Mikrofon* den Zugriff für Desktop-Apps erlauben.
- *„Das Verstehen auf diesem PC ist noch nicht geladen“*: Du hast *Auf diesem PC* gewählt. Lade es dort, oder wähl *Im Internet*. Lädt oder startet es nicht: [Ohne Internet sprechen](hoeren.md#wenn-es-nicht-startet).
- Die Sprechtaste `Pause` fehlt auf vielen Laptops. Unter *Einstellungen → Verhalten → Sprechtaste* eine andere Taste eintragen.

## Tastenkürzel greifen nicht

Ist eine Kombination schon von einem anderen Programm belegt, bleibt die bisherige aktiv, und Orynex sagt es. Unter *Einstellungen → Verhalten* eine andere wählen. Beim Not-Aus steht der Hinweis oben auf der Seite: *Anderes Kürzel wählen* führt gleich zum richtigen Feld, *Schließen* räumt ihn weg.

**Bis 0.13:** Wer Orynex per Klick auf die Leiste geöffnet hat, konnte unter *Verhalten* kein Kürzel aufnehmen — die Tasten gingen an das Programm dahinter. Ab 0.14 behoben; in 0.13 Orynex stattdessen mit dem Tastenkürzel öffnen.

## Ein Widget zeigt nichts

Meist fehlt der Ort oder der Kalender, oder Full Privacy ist an. Das Widget sagt selbst, was fehlt: [Widgets](widgets.md#wenn-etwas-fehlt). Ist ein Widget ganz weg, ist vielleicht ein [Modus](modi.md) an, der es ausblendet.

## Orynex sitzt auf dem falschen Bildschirm

*Einstellungen → Darstellung → Orynex wohnt auf*: [Zwei Bildschirme](bildschirme.md).

## Orynex startet nicht mit Windows

*Einstellungen → Verhalten → Mit Windows starten.* Ist der Schalter gesperrt, ist Orynex in Windows ausgeschaltet: *Windows-Einstellungen → Apps → Autostart*. Mehr dazu: [Einrichten](einrichten.md#mit-windows-starten).

## Orynex ruckelt oder macht den PC langsam

*Einstellungen → Darstellung → Sparsam*: [was das umstellt](sparsam.md).

## Ein Spiel ruckelt

Sag im Spiel *„Mein Spiel ruckelt“*, oder drück unter *Einstellungen → Spiel ruckelt* auf *Warum ruckelt es?*: [was Orynex dann misst](spiele.md#mein-spiel-ruckelt).

## Der bewegte Hintergrund steht still

Das macht er oft mit Absicht, zum Beispiel auf Akku oder mit *Sparsam*. Der Grund steht unter den Kacheln: [Hintergründe](hintergruende.md#bewegt-von-orynex-gezeichnet).

## OBS antwortet nicht, oder alles bleibt versteckt

[Live gehen: wenn etwas nicht klappt](live.md#wenn-etwas-nicht-klappt).

## Das Glas zeigt nicht mehr, was dahinter liegt

Unter dem Schalter in *Einstellungen → Darstellung* steht, warum: ein Programm füllt den ganzen Bildschirm, Windows spart Energie, oder es geht auf diesem PC gerade nicht ([mehr dazu](sparsam.md)). Auf einem zweiten Bildschirm haben Mini-Fenster immer Milchglas.

## „Zu wenig Arbeitsspeicher, um darin nachzusehen“

Das steht im Selbsttest bei *Notizen und Dokumente*, wenn eine KI auf deinem PC läuft und kaum Speicher frei ist. Orynex antwortet dann ohne deine Notizen. Schließ ein Programm, dann geht es wieder.

## Eine Aufgabe ist nur „teilweise“ fertig

Unter *Aufgaben* steht, was fehlt und warum: [Aufgaben, vom Plan bis zum Bericht](aufgaben.md#teilweise-erledigt).

## Ein Vorschlag für einen Ordner lässt sich nicht übernehmen

Orynex nennt dir den Grund und hat dann nichts angefasst. Meist wurde eine Datei seitdem geändert oder ist gerade offen: schließ sie, oder frag noch einmal. *„Der Ordner ist gerade nicht dort, wo er war“* heißt oft, dass ein Stick oder ein Laufwerk fehlt ([mehr dazu](ordner.md)).

## Alles zurück holt nicht alles

Orynex nennt die Dateien, die geblieben sind. Du hast sie seitdem selbst geändert, sie sind gerade offen, oder ein späterer Vorschlag wartet zuerst: [Alles zurück](ordner.md#alles-zurück).

## Ein verbundener Dienst antwortet nicht

Auf der Seite *Verbindungen* steht in seiner Zeile, was fehlt oder zuletzt nicht geklappt hat. Fehlt der Schlüssel oder die Anmeldung, führt *Weiter* dorthin. Was du freigegeben hast, bleibt ([mehr dazu](verbindungen.md)).

## Das Terminal sagt nicht Bescheid

Steht *Sag Bescheid* in der Leiste über dem Terminal auf an? Dann war der Befehl vielleicht kürzer als eine Minute, du hast gerade hingesehen, oder es ist Ruhezeit ([mehr dazu](terminal.md#sag-bescheid)).

## Eine Meldung von Orynex ist weg

Offenes steht in der Liste auf der Insel, die letzten Meldungen unter *Einstellungen → Von sich aus melden*: [Meldungen auf der Insel](meldungen.md).

## Orynex sieht die Benachrichtigungen anderer Apps nicht

Das Lesen muss unter *Einstellungen → Privatsphäre* eingeschaltet sein, und Windows fragt beim ersten Mal noch einmal selbst um Erlaubnis.

## Updates

| Meldung | heißt |
| --- | --- |
| *„GitHub hat gerade keine Update-Info geliefert“* | Problem auf GitHubs Seite; später noch einmal versuchen |
| *„GitHub ist gerade nicht erreichbar“* / *„Der Download brach ab“* | Internetverbindung prüfen, noch einmal versuchen |
| *„Das Update trägt keine gültige Signatur“* | Orynex installiert es absichtlich nicht; bitte melden ([Sicherheit](../../SECURITY.md)) |
| Windows fragt nach einem Admin-Passwort | normal: Orynex liegt in `Program Files` ([warum](installieren.md#3--der-installer)) |

## Anrufe kommen nicht an

Die Seite *Anruf* zeigt oben den Status. Steht dort *„nicht angemeldet seit …“*, hat Orynex die Verbindung zum Anruf-Server verloren (oft nach einem WLAN-Wechsel) und meldet sich von selbst neu an. Steht dort *„meldet sich an … stimmen Konto und Passwort?“* länger als eine halbe Minute, stimmt die Anmeldung nicht.

## „Die Anzeige war abgestürzt. Ich habe mich neu gestartet.“

Der Teil von Windows, der Orynex zeichnet, ist abgestürzt, meist weil der Arbeitsspeicher voll war. Orynex hat sich selbst neu gestartet; Chats, Einstellungen und Notizen sind da. Nur was gerade im Eingabefeld stand, kann weg sein, dann sagt Orynex es dazu. Passiert es zweimal in einer Stunde, fragt ein Fenster, ob Orynex enden soll. *Nein* heißt: weiter versuchen. Schließ am besten ein paar Programme.

## Orynex reagiert gar nicht mehr

1. Rechtsklick auf das Orynex-Symbol im Infobereich der Taskleiste (oft versteckt unter `^`) → *Beenden* (bis 0.13: *Quit*). Ab 0.14 steht *Beenden* auch unten in der Seitenleiste.
2. Hilft das nicht: Task-Manager → *Orynex* → *Task beenden*.
3. Orynex neu starten.

## Fehler melden

Ab Version 0.14 erstellt *Protokoll → Fehlerbericht erstellen* eine Datei in deinem Download-Ordner: die Protokolle der letzten drei Tage (Keys und Geheimnisse geschwärzt), den Selbsttest und die Version, **ohne** Chats, Einstellungen oder Keys. Es wird nichts automatisch verschickt.

Fehler meldest du unter [Issues](https://github.com/70cacao/Orynex/issues). Sicherheitslücken bitte **nicht** öffentlich: siehe [SECURITY.md](../../SECURITY.md).
