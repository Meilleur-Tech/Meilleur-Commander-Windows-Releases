# Fabric Commander für Windows installieren

## Windows x64 und ARM64

1. Auf der [Downloadseite](../README.md) die Version für dein Gerät auswählen.
2. Die passende **Setup.exe** herunterladen.
3. Das Installationsprogramm starten und den Anweisungen folgen.
4. **Ab 2.2.15 (x64):** „Mit Kundenkonto“ stehen lassen. Nach der Installation geht die App auf. „Mit Konto anmelden“ wählen und den Code im Browser bestätigen. Danach auswählen, was die KI darf.
5. **Mit eigenem Gateway oder 2.2.10 (ARM64):** den passenden Verbindungsweg auswählen und den Kopplungscode verwenden.

Windows warnt beim Start des Setups vor einem unbekannten Herausgeber: „Weitere Informationen“, dann „Trotzdem ausführen“.

Aktuell sind **2.3.1** für x64 und **2.2.10** für ARM64. Frühere Testversionen sind nicht die aktuellen Downloads. Wähle ausschließlich die Variante, die zu deinem Windows-Gerät passt.

## Von 2.3.0 auf 2.3.1 (x64)

In der App **Einstellungen → Update & Wartung → Nach Updates suchen** öffnen, dann **Update installieren**. Kopplung und Anmeldung bleiben erhalten. Den Computer direkt nach dem Update nicht hart ausschalten.

## Von 2.2.15 oder 2.2.10 auf 2.3.1 (x64)

Bitte einmal neu installieren:

1. In den Einstellungen der alten App das Gerät trennen.
2. Den Commander unter Einstellungen, Apps, Installierte Apps entfernen.
3. 2.3.1 installieren und neu anmelden oder koppeln.

Ohne Schritt 1 kann die alte Kopplung danach wieder aktiv sein, das Gerät ist dann nicht gesperrt.

## Entfernen

Unter Einstellungen, Apps, Installierte Apps entfernen. Bei einem Gerät mit Konto fragt 2.3.1, ob es abgemeldet werden soll. „Nein“ ist vorgewählt: Das Gerät bleibt im Konto, eine neue Installation nutzt die bisherige Anmeldung. „Ja“ meldet es ab und löscht auch die Daten.

## Aktualisieren

In der Anwendung **Einstellungen → Update & Wartung → Nach Updates suchen** öffnen. Wenn für dein Gerät eine freigegebene neuere Version angeboten wird, den Installationshinweisen folgen. Die Updatepakete mit Endung ZIP sind nicht zum manuellen Entpacken vorgesehen.

## Vorherige Version wiederherstellen

Falls die Anwendung die Wiederherstellung einer früheren Version anbietet, diese Funktion nutzen. Eine ältere Version ist nur auswählbar, wenn eine vollständige vorherige Installation vorhanden ist.

## Benötigt

- Passendes Windows-Gerät (x64 oder ARM64)
- Netzwerkzugang für die Geräteverbindung; das Herunterladen und Prüfen eines signierten Client-Updates benötigt kein laufendes Gateway
- Berechtigung, das Setup auszuführen und das Gerät zu verbinden

Siehe auch [Fehlerbehebung](FEHLERBEHEBUNG.md).
