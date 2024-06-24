## Der Befehl `list-snapshots`

Listet alle verfügbaren Snapshots der Enbrea-Datenbank auf.

```
enbrea list-snapshots
    {--config|-c} <Dateipfad>
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `list-snapshots` listet alle verfügbaren Snapshots der Enbrea-Datenbank mit ihrer ID und dem Zeitpunkt der Erstellung auf. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

Snapshots werden automatisch beim Import von Daten nach Enbrea angelegt, können aber auch manuell erzeugt werden.

Weitere Snapshot-Befehle wären:

+ [[create-snapshot|create-snapshot-command]]: Einen Snapshot der Enbrea-Datenbank erzeugen.
+ [[restore-snapshot|restore-snapshot-command]]: Einen Snapshot der Enbrea-Datenbank wieder einspielen.
+ [[delete-snapshot|delete-snapshot-command]]: Einen Snapshot der Enbrea-Datenbank löschen.

### Beispiele

#### Beispiel 1

Listet alle Snapshots der Enbrea-Datenbank auf.

```
enbrea list-snapshots --config c:\enbrea\config.json 
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea list-snapshots -c c:\enbrea\config.json
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).
