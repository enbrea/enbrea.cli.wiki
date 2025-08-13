## Der Befehl `enable-import-task`

Aktiviert die Aufgabe in der Windows-Aufgabenplanung zum Importieren von Daten nach Enbrea.

```
enbrea enable-import-task
    {--provider|-p} {bbsplanung | danis | davinci | edoosys | excel | magellan | saxsvs | schildnrw | untis}
    [{--suffix|-s} <Optionaler Namenssuffix>]
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `enable-import-task` aktiviert die Aufgabe in der Windows-Aufgabenplanung zum Importieren von Daten aus einer externen Fachanwendung nach Enbrea.

Weitere Aufgaben-Befehle wären:

+ [[create-import-task|create-import-task-command]]: Importieren von Daten nach Enbrea automatisieren.
+ [[disable-import-task|disable-import-task-command]]: Das Importieren von Daten nach Enbrea deaktivieren.
+ [[list-tasks|list-tasks-command]]: Listet alle Aufgaben in der Windows-Aufgabenplanung auf.
+ [[delete-tasks|delete-tasks-command]]: Löscht alle Aufgaben in der Windows-Aufgabenplanung.

### Beispiele

#### Beispiel 1

Aktiviert die Aufgabe in der Windows-Aufgabenplanung, welche Daten von DAVINCI nach Enbrea importiert. 

```
enbrea enable-import-task --provider davinci
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea enable-import-task -p davinci
```

#### Beispiel 3

Die Kurzform von Beispiel 2 mit zusätzlichem Namenssuffix.

```
enbrea enable-import-task -p davinci -s test
```
	
### Parameter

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

+ ``--suffix`` oder ``-s``
	
    Ein optionaler Namenssuffix für die Aufgabe
