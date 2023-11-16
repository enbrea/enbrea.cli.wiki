## Der Befehl `import`

Importiert Daten aus einer externen Fachanwendung nach ENBREA.

```
enbrea import 
    {--config|-c} <Dateipfad>
    {--provider|-p} {bbsplanung | davinci | edoosys | excel | magellan | schildnrw | untis}
    [{--log|-l} <Ordnerpfad>]
    [--skip-enbrea]
    [--skip-provider]
    [--skip-snapshot]
```

Erläuterungen zum Befehlssyntax [[findest Du hier|command-syntax]].

### Beschreibung

Der Befehl `import` orchestriert den Export aus einer Fachanwendung ins ECF-Format und das anschließende Hochladen und Einmischen der ECF-Dateien nach ENBREA. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Befehls [[init|init-command]] kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

Die folgenden Fachanwendungen werden unterstützt:

+ DAVINCI
+ MAGELLAN
+ Untis
+ edoo.sys
+ Schild-NRW
+ BBS-Planung
+ Einfache Exceltabellen (XLSX oder CSV)

### Beispiele

#### Beispiel 1

Exportiert DAVINCI-Daten ins ECF-Format und importiert diese Dateien anschließend nach ENBREA. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
enbrea import --config c:\enbrea\config.json --provider davinci 
```

#### Beispiel 2

Exportiert MAGELLAN-Daten ins ECF-Format, importiert diese Dateien aber *NICHT* nach ENBREA. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
enbrea import --config c:\enbrea\config.json --provider magellan --skip-enbrea 
```

#### Beispiel 3

Die Kurzform von Beispiel 1

```
enbrea import -c c:\enbrea\config.json -p davinci
```
	
### Parameter

+ ``--config`` oder ``-c``
	
    Dateipfad zur JSON-Konfigurationsdatei. Syntax und Beschreibung finden sich im [JSON-Schema der Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).

+ ``--provider`` oder ``-p``
	
    Einer der folgenden Werte:
	
	+ `davinci`
	+ `magellan`
	+ `untis`
	+ `edoosys`
	+ `schildnrw`
	+ `bbsplanung`
	+ `excel`

+ ``--log`` oder ``-l``
	
    Optionaler Ordnerpfad für Log-Dateien. Mit diesem Parameter kann gesteuert werden, ob und wo der Durchlauf des Befehls geloggt werden soll. Ein Log wird in Form von Textdateien angelegt. Für jeden Tag eine Datei, 90 Tage lang. Log-Dateien, die älter als 90 Tage sind, werden automatisch gelöscht.

+ ``--skip-provider``
	
    Ist dieser Schalter gesetzt, erzeugt ENBREA CLI keine neuen ECF-Dateien aus der externen Fachanwendung, sondern geht beim Import nach ENBREA davon aus, dass diese schon vorliegen. Dieser Schalter ist vor allem für Testzwecke gedacht.

+ ``--skip-enbrea``
	
    Ist dieser Schalter gesetzt, bricht ENBREA CLI nach dem Erzeugen der ECF-Dateien ab. Sehr praktisch, wenn man nur die ECF-Dateien haben möchte, aber keinen Import nach ENBREA durchführen will. Dieser Schalter ist vor allem für Testzwecke gedacht.

+ ``--skip-snapshot``
	
    Ist dieser Schalter gesetzt, erstellt ENBREA CLI keinen Snapshot vor dem Import nach ENBREA. Dieser Schalter ist vor allem für Testzwecke gedacht.
