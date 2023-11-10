## Befehlszeilensyntax

In der folgenden Tabelle wird die Notation beschrieben, die zum Angeben der Befehlszeilensyntax verwendet wird.

Notation                                   | Beschreibung
------------------------------------------ | ------------
Text ohne eckige oder geschweifte Klammern | Elemente, die Du wie gezeigt eingeben müssen.
`<Text zwischen spitzen Klammern>`         | Platzhalter, für den Du einen Wert angeben müssen.
`{Text zwischen geschweiften Klammern}`    | Satz erforderlicher Elemente. Du musst Dich für eine Option entscheiden.
`[Text zwischen eckigen Klammern]`         | Optionale Elemente.
Senkrechter Strich (`\|`)                  | Trennzeichen für sich gegenseitig ausschließende Elemente. Du musst Dich für eine Option entscheiden.

Es folgen ein paar Beispiele.

### Beispiel 1

Folgender Syntax:

```
enbrea export 
    {--config | -c} <Dateipfad>
```

Der Parameter nach dem Export-Befehl kann entweder `--config` oder `-c` lauten. Es muss aber einer von beiden sein. Die folgenden Aufrufe sind gültig:

```
enbrea export --config c:\MeinOrdner\MeineDatei
enbrea export -c c:\MeinOrdner\MeineDatei
```

### Beispiel 2

Folgender Syntax:

```
enbrea export 
    [{--config | -c} <Dateipfad>]
```

Der Parameter nach dem Export-Befehl kann entweder `--config` oder `-c` lauten. Es kann aber auch komplett weggeleassen werden. Die folgenden Aufrufe sind gültig:

```
enbrea export --config c:\MeinOrdner\MeineDatei
enbrea export -c c:\MeinOrdner\MeineDatei
enbrea export
```

### Beispiel 3

Folgender Syntax:

```
enbrea export 
    --provider {davinci | magellan}
```

Der Parameter nach dem Export-Befehl muss `--provider` lauten. Der Wert des Parameters muss entweder `davinci` oder `magellan` lauten. Die folgenden Aufrufe sind gültig:

```
enbrea export --provider davinci
enbrea export --provider magellan
```