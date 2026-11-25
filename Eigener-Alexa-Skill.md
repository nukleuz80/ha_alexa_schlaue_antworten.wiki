# 🎙️ Eigener Alexa-Skill „Schlaufuchs“

Mit einem eigenen Alexa-hosted Skill ruft Alexa Home Assistant direkt über eine geheime Webhook-Adresse auf. Die Antwort steht in der Skill-Antwort, und Alexa spricht sie sofort: ohne Alexa Media, ohne 255-Zeichen-Grenze und ohne geschätzte Wartezeiten.

## Voraussetzungen

- Home Assistant ist über eine öffentliche HTTPS-Adresse erreichbar, z. B. über Nabu Casa. Ohne sie zeigt der Optionspunkt einen Hinweis.
- Ein kostenloses Konto in der [Alexa-Entwicklerkonsole](https://developer.amazon.com/alexa/console/ask), mit demselben Amazon-Konto wie deine Echos.

## Skill anlegen

1. In Schlaue Antworten unter *⚙️ Einstellungen & Prompts* den **Sprachweg** auf *Eigener Skill* oder *Beide* stellen. Erst dann ist der Webhook aktiv.
2. Den Optionspunkt *🎙️ Eigener Alexa-Skill* öffnen und oben auf **„📋 Sprachmodell und Skill-Code mit Kopier-Knöpfen öffnen“** klicken. Es öffnet sich ein neuer Tab mit beiden Texten und je einem Kopier-Knopf (Link 30 Minuten gültig, weil der Code deine geheime Adresse enthält).
3. In der Entwicklerkonsole **Create Skill**: Sprache *Deutsch*, Typ *Custom*, Hosting **Alexa-hosted (Python)**, Region **EU (Irland)**.
4. **Build → Interaction Model → JSON Editor:** *Sprachmodell kopieren* drücken, im JSON-Editor alles ersetzen, *Save* und *Build* drücken.
5. **Code:** *Skill-Code kopieren* drücken, den Inhalt von `lambda_function.py` ersetzen und *Deploy* drücken.
6. **Test:** auf *Development* stellen.
7. Testen: „Alexa, frag Schlaufuchs, wie weit ist der Mond?“ Der erste Aufruf koppelt den Skill. Danach weist Home Assistant alle anderen Skills ab.

> ⏳ **„Moment.“ bei langsamen Antworten (ab v1.5.15):** Braucht Home Assistant länger als 1 s, sagt der Echo sofort „Moment.“ und liefert die Antwort danach. Text und Wartezeit stehen oben im Skill-Code (`PROGRESS_TEXT`, `PROGRESS_AFTER_SECONDS`); ein leerer Text schaltet das aus.

> 🖼️ **Antwortkarte auf dem Echo Show (ab v1.5.16):** Damit die Antwort auch als Text auf dem Bildschirm erscheint, in der Alexa-Konsole unter *Build → Interfaces* den Schalter **Alexa Presentation Language** einschalten und *Build Skill* drücken. Ohne den Schalter funktioniert alles wie bisher, nur ohne Karte.

> ⚠️ Der Skill-Code enthält deine geheime Adresse. Gib ihn nicht weiter. Wenn er doch in falsche Hände gerät: *Kopplung zurücksetzen* erzeugt eine neue Adresse, danach den Skill-Code neu einfügen.

## Nach einem Update

In den Release-Notes steht, ob das **Sprachmodell** neu eingefügt und gebaut werden muss. Der Skill-Code ist bewusst schlank und reicht alles an Home Assistant weiter. Er muss nur selten erneuert werden (zuletzt in v1.5.16 für „Moment.“ und die Antwortkarte) – auch das steht dann in den Release-Notes.

## Echos zuordnen

Alexa schickt dem Skill nur eine anonyme Geräte-ID. Damit die KI den Raum kennt und „Aufs Handy“ die richtige Antwort findet, sag an jedem Echo einmal:

> „Alexa, sag Schlaufuchs, du stehst in der Küche.“

Schlaue Antworten sucht den passenden Echo aus Alexa Media anhand von Name und Bereich. Korrigieren kannst du die Zuordnung unter *🔊 Echo-Zuordnung*. Ohne Zuordnung gilt der Standard-Echo.

## Alexa-App als Handy

Sag in der Alexa-App auf dem Handy einmal „Alexa, sag Schlaufuchs, das ist mein Handy“. Antworten auf Fragen aus der App kommen dann als Push. Für Claude-Aufträge aus der App muss außerdem *Alexa-App erlauben* eingeschaltet sein.

## Zeitverhalten

- Amazon wartet etwa 8 Sekunden auf den Skill, der Skill gibt Home Assistant 6,5 Sekunden.
- Schlaue Antworten plant mit dem **Zeitbudget** (Standard 6 s). Ist bis dahin keine Antwort da, sagt Alexa „Das dauert gerade zu lange …“ und die Antwort kommt per Push nach.
- Höchstens 20 Fragen pro Minute.

## Grenzen

- Der Skill kann nur antworten, wenn er angesprochen wird. Proaktive Fragen aus Automationen laufen weiter über Alexa Media bzw. den Community-Skill.
- Wie lange Alexa auf das Ende deines Satzes wartet, bestimmt Amazon. Ein Skill kann das nicht ändern. Falls es die Einstellung *Adaptives Zuhören* unter *Einstellungen → Barrierefreiheit* in der Alexa-App bei dir gibt, kann sie helfen.
