## Der Befehl `init`

Generiert eine neue JSON-Konfigurationsdatei als Vorlage. Diese Konfigurationsdatei ist Voraussetzung für alle weiteren Befehle von ENBREA CLI.

```
enbrea init 
    {--config|-c} <Dateipfad>
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Das Befehl `init` erstellt eine JSON-Datei, die als Konfigurationsvorlage für den Import von Daten nach ENBFEA, den Export von Daten aus ENBFEA sowie allen weiteren Behlen dient. Diese JSON-Datei muss anschließend in einem beliebigen Texteditor bearbeitet werden, um Pfade, Urls und andere Parameter an die eigenen Bedürfnisse anzupassen. 

### Beispiele

#### Beispiel 1

Erstellt eine neue Konfigurationsvorlage mit dem Dateinamen `config.json` im JSON-Format.

```
enbrea init --config c:\enbrea\config.json
```

#### Beispiel 2

Die Kurzform von Beispiel 1

```
enbrea init -c c:\enbrea\config.json
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).