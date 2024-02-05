## Was ist ENBREA CLI?

Das ENBREA Client Interface (kurz: ENBREA CLI) ist eine plattformunabhängige Konsolenanwendung. Sie erlaubt es, mit einer ENBREA-Instanz von einer lokalen Kommandozeile aus zu kommunizieren.

ENBREA CLI dient administrativen Zwecken und bietet folgende Funktionen:

+ Manueller oder automatisierter Import von Daten aus unterstützten Fachanwendungen nach ENBREA.
+ Manueller oder automatisierter Export von Daten aus ENBREA in unterstützte Fachanwendungen.
+ Erstellen und Wiedereinspielen von serverseitigen Datenbank-Snapshots
+ Erstellen und herunterladen von Datenbank-Backups

## ENBREA CLI unter Windows

### Installation

ENBREA CLI kann auf einem beliebigen Windows-Computer installiert werden:

1. Bitte die GitHub-Releases-Webseite für [ENBREA CLI][1] im Web-Browser öffnen.

2. Das passende Installationspaket für die aktuellste Version herunterladen. In der Regel wird dies das MSI-Paket für Windows 64bit sein.
	
3. Das MSI-Paket auf dem Computer starten und den Anweisungen folgen.	

  [1]: https://github.com/enbrea/enbrea.cli/releases

> [!IMPORTANT] 
> Die Installation von ENBREA CLI benötigt Administrationsrechte.

### Ein kurzer Test

ENBREA CLI wird über die Kommandozeile bedient. Dabei ist es Ihnen überlassen, ob Sie die klassische Windows-Eingabeaufforderung oder PowerShell nutzen möchten.

Ein Test mit Hilfe der Windows-Eingabeaufforderung soll sicherstellen, dass die Installation erfolgreich war:

1. Im Suchfeld der Windows-Taskleiste `Eingabeaufforderung` eintippen und die Windows-Eingabeaufforderung öffnen.

    [![Windows-Eingabeaufforderung starten][2]][2]

2. Folgendes eintippen und mit der Eingabetaste bestätigen.

    ```
	enbrea -?
	```

Es sollte eine Ausgabe erscheinen, welche die unterstützten Befehle von ENBREA CLI kurz und knapp beschreibt.

[![Ausgabe des Hilfe-Befehls von ENBREA CLI in der Windows-Eingabeaufforderung][3]][3]

  [2]: images/windows-prompt.png "Windows-Eingabeaufforderung starten"
  [3]: images/windows-prompt-help-cmd.png "Ausgabe des Hilfe-Befehls von ENBREA CLI in der Windows-Eingabeaufforderung"

## ENBREA CLI-Befehle

ENBREA CLI stellt die folgenden Befehle bereit:

+ [[init|init-command]]

   Legt eine neue [JSON-Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json) für den Import nach ENBREA und dem Export von ENBREA an. Diese Konfigurationsdatei muss anschließend editiert werden, um individuelle Dateipfade, URLs, Authentifizierung etc. festzulegen.

+ [[import|import-command]]

   Startet einen gewünschten Import nach ENBREA (z.B. von DAVINCI). Grundlage ist die zuvor erstellte und angepasste [JSON-Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).

+ [[export|export-command]]

   Startet einen gewünschten Export aus ENBREA (z.B. nach DAVINCI). Grundlage ist die zuvor erstellte und angepasste [JSON-Konfigurationsdatei](https://github.com/enbrea/enbrea.cli/blob/main/schema/config-schema.json).

+ [[list-schoolterms|list-schoolterms-command]]

   Listet alle verfügbaren ENBREA-Zeiträume auf.

+ [[create-snapshot|create-snapshot-command]]

   Erstellt einen Snapshot der ENBREA-Datenbank und legt diesen ab. Ein Snapshot (zu Deutsch: Momentaufnahme) ist ein serverseitiges Backup, dass Sie bei Bedarf zu einem späteren Zeitpunkt wieder einspielen können.

+ [[restore-snapshot|restore-snapshot-command]]

   Spielt einen Snapshot der ENBREA-Datenbank wieder ein.

+ [[delete-snapshot|delete-snapshot-command]]

   Löscht einen Snapshot der ENBREA-Datenbank und gibt den Speicherplatz wieder frei.

+ [[list-snapshots|list-snapshots-command]]

   Listet alle erstellten Snapshots der ENBREA-Datenbank auf.

+ [[create-import-task|create-import-task-command]]

   Plant eine Aufgabe im Windows-Aufgabenplaner zum automatisierten Import nach ENBREA.

+ [[enable-import-task|enable-import-task-command]]

   Aktiviert die Aufgabe im Windows-Aufgabenplaner zum automatisierten Import nach ENBREA.

+ [[disable-import-task|disable-import-task-command]]

   Deaktiviert die Aufgabe im Windows-Aufgabenplaner zum automatisierten Import nach ENBREA.

+ [[create-export-task|create-export-task-command]]

   Plant eine Aufgabe im Windows-Aufgabenplaner zum automatisierten Export aus ENBREA.

+ [[enable-export-task|enable-export-task-command]]

   Aktiviert die Aufgabe im Windows-Aufgabenplaner zum automatisierten Export aus ENBREA.

+ [[disable-export-task|disable-export-task-command]]

   Deaktiviert die Aufgabe im Windows-Aufgabenplaner zum automatisierten Export aus ENBREA.

+ [[delete-import-task|delete-import-task-command]]

   Löscht einen automatisierten Import aus dem Windows-Aufgabenplaner.

+ [[delete-export-task|delete-export-task-command]]

   Löscht einen automatisierten Export aus dem Windows-Aufgabenplaner.

+ [[delete-tasks|delete-tasks-command]]

   Löscht alle automatisierten Import- und Export-Aufgaben aus dem Windows-Aufgabenplaner.

+ [[list-tasks|list-tasks-command]]

   Listet alle erstellten Import- und Export-Aufgaben im Windows-Aufgabenplaner auf.

+ [[backup-offline|backup-offline-command]]

   Erstellt ein PostgreSQL-Backup der ENBREA-Datenbank und lädt es herunter. Mit dieser Funktion bekommen Sie Offline-Zugriff auf Ihre ENBREA-Daten.
