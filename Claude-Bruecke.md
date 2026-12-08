# 🤖 Claude-Brücke

Mit der Claude-Brücke gibst du einer laufenden [Claude-Code](https://claude.com/claude-code)-Sitzung Aufträge per Sprache:

> „Alexa, sag Schlaufuchs, Claude soll nachsehen, welche Fenster offen sind.“

Alexa bestätigt sofort: „Okay, ist bei Claude. Die Antwort kommt gleich hier.“ Wenn Claude fertig ist, spricht derselbe Echo den ersten Absatz der Antwort. Längere Antworten kommen zusätzlich aufs Handy.

Die Brücke braucht den [eigenen Skill](Eigener-Alexa-Skill).

## So funktioniert es

```
Echo ─► Skill „Schlaufuchs“ ─► Home Assistant (Schlaue Antworten)
                                   │  POST /prompt (Token)
                                   ▼
                     Rechner mit Claude Code: bridge.py (Port 8765)
                                   │  tippt in tmux-Sitzung „alexa“
                                   ▼
                     Claude Code ─► Stop-Hook ─► Home Assistant ─► Ansage auf dem Echo / Push
```

## Einrichtung

**Auf dem Rechner mit Claude Code** (tmux und python3 nötig):

```bash
tools/claude_bridge/install.sh <IP von Home Assistant>
```

Das Skript

- legt `~/claude-alexa` an und erzeugt ein Token in `~/.config/claude-alexa/token`,
- startet zwei systemd-User-Dienste: `claude-alexa-session` (Sitzung „alexa“ in tmux mit Stop-Hook und fester Session-ID) und `claude-alexa-bridge` (HTTP auf Port 8765, nimmt nur Anfragen von Home Assistant an).

Der Arbeitsordner ist `/mnt/ha_config`, oder `CLAUDE_ALEXA_WORKDIR` aus `~/.config/claude-alexa/env`. Ist der Ordner für Claude Code neu, einmal `tmux -L alexa attach -t alexa` öffnen und ihn als vertrauenswürdig bestätigen.

**In Schlaue Antworten** unter *🤖 Claude-Brücke*:

- **Adresse**, z. B. `http://192.168.1.50:8765`. Leer schaltet die Brücke ab.
- **Token** aus `~/.config/claude-alexa/token`.
- **Erlaubte Echos:** Nur Echos, die unter *🔊 Echo-Zuordnung* zugeordnet **und** hier erlaubt sind, dürfen Aufträge schicken. Der Standard-Echo zählt nicht.
- **Alexa-App erlauben** (Standard aus): Aufträge aus der Alexa-App gehen an Claude, die Antwort kommt als Push.

Danach das Sprachmodell neu in die Entwicklerkonsole einfügen und bauen.

## Lange Aufträge in zwei Schritten

Alexa hört bei der ersten kurzen Pause auf zuzuhören. Sag deshalb nur:

> „Alexa, frag Schlaufuchs, Claude soll.“

Alexa fragt *„Was soll ich Claude sagen?“*, und dein **ganzer nächster Satz** geht an Claude – ohne dass du „Claude“ noch einmal sagen musst. Auch „Ja“ oder „Nein“ als Antwort auf eine Rückfrage gehen so. Wird der Satz zweimal nicht verstanden, endet das Gespräch, ohne etwas zu schicken.

Ordnet Alexa einen ganzen Satz wie „Cloud soll nachsehen, welche Türen offen sind“ nicht dem Claude-Befehl zu, sondern dem Auffang-Befehl für Fragen, erkennt Schlaue Antworten das seit v1.5.4 am Anfang des Satzes (in allen Schreibweisen, die Alexa für „Claude“ verwendet) und schickt den Auftrag trotzdem an Claude statt an die KI-Antwort.

## Sitzungen

- Die Hauptsitzung heißt `alexa`.
- „… neue Claude-Sitzung Heizung …“ startet eine weitere Sitzung. Das erste Wort ist der Name.
- Höchstens 3 Sprach-Sitzungen neben der Hauptsitzung (`CLAUDE_ALEXA_MAX_SESSIONS`). Nach 2 Stunden ohne Auftrag enden sie von selbst (`CLAUDE_ALEXA_IDLE_SECONDS`).
- Antworten einer Sprach-Sitzung beginnen mit ihrem Namen.
- Zuschauen: `tmux -L alexa attach -t alexa` bzw. `tmux -L alexa-x attach -t heizung`. Per Remote Control sind die Sitzungen auch in der Claude-App sichtbar.

Alle Sätze stehen unter [Sprachbefehle](Sprachbefehle#-claude-brücke-eigener-skill).

## Rückfragen per Knopf

Braucht Claude eine Entscheidung, endet die Antwort mit einer Zeile wie `Optionen: Ja | Nein`. Daraus werden bis zu drei **Knöpfe in der Push-Nachricht**, dazu ein Feld **Antworten** für eigenen Text. Ein Tipp schickt die Antwort genau in die Sitzung, die gefragt hat. Per Sprache: „Alexa, sag Schlaufuchs, antworte Claude ja.“

Voraussetzung: Das Push-Ziel ist die Companion-App (`notify.mobile_app_…` oder eine Gruppe daraus), nicht `notify.notify`.

## Chat aus Home Assistant

Seit v1.5.5 bedient die Brücke auch das Chat-Panel der Integration *Agent Code Sessions* („AI Sessions“). Nachrichten von dort kommen mit dem Präfix `[HA-Chat]` an, laufen in eigenen Chat-Sitzungen (max. 3, kein Leerlauf-Ende) und die komplette Antwort erscheint im Panel. Adresse und Token übernimmt die Integration aus Schlaue Antworten. Die Sitzungen sind wie alle anderen per Remote Control auch in claude.ai/code sichtbar.

## Feste Agenten (ab v1.5.12)

Neben „alexa“ kann die Brücke dauerhaft weitere Claude-Sessions für feste Aufgaben betreiben, z. B. eine pro Projekt und eine nur zum Auswerten von Logs. Sie stehen in `~/claude-alexa/agents.json`:

```json
{"agents": [
  {"name": "brainstorm", "title": "Brainstorm"},
  {"name": "analyse", "title": "Analyse & Fragen", "model": "sonnet", "settings": "settings_readonly.json"}
]}
```

- Jeder Agent läuft als systemd-User-Dienst `claude-agent@<name>` in eigenem tmux (`tmux -L agent-<name> attach -t <name>`), startet nach Absturz neu und setzt dieselbe Unterhaltung fort (ID in `~/claude-alexa/state/agents/<name>.id`) Ab v1.5.22 folgt diese Datei automatisch der laufenden Session, auch nach `/clear`; die Brücke erkennt den Agenten an seinem Remote-Control-Namen.
- Slash-Befehle wie `/clear` oder `/compact` aus dem Panel „AI Sessions“ tippt die Brücke ab v1.5.26 genau einmal und wartet auf keine Antwort (Feld `"command": true`, ab Agent Sessions v1.20.16).
- Die Rolle steht in `~/claude-alexa/agents/<name>.md`, gemeinsame Regeln in `agents/_common.md`; beides wird an den System-Prompt angehängt.
- `model` (optional) wählt das Modell, `settings` (optional) eine eigene Einstellungsdatei, z. B. `settings_readonly.json`, die Bearbeiten und Schreiben sperrt.
- Die Brücke meldet die Agenten unter `fixed` und als chatbare Sessions an Home Assistant. Sie zählen nicht zur Grenze von 3 Chat-Sessions, werden nie wegen Leerlauf beendet und lassen sich nicht per `/end` beenden.
- Neuen Agenten anlegen: Eintrag in `agents.json`, Rollendatei anlegen, dann `systemctl --user enable --now claude-agent@<name>`.

## Freigaben per Handy (ab v1.5.13)

Würde Claude Code in einer Brücken-Session nachfragen, ob es etwas tun darf, geht die Frage zuerst ans Handy:

1. Der Hook `permission_hook.py` (eingetragen in `settings.json` und `settings_readonly.json` unter `PermissionRequest`) meldet die Anfrage an die Brücke (`POST /approval`).
2. Die Brücke führt sie unter `approvals` in `GET /sessions`. Die Integration **AI Sessions** (ab v1.19.0) schickt daraus einen Push „🔐 <Session> möchte <Werkzeug> ausführen“ mit **Erlauben** (nur entsperrt) und **Ablehnen**; im Panel erscheint dasselbe als Banner.
3. Die Antwort geht über `POST /approval/decide` zurück an den Hook, und Claude macht weiter oder bekommt die Ablehnung als Begründung. Ist die Anfrage beantwortet, verschwindet die Mitteilung vom Handy.

- Ohne Antwort in 120 s (`CLAUDE_ALEXA_APPROVAL_WAIT`) oder wenn die Brücke nicht erreichbar ist, erscheint wie bisher die normale Rückfrage in Terminal bzw. Claude-App.
- Der Hook wirkt erst, wenn eine Session neu gestartet wurde: `systemctl --user restart claude-alexa-session claude-agent@<name>`.
- Im Auto-Modus entscheidet die automatische Prüfung die meisten Werkzeugaufrufe selbst; ans Handy kommt nur, was Claude Code wirklich nachfragen würde.

## Sicherheit

- Der Schalter **„Claude-Brücke“** schaltet die Weitergabe jederzeit ab.
- Höchstens 6 Aufträge in 10 Minuten.
- Die Brücke nimmt nur Anfragen mit dem Token und von der Adresse von Home Assistant an.

> ⚠️ Jeder in Hörweite eines erlaubten Echos kann der Claude-Sitzung Aufträge geben. Läuft sie im Auto-Modus, darf sie ohne Rückfrage handeln. Erlaube nur Echos in Räumen, denen du vertraust. Jede Sitzung verbraucht Claude-Kontingent.
