# ⚙️ Einrichtung & Optionen

Alle Einstellungen findest du unter **Einstellungen → Geräte & Dienste → Schlaue Antworten → Konfigurieren**. Das Menü hat fünf Punkte.

## ⚙️ Einstellungen & Prompts

| Option | Bedeutung | Standard |
| :--- | :--- | :--- |
| **Sprachweg** | *Community* (Actionable-Notifications-Skill), *Eigener Skill* (Schlaufuchs) oder *Beide* | Community |
| **Primärer KI-Agent** | Hauptmodell für alle Antworten | – |
| **Ausweich-Agent** | springt bei Fehlern (z. B. 503) oder zu langsamer Antwort ein | – |
| **Zeitlimit für den primären Agenten** | Nach dieser Zeit startet der Ausweich-Agent parallel, die erste gültige Antwort gewinnt. Bei aktuellen Fragen gilt es auch für den primären Agenten, der nach dem Such-Agenten startet: Danach kommt der Ausweich-Agent dazu, bei 0 spätestens nach 4,5 s (seit v1.5.24). 0 = nur bei Fehler. | 2,5 s |
| **Zeitbudget bis zur Antwort** | Hat bis dahin kein Agent geantwortet, sagt Alexa den Text für zu langsame Antworten und die Antwort kommt per Push aufs Handy. 0 = kein Budget. Amazon wartet beim eigenen Skill nur etwa 8 s, mehr als 7 s sind deshalb nicht sinnvoll. | 6 s |
| **Standard-Echo** | wird genutzt, wenn der aktive Echo nicht erkannt wird | – |
| **Begrüßungsansage** | Start des Dialogs | „Schlaue Antworten: Was möchtest du wissen?“ |
| **Modellname ansagen** | hängt z. B. „Beantwortet von Google Gemini.“ an (kostet ca. 1,5 s Sprechzeit) | an |
| **Kurze Antworten erzwingen** | 1–2 Sätze für die Sprachausgabe | an |
| **Direktabfrage aktivieren** | Fragen in einem Satz („Alexa, schlaue Frage: …“) | an |
| **Signalwörter für Direktabfrage** | kommagetrennt | `schlaue frage, frage ki, ki frage, ki, schlaue antworten` |
| **Dialog-Log aktivieren** | protokolliert die letzten Dialoge | an |
| **Agent für aktuelle Fragen** | Fragen mit Zeitbezug (heute, gestern, Ergebnis, Nachrichten, Öffnungszeiten …) gehen zuerst an diesen Agenten mit Websuche; der primäre Agent springt erst nach mindestens 4,5 s ein. Auch „Ja, mehr Details“ sucht dann im Web. Die Wörter zählen nur als eigenes Wort (seit v1.5.18): *„Ergebnisse“*, *„Bundestagswahl“* oder *„Dollarkurs“* ja, *„Auswahlaxiom“*, *„Morgenstern“* oder *„gerade Zahl“* nicht. Tipp: unter Google Generative AI einen neuen Gesprächsagenten anlegen, „Empfohlene Einstellungen“ aus, Modell Gemini 2.5 Flash, keine KI-Werkzeuge, „Google-Suche“ an. | leer (aus) |
| **Smart-Home-Kontext** | übergibt Uhrzeit und Raum an die KI, Wetter und Anwesenheit nur, wenn die Frage sie braucht (Vertiefungen: alles) | an |
| **Haus-Wiki & Familien-Fakten** | eigenes Wissen für die KI, z. B. Müllabfuhr-Tage, Gäste-WLAN, Haustiernamen | leer |
| **Nachfrage für Vertiefung** | fragt nach der Kurzantwort, ob du mehr wissen willst | an |
| **Nachfragetext** | Text der Nachfrage | „Möchtest du eine ausführlichere Erklärung? Ja oder Nein?“ |
| **Abschiedstext** | bei „Nein“ | „Alles klar.“ |
| **Bestätigung bei Automatisierungs-Freigabe** | bei „Ja“ auf eine [proaktive Frage](Dienste-und-Automationen) | „Wird erledigt.“ |
| **Ziel für Smartphone-Push** | Auswahlliste der vorhandenen Benachrichtigungsdienste, Handys (`notify.mobile_app_…`) zuerst. Ein vertippter Dienst wird vor dem Speichern gemeldet. Gibt es das Ziel nicht, geht die Antwort an das einzige Handy mit Companion-App (seit v1.5.3). Für Knöpfe in Claude-Rückfragen muss es die Companion-App sein. | das einzige Handy, sonst `notify.notify` |
| **Sprachbestätigung beim Senden aufs Handy** | | „Ich habe dir die Antwort aufs Handy geschickt.“ |
| **Ansage bei zu langer Antwort** | | „Das dauert gerade zu lange, ich schicke dir die Antwort aufs Handy.“ |
| **Wiederholungsansage** | beim ersten unverständlichen Satz | „Das habe ich leider nicht verstanden. Bitte wiederhole deine Frage.“ |
| **Abbruchansage** | beim zweiten unverständlichen Satz | „Ich konnte dich leider wieder nicht verstehen. Versuche es bitte später noch einmal.“ |
| **KI-Prompt Kurzantwort** | muss `{question}` enthalten | |
| **KI-Prompt Vertiefung** | Platzhalter `{question}` und `{previous_answer}` | |

## 🎙️ Eigener Alexa-Skill

Zeigt den Status von Webhook und Kopplung, die letzte Frage über den Skill, den fertigen **Skill-Code** (`lambda_function.py`) und das **Sprachmodell** für den JSON-Editor. Einstellbar sind:

- **Aufrufname** (Standard `schlaufuchs`). Nach einer Änderung das Sprachmodell neu einfügen und bauen.
- **Dialog offen halten:** Nach jeder Antwort fragt Alexa „Noch eine Frage?“ und hört weiter zu.
- **Kopplung zurücksetzen:** erzeugt eine neue geheime Adresse. Danach muss der Skill-Code neu kopiert werden.

Mehr dazu: [Eigener Alexa-Skill](Eigener-Alexa-Skill).

## 🔊 Echo-Zuordnung

Listet alle Echos, die den eigenen Skill schon benutzt haben, und ordnet sie einem Echo aus Alexa Media zu. Daraus kennt die KI den Raum, und „Aufs Handy“ findet die letzte Antwort genau dieses Echos. Per Sprache geht es auch: „Alexa, sag Schlaufuchs, du stehst in der Küche.“

## 🤖 Claude-Brücke

Adresse und Token der Brücke, erlaubte Echos und die Option **Alexa-App erlauben**. Siehe [Claude-Brücke](Claude-Bruecke).

## 📜 Dialog-Log

Die letzten Dialoge mit Uhrzeit, Echo, Frage, Antwort, Agent, KI-Zeit, Gesamtzeit und Sprachweg.
