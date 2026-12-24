# Bekannte Grenzen

[English](../en/limits.md) · [Übersicht](../README.md)

Was Orynex in Version 1.12 bewusst noch nicht kann oder wo es ein Risiko gibt, das wir kennen und in Kauf nehmen. Lieber hier als überrascht.

| Grenze | Warum |
| --- | --- |
| Der Installer ist nicht signiert; Windows SmartScreen warnt beim ersten Start ([was tun](installieren.md#2--die-warnung-von-windows-der-computer-wurde-durch-windows-geschützt)). Die Prüfsummen stehen auf der Release-Seite neben jeder Datei, die Updates selbst sind signiert. | ein Zertifikat kostet jedes Jahr; Orynex ist ein Privatprojekt |
| Installation und jedes Update brauchen ein Admin-Passwort. | Orynex liegt in `Program Files`, damit kein Programm es verändern kann; darauf stützt sich der Hilfsdienst für Admin-Aktionen |
| Anthropic und Google Gemini sind nur mit automatischen Tests geprüft, nicht mit einem echten Key. OpenAI und xAI laufen über denselben Weg wie Groq. | kein Key zum Testen |
| NVIDIA nimmt keinen neuen Key mehr an. | NVIDIAs Bedingungen erlauben den kostenlosen Zugang nur zum Entwickeln |
| Von unterwegs (Telegram, Anruf) geht es nur, solange dein PC an ist und Orynex läuft. | Orynex hat keinen Server; alles läuft auf deinem PC |
| Anrufe laufen über die Linphone-App und zwei Gratis-Konten, nicht über eine eigene Handy-App oder eine Telefonnummer. | keine Kosten, kein Server |
| Rückgängig gilt für das, was Orynex in seinen eigenen Daten anlegt (Regel, Tracker-Eintrag, Timer, Notiz, Gemerktes), und für Dateien, die es gespeichert hat, sieben Tage lang. Eine gesendete Mail oder ein beendetes Programm holt es nicht zurück. | ein Rückweg, der nicht sicher hält, wäre ein falsches Versprechen |
| *Stopp* hält das Warten auf die KI sofort an; ein Werkzeug, das schon läuft, läuft zu Ende. | ein halb ausgeführtes Werkzeug wäre schlimmer |
| Aufgaben laufen nur, solange Orynex läuft. Nach einem Neustart steht eine laufende Aufgabe als *unterbrochen* da und wird nicht fortgesetzt; ein Schritt, der etwas geändert hat und dessen Ende fehlt, heißt *unklar* und wird nie von selbst wiederholt. | nichts soll aus Versehen zweimal passieren |
| Große Aufgaben mit einem Gratis-Tarif dauern. Sie warten, bis der Anbieter wieder antwortet. | der Anbieter begrenzt, wie viel umsonst ist |
| Widgets sind auf zwei Bildschirmen, während eines echten Spiels und mit echten Daten (Wetter, Kalender, laufendes Lied) noch nicht ausprobiert. Ein einfarbiger Windows-Hintergrund bekommt mit *Automatisch* immer weiße Schrift mit Schatten. | zum Testen hing nur ein Bildschirm am PC |
| Orynex braucht mit Leiste, Insel und Glas rund 410 MB Arbeitsspeicher (gemessen mit 1.11), fünf Widgets rund 50 bis 75 MB dazu. Nach einer Frage braucht das Gedächtnis für zehn Minuten rund 550 MB obendrauf. Version 1.10.0 ist einmal nach fast einem Tag auf mehrere GB gewachsen; ein Neustart von Orynex gibt den Speicher frei. | das Ziel sind 300 MB; die Ursache des Wachsens wird noch gesucht |
| Bei Google kannst du dich im Browser von Orynex nicht anmelden. Ein Knopf öffnet die Seite in deinem normalen Browser. | Google erlaubt die Anmeldung in eingebauten Browsern nicht |
| Lokale Modelle sind langsamer und ungenauer als große Cloud-Modelle. Ohne Grafikkarte dauert die erste Bitte, die ein Werkzeug braucht, rund anderthalb bis drei Minuten. | die Dauer ist aus dem gemessenen Lesetempo eines Laptops gerechnet |
| Eigene Verbindungen (MCP, OpenAPI) sind experimentell. | die Rechte sind geprüft (keine Verbindung erweitert still, was Orynex darf), aber kaum mit echten Servern benutzt |
| Die Deinstallation lässt Daten und Keys absichtlich liegen; alles zusammen löscht *Einstellungen → Alles löschen* ([mehr dazu](rechte-und-daten.md#daten-sichern-und-löschen)). | damit eine Neuinstallation deinen Verlauf wiederfindet |
| Mail: Outlook.com- und Hotmail-Konten gehen nicht. | Microsoft hat die Anmeldung per Passwort abgeschaltet |
| Was eine Cloud-KI mit deinen Nachrichten tut, regeln die Bedingungen deines Anbieters. Mit lokaler KI und Full Privacy geht nichts raus. | Orynex hat keinen eigenen Server und sieht nichts davon |
