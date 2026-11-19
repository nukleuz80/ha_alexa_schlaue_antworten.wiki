# 🛠️ Dienste & Automationen

## Dienste

| Dienst | Beschreibung | Parameter |
| :--- | :--- | :--- |
| `schlaue_antworten.start_dialog` | startet den Frage-Dialog auf einem Echo | `echo_device` *(optional)* |
| `schlaue_antworten.ask_question` | schickt eine Frage an die KI und spricht die Antwort | `question` *(Pflicht)*, `echo_device` *(optional)* |
| `schlaue_antworten.interactive_question` | stellt über Alexa eine Ja/Nein-Frage und feuert Events | `question` *(Pflicht)*, `echo_device`, `event_id` *(optional)* |

## Proaktive Ja/Nein-Frage

```yaml
# Automation 1: Alexa fragt mit offenem Mikrofon
action: schlaue_antworten.interactive_question
data:
  question: "Die Waschmaschine ist fertig. Soll ich die Steckdose ausschalten?"
  event_id: waschmaschine_fertig
```

```yaml
# Automation 2: reagiert auf „Ja“
triggers:
  - trigger: event
    event_type: schlaue_antworten_action_confirmed
    event_data:
      event_id: waschmaschine_fertig
actions:
  - action: switch.turn_off
    target:
      entity_id: switch.steckdose_waschmaschine
```

Bei „Nein“ kommt das Event `schlaue_antworten_action_declined`.

## Entitäten

| Entität | Zweck |
| :--- | :--- |
| `switch.alexa_schlaue_antworten_dialog_starten` | startet den Dialog, z. B. aus einer Alexa-Routine |
| `button.alexa_schlaue_antworten_dialog_starten` | dasselbe als Knopf für Dashboards |
| `sensor.alexa_schlaue_antworten_ki_anfragen_heute` | Anfragen heute, setzt sich um Mitternacht zurück |
| Schalter **Claude-Brücke** | schaltet die [Claude-Brücke](Claude-Bruecke) ab |
| Knopf **Skill-Kopplung zurücksetzen** | neue geheime Adresse für den eigenen Skill |

### Attribute des Statistik-Sensors

`anfragen_heute`, `kurze_antworten_heute`, `ausfuehrliche_antworten_heute`, `anfragen_gesamt`, `letzte_anfrage`, `letztes_echo`, `letzte_uhrzeit`, `letzte_dauer_sekunden`, `letzte_ki_dauer_sekunden`, `letzter_agent`, `letzter_weg`, `mittlere_ki_dauer_sekunden`, `mittlere_gesamtdauer_sekunden` (Mittel der letzten 20 Anfragen) sowie die letzte Skill-Anfrage zur Fehlersuche.
