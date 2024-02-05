## Der Befehl `enable-import-task`

Aktiviert die Aufgabe in der Windows-Aufgabenplanung zum Importieren von Daten nach ENBREA.

```
enbrea enable-import-task
    {--provider|-p} {bbsplanung | davinci | edoosys | excel | magellan | schildnrw | untis}
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `enable-import-task` aktiviert die Aufgabe in der Windows-Aufgabenplanung zum Importieren von Daten aus einer externen Fachanwendung nach ENBREA.

Weitere Aufgaben-Befehle wären:

+ [[create-import-task|create-import-task-command]]: Importieren von Daten nach ENBREA automatisieren.
+ [[disable-import-task|disable-import-task-command]]: Das Importieren von Daten nach ENBREA deaktivieren.
+ [[list-tasks|list-tasks-command]]: Listet alle Aufgaben in der Windows-Aufgabenplanung auf.
+ [[delete-tasks|delete-tasks-command]]: Löscht alle Aufgaben in der Windows-Aufgabenplanung.

### Beispiele

#### Beispiel 1

Aktiviert die Aufgabe in der Windows-Aufgabenplanung, welche Daten von DAVINCI nach ENBREA importiert. 

```
enbrea enable-import-task --provider davinci
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea enable-import-task -p davinci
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
	+ `excel`
