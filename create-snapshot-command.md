## Der Befehl `create-snapshot`

Erzeugt einen Snapshot der ENBREA-Datenbank.

```
enbrea create-snapshot
    {--config|-c} <Dateipfad>
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `create-snapshot` erzeugt ein Snapshot der ENBREA-Datenbank und gibt die ID des Snapshots zurück. Ein Snapshot ist ein Datenbank-Backup, das serverseitig gespeichert wird und bei Bedarf wieder eingespielt werden kann. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

Weitere Snapshot-Befehle wären:

+ [[restore-snapshot|restore-snapshot-command]]: Einen Snapshot der ENBREA-Datenbank wieder einspielen.
+ [[delete-snapshot|delete-snapshot-command]]: Einen Snapshot der ENBREA-Datenbank löschen.
+ [[list-snapshots|list-snapshots-command]]: Alle erstellten Snapshots der ENBREA-Datenbank auflisten.

### Beispiele

#### Beispiel 1

Erzeugt einen Snapshot der ENBREA-Datenbank und gibt die ID des Snapshots zurück.

```
enbrea create-snapshot --config c:\enbrea\config.json
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea create-snapshot -c c:\enbrea\config.json
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).
