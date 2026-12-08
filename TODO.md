---
source-git-commit: 47c41fe42fd87d402ccf62160887ac33a1d6395f
workflow-type: tm+mt
source-wordcount: '585'
ht-degree: 0%
---
# TODO


## Allgemein

### Werkzeuge

* [ ] Vorlagen für Verzeichnisseiten + Skript zum Aktualisieren von Seiten basierend auf der aktuellen Hierarchie
* [ ] Aktualisieren vorhandener Knotenseiten auf eine bereitgestellte Vorlage

### Ergänzungen

* [ ] Graf-Legende
* [ ] Tutorial-Links (Während der Schleife, ...)
* [ ] Tastenkombinationen: Touchpad-Tastaturbefehle für macOS hinzufügen
* [ ] Einstiegspunkte für Python-API-Dokumentation in AdobeDocs
* [ ] Beispiele auf der Seite &quot;Dokumentations-Popup&quot;
* [ ] Technische Probleme > Anwendung wird nicht gestartet: Manuelles Installieren von VC Redist unter Windows
* [ ]-Glossar:
  * [ ] HDR.
  * [ ] Metalität/Metallic
  * [ ] HDR.
  * [ ] Specular
  * [ ] Höhen-Map
  * [ ] Deckkraft
  * [ ] Frustum
  * [ ] Tangente
  * [ ] Seed/Zufallsverteilung
  * [ ] FX-Map
  * [ ] Pixelprozessor
  * [ ]-Vorgabe
  * [ ] Rasterung
* [ ] Aktualisieren Sie AGENTS.md und die zu verwaltenden Kenntnisse:
  * [ ] Bilder: Zentrieren, Zoomen
  * [ ] Tabellen: automatisches/statisches Layout, Textausrichtung
* [ ] DESIGNER-12465: Der `Refine level`-Parameter ist inert, wenn der Höhen-Map nicht vorhanden oder flach ist.
* [ ] DESIGNER-12652: Zeigen Sie den Benutzern auf den Leitfaden zur Fehlerbehebung für OpenGL-Renderer
* [ ] DESIGNER-11866: Tonemapping-Funktionen
* [ ] DESIGNER-10655: Hinzufügen von Beispielen + Verweisen auf Beispielprojekte für Pixelprozessor und FX-Maps

### Änderungen

* [ ] Umstrukturierung [Arbeiten mit Splines](help/learning-tutorials/workflows/working-with-path-and-splines/working-with-path-and-spline-tools.md), um Splines zu priorisieren
* [ ] Aktualisieren Sie die Seite `values-in-compositing-graphs`, um neue Knoten mit konstanten Werten zu berücksichtigen (und entfernen Sie die Erwähnung der gelben Kontur).
* [X] Knoten-Verbindungen-Visuals in [Vererbung-in-substance-compositing-Grafen.md](/help/compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) aktualisieren
* [ ] Entscheiden Sie, ob Sie das Navigationsseitengitter auf den Nadeln [navigation-page.md](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.md) und [the-Graf-view.md](help/interface/the-graph-view/the-graph-view.md) wiederholen oder nur auf einer dieser Nadeln anzeigen möchten.
  * [ ] Entfernen Sie anschließend das [alte GIF](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.resources/graph-pin_jumping.gif) aus der Nadel.
* [ ] Aktualisieren Sie die Seite [3d-Szene-resource.md](help\resources\3d-scene-resource\3d-scene-resource.md) (alte GIFs, Szenen mit dem Namen Mesh, veraltete Informationen zum UDIM-Status der Szene).
* [ ] Aktualisieren Sie die Seite &quot;[working-with-sdf-functions.md](help\learning-tutorials\workflows\working-with-sdf-functions.md)&quot; im Abschnitt &quot;Die P-Eingabe&quot;, in dem sich die GIF geändert hat und die Beschreibung entsprechend aktualisiert werden muss
* [ ] Auf den Knotenreferenzseiten werden die Visuals des Aktualisierungsfensters (keine Knoten) aktualisiert. Sie sind mechanisch nicht veraltet, sehen aber sehr veraltet aus (z. B. Verlaufs- und Tonwertkorrektur).

### Fehlerbehebungen

* [ ] Größe von Symbolen in [overview.md](help/getting-started/overview/overview.md) korrigieren
* [ ] Fehlerhafte Bilder auf Seite `BnW spots 2` reparieren
* [ ] Hyperlink für das erste Beispielbild in Knotenseiten (z. B. neue Rauschen)
* [X] Bestätigen, ob sich am Ende von [manage-parameters.md](help/compositing-graphs/manage-parameters/manage-parameters.md) eine leere Spalte befinden soll.

### nachforschen

* [ ] Vorher/Nachher-Komponente


## Version 16.1

### Neugestaltung von Grafen

* [X] Zusammenstellen von Grafen
  * [X] Elementare Knoten
  * [ ] Zugehörige Seiten
* [ ] Funktions-Graf:
  * [ ] Elementare Knoten
  * [ ] Kategoriefarben
* [ ] FX-Maps
* [X] Graphansicht-Visuals
* [X] Graf-Elemente
* [X] Knotensuche

### Lernhub (`learning` Verzweigung)

- [X] Erfahren Sie, welche Blöcke das Herunterladen SBS Dateien blockieren (hier [gefragt](https://adobe-3di.slack.com/archives/CMF1JGMLY/p1790005804708379))
- [X] Erfahren Sie, wie wir Seiten live testen können, ohne öffentlich zugänglich zu sein oder in das Inhaltsverzeichnis aufgenommen zu werden:
  - Seite: `hold: true` zum Titelblatt hinzufügen
  - Inhaltsverzeichnis: `{hide-from-toc}`-Tag für Inhaltsverzeichniselemente hinzufügen
- [X] Filterungen-Optionen für die Beispielliste erkunden: Microsite? ([Beispiel](https://experienceleague.adobe.com/en/tools/campaign-error-codes))
  - Evaluierung einer In-App-Bibliothek
- [ ] Erstellung des Beispielelements automatisieren
  - [ ] Metadaten aus Datei importieren (JSON, YAML, ...) —> SBS verwenden (Graf-Attribute + Metadaten, falls vorhanden)
  - [ ] Auffüllen der Hauptversion aus SBS Version
    - [ ] Einrichten und Abfragen eines Verweises für SBS Version pro Designer-Version
  - [X] Inline-Miniaturansicht (zum Vergrößern klicken)
  - [X] `Beginner-friendly` Marke
- [ ] Geben Sie Beispielautoren SBS Validierungstool an.
- [X] Erwähnen Sie herunterladbare SBS aus 3D-Assets (mit aktivem Abonnement).

#### Ergänzungen

* [X] Zielseite

Microsite für Glossar?

### `.ai` Dateien importieren

* [X] `.ai` Ressourcenseite hinzufügen
* [X] `.psd` Ressourcenseite hinzufügen
* [X] Seite `bitmap-resource` aktualisieren
* [X] Seite `vector-graphics` aktualisieren
* [X] Seite `resources` aktualisieren

### MaterialX-Export

* [X] Seite `export-materialx` hinzufügen
* [X] Seite `exporting-bitmaps` aktualisieren
* [X] Seite `glossary` aktualisieren
* [X] Detaillieren der Verarbeitung von Farbräumen

### Sonstige

* [X] Aktualisieren Sie die `bitmap`-Parameterseite, um neue elementare Knoten einzuschließen.
* [X] Aktualisieren Sie die `frame`-Seite mit einem neuen Modifizierer, um Rahmen in der Auswahlrechteck-Auswahl zu ignorieren
* [X] Hinzufügen von Verknüpfungen zu neuen Inhalten auf der Seite `version-16-1`
* [X] Neue Option in den Voreinstellungen für die Farbe zufälliger Rahmen
* [ ] Aktualisieren von `vector-editing-tools`-Seitenvisualisierungen mit neuen Interaktionsvisualisierungen
* [X] Umbenennen von &quot;GPU-Pathtracer&quot; in &quot;GPU-Pfadverfolgung&quot;
