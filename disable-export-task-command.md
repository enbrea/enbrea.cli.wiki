## Der Befehl `disable-export-task`

Deaktiviert die Aufgabe in der Windows-Aufgabenplanung zum Exportieren von Daten aus ENBREA.

```
enbrea disable-export-task
    {--provider|-p} {bbsplanung | davinci | edoosys | excel | magellan | schildnrw | untis}
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `disable-export-task` deaktiviert die Aufgabe in der Windows-Aufgabenplanung zum Exportieren von Daten aus ENBREA in eine externe Fachanwendung.

Weitere Aufgaben-Befehle wären:

+ [[create-export-task|create-export-task-command]]: Exportieren von Daten aus ENBREA automatisieren.
+ [[enable-export-task|enable-export-task-command]]: Das Exportieren von Daten aus ENBREA aktivieren.
+ [[list-tasks|list-tasks-command]]: Listet alle Aufgaben in der Windows-Aufgabenplanung auf.
+ [[delete-tasks|delete-tasks-command]]: Löscht alle Aufgaben in der Windows-Aufgabenplanung.

### Beispiele

#### Beispiel 1

Deaktiviert die Aufgabe in der Windows-Aufgabenplanung, welche Daten aus ENBREA nach DAVINCI exportiert. 

```
enbrea disable-export-task --provider davinci
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea disable-export-task -p davinci
```
	
### Parameter

+ ``--provider`` oder ``-p``
	
    Einer der folgenden Werte:
	
	+ `davinci`
	+ `magellan`
