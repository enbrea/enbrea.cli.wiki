## Der Befehl `restore-snapshot`

Spielt einen Snapshot der ENBREA-Datenbank wieder ein.

```
enbrea restore-snapshot
    {--config|-c} <Dateipfad>
    {--id|-id} <Snapshot-ID>
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `restore-snapshot` spielt einen zuvor erzeugten Snapshot der ENBREA-Datenbank wieder ein, setzt die ENBREA-Datenbank also zurück auf die Daten des Snaposhots.  Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

Snapshots werden automatisch beim Import von Daten nach ENBREA angelegt, können aber auch manuell erzeugt werden.

Weitere Snapshot-Befehle wären:

+ [[create-snapshot|create-snapshot-command]]: Einen Snapshot der ENBREA-Datenbank erzeugen.
+ [[delete-snapshot|delete-snapshot-command]]: Einen Snapshot der ENBREA-Datenbank löschen.
+ [[list-snapshots|list-snapshots-command]]: Alle erstellten Snapshots der ENBREA-Datenbank auflisten.

### Beispiele

#### Beispiel 1

Spielt einen Snapshot der ENBREA-Datenbank mit der ID `ef0ac248-5968-465a-ba33-6a649ee747da` wieder ein.

```
enbrea restore-snapshot --config c:\enbrea\config.json --id ef0ac248-5968-465a-ba33-6a649ee747da
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea restore-snapshot -c c:\enbrea\config.json -id ef0ac248-5968-465a-ba33-6a649ee747da
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).

+ ``--id`` oder ``-id``
	
    ID des Snaphots.
