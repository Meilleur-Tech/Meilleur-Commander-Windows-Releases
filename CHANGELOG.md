# Neuerungen bei Fabric Commander für Windows

## 2.3.1 (x64, stabile Version)

- Ausgaben langer Aufgaben kommen so an, wie das Programm sie geschrieben hat
- Befehle mit Anführungszeichen werden so ausgeführt, wie sie geschrieben sind
- Beim Entfernen eines Geräts mit Konto fragt der Client, ob es abgemeldet werden soll; „Nein“ ist vorgewählt, „Ja“ löscht auch die Daten
- Hält ein Programm eine ältere Sicherung fest, läuft das Update trotzdem durch
- Aktivitätsverlauf in der App schalten und löschen
- Eine abgelehnte Anmeldung nennt im Fenster, soweit bekannt, Grund und nächsten Schritt
- Weist der Dienst ein Gerät ab, nennt die App den nächsten Schritt

Von 2.3.0 in der App aktualisieren, von älteren Versionen einmal neu installieren. [Schritte](docs/INSTALLATION.md)

## 2.3.0 (x64, stabile Version)

- Nach dem Setup von Hand geht das Fenster auf; unverbunden steht Verbinden oder Anmelden oben
- Die Gateway-Adresse geht auch mit `/mcp`
- Ein KI-Befehl kann die Freigabe nicht mehr direkt erweitern; ein vollständiger Schutz ist das nicht
- Der Client startet auch auf stark ausgelasteten Computern zuverlässiger
- Die Updateprüfung geht auch auf frisch installierten Windows-Rechnern, denen ein Zertifikat fehlt

Umstieg von 2.2.15 oder 2.2.10: bitte einmal neu installieren. [Schritte](docs/INSTALLATION.md)

## 2.2.15 (x64, stabile Version)

- Anmeldung mit dem Konto: Code im Browser bestätigen, auch am Handy, ohne Serveradresse
- Mit Konto entscheidest du, was die KI darf: „Nur Status ansehen“ oder „Auch Dateien und Befehle“; ohne Auswahl bleibt alles gesperrt
- Neues Aussehen von App und Setup
- Eine Geräte- oder Kontosperre wird angezeigt
- Updates kommen immer aus dem öffentlichen Kanal, auch ohne Verbindung

Umstieg von 2.2.10: erst trennen und entfernen, dann neu installieren. [Schritte](docs/INSTALLATION.md)

## 2.2.10 (x64 und ARM64, stabile Version)

- Einheitliche aktuelle Windows-Version für x64 und ARM64
- Signierte direkte Updateprüfung über öffentliche Stable-Kanäle unabhängig von einem laufenden Gateway
- Stabilere lokale Updatevorbereitung bei vorübergehend unterbrochener Verbindung
- Verbesserte Wiederherstellung eines vorhandenen Windows-Lifecycle-Tasks bei Updates

## 2.2.8 (x64 und ARM64, Testversion)

- Verbesserte Updateprüfung auch während der Ersteinrichtung, sofern bereits ein Gateway eingestellt wurde
- Bereits verbundene Geräte verwenden weiterhin ihr konfiguriertes Gateway für Updates

## 2.2.7 (x64 und ARM64, Testversion)

- Vorabversion zur Erprobung von Installation, Updatefunktion und Benutzeroberfläche

## 2.2.3 (x64, stabile Version)

- Fortschrittsanzeige bei der Aktualisierung
- Deutsche Schaltfläche „Nach Updates suchen“
- Verbesserte Aktivitätsanzeige
- Verbesserte Scrollleisten in den Einstellungen

## 2.2.2 (x64, Testversion)

- Verständlichere Fehlermeldungen bei Zertifikatsproblemen
- Lokale Versionsanzeige auch bei vorübergehend fehlender Gateway-Verbindung

Ältere Versionen findest du im Bereich [Releases](https://github.com/Meilleur-Tech/Meilleur-Commander-Windows-Releases/releases).
