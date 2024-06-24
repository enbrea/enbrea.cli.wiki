## Der Befehl `list-schoolterms`

Listet alle verfügbaren Enbrea-Zeiträume auf.

```
enbrea list-schoolterms
    {--config|-c} <Dateipfad>
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `list-schoolterms` listet alle verfügbaren Enbrea-Zeiträume mit Kürzel, Von-Datum und Bis-Datum auf. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

### Beispiele

#### Beispiel 1

Listet alle verfügbaren Enbrea-Zeiträume auf.

```
enbrea list-schoolterms --config c:\enbrea\config.json 
```

#### Beispiel 2

Die Kurzform von Beispiel 1.

```
enbrea list-schoolterms -c c:\enbrea\config.json
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).
