# Claude Code mit okAI-helper

[English](CLAUDE_CODE.md) · [Deutsch](CLAUDE_CODE.de.md)

[Claude Code](https://code.claude.com) kann mit jedem Server sprechen, der Anthropics Messages-Format versteht. Der
Server von okAI-helper bietet dieses Format unter `/v1/messages` (seit 0.5.2). Damit arbeitet Claude Code mit einem
Sprachmodell auf deinem Mac: Es liest und ändert Dateien und führt Befehle in deinem Projekt aus, und das Modell, das
dafür denkt, läuft lokal.

Erwarte ehrlich nicht zu viel (siehe „Was du erwarten kannst“ unten): Kleine lokale Modelle sind
deutlich schwächer als Claude, und Anthropic unterstützt diesen Aufbau nicht offiziell. Claude Code gehört nicht zu
okAI-helper; du installierst es selbst.

## Einrichten in fünf Schritten

1. **Ein GGUF-Modell.** `/v1/messages` geht mit Modellen, die auf llama.cpp laufen (GGUF-Dateien); MLX-Modelle werden
   mit einer klaren Meldung abgelehnt. Nimm ein Modell, das Werkzeuge aufrufen kann (Qwen3 8B oder größer geht; welche
   scheitern, steht unten).
2. **Kontext.** Claude Code schickt lange Prompts (rund 11.000 Tokens, bevor du etwas schreibst). Öffne **Modelle**,
   beim Modell **Einstellungen dieses Modells**, und stelle die **Kontextlänge** auf mindestens **32768**. Mehr Kontext
   braucht mehr Speicher.
3. **Server.** Öffne **Server** und schalte **Lokaler Server** ein (Port 1235 als Standard). Kopiere das
   **Zugangstoken**.
4. **Ein kurzer Name** (freiwillig). In den Einstellungen des Modells gibt **Name auf dem Server** dem Modell einen
   kurzen Namen wie `qwen3-8b`; ohne ihn geht auch der Dateiname (zum Beispiel `Qwen3-8B-Q4_K_M`).
5. **Claude Code starten**, mit diesen Variablen in der Shell, aus der du es startest:

   ```bash
   export ANTHROPIC_BASE_URL=http://127.0.0.1:1235
   export ANTHROPIC_AUTH_TOKEN=<Token>
   export ANTHROPIC_MODEL=qwen3-8b
   export ANTHROPIC_DEFAULT_HAIKU_MODEL=qwen3-8b
   export CLAUDE_CODE_MAX_CONTEXT_TOKENS=32768
   export CLAUDE_CODE_ATTRIBUTION_HEADER=0
   claude
   ```

   Die erste Anfrage lädt das Modell; das kann dauern.

### Was die Variablen bewirken

| Variable | Wozu |
| --- | --- |
| `ANTHROPIC_BASE_URL` | wohin Claude Code seine Anfragen schickt: der Server von okAI-helper, ohne `/v1` |
| `ANTHROPIC_AUTH_TOKEN` | das Zugangstoken, gesendet als `Authorization: Bearer`. `ANTHROPIC_API_KEY` geht auch (gesendet als `x-api-key`), ersetzt aber zugleich ein Claude-Abo, mit dem du angemeldet bist |
| `ANTHROPIC_MODEL` | das Modell, mit dem okAI-helper antwortet: seine Kennung, sein kurzer Name oder sein Dateiname |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | das Modell für Hintergrundaufgaben von Claude Code; dasselbe Modell, damit nur eins geladen wird |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS` | der Kontext aus Schritt 2. Claude Code kennt lokale Modellnamen nicht und nimmt sonst 1.000.000 Tokens an, würde das Gespräch also nicht rechtzeitig zusammenfassen |
| `CLAUDE_CODE_ATTRIBUTION_HEADER=0` | lässt einen Block mit wechselndem Fingerabdruck am Anfang des Systemprompts weg. Sonst beginnt jeder Prompt anders, und llama.cpp kann schon Berechnetes nicht wiederverwenden |

Quellen: [LLM-Gateway-Protokoll](https://code.claude.com/docs/en/llm-gateway-protocol),
[Umgebungsvariablen](https://code.claude.com/docs/en/env-vars),
[Kontextfenster für eigene Modellnamen](https://code.claude.com/docs/en/model-config#correct-the-window-for-a-gateway-or-custom-model-id).

Von einem anderen Gerät aus nimmst du die Adresse, die die Server-Seite unter **Im Netzwerk** zeigt, und erlaubst das
Gerät dort (**Erlaubte Geräte**). Der Server spricht einfaches HTTP: nur im eigenen Netz oder über ein VPN.

## Was du erwarten kannst

Gemessen auf einem Mac mini M4 mit 16 GB (Qwen3-8B Q4_K_M, Kontext 32768, Claude Code 2.1.326, 30.11.2026):

| Aufgabe | Ergebnis | Zeit |
| --- | --- | --- |
| „Antworte nur mit: Hallo“ (Modell noch nicht geladen) | richtig | 79 s |
| „Was ist 2+3?“ | richtig | 25 s |
| „Ersetze in notiz.txt das Wort alt durch neu“ | Datei geändert | 162 s |

In acht weiteren Läufen brauchte die erste Anfrage allein 77–90 s: Der Prompt von Claude Code (rund 11.300 Tokens) wird
einmal je Gespräch berechnet, das ist die Untergrenze auf einem Mac mini mit 16 GB. Die Dateiaufgabe dauerte 274–563 s
und ging bei vier Versuchen einmal schief (das Modell antwortete, ohne zu ändern). Ohne
`CLAUDE_CODE_ATTRIBUTION_HEADER=0` wurde je Aufgabe einmal der ganze Prompt neu berechnet (rund 100 s mehr); mit der
Variable nie. Qwen3-14B auf einem M2 mit 24 GB war drei- bis viermal langsamer (die erste Anfrage allein 196–225 s)
und nicht zuverlässiger. Einzelheiten: [docs/MEASUREMENTS.md](https://github.com/revil-O/okAI-helper-releases/blob/main/docs/MEASUREMENTS.md) (englisch).

Frühere Tests mit Skills (24.11.2026, gleiches Modell): Ein 8B-Modell wählt einen Skill nicht von selbst, befolgt
einen einfachen Skill nur, wenn du ihn beim Namen aufrufst (`/name`), und scheitert an komplexen. **Ministral 3 8B**
von Mistral geht gar nicht: Seine Chat-Vorlage erlaubt keine System-Nachrichten, und der Server antwortet mit 500.

Also: Es geht, es ist privat und kostenlos, aber ein kleines Modell ist langsam und macht Fehler. Ein größeres Modell
ist nicht einfach besser: Qwen3-14B war langsamer und nicht zuverlässiger als Qwen3-8B; deutlich größere Modelle (30B
und mehr, ab 32 GB Speicher) sind nicht gemessen. Nimm es für kleine, klar beschriebene Aufgaben und prüfe, was es
geändert hat.

**Nicht alles bleibt lokal**: Claude Code selbst fragt für einige Prüfungen weiter bei Anthropic an (zum Beispiel, ob
der Fast Mode verfügbar ist, und eine Sicherheitsprüfung vor WebFetch), siehe
[LLM-Gateway-Protokoll](https://code.claude.com/docs/en/llm-gateway-protocol). Deine Prompts und Dateien gehen nur an
okAI-helper. Um auch die Update-Prüfung und Telemetrie von Claude Code abzuschalten, setze
`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`.

## Wenn etwas nicht klappt

| Meldung | Warum | Was tun |
| --- | --- | --- |
| `401 missing or wrong access token` | das Token fehlt oder ist alt | Token neu kopieren; nach **Neues Token** braucht jedes Programm das neue |
| `… runs on MLX: /v1/messages (Claude Code) needs a GGUF model` | das Modell läuft auf MLX | ein GGUF-Modell wählen |
| `404 unknown model …` | `ANTHROPIC_MODEL` nennt kein Modell der Bibliothek | Kennung, kurzen Namen oder Dateinamen aus **Modelle** nehmen |
| `409 … answers only loaded models` | unter Server ist **Nur geladene Modelle beantworten** an | Modell vorher laden oder den Schalter ausschalten |
| 500 vom Modell, es geht um Rollen oder System-Nachrichten | die Chat-Vorlage des Modells nimmt die Nachrichten von Claude Code nicht an | ein anderes Modell nehmen (Qwen3 geht) |
| `Unexpected value(s)` oder `Extra inputs are not permitted` | ein neueres Claude Code schickt Test-Funktionen, die der Server nicht kennt | `export CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` |
| „Claude Code doesn't recognize the model …“ | normal bei einem lokalen Modell | `CLAUDE_CODE_MAX_CONTEXT_TOKENS` wie oben setzen |
| die Antwort bricht ab oder das Gespräch wird gekürzt | der Kontext ist zu klein | **Kontextlänge** und `CLAUDE_CODE_MAX_CONTEXT_TOKENS` zusammen erhöhen |

Die Seite **Log** in okAI-helper zeigt jede Anfrage mit Status, Modell und Tokens.
