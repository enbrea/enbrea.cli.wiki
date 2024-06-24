## Der Befehl `delete-snapshot`

Löscht einen Snapshot der Enbrea-Datenbank.

```
enbrea delete-snapshot
    {--config|-c} <Dateipfad>
    {--id|-id} <Snapshot-ID>
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `delete-snapshot` löscht einen zuvor erzeugten Snapshot der Enbrea-Datenbank. Ein Snapshot ist ein Datenbank-Backup, das serverseitig gespeichert wird und bei Bedarf wieder eingespielt werden kann. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

Snapshots werden automatisch beim Import von Daten nach Enbrea angelegt, können aber auch manuell erzeugt werden.

Weitere Snapshot-Befehle wären:

+ [[create-snapshot|create-snapshot-command]]: Einen Snapshot der Enbrea-Datenbank erzeugen.
+ [[restore-snapshot|restore-snapshot-command]]: Einen Snapshot der Enbrea-Datenbank wieder einspielen.
+ [[list-snapshots|list-snapshots-command]]: Alle erstellten Snapshots der Enbrea-Datenbank auflisten.

### Beispiele

#### Beispiel 1

Löscht einen Snapshot der Enbrea-Datenbank mit der ID `ef0ac248-5968-465a-ba33-6a649ee747da`.

```
enbrea create-snapshot --config c:\enbrea\config.json --id ef0ac248-5968-465a-ba33-6a649ee747da
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea delete-snapshot -c c:\enbrea\config.json -id ef0ac248-5968-465a-ba33-6a649ee747da
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).

+ ``--id`` oder ``-id``
	
    ID des Snaphots.
