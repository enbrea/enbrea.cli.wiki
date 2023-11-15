## Der Befehl `delete-import-task`

Löscht eine Aufgabe in der Windows-Aufgabenplanung zum Importieren von Daten nach ENBREA.

```
enbrea delete-import-task
    {--config|-c} <Dateipfad>
    {--provider|-p} {bbsplanung | davinci | edoosys | excel | magellan | schildnrw | untis}
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `delete-import-task` löscht eine Aufgabe in der Windows-Aufgabenplanung zum Importieren von Daten aus einer externen Fachanwendung nach ENBREA. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

Weitere Aufgaben-Befehle wären:

+ [[create-import-task|create-import-task-command]]: Importieren von Daten nach ENBREA automatisieren.
+ [[create-export-task|create-export-task-command]]: Exportieren von Daten aus ENBREA automatisieren.
+ [[delete-export-task|delete-export-task-command]]: Löscht eine Aufgabe zum Exportieren von Daten aus ENBREA.
+ [[delete-tasks|delete-tasks-command]]: Löscht alle Aufgaben in der Windows-Aufgabenplanung.
+ [[list-tasks|list-tasks-command]]: Listet alle Aufgaben in der Windows-Aufgabenplanung auf.

### Beispiele

#### Beispiel 1

Löscht eine Aufgabe in der Windows-Aufgabenplanung, welche Daten von DAVINCI nach ENBREA importiert. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
enbrea delete-import-task --config c:\enbrea\config.json --provider davinci
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea delete-import-task -c c:\enbrea\config.json -p davinci
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).
	
+ ``--provider`` oder ``-p``
	
    Einer der folgenden Werte:
	
	+ `davinci`
	+ `magellan`
	+ `untis`
	+ `edoosys`
	+ `schildnrw`
	+ `bbsplanung`
	+ `excel`
