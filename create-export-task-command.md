## Der Befehl `create-export-task`

Erstellt eine Aufgabe in der Windows-Aufgabenplanung zum Exportieren von Daten aus Enbrea in eine externe Fachanwendung.

```
enbrea create-export-task
    {--config|-c} <Dateipfad>
    {--provider|p} {davinci | magellan}
    {--interval|-i} <Exportintervall in Minuten>
    [{--suffix|-s} <Optionaler Namenssuffix>]
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `create-export-task` erstellt eine Aufgabe in der Windows-Aufgabenplanung zum Exportieren von Daten aus Enbrea in eine externe Fachanwendung. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

> [!IMPORTANT] 
> Enbrea CLI erstellt diese Aufgabe stets als **deaktiviert**, um zu verhindern, dass der automatisierte Export unkontrolliert startet. Um die Aufgabe zu aktivieren, muss daher in einem zweiten Schritt der Befehl [[enable-export-task|enable-export-task-command]] aufgerufen werden.

Weitere Aufgaben-Befehle wären:

+ [[enable-export-task|enable-export-task-command]]: Aktiviert eine Aufgabe zum Exportieren von Daten aus Enbrea.
+ [[delete-export-task|delete-export-task-command]]: Löscht eine Aufgabe zum Exportieren von Daten aus Enbrea.
+ [[create-import-task|create-import-task-command]]: Importieren von Daten nach Enbrea automatisieren.
+ [[delete-import-task|delete-import-task-command]]: Löscht eine Aufgabe zum Importieren von Daten nach Enbrea.
+ [[delete-tasks|delete-tasks-command]]: Löscht alle Aufgaben in der Windows-Aufgabenplanung.
+ [[list-tasks|list-tasks-command]]: Listet alle Aufgaben in der Windows-Aufgabenplanung auf.

### Beispiele

#### Beispiel 1

Erstellt eine Aufgabe in der Windows-Aufgabenplanung, welche alle 15 Minuten Enbrea-Daten ins ECF-Format exportiert und anschließend diese Dateien nach DAVINCI importiert. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
enbrea create-export-task --config c:\enbrea\config.json --provider davinci --interval 15
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea create-export-task -c c:\enbrea\config.json -p davinci -i 15
```

#### Beispiel 3

Die Kurzform von Beispiel 2 mit zusätzlichem Namenssuffix.

```
enbrea create-export-task -c c:\enbrea\config.json -p davinci -i 15 -s test
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).
	
+ ``--provider`` oder ``-p``
	
    Einer der folgenden Werte:
	
	+ `davinci`
	+ `magellan`

+ ``--interval`` oder ``-i``
	
    Das Exportintervall in Minuten.

+ ``--suffix`` oder ``-s``
	
    Ein optionaler Namenssuffix für die Aufgabe
