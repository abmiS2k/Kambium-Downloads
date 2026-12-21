# Kambium für macOS

Kambium ist ein lokales Nachschlagewerk für Kursunterlagen, technische Zeichnungen und Normen. Suche nach einem Fachbegriff und lies die markierte Stelle direkt im Original-PDF. Die Suche funktioniert nach dem Import auch ohne Internet.

**[Kambium.dmg herunterladen](https://github.com/abmiS2k/Kambium-Downloads/releases/latest/download/Kambium.dmg)** · [Versionshinweise und Prüfsummen](https://github.com/abmiS2k/Kambium-Downloads/releases)

## Installation und Updates

Du brauchst einen Mac mit Apple Silicon und macOS 15 oder neuer. Der Download funktioniert ohne GitHub-Konto. Wähle unter «Assets» die Datei **Kambium.dmg**. Die automatisch erzeugten Quellarchive enthalten keine installierbare App.

1. Schliesse laufende Aufträge ab und beende Kambium.
2. Öffne das Installationsabbild und ziehe Kambium in «Programme». Bei einem Update kannst du die bisherige App ersetzen. Deine Bibliothek liegt separat.
3. Starte Kambium und folge dem Schnellstart. Unter **Einstellungen → Updates** kannst du später erneut nach einer Version suchen.

Die App ist nicht von Apple notarisiert. macOS kann beim Öffnen eine Sicherheitswarnung anzeigen. Prüfe bei Unsicherheit die Herkunft und vergleiche die SHA-256-Prüfsumme mit dem Wert im zugehörigen Release. Bei einem Download in den üblichen Ordner hilft dieser Terminalbefehl.

```sh
shasum -a 256 ~/Downloads/Kambium.dmg
```

## Von der PDF-Sammlung zur Fundstelle

- **Bibliothek** – Ziehe einen Hauptordner oder einzelne PDFs aus dem Finder in Kambium. Wähle, ob Kambium eine Kopie anlegen oder das Original verknüpfen soll. Verknüpfte Dateien müssen auch offline erreichbar sein.
- **Suche** – Drücke ⌘F und gib einen Suchbegriff ein. Unterlagen und Normen bleiben getrennt sichtbar. Mit einer expliziten Normensuche, etwa «SIA 241», stehen die Normen im Vordergrund.
- **Analyse** – Wähle eine Seite, ein PDF oder die gesamte Bibliothek. Die Analyse ist optional. Gespeicherte Entwürfe sind anschliessend offline durchsuchbar. Bei einem Neustart lässt «Vorhandene KI-Entwürfe behalten» bereits bearbeitete Seiten aus.
- **Prüfung** – Vergleiche erkannte Handschrift mit dem Original. Erst eine bestätigte Ergänzung fliesst in den erfassten Seitentext ein.

## Ab Version 0.17.0

**Fachrechner** – Für ältere Unterlagen wähle **Analyse → Gesamte Bibliothek → Aufgaben wählen → Formeln erfassen**. Deaktiviere «Inhalte erschliessen» für die rein lokale Formelsuche. Du kannst auch einen Screenshot einfügen und die erkannte Gleichung korrigieren. Prüfe insbesondere Brüche, Einheiten und Dezimalzeichen am Original. Die Grundformeln geben die erwarteten Einheiten an.

**Kursstruktur** – Importiere eine Modulübersicht als PDF mit einem Modulcode und Titel pro Zeile. Wähle sie unter **Bibliothek → Ordner → Modulübersicht auswählen**. Prüfe danach die vorgeschlagenen Ordner, bevor du sie übernimmst. Die Originaldateien bleiben am bisherigen Ort.

## Datenschutz und Quellen

Import und Suche benötigen kein Cloud-Konto. Bei der optionalen ChatGPT-Analyse werden nach Freigabe die ausgewählten Seitentexte einschliesslich bestätigter Ergänzungen an OpenAI übertragen. Seitenbilder können sichtbare Notizen enthalten und werden nur bei aktivierter Bildoption mitgesendet. Verwende ausschliesslich Unterlagen, die du dafür freigeben darfst.

Texterkennung und KI können Fehler machen. Für technische Angaben, Berechnungen und Normen ist das Original massgebend. Prüfe vor einer Offline-Prüfung, ob sich die benötigten Originale ohne Netzwerk öffnen lassen.
