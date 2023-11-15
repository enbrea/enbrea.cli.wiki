## Der Befehl `delete-tasks`

Löscht alle Aufgaben in der Windows-Aufgabenplanung, die zum Importieren von Daten nach ENBREA oder zum Exportieren von Daten aus ENBREA angelegt wurden.

```
enbrea delete-tasks
    {--config|-c} <Dateipfad>
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `delete-tasks` löscht alle Aufgaben in der Windows-Aufgabenplanung zum Importieren von Daten aus einer externen Fachanwendung nach ENBREA und zum Exportieren von Daten aus ENBREA in eine externe Fachanwendung. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

Weitere Aufgaben-Befehle wären:

+ [[create-import-task|create-import-task-command]]: Importieren von Daten nach ENBREA automatisieren.
+ [[create-export-task|create-export-task-command]]: Exportieren von Daten aus ENBREA automatisieren.
+ [[delete-import-task|delete-import-task-command]]: Löscht eine Aufgabe zum Importieren von Daten nach ENBREA.
+ [[delete-export-task|delete-export-task-command]]: Löscht eine Aufgabe zum Exportieren von Daten aus ENBREA.
+ [[list-tasks|list-tasks-command]]: Listet alle Aufgaben in der Windows-Aufgabenplanung auf.

### Beispiele

#### Beispiel 1

Löscht alle Aufgaben in der Windows-Aufgabenplanung, welche Daten nach ENBREA importieren oder Daten aus ENBREA exportieren. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
enbrea delete-tasks --config c:\enbrea\config.json
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea delete-tasks -c c:\enbrea\config.json
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).
