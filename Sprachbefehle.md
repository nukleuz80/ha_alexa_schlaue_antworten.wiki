# 🗣️ Sprachbefehle

## ⚡ Direktabfrage (Community-Weg)

Eine Frage in einem Satz, ohne Zwischenfrage:

- *„Alexa, schlaue Frage: Wie weit ist der Mond entfernt?“*
- *„Alexa, frage KI: Was kann ich mit Kartoffeln und Spinat kochen?“*
- *„Alexa, KI: Wie spät ist es in Tokio?“*

Die Signalwörter sind unter *Einstellungen & Prompts* einstellbar.

## 💬 Dialog (Community-Weg)

1. *„Alexa, öffne Schlaue Antworten“* (braucht die [Routine](Installation#alexa-routine-für-den-dialog-community-weg))
2. Alexa: *„Schlaue Antworten: Was möchtest du wissen?“*
3. Du stellst deine Frage frei.

## 🎙️ Eigener Skill „Schlaufuchs“

| Du sagst | Was passiert |
| :--- | :--- |
| „Alexa, frag Schlaufuchs, wie weit ist der Mond?“ | Antwort direkt vom Skill |
| „Alexa, öffne Schlaufuchs“ | Alexa fragt „Was möchtest du wissen?“ |
| „Alexa, sag Schlaufuchs, erklär mir die Relativitätstheorie“ | auch mit *erklär mir, erzähl mir, nenne mir, übersetze, gibt es, kannst du mir sagen …* |
| „… und schick es mir aufs Handy“ | beantwortet und schickt die Antwort zusätzlich als Push |
| „Alexa, sag Schlaufuchs, schick es aufs Handy“ | schickt die letzte Antwort dieses Echos (bis 15 Minuten danach) |
| „Alexa, sag Schlaufuchs, du stehst in der Küche“ | ordnet diesen Echo einem Raum zu (auch „dieser Echo steht im Bad“, „ich bin im Wohnzimmer“) |
| „Alexa, sag Schlaufuchs, das ist mein Handy“ | in der Alexa-App gesagt: merkt sich die App als dein Handy |

Fragewörter, die der Skill erkennt: wer, was, wie, wo, wann, warum, wieso, weshalb, welche/r/s/n, woher, wohin, wozu, womit, wovon, ist, sind, kann, hat, gibt es, erkläre, erzähl, nenne, übersetze.

## 💡 Vertiefung (alle Wege)

Ist die Nachfrage eingeschaltet, fragt Alexa nach der Kurzantwort: *„Möchtest du eine ausführlichere Erklärung? Ja oder Nein?“*

- **„Ja“:** 2–3 weitere Sätze, ohne die Kurzantwort zu wiederholen. Die ausführliche Antwort wird schon berechnet, während Alexa fragt.
- **„Nein“ / „Stopp“:** Abschiedstext. Im offenen Dialog fragt Alexa stattdessen „Noch eine Frage?“.

## 🤖 Claude-Brücke (eigener Skill)

| Du sagst („Alexa, sag Schlaufuchs, …“) | Was passiert |
| :--- | :--- |
| „… Claude soll“ *(und dann Pause)* | Alexa fragt „Was soll ich Claude sagen?“ – der ganze nächste Satz geht an Claude |
| „… Claude soll nachsehen, welche Fenster offen sind“ | Auftrag an die aktive Claude-Sitzung; auch „sag Claude …“, „frag Claude …“, „an Claude …“, „Claude bitte …“ |
| „… neue Claude-Sitzung Heizung prüf, warum das Bad kalt ist“ | startet die Sitzung `heizung` mit erstem Auftrag |
| „… wechsle zu Claude Heizung“ / „… wechsle zu Claude Hauptsitzung“ | wechselt die aktive Sitzung |
| „… welche Claude-Sitzungen laufen?“ | nennt alle Sitzungen und die aktive |
| „… beende Claude Heizung“ | beendet die Sitzung |
| „… antworte Claude ja“ / „… Antwort an Claude …“ | beantwortet eine Rückfrage von Claude |

Alexa versteht „Claude“ oft als „Cloud“, „Coth“ oder „Klod“. Diese Varianten stehen im Sprachmodell und funktionieren auch. Details: [Claude-Brücke](Claude-Bruecke).

## 🏠 Assist & To-do

Schlaue Antworten hat keine eigenen Assist-Sätze oder To-do-Intents. Für Assist nutzt du deinen KI-Agenten direkt in Home Assistant.
