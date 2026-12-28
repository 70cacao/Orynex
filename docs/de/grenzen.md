# Bekannte Grenzen

[English](../en/limits.md) · [Übersicht](../README.md)

Was Orynex in Version 1.20 bewusst noch nicht kann oder wo es ein Risiko gibt, das wir kennen und in Kauf nehmen. Lieber hier als überrascht.

| Grenze | Warum |
| --- | --- |
| Der Installer ist nicht signiert; Windows SmartScreen warnt beim ersten Start ([was tun](installieren.md#2--die-warnung-von-windows-der-computer-wurde-durch-windows-geschützt)). Die Prüfsummen stehen auf der Release-Seite neben jeder Datei, die Updates selbst sind signiert. | ein Zertifikat kostet jedes Jahr; Orynex ist ein Privatprojekt |
| Installation und jedes Update brauchen ein Admin-Passwort. | Orynex liegt in `Program Files`, damit kein Programm es verändern kann; darauf stützt sich der Hilfsdienst für Admin-Aktionen |
| Anthropic und Google Gemini sind nur mit automatischen Tests geprüft, nicht mit einem echten Key. OpenAI und xAI laufen über denselben Weg wie Groq. | kein Key zum Testen |
| NVIDIA nimmt keinen neuen Key mehr an. | NVIDIAs Bedingungen erlauben den kostenlosen Zugang nur zum Entwickeln |
| Von unterwegs (Telegram, Anruf) geht es nur, solange dein PC an ist und Orynex läuft. | Orynex hat keinen Server; alles läuft auf deinem PC |
| Anrufe laufen über die Linphone-App und zwei Gratis-Konten, nicht über eine eigene Handy-App oder eine Telefonnummer. | keine Kosten, kein Server |
| Rückgängig gilt für das, was Orynex in seinen eigenen Daten anlegt (Regel, Tracker-Eintrag, Timer, Notiz, Gemerktes), und für Dateien, die es gespeichert, umbenannt oder in einem Projekt oder freigegebenen Ordner geändert hat, sieben Tage lang. Eine gesendete Mail oder ein beendetes Programm holt es nicht zurück. | ein Rückweg, der nicht sicher hält, wäre ein falsches Versprechen |
| PDFs liest Orynex nur in einem [Ordner, den du freigibst](ordner.md). Es erkennt den Text aus dem Bild der Seite, dabei kann eine Ziffer falsch sein. | in Rechnungen stehen Adresse und Kontonummer, und das geht an deinen KI-Anbieter. Sieh bei Beträgen kurz nach |
| Ein Vorschlag für einen Ordner hat höchstens 200 Dateien, und es gibt ihn nur im Chat, nicht in Aufgaben, Regeln und Anrufen. Ordner auf einem anderen Gerät im Netz gehen noch nicht. | einen Vorschlag muss jemand ansehen, und eine längere Liste liest niemand |
| *Stopp* hält das Warten auf die KI sofort an; ein Werkzeug, das schon läuft, läuft zu Ende. | ein halb ausgeführtes Werkzeug wäre schlimmer |
| Aufgaben laufen nur, solange Orynex läuft. Nach einem Neustart steht eine laufende Aufgabe als *unterbrochen* da und wird nicht fortgesetzt; ein Schritt, der etwas geändert hat und dessen Ende fehlt, heißt *unklar* und wird nie von selbst wiederholt. | nichts soll aus Versehen zweimal passieren |
| Große Aufgaben mit einem Gratis-Tarif dauern. Sie warten, bis der Anbieter wieder antwortet. | der Anbieter begrenzt, wie viel umsonst ist |
| Mit zwei Bildschirmen wohnt Orynex auf einem. Eine zweite Leiste oder Insel gibt es nicht, und das automatische Ausblenden der Taskleiste gilt in Windows für alle Bildschirme ([mehr dazu](bildschirme.md)). | ein Zuhause, das stimmt, statt zwei halber |
| An echten zwei Bildschirmen und auf einem schwachen PC (8 GB, ohne Grafikkarte) ist 1.14 noch nicht ausprobiert. Die Größen von 100 bis 200 % sind gerechnet. | zum Testen gab es nur einen Bildschirm und einen starken PC |
| Läuft auf dem Zuhause ein randloses Spiel und du klickst auf den anderen Bildschirm, kommen Leiste und Insel über dem Spiel wieder hervor. | Orynex achtet dabei nur auf das Programm, das vorn ist |
| Solange das Glas zeigt, was dahinter liegt, fehlen Leiste, Insel und Mini-Fenster auf Screenshots und beim Bildschirm-Teilen. | sonst sähe sich das Glas selbst; der Schalter steht unter *Einstellungen → Darstellung* |
| Bei großen Zielen erkennt Orynex nur eine Zahl in Ziffern vor einer Sache. Ohne Häkchen und immer von unterwegs sucht es zuerst 15 ([mehr dazu](aufgaben.md)). | im Zweifel soll eine Aufgabe nicht aus Versehen kleiner werden |
| *Ja, bis das Netz zurück ist* gilt nur für den Chat, nicht für Aufgaben, Wächter und Regeln. | die fragen weiter den Anbieter aus deinen Einstellungen |
| *„Räum meinen PC auf“*: Dass es um deinen PC geht, erkennt Orynex an Worten wie *mein PC*, *mein Speicher* oder *meine Downloads*. Fehlen sie, sieht die [Aufgabe](aufgaben.md) nicht zuerst nach. | was Orynex dabei liest, geht an deinen KI-Anbieter; im Zweifel liest es lieber nichts |
| Widgets sind auf zwei Bildschirmen, während eines echten Spiels und mit echten Daten (Wetter, Kalender, laufendes Lied) noch nicht ausprobiert. Ein einfarbiger Windows-Hintergrund bekommt mit *Automatisch* immer weiße Schrift mit Schatten. | wie oben: nur ein Bildschirm zum Testen |
| Orynex braucht mit Leiste, Insel und Glas rund 410 MB Arbeitsspeicher (gemessen mit 1.11; 1.14 in Ruhe, ohne Leiste und Glas: 305 MB), fünf Widgets rund 50 bis 75 MB dazu. Nach einer Frage braucht das Gedächtnis für zehn Minuten rund 550 MB obendrauf. Version 1.10.0 ist einmal nach fast einem Tag auf mehrere GB gewachsen; ein Neustart von Orynex gibt den Speicher frei. | das Ziel sind 300 MB; die Ursache des Wachsens ist seit 1.12 sehr wahrscheinlich behoben, ein ganzer Tag ist aber noch nicht gemessen |
| [Modi](modi.md) lassen sich noch nicht auf das Rad legen. Sie blenden Widgets aus, bringen aber keine eigenen mit, und was ihre Schritte gestartet haben, bleibt offen. | ein Programm von selbst zu schließen, könnte deine Arbeit kosten |
| Beim [Live-Gehen](live.md) stoppt Orynex nur seine eigenen Meldungen, nicht die anderer Programme. | das kann nur Windows, mit *Nicht stören* |
| Live gehen kann Orynex nur mit OBS auf demselben PC, ab OBS 28. Fängst du direkt in OBS an, merkt Orynex es nicht. | das Passwort und der Weg zu OBS bleiben so auf diesem PC, und von selbst sieht Orynex nicht nach |
| Sprachnachrichten aus Telegram und Anrufe kommen über fremde Server auf deinen PC, auch wenn Orynex sie dann [hier versteht](hoeren.md). | so arbeiten Telegram und die Anrufe |
| Versteht dich dein PC, teilt er lange Aufnahmen in den Pausen. Sprichst du lange ohne Atempause, kann an so einer Stelle ein Wort falsch sein. | am Stück bräuchte er für lange Aufnahmen viel länger |
| *„Mein Spiel ruckelt“* misst nur Spiele, die den ganzen Bildschirm füllen, und sieht keine einzelnen kurzen Hänger ([mehr dazu](spiele.md#mein-spiel-ruckelt)). | gemessen werden zehn Sekunden im Schnitt |
| Das [Rad je Programm](rad.md) kennt neun feste Kürzel für bestimmte Browser, Editoren und Ordner. Eigene Kürzel gibt es nicht. | dieselbe Taste tut in einem anderen Programm etwas ganz anderes |
| Bei Google kannst du dich im Browser von Orynex nicht anmelden. Ein Knopf öffnet die Seite in deinem normalen Browser. | Google erlaubt die Anmeldung in eingebauten Browsern nicht |
| Lokale Modelle sind langsamer und ungenauer als große Cloud-Modelle. Ohne Grafikkarte dauert die erste Bitte, die ein Werkzeug braucht, rund anderthalb bis drei Minuten. | die Dauer ist aus dem gemessenen Lesetempo eines Laptops gerechnet |
| Einen Termin sagt Orynex einmal an, frühestens 45 Minuten vorher, und kurz davor nicht noch einmal. *In 10 Minuten nochmal* holt die Meldung zurück ([mehr dazu](meldungen.md)). | jede Meldung kommt nur einmal, damit es nicht nervt |
| Eine Meldung auf der Insel merkt nicht von selbst, dass sich die Sache erledigt hat, etwa ein leerer Akku nach dem Einstecken. Mit × ist sie weg, sonst spätestens nach einem Tag. Nur Meldungen über ein Terminal gehen von selbst. | Orynex sagt nur Neues und sieht nicht laufend nach, ob Altes noch stimmt |
| [*Sag Bescheid*](terminal.md#sag-bescheid) meldet lieber einmal zu wenig. *Fertig* heißt nicht *geklappt*. | Orynex sieht nur, dass etwas zu Ende ist, nicht wie |
| [*Nur Ton*](browser.md) spart Arbeit für die Grafikkarte, keine Daten. | was geladen wird, entscheidet die Seite |
| *„Was kannst du?“* und klare Fragen nach einer Fähigkeit beantwortet Orynex aus seiner eigenen Liste. Bei allen anderen Formulierungen antwortet die KI, und die kann sich etwas dazudenken. | lieber einmal zu selten, als einen Auftrag für eine Frage zu halten |
| In der englischen App ist noch einiges deutsch: die Startseite im Handy-Browser und Notizen zu deinen Mails. | diese Texte sind noch nicht übersetzt |
| Am Telefon spricht Orynex mit der Stimme der App-Sprache. Sprichst du eine andere Sprache, klingt die Antwort falsch betont. | die Stimme wird pro App-Sprache gewählt |
| [Verbindungen](verbindungen.md) zu fremden Diensten sind experimentell, auch der eigene Server und die eigene API. | die Rechte sind geprüft (keine Verbindung erweitert still, was Orynex darf), aber kaum mit echten Konten benutzt |
| Google Drive, Slack, Microsoft Teams und WhatsApp lassen sich nicht verbinden. | sie verlangen eine bezahlte Prüfung oder eine Anmeldung als eigene App, oder es gibt keinen Zugang |
| Die Deinstallation lässt Daten und Keys absichtlich liegen; alles zusammen löscht *Einstellungen → Alles löschen* ([mehr dazu](rechte-und-daten.md#daten-sichern-und-löschen)). | damit eine Neuinstallation deinen Verlauf wiederfindet |
| Mail: Outlook.com- und Hotmail-Konten gehen nicht. | Microsoft hat die Anmeldung per Passwort abgeschaltet |
| Was eine Cloud-KI mit deinen Nachrichten tut, regeln die Bedingungen deines Anbieters. Mit lokaler KI und Full Privacy geht nichts raus. | Orynex hat keinen eigenen Server und sieht nichts davon |
