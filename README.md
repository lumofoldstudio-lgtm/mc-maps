<p align="center"><img src="bilder/icon.png" width="112" alt=""></p>

<h1 align="center">MC Maps</h1>

<p align="center">Weltkarte für deine Minecraft-Java-Welten. Läuft auf deinem PC, ohne Mod, ohne Server und ohne Konto.</p>

<p align="center"><a href="../../releases/latest"><b>⬇ Neueste Version für Windows herunterladen</b></a></p>

![Karte einer Beispielwelt mit gespeicherten Orten](bilder/karte.png)

## Was MC Maps kann

- **Karte deiner Welt:** zeigt alles, was du schon erkundet hast, in Oberwelt, Nether und End.
- **Welten automatisch finden:** normale Minecraft-Welten sowie Instanzen aus CurseForge, Modrinth, Prism und weiteren Launchern. Eine Laufwerks-Suche findet den Rest.
- **Orte speichern:** Doppelklick auf die Karte, Namen eingeben, fertig. Mit Symbolen, Ebenen und Favoriten.
- **Navigation:** Entfernung und Richtung zu deinen Orten.
- **Mini-Map:** legt sich mit `Strg + Umschalt + M` als kleines Fenster über das Spiel.
- **Teleport-Befehl:** Rechtsklick auf die Karte kopiert den passenden Befehl.

<p align="center"><img src="bilder/mini-map.png" width="300" alt="Mini-Map als kleines Fenster"></p>

## Installieren

1. Unter [Releases](../../releases/latest) die Datei `MC-Maps-Setup-….exe` herunterladen.
2. Datei starten und dem Installer folgen. Administratorrechte sind nicht nötig.
3. MC Maps öffnen. Die zuletzt gespielte Welt wird automatisch geladen.

**Windows zeigt „Der Computer wurde durch Windows geschützt“?** Die App ist nicht signiert, deshalb kennt Windows den Herausgeber nicht. Lade sie nur von dieser Seite und vergleiche vor dem Start die Prüfsumme (siehe unten). Stimmt sie nicht überein, starte die Datei nicht und lösche sie. Stimmt sie, geht es über „Weitere Informationen“ → „Trotzdem ausführen“ weiter.

**Voraussetzungen:** Windows 10 oder 11 (64 Bit) und Welten der Java Edition ab Minecraft 1.18. Bedrock-Welten werden nicht unterstützt.

## Gut zu wissen

- Position und neues Gelände erscheinen, sobald Minecraft die Welt speichert, also beim Autosave oder wenn du mit `Esc` pausierst.
- Große Welten brauchen beim ersten Öffnen etwas Zeit. Danach werden nur geänderte Bereiche neu gezeichnet.
- Die Mini-Map liegt über dem Spiel, wenn Minecraft im Fenster oder randlosen Fenster läuft.

## Datenschutz und Sicherheit

- **Keine Internetverbindung nötig:** MC Maps sendet nichts ins Internet und lädt nichts nach. Es gibt keine Werbung, keine Statistik und kein Konto. Nur wenn du selbst ein Netzlaufwerk durchsuchst oder dort eine Welt öffnest, greift Windows auf dieses Laufwerk zu.
- **Deine Welten werden nur gelesen**, nie verändert.
- **Keine Zugangsdaten:** Für Spielernamen liest MC Maps nur die Namenslisten `usercache.json` und `usernamecache.json`, nicht die Kontodatei des Launchers.
- **Lokal gespeichert:** Orte, Einstellungen, gefundene Weltordner und Kartenbilder liegen in `%APPDATA%\mc-maps`. Beim Deinstallieren bleiben sie erhalten. Wer alles entfernen will, löscht danach diesen Ordner.

### Prüfsumme vergleichen

Die SHA-256-Prüfsumme steht in den Versionshinweisen jeder Version. In PowerShell:

```powershell
Get-FileHash "$HOME\Downloads\MC-Maps-Setup-2.1.0.exe"
```

## Fehler melden

Bitte unter [Issues](../../issues) mit Version, Minecraft-Version und einer kurzen Beschreibung. Achte bei Screenshots darauf, dass keine privaten Ordnernamen oder Koordinaten zu sehen sind, und lade nie den Ordner `%APPDATA%\mc-maps` hoch.

## Nutzung

MC Maps ist kostenlos. Der Quellcode ist nicht öffentlich. Es gelten die [Nutzungsbedingungen](NUTZUNGSBEDINGUNGEN.md). Hinweise zu verwendeten Open-Source-Komponenten liegen im Installationsordner in `THIRD-PARTY-LICENSES.txt`.

---

<sub>NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.<br>MC Maps ist kein offizielles Minecraft-Produkt und steht in keiner Verbindung zu Mojang oder Microsoft.</sub>
