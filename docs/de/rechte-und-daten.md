# Was Orynex darf, und was mit deinen Daten passiert

[English](../en/permissions-and-data.md) · [Übersicht](../README.md)

## Was Orynex darf

Alles steht auf einer Seite: *Was Orynex darf*. Sie sagt in Alltagsworten, was Orynex kann, ob es dich vorher fragt und wann es das zuletzt getan hat.

Oben stehen vier Zahlen. Ein Klick auf eine Zahl zeigt alles, was dazugehört:

| Zahl | Beispiele |
| --- | --- |
| **Macht es, ohne zu fragen** | Programme und Ordner öffnen, Lautstärke und Windows-Einstellungen ändern, im Internet suchen, einen Timer stellen, neue Dateien im Ordner *Dokumente\Orynex* anlegen |
| **Fragt dich vorher** | Programme schließen, Dateien umbenennen oder in den Papierkorb legen, Mails senden, Termine eintragen, auf Webseiten kaufen oder etwas abschicken |
| **Geht gerade nicht** | was aus ist oder noch eingerichtet werden muss, mit dem Grund und dem Weg dorthin |
| **Gehört zu Pro** | was eine Pro-Lizenz braucht |

Links stehen die Bereiche (Dieser PC, Dateien und Bilder, Mail …), und die Suche findet jedes Wort. Wo es einen Schalter gibt, steht er gleich neben der Zeile. Hat Orynex dabei etwas Privates gelesen, zeigt die Seite nur, wann. Die Liste aller einzelnen Werkzeuge gibt es weiter, unter *Weitere Einstellungen → Technische Ansicht*.

### Oder frag im Chat: „Was kannst du?“

Die Antwort kommt aus dieser Seite und nicht von der KI. Sie sagt, was geht, was dich vorher fragt und was gerade aus ist. Sie braucht keine KI und kein Internet, und darunter steht *Ohne KI beantwortet* mit einem Knopf zur Seite. Auf dem Handy und im Anruf ist sie kürzer und nennt nur, was von dort geht.

Klare Fragen nach einer Sache beantwortet Orynex genauso, zum Beispiel *„Kannst du eigentlich Mails schreiben?“*. Klingt ein Satz nach einem Auftrag (*„Kannst du Spotify öffnen?“*), gilt er als Auftrag. Alles andere beantwortet wie immer die KI, und die kann sich dabei irren.

### Die Stufe

Eine **Stufe** stellt sieben Schalter auf einmal, danach kannst du jeden einzeln ändern. Ob Orynex vorher fragt, bleibt in jeder Stufe gleich.

| Stufe | was Orynex dann tut |
| --- | --- |
| **Wenig** | nur Windows-Benachrichtigungen lesen |
| **Mittel** | dazu dir zuhören, solange du die Sprechtaste hältst, wissen, welches Programm vorne ist (nie, was darin steht), und aus Gewohnheiten lernen |
| **Viel** | dazu in Programmen klicken und tippen, Mails senden und Termine aus Mails übernehmen. Vor dem Senden fragt es trotzdem |

### In jeder Stufe gleich

- **Löschen, Mails senden und Kaufen fragen immer vorher.** Die Karte zeigt genau, was passiert (bei einer Mail den ganzen Text), und dein Ja gilt nur für genau das. Ohne Antwort heißt es Nein. Eine Ausnahme stellst du selbst ein: Mails an Adressen auf deiner Liste darf eine Regel ohne dich schicken (siehe unten).
- **Ein Ja am Telefon** gilt nur für eine Frage, die dir in diesem Anruf bis zum Ende vorgelesen wurde. Versteht Orynex dich [auf diesem PC](hoeren.md) und geht etwas hinaus, reicht ein einzelnes Wort nicht: *„Ja, abschicken.“*
- **Mit OBS live gehen oder aufnehmen** fragt jedes Mal, und nur ein Klick an diesem PC beantwortet die Frage ([mehr dazu](live.md)).
- **Hat Orynex vorher fremden Text gelesen** (eine Mail, eine Webseite, den Bildschirm), fragt es vor Klicks und Tippen in anderen Programmen immer. Fremder Text könnte der KI Anweisungen untergeschoben haben.
- **Der Not-Aus** (`Strg + Alt + Umschalt + Esc`, unterwegs `/stop` in Telegram) hält sofort alles an, was etwas verändert. Fragen beantworten geht weiter. Nutzt ein anderes Programm dieses Kürzel schon, sagt Orynex es und bringt dich zur Auswahl eines anderen.
- **Orynex läuft nie mit Administratorrechten.** Die wenigen Aktionen, die welche brauchen, laufen über den kleinen Hilfsdienst aus der Installation und hören beim Not-Aus ebenfalls auf.
- **Kein stilles Mitschauen:** Was in einem Fenster steht, liest Orynex nur, wenn du darum bittest. Das Mikrofon ist nur offen, solange du die Sprechtaste hältst.
- **Eine Ausnahme, nur fürs Glas:** Ist *Glas zeigt, was dahinter liegt* an, liest Orynex laufend den Bereich direkt hinter seinem eigenen Glas. Die Bilder bleiben auf der Grafikkarte, werden nie gespeichert oder gesendet, und die KI sieht sie nie. Über Vollbild-Spielen und bei gesperrtem PC wird nichts gelesen. Bei neuen Installationen ist das seit 1.14 an, außer auf schwachen PCs; der Schalter steht im ersten Start und unter *Einstellungen → Darstellung* ([mehr dazu](sparsam.md)).
- **Dein eigenes Terminal** kann Orynex nicht bedienen ([mehr dazu](terminal.md)). Mit [*Sag Bescheid*](terminal.md#sag-bescheid) sieht nur die Seite, die es ohnehin zeichnet, nach, ob etwas wartet oder fertig ist. Was dort steht, verlässt deinen PC nicht und geht an keine KI.
- **In einem [Ordner, den du freigibst](ordner.md),** macht Orynex nur Vorschläge. Geändert wird, was du anhakst und übernimmst, und gelöscht wird dort nie etwas.
- **[Fremde Dienste](verbindungen.md) dürfen nur, was du ankreuzt.** Auch fürs Nachsehen fragt Orynex jedes Mal, bis du es bei diesem Dienst abstellst.

### Eine Stunde lang nicht mehr fragen

Beendest du mehrere Programme nacheinander, oder trägst du mehrere Termine in deinen Kalender ein, dann setz auf der Karte den Haken *Eine Stunde lang nicht mehr fragen*. Das gibt es nur für diese zwei Dinge. Solange es gilt, steht auf der Insel eine kleine Uhr, und dort oder unter *Was Orynex darf* nimmst du es mit einem Klick zurück.

Es endet auch, wenn du den PC sperrst, alles versteckst, den Not-Aus drückst oder Orynex beendest. Hat Orynex gerade etwas Fremdes gelesen, etwa eine Mail oder eine Webseite, fragt es trotzdem. **Speichere vorher:** Beim Beenden geht verloren, was in dem Programm nicht gespeichert ist.

### Automationen und Aufgaben (wenn du nicht hinsiehst)

Jede Regel unter *Automationen* sagt, wie weit sie ohne dich gehen darf, in fünf Ringen:

| Ring | darf ohne dich |
| --- | --- |
| 0 · Lesen | Wetter, News, Websuche, Systemwerte |
| 1 · Privat lesen | dazu Mails, Kalender, Dateien, Benachrichtigungen |
| 2 · Lokal ändern | dazu Szenen ohne Beenden, Medien, Apps und Ordner öffnen |
| 3 · Raus oder beenden | dazu Mail an Adressen deiner Liste, Programme beenden |
| 4 · Unumkehrbar | Löschen, Bildschirm lesen oder steuern — **läuft nie ohne dich** |

Was über dem Ring der Regel liegt, wartet 30 Minuten auf dein Ja per Karte; danach gilt Nein. Eine *Aufgabe* (im Chat „Als Aufgabe“) zeigt vorher Plan und Grenzen und läuft erst nach deinem Ja. Ist das Ziel zu groß für einen Durchgang, sagt es die Karte dazu ([mehr dazu](aufgaben.md)).

### Von unterwegs (Telegram, Anruf)

Was von unterwegs kommt, läuft über eine **Ampel**: Lesen und Harmloses läuft wie am PC; was nach draußen geht oder etwas beendet, prüft eine zweite KI und fragt dich dann auf dem Handy; Bildschirm, Terminals, Befehle und Unumkehrbares gehen nur am PC. Chats mit Telegram-Bots sind nicht Ende-zu-Ende-verschlüsselt.

**Telegram aus heißt aus, auch hinterher.** Was du schickst, während es ausgeschaltet ist, führt Orynex auch später nicht aus. Ist es wieder an, sagt es dir auf dem Handy, wie viele Nachrichten kamen. Full Privacy zählt dabei wie der Schalter. War nur der PC aus, holt Orynex das Verpasste nach.

**Ins Terminal tippen geht nur am PC.** Von unterwegs lässt sich kein Terminal lesen, öffnen oder bedienen. Eine Ausnahme liegt bei dir: Hat Orynex dir am PC in einer Antwort etwas aus seinem eigenen Terminal zitiert, steht das im Gesprächsverlauf, und den siehst du auch auf dem gekoppelten Handy.

### Rückgängig

Was Orynex in seinen eigenen Daten anlegt (eine Regel, einen Tracker-Eintrag, einen Timer, eine Notiz, etwas Gemerktes), kannst du unter *Aktivität* sieben Tage lang zurücknehmen, ebenso Dateien, die es gespeichert, umbenannt oder in einem Projekt oder einem freigegebenen Ordner geändert hat ([mehr dazu](rueckgaengig.md)). Eine gesendete Mail oder ein beendetes Programm lässt sich nicht zurückholen; deshalb fragt Orynex davor.

## Was wohin geht

| Was | wohin |
| --- | --- |
| Deine Nachrichten, der Verlauf, der mitgeschickte Kontext | an deinen KI-Anbieter — bei lokaler KI nirgendwohin |
| Was Orynex aus Mails, Kalender, Bildschirm, Dateien liest | an deinen KI-Anbieter, wenn es für eine Antwort gebraucht wird |
| Spracheingabe und [Diktieren](diktieren.md) (die Aufnahme) | an Groq zur Erkennung, nicht gespeichert. Mit [*Auf diesem PC*](hoeren.md) nirgendwohin |
| Was du Orynex sagst (der erkannte Text) | an deinen KI-Anbieter, wie alles, was du tippst |
| Das einmalige Laden für *Auf diesem PC* | holt zwei Dateien von GitHub und Hugging Face, erst nach deinem Klick |
| Was du diktierst (der Text) | in das Programm, in dem du schreibst, sonst nirgendwohin |
| Was in der [Ablage](rad.md) liegt | auf diesen PC, sonst nirgendwohin |
| Was du bei [*Was ist das?*](helfer.md) einrahmst oder einkreist | an deinen KI-Anbieter, erst wenn du *Fragen* oder einen der drei Knöpfe daneben drückst; das Bild wird nicht gespeichert |
| Was Orynex in einem [freigegebenen Ordner](ordner.md) liest | an deinen KI-Anbieter; die Frage vor dem Freigeben nennt ihn. Mit lokaler KI nirgendwohin |
| Was Orynex einen [fremden Dienst](verbindungen.md) fragt | an diesen Dienst; was er antwortet, an deinen KI-Anbieter |
| Beschlüsse, Ziel und Notizen einer [Workbench](workbench.md) | mit jeder Arbeit dort an deinen KI-Anbieter |
| Namen und Größen von Ordnern und Programmen, wenn eine [Aufgabe](aufgaben.md) deinen PC betrifft | an deinen KI-Anbieter, auch schon für den Plan |
| Was in deinem eigenen Terminal steht | nirgendwohin, außer du [zeigst selbst darauf](terminal.md#gut-zu-wissen) |
| Was du aus dem [Gedächtnis](gedaechtnis.md) freigibst | in die Dateien auf diesem PC oder in deine Zwischenablage, jede Zeile erst nach deinem Ja |
| Vorgelesener Text | nirgendwohin (Windows-Stimme, Piper), oder an ElevenLabs, wenn du es wählst |
| Was Orynex mit OBS bespricht | nur zum OBS auf diesem PC, nie zu einem anderen |
| Welches Programm vorn ist, wenn du das [Rad je Programm](rad.md) eingerichtet hast | nirgendwohin, und es wird nicht aufgeschrieben |
| Wetter und Liedtext, auch in den [Widgets](widgets.md) | der Ort an Open-Meteo, Titel und Künstler an LRCLIB; unter Full Privacy nichts davon |
| Updates deiner anderen Programme | über winget, ein Programm von Windows, ins Internet; auch unter Full Privacy, die Karte sagt es dann vorher |
| Das Bild hinter dem Glas, wenn *Glas zeigt, was dahinter liegt* an ist | auf die Grafikkarte, sonst nirgendwohin |
| Keys und Passwörter, auch das von OBS | in die Windows-Anmeldeinformationsverwaltung, sonst nirgendwohin |
| Chats, Gedächtnis, Tracker, Regeln | auf diesen PC, nirgendwohin sonst |

Orynex hat **keine Telemetrie** und keinen eigenen Server. Updates werden nur gesucht, wenn du den Knopf drückst. Welche Verbindungen seit dem Start nach draußen gingen, steht unter *Einstellungen → Privatsphäre*.

Alles zusammen, mit jedem Dienst beim Namen: [Datenschutzerklärung](datenschutz.md).

## Daten sichern und löschen

**Wo die Daten liegen:**

| Ordner | darin |
| --- | --- |
| `%APPDATA%\com.ceruleancircle.copilot` | `orynex.db` (Chats, Gedächtnis, Regeln, Tracker, Kontakte …), `prefs.json` (Einstellungen), `ordner` (Vorschläge für deine Ordner mit den alten Fassungen), auf Wunsch der Mitschnitt |
| `%LOCALAPPDATA%\com.ceruleancircle.copilot` | Protokolldateien, Stimmen, Anruf-Daten, das Verstehen auf diesem PC |
| Windows-Anmeldeinformationsverwaltung | API-Keys, App-Passwörter, Tokens (Einträge mit `com.ceruleancircle.copilot` oder `orynex-sip` im Namen) |

Der Name `com.ceruleancircle.copilot` ist ein technischer Rest aus der Zeit, bevor Orynex Orynex hieß; er bleibt, damit beim Update nichts verloren geht.

**Sichern:** Orynex beenden (Rechtsklick auf das Symbol im Infobereich der Taskleiste → *Beenden*), dann den Ordner `%APPDATA%\com.ceruleancircle.copilot` kopieren. Keys sichert das nicht mit; die trägst du nach einer Neuinstallation neu ein.

**Eine Kopie macht Orynex selbst,** bevor eine neue Version deine Daten zum ersten Mal öffnet: Chats, Gedächtnis und Einstellungen, keine Schlüssel, im Ordner `sicherung` neben der Datenbank. Höchstens zwei bleiben, höchstens 30 Tage. Löschst du den Chatverlauf oder Gemerktes, gehen sie mit. Du findest sie unter *Einstellungen → Daten*.

**Eine ältere Orynex öffnet neuere Daten nicht.** Sie sagt es und bietet dir die neuere Version oder die Kopie von vorher an.

**Löschen in der App:**

- *Einstellungen → Daten:* Chatverlauf löschen, Gemerktes löschen, gelernte Gewohnheiten löschen, gemerkte Befehle löschen, Mitschnitt löschen.
- *Gedächtnis:* einzelne Einträge vergessen, oder *Alles vergessen*.
- *Konto:* jeden Key und jede Verbindung einzeln entfernen.

**Alles restlos entfernen:**

1. *Einstellungen → Alles löschen:* Chats, Gedächtnis, Einstellungen, Stimmen und alle Keys und Passwörter von Orynex gehen weg, danach startet Orynex wie beim ersten Mal. Vorher kannst du dort Datenbank und Einstellungen als ZIP sichern, ohne Keys.
2. Soll auch das Programm weg: Orynex danach deinstallieren (siehe [Installieren](installieren.md#deinstallieren)).
3. Bei Gmail das App-Passwort unter `myaccount.google.com/apppasswords` widerrufen; bei Google Kalender und Telegram den Zugang dort widerrufen bzw. den Bot löschen.
