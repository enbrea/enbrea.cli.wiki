## Der Befehl `enable-export-task`

Aktiviert die Aufgabe in der Windows-Aufgabenplanung zum Exportieren von Daten aus ENBREA.

```
enbrea enable-export-task
    {--provider|-p} {davinci | magellan}
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `enable-export-task` aktiviert die Aufgabe in der Windows-Aufgabenplanung zum Exportieren von Daten aus ENBREA in eine externe Fachanwendung.

Weitere Aufgaben-Befehle wären:

+ [[create-export-task|create-export-task-command]]: Exportieren von Daten aus ENBREA automatisieren.
+ [[disable-export-task|disable-export-task-command]]: Das Exportieren von Daten aus ENBREA deaktivieren.
+ [[list-tasks|list-tasks-command]]: Listet alle Aufgaben in der Windows-Aufgabenplanung auf.
+ [[delete-tasks|delete-tasks-command]]: Löscht alle Aufgaben in der Windows-Aufgabenplanung.

### Beispiele

#### Beispiel 1

Aktiviert die Aufgabe in der Windows-Aufgabenplanung, welche Daten aus ENBREA nach DAVINCI exportiert. 

```
enbrea enable-export-task --provider davinci
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea enable-export-task -p davinci
```
	
### Parameter

+ ``--provider`` oder ``-p``
	
    Einer der folgenden Werte:
	
	+ `davinci`
	+ `magellan`
