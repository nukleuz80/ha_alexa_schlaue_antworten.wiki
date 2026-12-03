# 🩺 Fehlerbehebung

| Problem | Ursache und Lösung |
| :--- | :--- |
| Alexa sagt „Bei dem Skill ist ein Problem aufgetreten“ | Der Skill hat nicht rechtzeitig geantwortet (Amazon wartet ca. 8 s). Das **Zeitbudget** nicht über 7 s stellen, einen schnelleren KI-Agenten wählen ([Speed-Guide](KI-Modelle)) oder das Zeitlimit für den Ausweich-Agenten senken. |
| „Das dauert gerade zu lange …“ kommt oft | Der KI-Agent ist zu langsam. Modellansage abschalten, Websuche beim Agenten abschalten, schnelleres Modell nehmen. Die Antwort kommt trotzdem per Push. |
| Der eigene Skill antwortet gar nicht | Sprachweg steht auf *Community*: auf *Eigener Skill* oder *Beide* stellen. Gibt es keine öffentliche HTTPS-Adresse, zeigt der Optionspunkt einen Hinweis. |
| Neuer Sprachbefehl wird nicht erkannt | Nach Updates mit Hinweis „Sprachmodell neu bauen“ das Sprachmodell aus *🎙️ Eigener Alexa-Skill* neu in den JSON-Editor einfügen und *Build* drücken. |
| „Claude“ wird nicht erkannt | Alexa schreibt oft „Cloud“ oder „Klod“. Diese Varianten sind seit v1.2.1 im Sprachmodell. Sprachmodell neu bauen. |
| Claude-Auftrag wird abgelehnt | Der Echo ist nicht zugeordnet oder nicht unter *Erlaubte Echos*. Aus der App: *Alexa-App erlauben* einschalten und „das ist mein Handy“ sagen. Limit: 6 Aufträge in 10 Minuten. |
| Keine Knöpfe bei Claude-Rückfragen | Das Push-Ziel muss `notify.mobile_app_…` sein, nicht `notify.notify`. |
| Community-Skill antwortet auf dem falschen Echo | Vorher kurz „Alexa, wie spät ist es?“ fragen – danach gilt dieser Echo als „zuletzt benutzt“. Oder zum eigenen Skill wechseln, er kennt den Echo genau. |
| Claude-Auftrag kommt abgeschnitten an | Alexa beendet die Aufnahme bei einer Pause. Zwei Schritte nutzen: „… Claude soll“ – dann den Auftrag als eigenen Satz. |
| Build-Fehler „Slot … cannot reference more than one slot type“ | Altes Sprachmodell aus v1.4.0. Ab v1.5.0 Sprachmodell **und** Skill-Code neu einfügen. |
| Falscher Raum in Antworten | Echo unter *🔊 Echo-Zuordnung* korrigieren oder am Echo sagen: „Alexa, sag Schlaufuchs, du stehst in …“. |
| Alexa schneidet mich bei Redepausen ab | Wann ein Satz endet, entscheidet Amazon, nicht der Skill. Mit *Dialog offen halten* kannst du direkt weitersprechen. |
| Alexa antwortet bei der Direktabfrage selbst („Dazu weiß ich nichts“) | Bekannte Schwäche des Community-Wegs. Der eigene Skill vermeidet das. |
| Aktuelle Fragen dauern länger oder kommen ohne Websuche, im Log steht *„Agent … answered with an error“* mit *RESOURCE_EXHAUSTED* oder *429* | Das Kontingent des Google-Agenten (meist der Such-Agent) ist aufgebraucht. Seit v1.5.23 springt dann der primäre Agent ein, statt dass Alexa die Fehlermeldung vorliest. Abhilfe: warten, bis Google das Kontingent zurücksetzt (täglich um 9 Uhr deutscher Zeit), in Google AI Studio die Nutzung prüfen oder Abrechnung einschalten. |

Für die Fehlersuche: *📜 Dialog-Log* in den Optionen, die Attribute des Statistik-Sensors und das Home-Assistant-Log (`custom_components.schlaue_antworten`).

Fehler melden: [Issues](https://github.com/nukleuz80/ha_alexa_schlaue_antworten/issues)
