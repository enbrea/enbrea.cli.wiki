## Der Befehl `create-import-task`

Erstellt eine Aufgabe in der Windows-Aufgabenplanung zum Importieren von Daten aus einer externen Fachanwendung nach Enbrea.

```
enbrea create-import-task
    {--config|-c} <Dateipfad>
    {--provider|p} {bbsplanung | danis | davinci | edoosys | excel | magellan | schildnrw | untis}
    {--interval|-i} <Importintervall in Minuten>
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `create-snapshot` erstellt eine Aufgabe in der Windows-Aufgabenplanung zum Importieren von Daten aus einer externen Fachanwendung nach Enbrea. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

Weitere Aufgaben-Befehle wären:

+ [[create-import-task|create-import-task-command]]: Importieren von Daten nach Enbrea automatisieren.
+ [[delete-import-task|delete-import-task-command]]: Löscht eine Aufgabe zum Importieren von Daten nach Enbrea.
+ [[delete-export-task|delete-export-task-command]]: Löscht eine Aufgabe zum Exportieren von Daten aus Enbrea.
+ [[delete-tasks|delete-tasks-command]]: Löscht alle Aufgaben in der Windows-Aufgabenplanung.
+ [[list-tasks|list-tasks-command]]: Listet alle Aufgaben in der Windows-Aufgabenplanung auf.

### Beispiele

#### Beispiel 1

Erstellt eine Aufgabe in der Windows-Aufgabenplanung, welche alle 15 Minuten DAVINCI-Daten ins ECF-Format exportiert und anschließend diese Dateien nach Enbrea importiert. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
enbrea create-import-task --config c:\enbrea\config.json --provider davinci --interval 15
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea create-import-task -c c:\enbrea\config.json -p davinci -i 15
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
	+ `danis`
	+ `excel`

+ ``--interval`` oder ``-i``
	
    Das Importintervall in Minuten.
