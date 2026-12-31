# Fabric Commander für Windows

[![Fabric Commander MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/live.meilleur/fabric-commander/badges/score.svg)](https://glama.ai/mcp/connectors/live.meilleur/fabric-commander)

Hier findest du die Windows-Downloads und Anleitungen für Fabric Commander.

## Downloads

| Windows-Version | Veröffentlichung | Download |
|---|---|---|
| **Windows x64, Version 2.3.1** | Aktuelle stabile Version · GitHub Latest | [Setup für x64 herunterladen](https://github.com/Meilleur-Tech/Meilleur-Commander-Windows-Releases/releases/download/windows-client-v2.3.1/Meilleur-Commander-Client-Windows-x86_64-2.3.1-Setup.exe) · [Neuerungen und Prüfsummen](https://github.com/Meilleur-Tech/Meilleur-Commander-Windows-Releases/releases/tag/windows-client-v2.3.1) |
| **Windows ARM64, Version 2.2.10** | Bleibt vorerst bei 2.2.10, ohne Anmeldung mit Konto | [ARM64 herunterladen](https://github.com/Meilleur-Tech/Meilleur-Commander-Windows-Releases/releases/tag/windows-client-arm64-v2.2.10) |

**Wichtig:** Für normale Installationen die zu deiner CPU passende stabile Version verwenden. Frühere Testversionen bleiben unter [Releases](https://github.com/Meilleur-Tech/Meilleur-Commander-Windows-Releases/releases) erreichbar.

**Von 2.3.0 (x64):** in der App aktualisieren, unter **Einstellungen → Update & Wartung → Nach Updates suchen**, dann **Update installieren**.

**Von einer älteren Version (x64):** bitte einmal neu installieren. Erst in der App trennen, dann die App entfernen, dann 2.3.1 installieren und neu anmelden oder koppeln. [Schritte](docs/INSTALLATION.md)

## Funktionen

- Native Windows-Anwendung mit grafischer Oberfläche
- Ab 2.2.15 (x64): Anmeldung mit dem Konto, der Code wird im Browser bestätigt, auch am Handy
- Ab 2.2.15 (x64), mit Konto: Du entscheidest, was die KI darf. Ohne Auswahl bleibt alles gesperrt
- Verbindung mit einem eigenen Gateway über einen Kopplungscode
- Updateprüfung aus der Anwendung über signierte öffentliche Stable-Kanäle, auch wenn das Gateway vorübergehend nicht erreichbar ist
- Wiederherstellung der vorherigen Programmversion, sofern verfügbar

## Installation

1. Den passenden Download für **x64** oder **ARM64** öffnen.
2. Die Datei mit der Endung **Setup.exe** herunterladen und starten.
3. Ab 2.2.15: „Mit Kundenkonto“ stehen lassen, installieren, dann in der App „Mit Konto anmelden“ wählen. Mit eigenem Gateway: „Eigenes Gateway“ wählen. Bei 2.2.10 (ARM64) den angebotenen Verbindungsweg und den Kopplungscode verwenden.
4. Updates später in der Anwendung unter **Einstellungen → Update & Wartung → Nach Updates suchen** prüfen.

ZIP-Dateien sind Updatepakete für die Anwendung und normalerweise nicht für eine manuelle Installation gedacht.

## Hinweise

[Installation](docs/INSTALLATION.md) · [Neuerungen](CHANGELOG.md) · [Fehlerbehebung](docs/FEHLERBEHEBUNG.md) · [Sicherheit und Kompatibilität](docs/SICHERHEIT-UND-KOMPATIBILITAET.md)

YouTube channel / YouTube-Kanal: [@meilleur-tech](https://www.youtube.com/@meilleur-tech)

Die Downloads enthalten die für sichere Updates benötigten Signatur- und Prüfinformationen. Das Installationsprogramm besitzt derzeit keine Windows-Authenticode-Signatur, deshalb warnt Windows beim Start vor einem unbekannten Herausgeber. Lade es ausschließlich von dieser offiziellen Veröffentlichungsseite herunter.
