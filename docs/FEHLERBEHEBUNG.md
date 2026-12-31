# Meilleur Commander für Windows: Fehlerbehebung

## Gerät verbindet sich nicht

Prüfe die Netzwerkverbindung, mit eigenem Gateway auch die eingestellte Adresse. Starte die Anmeldung oder Kopplung erneut und verwende einen aktuell angezeigten Code. Ältere Codes können ablaufen.

## Die KI bekommt keinen Zugriff

Mit Konto (ab 2.2.15) ist ohne Auswahl alles gesperrt. Öffne die Einstellungen und wähle dort den Zugriff aus.

## Keine Updates gefunden

Nicht jede neue Download-Version ist für jedes Gerät freigegeben. Prüfe die Internetverbindung und öffne **Einstellungen → Update & Wartung → Nach Updates suchen** erneut.

## „Updatequelle nicht erreichbar“ in 2.2.15, obwohl das Internet geht

Auf manchen frisch installierten Windows-Rechnern fehlt der App ein Zertifikat, das Windows erst bei Bedarf nachlädt. Die Updateprüfung schlägt dann fehl, Anmeldung und Verbindung sind davon nicht betroffen. Seit 2.3.0 ist das behoben. Bitte die aktuelle Version von der [Downloadseite](../README.md) neu installieren.

## Zertifikats- oder HTTPS-Fehler

Windows muss der Zertifikatskette des verwendeten Gateways vertrauen. Prüfe Datum, Uhrzeit und die vertrauenswürdige Zertifikatskonfiguration deines Geräts. Sicherheitswarnungen nicht durch das Abschalten der Zertifikatsprüfung umgehen.

## Falsche Windows-Version

Verwende für einen normalen x64-Rechner die x64-Setup-Datei. Für Windows-Geräte mit ARM-Prozessor benötigst du die ARM64-Datei. Die Architektur des Setups muss zu deinem Gerät passen.

## „Nicht verbunden“ nach einem Stromausfall

Scheitern auch Anmelden oder Update: erst „Logout / Gerät trennen“ wählen, dann aktualisieren, dann neu verbinden (neu anmelden bzw. neu koppeln).

## Probleme nach einem Update

Wenn verfügbar, nutze die Wiederherstellung der vorherigen Version in der Anwendung. Falls die Anwendung nicht mehr startet, installiere die passende freigegebene Setup-Version erneut.

Eine Beschreibung der letzten Änderungen findest du in den [Neuerungen](../CHANGELOG.md).
