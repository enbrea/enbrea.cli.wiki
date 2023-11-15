## Der Befehl `export`

Exportiert Daten aus ENBREA in eine externe Fachanwendung.

```
enbrea export 
    {--config|-c} <Dateipfad>
    {--provider|-p} {davinci | magellan}
    [{--log|-l} <Ordnerpfad>]
    [--skip-enbrea]
    [--skip-provider]
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `export` orchestriert den Export aus ENBREA ins ECF-Format und das anschließende Einspielen der ECF-Dateien in eine Fachanwendung. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

Die folgenden Fachanwendungen werden unterstützt:

+ DAVINCI
+ MAGELLAN

### Beispiele

#### Beispiel 1

Exportiert ENBREA-Daten ins ECF-Format und importiert diese Dateien anschließend nach DAVINCI. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
enbrea export --config c:\enbrea\config.json --provider davinci 
```

#### Beispiel 2

Exportiert ENBREA-Daten ins ECF-Format, importiert diese Dateien aber *NICHT* nach MAGELLAN. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
enbrea export --config c:\enbrea\config.json --provider magellan --skip-provider 
```

#### Beispiel 3

Die Kurzform von Beispiel 1.

```
enbrea export -c c:\enbrea\config.json -p davinci
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).

+ ``--provider`` oder ``-p``
	
    Einer der folgenden Werte: 
	
	+ `davinci`
	+ `magellan`

+ ``--log`` oder ``-l``
	
    Optionaler Ordnerpfad für Log-Dateien. Mit diesem Parameter kann gesteuert werden, ob und wo der Durchlauf des Befehls geloggt werden soll. Ein Log wird in Form von Textdateien angelegt. Für jeden Tag eine Datei, 90 Tage lang. Log-Dateien, die älter als 90 Tage sind, werden automatisch gelöscht.

+ ``--skip-enbrea``
	
    Ist dieser Schalter gesetzt, erzeugt ENBREA CLI keine neuen ECF-Dateien aus ENBREA, sondern geht beim Import in die Fachanwendung aus, dass diese schon vorliegen. Dieser Schalter ist vor allem für Testzwecke gedacht.

+ ``--skip-provider``
	
    Ist dieser Schalter gesetzt, bricht ENBREA CLI nach dem Erzeugen der ECF-Dateien ab. Sehr praktisch, wenn man nur die ECF-Dateien haben möchte, aber keinen Import in die Fachanwendung durchführen will. Dieser Schalter ist vor allem für Testzwecke gedacht.
