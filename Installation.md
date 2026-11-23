# 📦 Installation

## Voraussetzungen

| Was | Wofür | Pflicht? |
| :--- | :--- | :--- |
| Home Assistant 2024.1 oder neuer | Grundlage | ja |
| Mindestens ein KI-Agent (Conversation Agent) | beantwortet die Fragen, z. B. Google Generative AI, OpenRouter, OpenAI, Anthropic, Ollama | ja |
| [Alexa Media Player](https://github.com/alandtse/alexa_media_player) (Marketplace/HACS) | Sprachausgabe und Echo-Erkennung für die Community-Wege | für Direktabfrage und Dialog |
| Actionable-Notifications-Skill `amzn1.ask.skill.77bf0c24-791b-4993-9aaa-236298a83d40` | offenes Mikrofon im Dialog | für den Dialog |
| Öffentliche HTTPS-Adresse (z. B. Nabu Casa) und ein Amazon-Entwicklerkonto | eigener Skill „Schlaufuchs“ | nur für den [eigenen Skill](Eigener-Alexa-Skill) |

Tipps zur Wahl des KI-Agenten stehen im [KI-Modelle & Speed-Guide](KI-Modelle). Für den Einstieg reichen Google Gemini 2.5 Flash (kostenlos, sehr schnell) oder ein kostenloses Modell über OpenRouter.

## Variante A: Marketplace (empfohlen)

Ab Home Assistant 2026.11 ist HACS als **Marketplace** eingebaut. Unter älteren Versionen gelten die Schritte genauso in HACS.

1. Im Marketplace oben rechts auf **⋮ → Benutzerdefinierte Repositories** gehen.
2. Adresse `https://github.com/nukleuz80/ha_alexa_schlaue_antworten` eintragen, Typ **Integration**, hinzufügen.
3. **Schlaue Antworten** suchen und herunterladen.
4. Home Assistant neu starten.

Updates erscheinen danach im Marketplace, sobald es ein neues [Release](https://github.com/nukleuz80/ha_alexa_schlaue_antworten/releases) gibt.

## Variante B: Manuell

1. Das neueste Release als ZIP herunterladen oder das Repository klonen.
2. Den Ordner `custom_components/schlaue_antworten` nach `/config/custom_components/schlaue_antworten` kopieren.
3. Optional die Bilder aus `www/schlaue_antworten` nach `/config/www/schlaue_antworten` kopieren.
4. Home Assistant neu starten.

## Integration hinzufügen

1. **Einstellungen → Geräte & Dienste → + Integration hinzufügen → Schlaue Antworten**.
2. Primären KI-Agenten und Standard-Echo auswählen.
3. Fertig. Alle weiteren Einstellungen findest du unter **Konfigurieren**, siehe [Einrichtung & Optionen](Einrichtung-und-Optionen).

## Alexa-Routine für den Dialog (Community-Weg)

In der Alexa-App eine Routine anlegen:

- **Wenn:** Stimme → `öffne schlaue antworten`
- **Aktion:** Smart Home → Geräte → Schalter **Schlaue Antworten: Dialog starten** → **An**

Für die Direktabfrage („Alexa, schlaue Frage: …“) und den eigenen Skill brauchst du keine Routine.

## Bestehende YAML-Setups

Ältere Setups mit `sensor.last_alexa`, `input_boolean.alexa_ki_trigger` oder `script.activate_alexa_actionable_notification` funktionieren weiter. Die Integration erkennt sie und nutzt sie bevorzugt. Du musst nichts löschen.
