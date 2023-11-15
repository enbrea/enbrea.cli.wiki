## Der Befehl `backup-offline`

Erstellt ein Backup der ENBREA-Datenbank und stellt es als Datei zur Verfügung.

```
enbrea backup-offline
    {--config|-c} <Dateipfad>
    {--out|-o} <Dateipfad>
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `backup-offline` erstellt ein aktuelles Backup der ENBREA-Datenbank und stellt es als Backup-Datei zur Verfügung. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

ENBREA nutzt [PostgreSQL][1] als Datenbank-Management-System, das Backup kann also in eine eigene PostgreSQL-Instanz eingespielt und genutzt werden (z.B. für Statistikzwecke).

  [1]: https://www.postgresql.org/

### Beispiele

#### Beispiel 1

Erstellt ein Backup der ENBREA-Datenbank, lädt es herunter und speichert es in der Datei `meine-daten.backup`.

```
enbrea backup-offline --config c:\enbrea\config.json --out c:\enbrea\meine-daten.backup
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea backup-offline -c c:\enbrea\config.json -o c:\enbrea\meine-daten.backup
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).

+ ``--out`` oder ``-o``
	
    Dateipfad zur Backupdatei, die erstellt werden soll.
