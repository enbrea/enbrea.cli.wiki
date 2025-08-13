## Der Befehl `create-import-task`

Erstellt eine Aufgabe in der Windows-Aufgabenplanung zum Importieren von Daten nach Enbrea.

```
enbrea create-import-task
    {--config|-c} <Dateipfad>
    {--provider|-p} {bbsplanung | danis | davinci | edoosys | excel | magellan | saxsvs | schildnrw | untis}
    {--interval|-i} <Importintervall in Minuten>
    [{--suffix|-s} <Optionaler Namenssuffix>]
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `create-import-task` erstellt eine Aufgabe in der Windows-Aufgabenplanung zum Importieren von Daten aus einer externen Fachanwendung nach Enbrea. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

> [!IMPORTANT] 
> Enbrea CLI erstellt diese Aufgabe stets als **deaktiviert**, um zu verhindern, dass der automatisierte Import unkontrolliert startet. Um die Aufgabe zu aktivieren, muss daher in einem zweiten Schritt der Befehl [[enable-import-task|enable-import-task-command]] aufgerufen werden.

Weitere Aufgaben-Befehle wären:

+ [[enable-import-task|enable-import-task-command]]: Aktiviert eine Aufgabe zum Importieren von Daten nach Enbrea.
+ [[delete-import-task|delete-import-task-command]]: Löscht eine Aufgabe zum Importieren von Daten nach Enbrea.
+ [[create-export-task|create-export-task-command]]: Exportieren von Daten aus Enbrea automatisieren.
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

#### Beispiel 3

Die Kurzform von Beispiel 2 mit zusätzlichem Namenssuffix.

```
enbrea create-import-task -c c:\enbrea\config.json -p davinci -i 15 -s test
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
	+ `saxsvs`
	+ `excel`

+ ``--interval`` oder ``-i``
	
    Das Importintervall in Minuten.

+ ``--suffix`` oder ``-s``
	
    Ein optionaler Namenssuffix für die Aufgabe
