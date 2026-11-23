<p align="center">
  <img src="https://raw.githubusercontent.com/nukleuz80/ha_alexa_schlaue_antworten/main/www/schlaue_antworten/logo.png" alt="Schlaue Antworten Logo" width="160">
</p>

# Schlaue Antworten – Wiki

**Schlaue Antworten** ist eine Home-Assistant-Integration, die deine Amazon-Echo-Lautsprecher mit einem KI-Sprachmodell verbindet, zum Beispiel Google Gemini, Claude, OpenAI oder ein lokales Modell. Du fragst Alexa, die Frage geht an deinen KI-Agenten in Home Assistant, und Alexa spricht die Antwort.

## Zwei Wege zu Alexa

| | 🎙️ **Eigener Skill** *(empfohlen)* | 🔔 **Community-Skill** *(ohne Entwicklerkonto)* |
| :--- | :--- | :--- |
| **Einrichtung** | ~10 Minuten, Sprachmodell und Code per 📋-Knopf | ~3 Minuten, Skill aktivieren + Routine |
| **Geschwindigkeit** | ⚡ Antwort direkt als Skill-Antwort | Umweg über Routine und Ansage |
| **Spracherkennung** | 🗣️ Ganze Sätze in einem Rutsch, Freitext, Folgefragen | Feste Auslöser, Frage im zweiten Schritt |
| **Richtiger Echo** | 🎯 Immer der Echo, der gefragt wurde | „Zuletzt benutzt“ – kann danebenliegen |
| **Alexa-App** | 📱 Sprache und Texteingabe | – |
| **Claude Code** | 🤖 Aufträge, Sitzungen, Rückfragen per Knopf | – |
| **Voraussetzung** | Öffentliche HTTPS-Adresse (z. B. Nabu Casa) | Alexa Media Player |

So klingt es:
- 🎙️ *„Alexa, frag Schlaufuchs, wie weit ist der Mond?“*
- ⚡ *„Alexa, schlaue Frage: Wie weit ist der Mond entfernt?“*
- 💬 *„Alexa, öffne Schlaue Antworten“* → *„Was möchtest du wissen?“*

> 💡 **Tipp für den Community-Skill:** Antwortet er auf dem falschen Echo, frag vorher kurz *„Alexa, wie spät ist es?“*. Danach gilt dieser Echo als „zuletzt benutzt“, und die nächste Antwort kommt dort an.

## Seiten in diesem Wiki

- [Installation](Installation): Marketplace (früher HACS) oder manuell, Voraussetzungen
- [Einrichtung & Optionen](Einrichtung-und-Optionen): alle Menüpunkte und Einstellungen
- [Sprachbefehle](Sprachbefehle): alle Sätze für Direktabfrage, Dialog, eigenen Skill und Claude
- [Eigener Alexa-Skill](Eigener-Alexa-Skill): Skill „Schlaufuchs“ anlegen, Echos zuordnen
- [Claude-Brücke](Claude-Bruecke): Sprachaufträge an Claude Code
- [Dienste & Automationen](Dienste-und-Automationen): Services, Events, Sensor
- [KI-Modelle & Speed-Guide](KI-Modelle): welche Modelle am schnellsten antworten
- [Fehlerbehebung](Fehlerbehebung)
- [Changelog](Changelog)

## 💡 Ideen & Wünsche sind willkommen

Feature-Wünsche, Ideen, Fehlerberichte und Verbesserungsvorschläge sind **ausdrücklich erwünscht**. Viele Funktionen sind genau so entstanden. Ein Satz im [Issue-Formular](https://github.com/nukleuz80/ha_alexa_schlaue_antworten/issues/new) reicht.

## 🤖 Mit KI entwickelt

Dieses Projekt entsteht offen mit KI-Unterstützung (u. a. Claude Code, Google Gemini). Ideen und Praxistests kommen aus einem echten Smart Home, jede Funktion wird an echten Echos ausprobiert, und über 80 automatische Tests sichern jede Version ab.

## Kurz zum Datenschutz

Fragen und Antworten laufen über deine eigene Home-Assistant-Instanz und den KI-Agenten, den du dort eingerichtet hast. Für die Community-Wege brauchst du kein Amazon-Entwicklerkonto. Der eigene Skill braucht eines (kostenlos) und eine geheime Webhook-Adresse, die nur dein Skill kennt.

---

Lizenz: MIT · Quellcode: [nukleuz80/ha_alexa_schlaue_antworten](https://github.com/nukleuz80/ha_alexa_schlaue_antworten)
