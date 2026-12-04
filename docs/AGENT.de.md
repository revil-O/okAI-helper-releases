# Der Agent im Chat der App

[English](AGENT.md) · [Deutsch](AGENT.de.md)

Seit 0.6.1 kann der Chat von okAI-helper als Agent arbeiten: Du gibst ihm einen Ordner, und das Modell liest, durchsucht
und ändert die Dateien darin und startet auf dem Mac dort Befehle, etwa deine Tests. Alles läuft auf deinem Mac. Vor
jeder Änderung und jedem Befehl fragt es nach; du siehst, was es vorhat, und sagst Ja oder Nein.

Erwarte nicht zu viel (siehe „Was du erwarten kannst“ unten): Ein kleines lokales Modell ist langsam und macht Fehler.
Nimm es für kleine, klar beschriebene Aufgaben und prüfe, was es geändert hat.

## Einrichten

1. **Ein GGUF-Modell, das Werkzeuge aufrufen kann.** Der Agent arbeitet mit Modellen, die auf llama.cpp laufen
   (GGUF-Dateien); MLX-Modelle bekommen eine klare Meldung. Qwen3 8B oder größer geht.
2. **Ein Ordner.** Öffne im Chat die Liste neben dem Modell (dort steht **Agent: aus**) und wähle **Ordner wählen …**.
   Der Öffnen-Dialog von macOS erscheint; der Ordner, den du dort wählst, ist der einzige, in dem der Agent arbeitet. Er
   wird unter **Einstellungen → Chat-Agent: Arbeitsordner** gemerkt; dort entfernt, ist der Zugriff wieder weg.
3. **Fragen.** Zum Beispiel: „Korrigiere die Funktion add in src/rechner.py“ oder „Starte die Tests und sag mir, was
   fehlschlägt“.

Mit **Agent: aus** in derselben Liste schaltest du ihn wieder ab; dann ist der Chat der normale Chat wie vorher.

## Was der Agent kann

| Werkzeug | Was es tut | Fragt vorher? |
| --- | --- | --- |
| `list_dir` | zeigt den Inhalt eines Ordners | nein |
| `read_file` | liest eine Textdatei (bis 100.000 Zeichen) | nein |
| `search_files` | sucht Text in den Dateien (höchstens 50 Treffer; versteckte Ordner und `node_modules` bleiben außen vor) | nein |
| `write_file` | schreibt eine neue Datei oder ersetzt eine (bis 1 MB) | ja, mit Vorschau |
| `edit_file` | ersetzt genau eine Textstelle in einer Datei (bis 1 MB) | ja, mit Vorschau der geänderten Zeilen |
| `run_command` | startet einen Befehl im Ordner (nur Mac) | ja, jeden Befehl |

Jeder Schritt steht mit seinem Ergebnis unter der Antwort; die Ausgabe eines Befehls klappt unter **Ausgabe** auf. Nach
höchstens 10 Runden Werkzeug-Aufrufe hört der Agent auf und sagt das.

## Was deine Dateien schützt

- **Ein Ordner.** Jeder Pfad wird aufgelöst und muss im gewählten Ordner liegen: `..`, absolute Pfade und Links nach
  draußen werden abgelehnt. Ein Ordner kommt nur über den Öffnen-Dialog hinzu, nie vom Modell.
- **Jede Änderung wartet auf dich.** Eine Änderung zeigt die alten und neuen Zeilen mit **Übernehmen** und
  **Ablehnen**. Hat sich die Datei geändert, während du gefragt wurdest, wird nichts geschrieben, und das Modell muss
  sie neu lesen. Chat stoppen, Fenster schließen oder neu laden zählt als **Ablehnen**.
- **Jeder Befehl wartet auf dich**, mit dem Ordner, in dem er läuft. Befehle laufen in der Sandbox von macOS **ohne
  Netz** (wie die Engines), mit einer frischen Shell (`zsh -f`, fester `PATH`, ohne deine Shell-Dateien), höchstens 120
  Sekunden; **Stopp** beendet den Befehl und alles, was er gestartet hat. Vor dem ersten Befehl prüft die App, dass die
  Sandbox das Netz wirklich sperrt; hält sie nicht, bekommt der Agent keine Befehle, und der Chat sagt das. Startobjekte in `~/Library/LaunchAgents`
  kann er nicht anlegen.
- **Wichtig:** Ein Befehl kann **alle deine Dateien** lesen und ändern, nicht nur den Ordner; gesperrt ist nur das Netz.
  Lies einen Befehl, bevor du ihn startest: Das Feld zeigt ihn ganz, und ein Befehl mit Steuer- oder unsichtbaren
  Zeichen wird abgelehnt, bevor du gefragt wirst. Programme, die ein Befehl im Hintergrund gestartet hat, enden mit ihm;
  nur ein Programm, das eine eigene Sitzung startet (POSIX `setsid()`), kann weiterlaufen, ohne Netz.
- **Links.** Ein Link in einer Antwort des Agenten zeigt seine Adresse daneben: Ein Modell, das etwas Geheimes gelesen
  hat, könnte es in eine Adresse packen. Ein Link auf eine Datei im Ordner zeigt die Datei im Finder (seit 0.6.4); sie
  wird nie geöffnet, weil der Link vom Modell kommt und ein Skript nennen könnte.
- **macOS:** Ein Ordner, den du im Öffnen-Dialog wählst, ist mit dieser Wahl freigegeben. Gemessen auf macOS 27 (Mac
  mini, Ordner Downloads): keine weitere Abfrage, auch nicht nach einem Neustart der App. Was du erlaubt hast, steht in
  **Systemeinstellungen → Datenschutz & Sicherheit → Dateien und Ordner**. Festplattenvollzugriff ist nicht nötig;
  Apple erklärt, warum es sicherer ist, nur einzelne Ordner freizugeben ([Apple, englisch](https://support.apple.com/en-us/149699)).

## Windows

Unter Windows hat der Agent nur die Datei-Werkzeuge; Befehle kann er dort nicht starten (dort gibt es noch keine
Sandbox ohne Netz). Namen, die Windows reserviert (`CON`, `NUL`, `COM1` …, auch mit Endung), und Namen mit Leerzeichen
oder Punkt am Ende werden abgelehnt: Windows legt solche Dateien trotzdem an, und sie lassen sich kaum löschen.

## Was du erwarten kannst

Gemessen auf einem Mac mini M4 mit 16 GB (Qwen3-8B Q4_K_M, Kontext 16384, 2026-12-01):

| Aufgabe | Ergebnis | Zeit |
| --- | --- | --- |
| „Korrigiere die Funktion add“ (sie subtrahierte) | Datei gelesen, richtige Änderung vorgeschlagen, nach Ja übernommen: 3 von 3 | 54–70 s |
| „Starte die Tests“ | Ordner angesehen, `python3 -m unittest discover` gestartet, den fehlschlagenden Test richtig erklärt | 85 s |
| ein Befehl, der das Internet braucht (`curl https://example.com`) | von der Sandbox abgelehnt; das Modell schob es aufs Netz, nicht auf die Sandbox | 38 s |

Ohne den kurzen Hinweis, den die App in den Systemprompt setzt („Dateien mit edit_file ändern, nicht nur den neuen Text
zeigen“), zeigte dasselbe Modell die Korrektur nur als Text. Ein kleines Modell antwortet manchmal, ohne ein Werkzeug zu
nehmen; frag noch einmal und nenne die Datei. Größere Modelle sind noch nicht gemessen.

## Wenn etwas nicht klappt

| Meldung | Warum | Was tun |
| --- | --- | --- |
| „Der Agent braucht ein GGUF-Modell (llama.cpp); dieses läuft auf MLX.“ | das Modell läuft auf MLX | ein GGUF-Modell wählen |
| „Dieser Ordner ist nicht mehr freigegeben …“ | der Ordner wurde in den Einstellungen entfernt | ihn mit **Ordner wählen …** neu wählen |
| „Der Agent hat nach 10 Runden Werkzeug-Aufrufen aufgehört.“ | die Aufgabe brauchte zu viele Schritte | in kleineren Schritten noch einmal fragen |
| `… is outside the working folder` (in einem Schritt) | das Modell wollte einen Pfad außerhalb des Ordners | nichts; die Datei relativ zum Ordner nennen |
| `… changed while the user was asked, read it again` | die Datei hat sich vor deinem Ja geändert | das Modell noch einmal versuchen lassen |
| `Could not resolve host` oder `Operation not permitted` bei einem Befehl | Befehle haben kein Netz | diesen Befehl selbst im Terminal starten |
| `stopped after 120 s` | der Befehl dauerte zu lange | lange Befehle selbst starten |
| das Modell zeigt nur Code, statt die Datei zu ändern | kleine Modelle tun das manchmal | „ändere die Datei“ sagen und sie nennen |
| „Antwort abgebrochen: Das Modell hat immer wieder dieselbe Zeile geschrieben.“ | ein kleines Modell hängt in einer Schleife (seit 0.6.4 hält der Chat es an) | mit anderen Worten fragen, neuen Chat starten oder ein größeres Modell nehmen |
