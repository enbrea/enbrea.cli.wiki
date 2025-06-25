## Der Befehl `enable-export-task`

Aktiviert die Aufgabe in der Windows-Aufgabenplanung zum Exportieren von Daten aus Enbrea.

```
enbrea enable-export-task
    {--provider|-p} {davinci | magellan}
    [{--suffix|-s} <Optionaler Namenssuffix>]
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `enable-export-task` aktiviert die Aufgabe in der Windows-Aufgabenplanung zum Exportieren von Daten aus Enbrea in eine externe Fachanwendung.

Weitere Aufgaben-Befehle wären:

+ [[create-export-task|create-export-task-command]]: Exportieren von Daten aus Enbrea automatisieren.
+ [[disable-export-task|disable-export-task-command]]: Das Exportieren von Daten aus Enbrea deaktivieren.
+ [[list-tasks|list-tasks-command]]: Listet alle Aufgaben in der Windows-Aufgabenplanung auf.
+ [[delete-tasks|delete-tasks-command]]: Löscht alle Aufgaben in der Windows-Aufgabenplanung.

### Beispiele

#### Beispiel 1

Aktiviert die Aufgabe in der Windows-Aufgabenplanung, welche Daten aus Enbrea nach DAVINCI exportiert. 

```
enbrea enable-export-task --provider davinci
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea enable-export-task -p davinci
```

#### Beispiel 3

Die Kurzform von Beispiel 2 mit zusätzlichem Namenssuffix.

```
enbrea enable-export-task -p davinci -s test
```
	
### Parameter

+ ``--provider`` oder ``-p``
	
    Einer der folgenden Werte:
	
	+ `davinci`
	+ `magellan`

+ ``--suffix`` oder ``-s``
	
    Ein optionaler Namenssuffix für die Aufgabe
