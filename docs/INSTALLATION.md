# Fabric Commander für Windows installieren

## Windows x64 und ARM64

1. Auf der [Downloadseite](../README.md) die Version für dein Gerät auswählen.
2. Die passende **Setup.exe** herunterladen.
3. Das Installationsprogramm starten und den Anweisungen folgen.
4. **Ab 2.2.15 (x64):** „Mit Kundenkonto“ stehen lassen. Nach der Installation die App öffnen, falls sie nicht erscheint: über das Startmenü. „Mit Konto anmelden“ wählen und den Code im Browser bestätigen. Danach auswählen, was die KI darf.
5. **Mit eigenem Gateway oder 2.2.10 (ARM64):** den passenden Verbindungsweg auswählen und den Kopplungscode verwenden.

Windows warnt beim Start des Setups vor einem unbekannten Herausgeber: „Weitere Informationen“, dann „Trotzdem ausführen“.

Aktuell sind **2.2.15** für x64 und **2.2.10** für ARM64. Frühere Testversionen sind nicht die aktuellen Downloads. Wähle ausschließlich die Variante, die zu deinem Windows-Gerät passt.

## Von 2.2.10 auf 2.2.15 (x64)

2.2.10 zeigt 2.2.15 als Update an. Bitte nicht darüber aktualisieren, das ist nicht getestet. Stattdessen:

1. In den Einstellungen von 2.2.10 „Logout / Gerät trennen“ wählen.
2. Den Commander unter Einstellungen, Apps, Installierte Apps entfernen.
3. 2.2.15 installieren und neu verbinden.

Ohne Schritt 1 kann die alte Kopplung danach wieder aktiv sein, das Gerät ist dann nicht gesperrt.

## Entfernen

Mit Konto zuerst in der App „Logout / Gerät trennen“ wählen, sonst bleibt das Gerät im Konto. Dann unter Einstellungen, Apps, Installierte Apps entfernen.

## Aktualisieren

In der Anwendung **Einstellungen → Update & Wartung → Nach Updates suchen** öffnen. Wenn für dein Gerät eine freigegebene neuere Version angeboten wird, den Installationshinweisen folgen. Die Updatepakete mit Endung ZIP sind nicht zum manuellen Entpacken vorgesehen.

## Vorherige Version wiederherstellen

Falls die Anwendung die Wiederherstellung einer früheren Version anbietet, diese Funktion nutzen. Eine ältere Version ist nur auswählbar, wenn eine vollständige vorherige Installation vorhanden ist.

## Benötigt

- Passendes Windows-Gerät (x64 oder ARM64)
- Netzwerkzugang für die Geräteverbindung; das Herunterladen und Prüfen eines signierten Client-Updates benötigt kein laufendes Gateway
- Berechtigung, das Setup auszuführen und das Gerät zu verbinden

Siehe auch [Fehlerbehebung](FEHLERBEHEBUNG.md).
