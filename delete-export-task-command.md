## Der Befehl `delete-export-task`

Löscht eine Aufgabe in der Windows-Aufgabenplanung zum Exportieren von Daten aus ENBREA.

```
enbrea delete-export-task
    {--config|-c} <Dateipfad>
    {--provider|-p} {davinci | magellan}
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `delete-export-task` löscht eine Aufgabe in der Windows-Aufgabenplanung zum Exportieren von Daten aus ENBREA in eine externe Fachanwendung. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

Weitere Aufgaben-Befehle wären:

+ [[create-import-task|create-import-task-command]]: Importieren von Daten nach ENBREA automatisieren.
+ [[create-export-task|create-export-task-command]]: Exportieren von Daten aus ENBREA automatisieren.
+ [[delete-import-task|delete-import-task-command]]: Löscht eine Aufgabe zum Importieren von Daten nach ENBREA.
+ [[delete-tasks|delete-tasks-command]]: Löscht alle Aufgaben in der Windows-Aufgabenplanung.
+ [[list-tasks|list-tasks-command]]: Listet alle Aufgaben in der Windows-Aufgabenplanung auf.

### Beispiele

#### Beispiel 1

Löscht eine Aufgabe in der Windows-Aufgabenplanung, welche Daten von ENBREA nach DAVINCI exportieren. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
enbrea delete-export-task --config c:\enbrea\config.json --provider davinci
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea delete-export-task -c c:\enbrea\config.json -p davinci
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).
	
+ ``--provider`` oder ``-p``
	
    Einer der folgenden Werte:
	
	+ `davinci`
	+ `magellan`
