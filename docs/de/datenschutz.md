# Datenschutzerklärung von Orynex

[English](../en/privacy.md) · [Übersicht](../README.md)

*Für das Windows-Programm Orynex, ab Version 1.20. Stand: Dezember 2026. Die Webseite hat [ihre eigene Erklärung](https://orynex.pages.dev/datenschutz).*

## Kurz gesagt

- **Wir bekommen von Orynex nichts.** Es gibt keinen Orynex-Server, kein Konto, keine Telemetrie, keine Werbung und keinen Fehlerbericht, der irgendwohin geschickt wird.
- **Deine Daten liegen auf deinem PC:** Chats, Gedächtnis, Einstellungen, Regeln, Notizen.
- **Etwas verlässt deinen PC, wenn ein Dienst, den du gewählt hast, es für deinen Wunsch braucht,** vor allem der KI-Anbieter, dessen Schlüssel du eingetragen hast. Die Tabelle unten nennt jeden.
- **Mit einer KI auf deinem PC und *Full Privacy* an** schickt Orynex nichts an eine KI, eine Cloud oder einen Webdienst.

## Wer verantwortlich ist

Orynex kommt von Micha Noel Donges, Deutschland. Anschrift und E-Mail: [Impressum](https://orynex.pages.dev/impressum). Für Sicherheitslücken: [SECURITY.md](../../SECURITY.md).

Weil wir keine deiner Daten bekommen, können wir auch keine lesen, weitergeben oder löschen. Die Dienste unten verarbeiten, was sie bekommen, nach ihren eigenen Bedingungen, in deinem Konto bei ihnen. Sie sind nicht unsere Auftragsverarbeiter.

## Was außerhalb deines PCs verarbeitet wird

Nichts aus dieser Tabelle passiert, bevor du es einrichtest, danach fragst oder den Knopf dafür drückst. Die Verbindungen gehen verschlüsselt hinaus (HTTPS oder TLS); ein Server in deinem Heimnetz, den du selbst einträgst, kann auch ohne arbeiten.

| Wofür | Was geschickt wird | An wen |
| --- | --- | --- |
| **Antworten der KI** | deine Nachricht, das bisherige Gespräch, was Orynex sich gemerkt hat und zur Frage passt, Dateien und Bilder, die du anhängst, und was Orynex für die Antwort gelesen hat (zum Beispiel eine Mail, einen Termin, eine Webseite, den eingerahmten Teil des Bildschirms, eine Datei in einem freigegebenen Ordner) | der KI-Anbieter, dessen Schlüssel du eingetragen hast: [Groq](https://groq.com/privacy-policy), [OpenAI](https://openai.com/policies/privacy-policy/), [Anthropic](https://www.anthropic.com/legal/privacy), [Google Gemini](https://policies.google.com/privacy), [xAI](https://x.ai/legal/privacy-policy), [OpenRouter](https://openrouter.ai/privacy), [NVIDIA](https://www.nvidia.com/en-us/about-nvidia/privacy-policy/) oder [Cloudflare](https://www.cloudflare.com/privacypolicy/). Mit einer KI auf deinem PC: niemand |
| **Wissen, woran du arbeitest** | mit jeder Frage der Name des Programms, das vorne ist, und einige der letzten Stunde, nie, was darin steht, keine Fenstertitel, keine Tasten. **Von Anfang an an**; der erste Start sagt es, und *Einstellungen → Weiß, woran du gerade arbeitest* schaltet es ab | derselbe KI-Anbieter. Mit einer KI auf deinem PC: niemand |
| **Spracheingabe und Diktat** | die Aufnahme, nur solange du die Taste hältst | Groq. Mit *Auf diesem PC*: niemand |
| **Vorlesen** | der Text, der vorgelesen wird | [ElevenLabs](https://elevenlabs.io/privacy-policy), nur wenn du es wählst. Sonst eine Stimme auf deinem PC |
| **Websuche** | die gesuchten Wörter | [Tavily](https://www.tavily.com/privacy), dessen Schlüssel du eingetragen hast |
| **Eine Webseite lesen**, nach der du fragst | nur die Anfrage selbst | diese Seite |
| **Bilder suchen** | die gesuchten Wörter | [Wikimedia Commons](https://foundation.wikimedia.org/wiki/Policy:Privacy_policy); öffnest du die Suche im Browser, [DuckDuckGo](https://duckduckgo.com/privacy) oder Bing |
| **Wetter** | der Ort, den du eingetragen hast, und seine Koordinaten | [OpenStreetMap](https://osmfoundation.org/wiki/Privacy_Policy) (sucht den Ort einmal), [Open-Meteo](https://open-meteo.com/en/terms) |
| **Liedtexte** | Titel und Künstler des laufenden Lieds | LRCLIB |
| **Nachrichten, Wechselkurse, Kalender-Links** | nur die Anfrage selbst | die Seiten, deren Feeds oder Links du eingetragen hast; die Europäische Zentralbank |
| **Mail** | deine Anmeldung, und Mails, die du nach deinem Ja verschickst | dein eigener Mail-Anbieter |
| **Kalender** | deine Anmeldung, und Termine, die du nach deinem Ja einträgst | [Google](https://policies.google.com/privacy) oder Cal.com |
| **Orynex am Handy** | deine Nachrichten und die Antworten | [Telegram](https://telegram.org/privacy), über deinen eigenen Bot; diese Chats sind nicht Ende-zu-Ende verschlüsselt. In deinem Heimnetz: niemand |
| **Anrufe** | was im Anruf gesprochen wird | [Linphone](https://www.linphone.org/en/privacy-policy/), mit deinen zwei Konten |
| **Dienste, die du verbindest** (zum Beispiel Notion, GitHub) | was Orynex diesen Dienst fragt, und nur, was du angekreuzt hast | dieser Dienst |
| **Updates, Hintergründe aus der Galerie** | nur die Anfrage selbst, wenn du den Knopf drückst | [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) |
| **Eine KI, eine Stimme oder das Verstehen für deinen PC** | nur die Anfrage selbst, wenn du den Knopf drückst | [Hugging Face](https://huggingface.co/privacy), GitHub oder das Programm, das die KI ausführt (zum Beispiel Ollama) |
| **Andere Programme installieren oder aktualisieren** | die Namen der Programme, wenn du den Knopf drückst oder ja dazu sagst | winget, das zu Windows gehört; bei Paketen für Entwickler npm oder PyPI |

Wie bei jeder Verbindung sieht ein Dienst auch deine IP-Adresse. Wie lange ein Dienst behält, was er bekommen hat, und ob er seine KI damit trainiert, bestimmt dieser Dienst; bei kostenlosen Angeboten erlauben sich KI-Anbieter oft mehr als bei bezahlten. Ihre Erklärungen sind oben verlinkt.

## Was auf deinem PC bleibt

| Was | Wie lange |
| --- | --- |
| Chats, Gedächtnis, Regeln, Tracker, Notizen, Kontakte | bis du sie löschst |
| Liste, was Orynex getan hat | die letzten 1.000 Einträge |
| Welche Programme du wann benutzt, um Gewohnheiten zu lernen. Keine Fenstertitel, keine Tasten, keine Zwischenablage | 14 Tage; was daraus gelernt wurde, bis du es löschst |
| Alte Fassungen von Dateien, die Orynex geändert hat, für *Rückgängig* | 7 Tage |
| Protokolldateien | 7 Tage |
| Kopie deiner Daten vor einem Update | höchstens zwei, höchstens 30 Tage |
| Mitschnitt ganzer Anfragen, um Fehler zu finden | nur, wenn du ihn einschaltest, bis du ihn löschst |
| Aufnahmen deiner Stimme, Bilder vom Bildschirm | werden nicht gespeichert |

Ist *Glas zeigt, was dahinter liegt* an, liest Orynex den Bildschirm direkt hinter seinem eigenen Glas. Diese Bilder bleiben auf der Grafikkarte: nicht gespeichert, nicht verschickt, von keiner KI gesehen.

## Schlüssel und Passwörter

API-Schlüssel, App-Passwörter und Anmeldungen liegen im **Windows-Anmeldeinformationstresor** und sonst nirgends: nicht in einer Einstellungsdatei, nicht im Protokoll, nicht in einer Sicherung. Ein Schlüssel geht nur an den Dienst, zu dem er gehört, nie an die KI. Meldest du dich im Browser bei einem Dienst an, sieht Orynex dein Passwort nie.

## Was du bestimmst

- **Wer antwortet:** ein Anbieter deiner Wahl oder eine KI auf deinem PC (*Konto*).
- ***Full Privacy*** (*Konto*) hält mit einem Schalter alles an, was an eine KI, eine Cloud oder einen Webdienst ginge. Was du selbst im Browser oder in einem anderen Programm öffnest, gehört nicht dazu, Updates anderer Programme auch nicht; die Karte sagt es vorher.
- **Jedes Recht hat seinen Schalter,** mit dem, was es erlaubt, und wann es zuletzt benutzt wurde, auf der Seite *Was Orynex darf*.
- **Verschicken, Löschen und Kaufen fragen dich jedes Mal.** Die einzige Ausnahme ist eine Regel, die du selbst für Adressen auf deiner eigenen Liste gemacht hast.
- **Sehen, was hinausging:** *Einstellungen → Privatsphäre* nennt die Verbindungen seit dem Start.
- **Löschen:** einzelne Einträge unter *Gedächtnis*, ganze Bereiche unter *Einstellungen → Daten*, jeden Schlüssel und jede Verbindung unter *Konto*. *Einstellungen → Alles löschen* nimmt Chats, Gedächtnis, Einstellungen und jeden Schlüssel von Orynex weg.
- **Mitnehmen:** Datenbank und Einstellungen lassen sich dort als ZIP sichern, ohne Schlüssel.

Was ein Dienst schon bekommen hat, löschst du dort, in deinem Konto bei ihm. Wo auf deinem PC genau was liegt und wie du alles entfernst: [Was Orynex darf, und deine Daten](rechte-und-daten.md#daten-sichern-und-löschen).

## Daten anderer Leute

Lässt du Orynex eine Mail lesen oder einen Kontakt speichern, können das Daten von anderen sein. Sie bleiben nach denselben Regeln auf deinem PC und gehen nur an deinen KI-Anbieter, wenn eine Antwort sie braucht. Gib bitte nur weiter, was du weitergeben darfst.

## Deine Rechte

Du hast gegenüber jedem, der deine Daten verarbeitet, die Rechte aus der DSGVO: Auskunft, Berichtigung, Löschung, Einschränkung, Übertragbarkeit und Widerspruch. Gegenüber den Diensten oben nutzt du sie dort. Schreibst du uns, verwenden wir deine Nachricht nur, um sie zu beantworten. Beschweren kannst du dich bei einer Datenschutzbehörde; für uns ist das [Bayerische Landesamt für Datenschutzaufsicht](https://www.lda.bayern.de) zuständig.

## Änderungen

Schickt eine neue Version etwas anderes oder an jemand anderen, steht es hier und in den Notizen dieser Version. Ältere Fassungen dieser Seite stehen im [Verlauf auf GitHub](https://github.com/70cacao/Orynex/commits/main/docs/de/datenschutz.md).
