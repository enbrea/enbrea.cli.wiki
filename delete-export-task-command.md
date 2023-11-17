## Der Befehl `delete-export-task`

Löscht eine Aufgabe in der Windows-Aufgabenplanung zum Exportieren von Daten aus ENBREA.

```
enbrea delete-export-task
    {--provider|-p} {davinci | magellan}
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `delete-export-task` löscht eine Aufgabe in der Windows-Aufgabenplanung zum Exportieren von Daten aus ENBREA in eine externe Fachanwendung.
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
enbrea delete-export-task --provider davinci
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea delete-export-task -p davinci
```
	
### Parameter

+ ``--provider`` oder ``-p``
	
    Einer der folgenden Werte:
	
	+ `davinci`
	+ `magellan`
