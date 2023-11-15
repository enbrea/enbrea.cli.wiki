## Der Befehl `list-tasks`

Listet alle erstellten Aufgaben in der Windows-Aufgabenplanung auf, die zum Importieren von Daten nach ENBREA oder zum Exportieren von Daten aus ENBREA angelegt wurden.

```
enbrea list-tasks
    {--config|-c} <Dateipfad>
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `list-tasks` listet alle Aufgaben in der Windows-Aufgabenplanung auf, die zum Importieren von Daten aus einer externen Fachanwendung nach ENBREA und zum Exportieren von Daten aus ENBREA in eine externe Fachanwendung erstellt wurden. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

Weitere Aufgaben-Befehle wären:

+ [[create-import-task|create-import-task-command]]: Importieren von Daten nach ENBREA automatisieren.
+ [[create-export-task|create-export-task-command]]: Exportieren von Daten aus ENBREA automatisieren.
+ [[delete-import-task|delete-import-task-command]]: Löscht eine Aufgabe zum Importieren von Daten nach ENBREA.
+ [[delete-export-task|delete-export-task-command]]: Löscht eine Aufgabe zum Exportieren von Daten aus ENBREA.
+ [[delete-tasks|delete-tasks-command]]: Löscht alle Aufgaben in der Windows-Aufgabenplanung.

### Beispiele

#### Beispiel 1

Listet alle erstellten Aufgaben in der Windows-Aufgabenplanung auf, welche Daten nach ENBREA importieren oder Daten aus ENBREA exportieren. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
enbrea list-tasks --config c:\enbrea\config.json
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea list-tasks -c c:\enbrea\config.json
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).
