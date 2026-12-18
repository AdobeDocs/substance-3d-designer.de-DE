---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/release-notes/all-changes.html"
breadcrumb-title: ""
description: Prüfe alle Änderungen und Updates in den verschiedenen Versionen von Substance 3D Designer, um die Entwicklung und Verbesserungen der neuen Funktionen verfolgen zu können.
helpx_creative_field: ""
helpx_description: Designer > Release Notes > All changes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Alle Änderungen
user-guide-description: ""
user-guide-title: ""
source-git-commit: e66ca92ae60f76c6ac4991a1af1407e73a692a2c
workflow-type: tm+mt
source-wordcount: '33027'
ht-degree: 0%
---

# Alle Änderungen

## Version 16

### 16.1.2

*(Release 18. Dezember 2026)*

**Fest:**

* [Graf] Graf Typ- und Materialmodell-Attribute werden nicht korrekt gespeichert, wenn sie in den Eigenschaften bearbeitet werden
* [Graf] Reduzierte Rahmen-Rate beim Schwenken oder Zoomen von Funktionsknoten mit ca. 50 oder mehr Graf

### 16.1.1

*(Release 15. Dezember 2026)*

**Hinzugefügt:**

* [Engine] Update Substance Engine auf Version 9.8.0
* [Exportieren]&#x200B;[MaterialX] Reduzieren Sie die exportierte Graf-Struktur, um die Bearbeitung in Drittanbieteranwendungen zu vereinfachen.

**Fest:**

* [3D-Ansicht]&#x200B;[MacOS] Speicherverlust beim Aktualisieren von Texturen mit dem Rasterprogramm oder dem GPU-Pfadverfolgung
* [Export]&#x200B;[MaterialX] Ausgabe der Height-Skalierung fehlt im Graf des exportierten Versatzes
* [Export]&#x200B;[MaterialX] Normalen-Map-Nodes verwenden einen falschen Eingabetyp
* [Library] Illustrator-Zeichenflächen werden nur angezeigt, nachdem die Quelldatei in ein Paket importiert wurde
* [Library] Miniaturansichten werden für Dateinamen, die bestimmte nicht-kanonische Unicode-Zeichen enthalten, nicht aktualisiert
* [Eigenschaften] Aufeinander folgende Änderungen an Enumerationsparametern für Grapheninstanzen werden nicht einzeln im Rückgängig-Verlauf aufgezeichnet
* [Ressourcen] Photoshop-Dateien mit Sonderzeichen im Dateinamen können nicht importiert werden
* [Ressourcen] Illustrator-Dateien mit Sonderzeichen im Dateinamen können nicht importiert werden

### 16.1.0

*(veröffentlicht am 8. Dezember 2026)*

**Hinzugefügt:**

* [3D-Ansicht] Halten Sie die Szene beim Schwenken der Kamera unter dem Mauszeiger
* [3D-Ansicht] Laden von Szene-Dateien mit OpenPBR-Materialien anstelle von ASM
* [3D-Ansicht] Umbenennen von &quot;GPU-Pathtracer&quot; in &quot;GPU-Pfadverfolgung&quot;
* [Bitmap] Hinzufügen von Größenänderungsoptionen zum Bitmap-Knoten (Größenänderungsmodus, Ausrichtung, Auffüllungsfarbe)
* [Bitmap] Bitmap-Knotenparameter aktualisieren, Beschreibungen
* [Engine] Update auf Version 9.7.0
* [Exportieren] Exportieren von Substance-Grafen als MaterialX
* [Exportieren] Ausblenden des Farbraum-Kombinationsfelds
* [Exportieren] Registerkarte &quot;Stapel&quot; in &quot;Stapel-Texturen&quot; umbenennen
* [Exportieren] Registerkarte &quot;Vom Graf&quot; in &quot;Texturen&quot; umbenennen
* [Graf] Modernisieren Sie den Look und die Interaktionen von Grafen
* [Graf] Aussehen des Substance-Grafen aktualisieren
* [Graf] Funktion Graf Look aktualisieren
* [Graf] FX-Map Graf-Look aktualisieren
* [Graf] Hinzufügen von Knoten an der Cursorposition, wenn Tastaturbefehle verwendet werden
* [Graf] Zulassen, dass beim Erstellen von Rahmen eine zufällige Farbe (Farbton) verwendet wird
* [Graf] Anzeigen der vollständigen Statusfarbe des Elements, wenn verkleinert
* [Graf] Zeigen Sie Knoten mit Mauszeiger über anderen an
* [Graf] Fügen Sie keine Rahmen in Auswahlfelder ein, wenn Sie Alt gedrückt halten.
* [Graf] Elemente beim Bewegen des Mauszeigers hervorheben
* [Graf] Ausgewählte Verbindungen ignorieren, wenn Objekte mit der Taste &quot;F&quot; eingerahmt werden
* [Graf] Suchleiste immer oben rechts angezeigt
* [Graf] Aktivieren Sie die Option &quot;Verbindung-Namen anzeigen&quot; für Graf mit FX-Map-Grafen.
* [Importieren] Importieren von Illustrator-AI-Dateien und Rastern von Zeichenflächen in Bitmapknoten
* [Importieren] Verwenden Sie das Knotenformat beim Rendern einer Illustrator Zeichenfläche
* [Importieren] Konsistentes Verknüpfen von Bitmap-Ressourcen in der Benutzeroberfläche
* [Importieren] Erweitern der Einstellung &quot;Ebenen in Photoshop-Dokumenten anzeigen&quot; auf Illustrator-Zeichenflächen
* [Importieren] Verbessern des Explorer-Layouts für über-/untergeordnete Ressourcen (Photoshop-Ebenen, Illustrator-Zeichenflächen)
* [Importieren] Illustrator-Zeichenfläche und Photoshop-Ebenenressourcen werden automatisch neu geladen, wenn sich die Quelldatei ändert
* [Parameter] Parallele Schaltflächen für Enumerationsparameter zulassen
* [Player] Ressourcen für den Support für Illustrator
* [Eigenschaften] Hinzufügen einer QuickInfo zum Graf-Symbol für eine größere Vorschau
* [Eigenschaften] Generieren von Graf-Symbolen mit dem neuen 3D-Ansicht-Renderer
* [Eigenschaften] Benennen Sie das Farbraumattribut &quot;NormalXYZ&quot; in &quot;DirectX/OpenGL&quot; um
* [Suche] Die Suchwerkzeuge immer im Graf sichtbar machen
* [SVG] Cursor-Feedback für das Transformations-Gizmo
* [SVG] Verbesserter Pfadgenerator
* [SVG] Verbesserter Formgenerator
* [SVG] Vollständige Unterstützung für das Sperren des Seitenverhältnisses der Formen
* [Drittanbieter] Update auf Qt 6.8.9
* [USD Export] Verwenden Sie den Ursprung der Texturen, um exportierte Texturen anstelle eines generischen Namens zu benennen.

**Fest:**

* [2D-Ansicht] Die Option &quot;Zoom beibehalten&quot; wurde nicht ordnungsgemäß wiederhergestellt.
* [2D-Ansicht] Absturz beim Wechseln der UDIM für nicht verfügbaren Bitmapsatz
* [3D-Ansicht] Werte von &quot;Pegel verbessern&quot; von 0 und 1 führen zu identischen Ergebnissen
* [3D-Ansicht] Absturz beim Schließen von Designer
* [3D-Ansicht] Exportierte GLB/GLTF-Szenen sind defekt
* [3D-Ansicht] Ressourcen, die mit &quot;3D-Ressource aus aktueller Szene erstellen&quot; erstellt wurden, werden nicht in &quot;&lt;pkg>/Resources&quot; platziert.
* [3D-Ansicht] Viewport wird mit Speichermangel während der Initialisierung in einem bestimmten Fall gezeichnet
* [Barrierefreiheit] Statusmeldung wird nicht automatisch im Dialogfeld &quot;Exportausgaben&quot; angekündigt (nur Windows)
* [Barrierefreiheit] Menüschaltfläche neben &quot;Muster&quot; fehlt eine Beschriftung im Dialogfeld &quot;Exportausgaben&quot; (nur Windows)
* [Inhalt] Höhenextrusionen: Der Parameter &quot;Normales Format&quot; hat einen falschen Editortyp.
* [Absturz] Absturz beim Starten beim Importieren von Python-Builtingmodulen (nur Windows)
* [Engine] Überblendung: HDR. Die Maske ist auf GPU-Enginen mit bearbeitetem Zuschneidebereich eingespannt
* [Explorer] &#39;Neue &lt;Ressource>&#39; erstellt die Ressource in &#39;Ressourcen&#39;, unabhängig vom angeklickten Ordner.
* [Export] Dialogfeld &quot;Ausgaben exportieren&quot; zeigt beim Öffnen die Meldung &quot;Laden fehlgeschlagen&quot; an
* [Graf] Falsches Ergebnis auf Bitmapknoten mit Leistung von zwei Ressourcen, wenn die Größenänderungsmethode &quot;Nächstliegend&quot; ist
* [Graf] Das Rückgängigmachen einer Umbenennung kann das Dialogfeld &quot;Pfad aktualisieren&quot; in der Instanz des Phantoms auslösen
* [I/O] Keine Miniaturansichten für .webp- und .surface-Dateien im Dialogfeld &quot;Bilder auswählen&quot;
* [Importieren] Miniaturansichten werden im Dialogfeld &quot;Bilder auswählen&quot; nicht zentriert (nur macOS)
* [Library] Zufälliger Absturz, wenn Graf-Miniaturansichten berechnet werden
* [PSD] Dateien mit der Erweiterung .PSD (Großbuchstaben) werden nicht als .psd importiert
* [Ressourcen] Das Verknüpfen eines Pakets als Ressource verknüpft auch dessen Inhalt.
* [Suche] Beheben von Fuzzy-Suchproblemen
* [SVG] Die Vorschau für Form- und Pfadzeichnungen ignoriert die aktuellen Flächen- und Konturfarben
* [UI] Dialogfeld &quot;Plug-in-Manager&quot; hat keine Titelleiste und kann nicht verschoben werden (nur macOS)
* [UI] Kurventasten bleiben beim Bearbeiten im Kontext hängen


### 16.0.7

*(veröffentlicht am 8. Oktober 2026)*

**Hinzugefügt:**

* [Engine] Substance-Engine auf Version 9.6.1 aktualisieren
* [OpenGL]&#x200B;[OpenPBR] Verbessern der numerischen Stabilität von VNDF-Sampling und kleineren ALU-Optimierungen

**Fest:**

* [3D-Ansicht]&#x200B;[USD] Falsches Aussehen der Oberfläche nach dem Überschreiben des Materials in einer bestimmten USD Szene
* [Inhalt] Vektormorphologie: Kachelung wird nicht unterstützt
* [Sicherheit] Es wurde eine NULL-Zeigerdereferenzlücke beim Analysieren von PLY-Dateien behoben.
* [Sicherheit] Es wurde eine Sicherheitslücke bezüglich eines Stapel-Überlaufs beim Analysieren von FBX behoben.
* [Sicherheit] Es wurde eine Sicherheitslücke bezüglich eines Stapel-Überlaufs beim Analysieren von Sbsar-Dateien behoben.
* [Sicherheit] Es wurde eine Sicherheitslücke beim Lesen außerhalb des gültigen Bereichs beim Analysieren von Sbsar-Dateien behoben.
* [Sicherheit] Es wurde eine Sicherheitslücke beim Schreiben außerhalb des gültigen Bereichs beim Analysieren von FBX behoben.

### 16.0.6

*(veröffentlicht am 4. September 2026)*

**Fest:**

* [Stabilität] Absturz beim Schließen der Anwendung während der Kompilierung von Shadern behoben
* [Stabilität] Absturz beim Exportieren eines Bildes in einen Pfad, der Nicht-ASCII-Zeichen enthält, behoben
* [Sicherheit] Es wurde eine Sicherheitslücke beim Lesen außerhalb des gültigen Bereichs beim Analysieren von TGA-Dateien behoben.
* [Sicherheit] Es wurde eine NULL-Zeigerdereferenzlücke beim Analysieren von TIFF-Dateien behoben.
* [Sicherheit] Es wurde eine NULL-Zeigerdereferenzlücke beim Analysieren von TGA-Dateien behoben.

### 16.0.5

*(veröffentlicht am 26. August 2026)*

**Hinzugefügt:**

* [3D-Ansichten] Es wurde eine Schaltfläche zur Auswahl der aktuellen AOV hinzugefügt.
* [Inhalt] Perlin/Gaußscher Rauschen: Skalenparameter freigeben
* [Inhalt] Unnötige Bitmapressourcen aus der Bibliothek ausblenden
<!--
* &#91;Legal&#93; To meet generative AI transparency legal requirements, this version is updated to automatically attach Content Credentials to qualifying content created or edited with generative AI tools.  
-->

**Fest:**

* [3D-Ansicht] Änderungen der Umgebungssichtbarkeit, die in OpenGL vorgenommen wurden, werden nicht auf Eclair-Renderer übertragen.
* [Baker] Baking führend Kontext wurde nach dem Aktualisieren von Baking führte für eine gelöschte UDIM-Bitmap-Ressource nicht zerstört
* [Baker] Absturz beim Löschen einer UDIM-Bitmap-Ressource während der Aktualisierung der Baking führte behoben
* [Inhalt] Formspritzer v2: Height der Zylinderform ist nicht korrekt
* [Inhalt] Formspritzer v2: Dichte-Map funktioniert nicht ordnungsgemäß, wenn die Knotengröße 4096 überschreitet
* [Inhalt] Formspritzer v2: Die Verwendung des &#39;Rock&#39; SDF hinter einem If/Else kann zu einer Endlosschleife führen
* [Sicherheit] Es wurde eine NULL-Zeigerdereferenzlücke beim Analysieren von AxF-Dateien behoben.
* [Sicherheit] Es wurde eine NULL-Zeigerdereferenzlücke beim Analysieren von GLB-Dateien behoben.
* [Sicherheit] Sicherheitslücken beim Schreiben außerhalb des gültigen Bereichs beim Analysieren von Sbsar-Dateien behoben
* [Sicherheit] Es wurde eine Sicherheitslücke behoben, durch die beim Analysieren von DDS-Dateien ein Heap beschädigt wurde.
* [Sicherheit] Es wurde eine Sicherheitslücke aufgrund einer Heap-Beschädigung beim Analysieren von GLB-Dateien behoben.
* [Sicherheit] Es wurde eine Sicherheitslücke aufgrund einer Heap-Beschädigung beim Analysieren von TGA-Dateien behoben.
* [Sicherheit] Es wurde eine Sicherheitslücke behoben, durch die beim Analysieren von TIFF-Dateien ein Heap beschädigt wurde.
* [Sicherheit] Es wurde eine Sicherheitslücke aufgrund einer Heap-Beschädigung beim Analysieren von USDA-Dateien behoben.
* [Sicherheit] Bei der Analyse von WEBP-Dateien wurde eine Sicherheitslücke aufgrund einer Heap-Beschädigung behoben.
* [UI] Das Kontrollkästchen von Elementen in dauerhaften Kontrollkästchenmenüs erstreckt sich nur über den Elementtext.


### 16.0.4

*(veröffentlicht am 2. Juli 2026)*

**Hinzugefügt:**

* [3D-Ansicht] Die Renderauflösung wurde in X und Y auf 4096 Beschränkt.
* [Baker] Aktualisieren von Baking-SDK auf 3.22.3
* [Engine] Substance-Engine auf Version 9.4.4 aktualisieren
* [OpenGL]&#x200B;[OpenPBR] Reduzieren des Rauschen im Specular-Lappen für hohe Rauheit + Anisotropie
* [Szenen] Beibehalten des UV primvar-Interpolationsmodus

**Fest:**

* [3D-Ansicht] USD: Ressourcenpfad wird mit dem absoluten Pfad gespeichert
* [Baker] Baking schlägt fehl, wenn das Laden von High-Poly-Mesh abgebrochen wird (Windows)
* [Baker] Liste der 3D-Szenen mit hohem Poly enthält keine Ressourcen mit derselben Identifizierung wie das niedrige Poly.
* [Baker] Normaler Welt-Raum: Eine WS-Normale wird immer zurückgegeben, wenn eine Eingabe-Normale vorhanden ist.
* [Inhalt] Falsche Normale bei ungleichmäßiger Skalierung des Musters in der Formaufteilung V2
* [Inhalt] Formspritzer V2: Schwarze Normale für die Formen &quot;Plane&quot; und &quot;Disc&quot;
* [Inhalt] Formspritzer v2: Die erste Form wurde nicht korrekt mit dem Hintergrund überblendet.
* [Absturz] Möglicher zufälliger Absturz in Verbindung mit Video (Rich-Text-QuickInfos)
* [Graf] Absturz beim Einfügen eines von einem neuen Graf mit leerer Identifizierung kopierten Knotens
* [PSD] PSD-Dateien werden zu oft geladen

### 16.0.3

*(veröffentlicht am 29. Mai 2026)*

**Fest:**

* [Absturz] Beheben Sie eine Regression, die in Version 16.0.2 eingeführt wurde und bei einigen Anwendern beim Start einen Absturz verursacht hat.

### 16.0.2

*(veröffentlicht am 28. Mai 2026)*

**Hinzugefügt:**

* [OpenPBR] Unterstützung für Grundfarbe/AO-Konstanten hinzufügen

**Fest:**

* [3D-Ansicht] Leak of VRAM in GPU-Pathtracer, wenn Versatz aktiviert ist
* [3D-Ansicht] Hauptthread bleibt belegt, wenn die 3D-Ansicht vorhanden ist
* [3D-Ansicht]&#x200B;[OpenPBR] OpenGL: Widgets vom Typ &quot;Gewicht&quot; scheinen festgeklemmt zu sein, akzeptieren aber Werte außerhalb des zulässigen Bereichs
* [Absturz] Absturz beim Verschieben referenzierter Eingaben um mehrere Stellen gleichzeitig
* [Absturz] Absturz beim Aufheben der Maximierung eines Fensters
* [Absturz] Absturz beim Schreiben von TARGA oder BMP vom Baker
* [Absturz] Zufälliger Absturz bei der Anzeige der 3D-Ansicht
* [Graf] Falsche Reihenfolge von E/A-Nadeln beim Verschieben von E/A nach dem Bearbeiten von Identifizierungen
* [Linux]&#x200B;[Export] Die Dialogfelder &quot;Publish sbsar&quot; und &quot;Senden an&quot; fügen keine Dateierweiterung hinzu.

### 16.0.1

*(veröffentlicht am 5. Mai 2026)*

**Hinzugefügt:**

* [Beispiele] Hinzufügen eines Material-Beispiels, das SDF/Shape Splatter gewidmet ist
* [Inhalt] 3D-Viewer: Standardstatus ändern
* [Inhalt] 3D-Viewer: Standardumgebung hinzufügen
* [Inhalt] Shape Splater v2 Mapper: Hinzufügen eines Zentrumsparameters für die Projektion pro Achse für triplanares Mapping
* [Inhalt] Shape Splater v2 Mapper: Parameter &quot;Kachelung hinzufügen&quot;
* [Inhalt] Formspritzer v2: Das Extrudieren von Formen standardmäßig aktivieren
* [3DView] Unterstützung von Intel Panther Lake-GPUs im Pathtracer
* [3D-Ansicht] Verbessern der Formatierung von &quot;Versatz&quot;-Popup-QuickInfos
* [Engine] Update auf Substance Engine 9.4.3
* [OpenPBR] geometry_Tangente: Unterstützung für Konstanten hinzufügen
* [Voreinstellungen] Fügen Sie eine Option hinzu, mit der TGA/BMP den Alphakanal schreiben kann, wenn er vollständig deckend ist
* [Drittanbieter] Update auf &quot;Adobe Color Engine&quot; (ACE) 7.0
* [UI] Fenster &quot;Plug-in-Manager&quot; immer sichtbar machen (modal)

**Fest:**

* [3D-Ansicht] Viewport-Skalierung wird bei Verwendung von fester Auflösung angewendet
* [3D-Ansicht]&#x200B;[OpenPBR] Einfrieren beim Laden einer aus Designer exportierten GLTF-Szene und bei Verwendung eines OpenPBR-Materials
* [3D-Ansicht]&#x200B;[OpenPBR] Aus Painter exportierte Materialien können in Designer nicht überschrieben werden
* [Inhalt] 3D-Viewer: shape.id ist nicht initialisiert und generiert Meldungen in der Konsole
* [Inhalt] Form Splutter v2 Mapper Graustufen: Die Mustereingabe 4 wird in der triplanare Projektion nicht verwendet.
* [Inhalt] Shape Splater v2 Mapper: SDF-ID wird bei Verwendung des Modus &quot;1 Bild pro Material-ID&quot; um -1 versetzt
* [Eclair]&#x200B;[USD] Falsches Ergebnis beim Anwenden eines Materials auf ein von Designer generiertes USD
* [Engine] Berechnen eines neuen Levels-Knotens Shape Splatter V2 Haupt-Graf verwürfelt folgende Berechnungen
* [Engine] Das Modulo einer Variablen mit ihrem Gleichheitswert gibt in einigen Fällen nicht 0 mit dem GPU-Engine zurück.
* [Engine]&#x200B;[Inhalt] Arc Tangente 2 gibt 0 oder Pi für X-Right-Vektoren in einem bestimmten Fall zurück.
* [Engine]&#x200B;[Ubuntu]&#x200B;[SSE2] Absturz beim Laden eines bestimmten SBSAR im Graf
* [Graf] Absturz beim Verbinden der Wertprozessor-Ausgabe mit der Bitmap-Eingabe
* [Graf] Absturz beim Einfügen des Werts in die Bildeingabe in einigen Fällen
* [Graf] Graf wird bei jedem automatischen Speichern automatisch berechnet, wenn durch Baking erzeugte Map verwendet werden
* [GraphRender] Absturz beim Verbinden der Wertausgabe der Atlas Scatter mit der Bildeingabe des Atlas Splitters
* [Linux]&#x200B;[Export] Das bearbeitete Dateiformat wird in Dialogfeldern zum Speichern von Dateien ignoriert
* [Mac]&#x200B;[Steam] Sicherheits-Popup wird angezeigt, wenn Designer gestartet wird
* [Mesh] OBJ Materialien werden nicht korrekt importiert.
* [PSD] Der PSD-Importer fordert, bei jedem automatischen Speichern Ebenen aus der PSD-Datei zu extrahieren

### 16.0.0

*(veröffentlicht am 14. April 2026)*

**Hinzugefügt:**

* [Inhalt] Shape-Splatter v2-Knoten
* [Inhalt] Shape Splater v2 Mapper Color/Grayscale Nodes
* [Inhalt] Form Splint v2 zu Maskenknoten
* [Inhalt] Rasteratlas
* [Content] 3D-Viewer-Knoten
* [Content] 3D SDF-Operatorknoten
* [Content] 3D SDF primitive Knoten
* [Content] 3D SDF transformieren Nodes
* [Content] 3D SDF Material Nodes
* [Inhalt] Winkel zum Vektorknoten
* [Content] Knoten mit konstanten Werten
* [3D-Ansicht] OpenPBR Shader für OpenGL-Renderer
* [3D-Ansicht] OpenPBR Shader für Rasterizer und GPU-Pathtracer-Renderer
* [3D-Ansicht] Versatz-Fenster, um Height-Skalierung, Height-Ebene und Tessellation festzulegen
* [3D-Ansicht] Neuorganisieren der Symbolleistenelemente
* [3D-Ansicht] Legen Sie OpenPBR als Standard-Materialmodell in der 3D-Ansicht fest.
* [3D-Ansicht] Lassen Sie die 3D-Ansicht das Attribut &quot;Materialmodell&quot;-Graf berücksichtigen.
* [3D-Ansicht] Synchronisieren von Materialmodellen beim Wechsel zwischen Rasterbildern/GPU-Pathtracer und OpenGL-Renderern
* [3D-Ansicht] Vergewissern Sie sich, dass das Materialmodell dauerhaft ist, wenn das Wechseln von 3D-Renderern und Änderungen an der Material-Definition synchronisiert werden.
* [3D-Ansicht] GPU-Pathtracer: Blauer Rauschen-Pixelzyklus aktivieren
* [3D-Ansicht] Ambient occlusion-Deckkraftsteuerung Gelegt
* [3D-Ansicht] Stellen Sie den Parameterbereich &quot;Kachelung&quot; für alle Shader auf [0, 10] ein.
* [3D-Ansicht] Umbenennen der Aktion &quot;Fokus&quot; in &quot;Rahmen&quot;
* [3D-Ansicht] Verarbeiten Sie den neuen Parameter refineLevel, der tesselationFactor ersetzt.
* [3D-Ansicht] FPS-Zähler hinzufügen
* [3D-Ansicht] Bewegen Sie den Fortschrittsbalken in derselben horizontalen Symbolleiste wie den Farbraum am unteren Rand.
* [Baker] Zeigt die UV des markierten Bakers in der Vorschau an.
* [Graf] Neues Materialmodell-Attribut zu Substance-Grafen hinzufügen
* [NewGraph] Hinzufügen von Trennlinien in der Miniaturansicht
* [Parameter] Definieren des Standardkonstanten für Eingabeparameter mit dem Editor &quot;Funktion&quot;
* [Parameter] Kombinationsfeld aus `Set` und `Is defined` Knotenparametern mit verfügbaren Variablen auffüllen
* [Voreinstellungen] Entfernen der veralteten Option &quot;Skalierungsfaktor deaktivieren&quot; auf der Registerkarte &quot;3D-Ansicht&quot;
* [Publish] Dialogfeld &quot;Publish&quot;: Materialmodell in Graf-Informationen einschließen
* [Python] Fügen Sie die neue Klasse SDMaterialModelDescription hinzu, um die Informationen eines Materialmodells abzurufen.
* [Python] Erlaubt das Abrufen/Festlegen der Materialmodell-Eigenschaft von SDSBSCompGraph-Objekten.
* [Python-Editor] Erhöhung der Schriftgröße auf 12
* [Vorlagen] OpenPBR-Vorlagen hinzufügen
* [Vorlagen] Konvertieren von Material-Beispielen in OpenPBR
* [Drittanbieter] Update Boost auf Version 1.88
* [Drittanbieter] C++-API auf C++20 aktualisieren
* [Drittanbieter] NGL-Aktualisierung auf 1.42
* [Drittanbieter] OneTBB auf Version 2022.x aktualisieren
* [Drittanbieter] Update OpenColorIO auf Version 2.5.x
* [Drittanbieter] Update OpenEXR auf Version 3.4.x
* [Drittanbieter] Update Qt &amp; QtForPython auf 6.8.x und Python auf 3.13.x
* [Drittanbieter] Update TBB auf oneTBB 2021.x
* [Verworfen] Entfernen von Iray und MDL-Editor

**Fest:**

* [2D-Ansicht] Der Histogrammauswahlbereich wird nicht beibehalten, wenn die Breite des Widgets klein wird
* [3D-Export] Aus Designer exportierte Meshs werden in usdview nicht gleich gerendert
* [3D-Ansicht] Das Zuweisen von Nicht-Audiomaterial zur 3D-Ansicht verlässt den Einzelkachel-Rendermodus.
* [3D-Ansicht] Beschränkt Ergebnis bei Verwendung von OCIO
* [3D-Ansicht] Absturz beim Anwenden einer Graf-Textur auf ein nicht überschriebenes Material für eine bestimmte Szene
* [3D-Ansicht] Absturz beim Erstellen von Rahmen-Puffern
* [3D-Ansicht] Eclair-GPU-Pathtracer: Fehlerhafte Geometrie und geringe Leistung beim Rendern eines bestimmten Modells
* [3D-Ansicht] Falsche Textur-Transformation für bestimmte Szene(en)
* [3D-Ansicht] Inkonsistentes Framing von Szene/Auswahl bei Verwendung einer festen Renderauflösung
* [3D-Ansicht] Falsche diffuse Farbe beim Rendern bestimmter GLTF-Dateien
* [3D-Ansicht] Unsichtbare Umgebung beim Wechseln von Renderern in einem bestimmten Fall
* [3D-Ansicht] Materials werden beim Importieren einiger .fbx-Dateien nicht korrekt erkannt
* [3D-Ansicht] Beim mehrmaligen Überschreiben von Materialien wird die Kachelung auf 1 zurückgesetzt.
* [3D-Ansicht] Eigenschaften in der Kategorie &quot;UVs&quot; werden nicht in SBSSCN-Dateien gespeichert
* [3D-Ansicht] &quot;Zurücksetzen und Anzeigen von Ausgaben in der 3D-Ansicht&quot; von Grafen mit einer Ausgabe setzt Materialien nicht zurück
* [3D-Ansicht] &quot;Rendering speichern&quot;: Das bearbeitete Bildformat bleibt nicht erhalten
* [3D-Ansicht] Auswahl funktioniert nicht auf AMD-GPUs
* [3D-Ansicht] Abgeschlossene 3D-Szenen werden nicht aktualisiert, wenn sie auf der Festplatte geändert werden
* [3D-Ansicht] Einige Color-Material-Eigenschaften werden beim Überschreiben nicht ordnungsgemäß farbverwaltet.
* [3D-Ansicht] UDIM-Texturen werden auf einem bestimmten Mesh nicht korrekt angewendet
* [3D-Ansicht] USD Szene mit MaterialX-Material wird nicht mehr korrekt gerendert
* [Baker] Absturz mit einigen Meshs
* [Baker] Textur: Absturz in bkBufferViewCopy
* [Cooker] Endlose Schleife im While-Schleifen-Knoten in einem Fall, der verhindert werden konnte
* [Engine] Beenden des Substance von Engine beim Schließen der Anwendung
* [Allgemein] Vermeiden Sie zufällige Absturz beim Beenden der Anwendung (nur Windows)
* [Graf] Funktions-Graf: Typweitergabe funktioniert in einigen Situationen nicht richtig
* [Graf] Graf-Links werden gelöscht, wenn ein Bild-Eingabeknoten umbenannt wird
* [Graf] Verknüpfungen und Nadeln zeigen manchmal Artefakte an.
* [Voreinstellungen] &quot;Viewport-Skalierung&quot; ist invertiert
* [Eigenschaften] Absturz beim Ändern der Graf-Eingabetaste beim Anzeigen der Instanzparameter
* [Python] PySide6-Module können nicht importiert werden (möglicher Konflikt mit der vorhandenen PySide6-Installation)
* [Python] Bestehende PySide- und Shiboken-Module stehen im Konflikt mit Designers
* [UI] Hover-Stil verschwindet bei Schaltflächen in bestimmten Fällen (nur Windows)
* [UI] Hover-Stil ist nicht auf Dropdown-Schaltflächen sichtbar, wenn darauf geklickt wird (nur macOS)
* [UI] Schaltfläche &quot;Weitere Informationen&quot; in &quot;?&quot; QuickInfo funktioniert nicht, wenn sich die QuickInfo außerhalb der Dialogfeldgrenzen befindet (nur Windows)

**Bekannte Probleme:**

* [Graf] Generierte Symbole für OpenPBR-Graf sind nicht korrekt
* [3D-Ansicht] Szenen mit animierten Grundformen werden nicht ordnungsgemäß unterstützt.
* [3D-Ansicht] Pathtracer wird nicht auf allen AMD-Grafikkarten unterstützt

## Version 15

### 15.1.3

*(veröffentlicht am 10. März 2026)*

**Hinzugefügt:**

* [Baker] Hinzufügen von Makros für die Ausgabegröße des Dateinamens
* [Baker] Vermeiden Sie vor dem Baking das Laden des Meshs.
* [Baker] CLI: Aktualisieren der Beschreibung der Option &quot;output-size&quot; mit Makros für die Größe
* [Baker] Konvertieren des Textur-Eingabeformats in das angeforderte Format
* [Baker] Deaktivieren der Option &quot;Offset-Map&quot;, wenn &quot;Käfig verwenden&quot; aktiviert ist
* [Baker] Zeigt bereits durch Baking erzeugte Map an, wenn das Baking-Fenster erneut geöffnet wird.
* [Baker] Lassen Sie das Baking führend Fenster geöffnet, bis alle Baking führend Prozesse effektiv abgebrochen werden.
* [Baker] BindTexture-Funktion migrieren
* [Baker] [Einstellungen] Legen Sie den Standardwert für &quot;Name-Filtermethode&quot; auf &quot;Übergeordneter Name (veraltet)&quot; fest.
* [Baker] [QuickInfo] Fügen Sie der QuickInfo für den Parameter &quot;Entsprechen&quot; den Wert &quot;Name Filtermethode&quot; hinzu.
* [Engine] Upgrade des Substance-Engine auf Version 9.3.4

**Fest:**

* [3D-Ansicht] &quot;Ausgaben in 3D-Ansicht anzeigen&quot; überschreibt nicht die bestehende Zuweisung auf Grafen mit Einzelausgabe
* [3D-Ansicht] UVs können in einigen Fällen nicht angezeigt werden
* [3D-Ansicht] Berechnete Tangenten werden für USD als fehlerhaft angezeigt
* [3D-Ansicht] Absturz beim Öffnen des Renderer-Menüs
* [Baker] Der Abstand kann nicht größer als 1 sein, wenn &quot;Relativ zu Box&quot; deaktiviert ist
* [Baker] In bestimmten Fällen dauert die Fertigstellung des Farb-Baker zu lange
* [Baker] Farbe: Absturz beim Baking führ von UV-Inseln
* [Baker] Die Bereiche der Abstands- und Radiusparameter sind zu eng, wenn der Wert absolut ist
* [Baker] Fehler beim Baking von hoher fehlender Poly-Tangente und Bitangenten, die nicht erforderlich sind
* [Baker] Material-Farben in Baker-Befehlszeile nicht korrekt
* [Baker] Mehrere hohe Poly-Mesh werden in einigen Situationen ignoriert.
* [Baker] Normal: Schwarze Ausgabe bei Verwendung von Anti-Aliasing und Diffusion (nur macOS)
* [Baker] Die Offset-Map-Pfadprüfung meldet unerwartete Fehler bei der Verwendung von Bitmap-Paketressourcen
* [Baker] Die QuickInfo für die Offsetzuordnung ist falsch
* [Baker] Das Platzieren der Ressource in einem Ordner, der für einen bestimmten Mesh festgelegt ist, funktioniert nicht
* [Baker] Textur: Der Wert &quot;UV-Satz&quot; wird nicht wie beim erneuten Öffnen des Bakings wiederhergestellt
* [Baker] Textur: Eine Graustufeneingabe führt nicht zu einer Graustufenausgabe
* [Baker] Warnung für deaktivierten geerbten Baker wird nicht gelöscht, wenn die Quelldatei der Textur im Ziel-Baker geändert wird
* [Baker] [UDIM] Offset-Map wird nur auf UDIM 1001 angewendet
* [Graf] UDIM 1001 wird immer berechnet, unabhängig von der verwendeten UVTile.

### 15.1.2

*(veröffentlicht am 3. Februar 2026)*

**Fest:**

* [Engine] Stufen: Fließkommawert werden immer auf [0, 1] eingespannt
* [Baker] Das Anpassen der Geometrie an den übergeordneten Namen (veraltet) funktioniert nicht für Subnetze
* [Baker] Farbe: Änderungen an Material-Farben in der Benutzeroberfläche werden ignoriert
* [3D-Ansicht]&#x200B;[Baker] Das Laden OBJ Datei dauert sehr lange.

### 15.1.1

*(veröffentlicht am 20. Januar 2026)*

**Hinzugefügt:**

* [Beispiele] Fügen Sie zwei Beispiele hinzu, um Abschnitte zu erstellen, die dem Painter-Menüband-Tool zugeführt werden
* [Engine] Update auf Substance Engine 9.3.2
* [Engine]&#x200B;[Metal] Verbessern der Leistung
* [Engine] Bilineare Interpolation von Ganzzahl-Texturen wird jetzt mit erhöhter Präzision ausgeführt (CPU-Backend)
* [Baker] Protokollieren Sie eine Warnung, wenn die Farbe des Scheitelpunkts in High-Poly-Mesh fehlt
* [Branding] Aktualisieren von Dateitypsymbolen
* [NewGraph] Anwenden von Hover-Formatvorlagen auf das Symbol (i) in den Ansichtsmodi &quot;Liste&quot;, &quot;Pakete&quot; und &quot;Verzeichnisse&quot;

**Fest:**

* [3DView] UDIM-Mesh rendern keine einzelne Kachel mehr.
* [3DView] Absturz, wenn kein renderDevice erkannt wird
* [Branding] Beheben von Symbolen für .SBS-Dateien unter Linux
* [Inhalt] RGB auf HSL: Falsches Ergebnis für fast 0 Eingaben
* [Graf] Graf-Symbol/Miniaturbildgenerator funktioniert nicht
* [Graf] Knotenmenü: gruppierte Elemente ohne Miniaturansicht ohne Einzug
* [Engine]&#x200B;[Inhalt] Farbe für Maske v2: Artefakte am SSE2-Engine bei Verwendung des Labor-Abstands-Farbraums
* [Engine]&#x200B;[Inhalt] Farbe für Maske v2: Artefakte an arm64 GPU-Enginen bei Verwendung des Labor-Abstands-Farbraums
* [Engine]&#x200B;[Metal] Schwarzstrahlungsausgabe für PBR-Rendering-Node
* [Engine]&#x200B;[Mac] Falsches Ergebnis in einer Pixelprozessor-Funktion auf Metal
* [Engine]&#x200B;[Mac] Verbessern der Genauigkeit einiger Anweisungen, die in Pixelprozessoren auf Apple Silicon M1/M2-GPUs verwendet werden
* [Engine] Größenänderung von Eingabebildern (oder eingebetteten Ressourcen) führt nicht mehr zu Randartefakten (CPU-Backend).
* [Engine] Der Pegelfilter klammert seine Gleitkomma-Eingangswerte nicht mehr ein, wenn 8I/16I-Texturen ausgegeben werden (CPU-Back-End)
* [Engine] Es wurde ein FxMaps-Fehler behoben, durch den von FxMaps-Nodes verbrauchte Graustufen-Eingabebild falsch gesampelt wurden (CPU-Backend).
* [Engine] Einige Artefakte in der 1-Seed-Version des Distanzfilters (GPU-Backends) wurden behoben

### 15.1.0

*(veröffentlicht am 11. Dezember 2025)*

**Hinzugefügt:**

* [NewGraph] Überarbeitung des neuen Graf-Fensters
* [NewGraph] Beispiele für Materialien und erweiterte Beispiele hinzufügen
* [NewGraph] Hinzufügen eines neuen Attributs für Graf für die Vorlagendaten (Kategorie und Untertitel)
* [NewGraph] Option &quot;Ausgabeformat entfernen&quot;
* [Inhalt] Hashfunktionen hinzufügen
* [Content] Hinzufügen von Tonabbildungen zu functions.sbs
* [Inhalt] Anisotropes Rauschen v2: Standardausgabeformat hinzufügen, Störung hinzufügen
* [Inhalt] Anwenden von Groß- und Kleinschreibung auf Knoten- und Parameterbeschriftungen
* [Inhalt] BnW-Punkte 1 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] BnW-Punkte 2 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] BnW-Punkte 3 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Zellen 1,2,3,4 v2: Hinzufügen von Standardausgabeformaten, keine Unterstützung für Kachelungen, Unordnungsoptionen
* [Inhalt] Clouds 1 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Clouds 2 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Clouds 3 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Farbe für Maske v2
* [Inhalt] Richtungsrauschen 1 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Richtungsrauschen 2 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Richtungsrauschen 3 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Richtungsrauschen 4 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Richtungsabhängige Kratzer v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Dirt 1 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Dirt 2 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Dirt 3 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Dirt 4 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Dirt 5 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Dirt-Verlauf v2: Standardausgabeformat hinzufügen, neue Unordnungsoptionen
* [Content] Fraktalsumme Base v2: Standardausgabeformat hinzufügen, Störung, keine Unterstützung für Kachelung
* [Inhalt] Fraktalsumme 1,2,3,4 v2: Standardausgabeformat hinzufügen
* [Inhalt] Gaußscher Rauschen v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Gaußsche Flecken 1&amp;2 v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Messy Fasern 1,2,3 v2: Hinzufügen von Standardausgabeformaten, keine Unterstützung für Kachelungen, Unordnungsoptionen
* [Inhalt] Feuchtigkeits-Rauschen v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Neuer Knoten &quot;Moisture Rauschen 2&quot;
* [Inhalt] Rauschen: Aktualisieren, um das Standardausgabeformat hinzuzufügen
* [Inhalt] Perlin Rauschen v2: Hinzufügen des Standardausgabeformats, keine Unterstützung für Kachelungen
* [Inhalt] Formzuordnung: Filtermethode hinzufügen
* [Content] UV-Mapper: Filtermethode hinzufügen
* [Inhalt] Wellenform 1 v2: Verwenden des Standardausgabeformats + neue Optionen
* [Inhalt] White Rauschen v2: Standardausgabeformat verwenden, Verteilungsoptionen hinzufügen
* [Baker] zeigt nur die UVs des ausgewählten Meshs an.
* [Baker] Fügen Sie eine Option hinzu, um die Methode zum Abgleichen der Geometrie nach dem Namen auszuwählen.
* [Baker] Wählen Sie beim Löschen eines Bakers den nächstgelegenen Baker aus.
* [Baker] UDIM: eine Liste der zu Baking führend UV-Kacheln definieren
* [Baker] Baking SDK auf 3.15.4 aktualisieren
* [3D-Ansicht/SceneBrowser] Vermeiden Sie die Auswahl einer UsdPrimitive, wenn Sie einen Rechtsklick darauf machen
* [ColorManagement] Support ACE 2.0
* [Compositing-Graf] Erlauben Sie, einen Ausgabeknoten als &quot;Standardausgabe&quot; festzulegen.
* [Cooker] Warnung bei nicht verbundenen Eingängen von Funktionsinstanzen entfernen¬†
* [Functions] Add isDefined-Operator
* [Graf] Gruppieren Sie die Elemente nach dem Attribut &quot;Gruppe&quot; im Knotenmenü.
* [Graf] Verbessern der Wiedergabe von Miniaturen

**Fest:**

* [3D-Ansicht] L16 Graustufen-Textur wird mit einem roten Farbton angezeigt, wenn sie an die Umgebung oder die baseColor angeschlossen ist
* [3D-Ansicht] Das Ändern der Material-Bindung einer Szene ohne Material erstellt ein neues &quot;Standard&quot;-Material.
* [3D-Ansicht] Berechnete Normale sind für bestimmte OBJ Mesh nicht korrekt
* [3D-Ansicht] Benutzerdefinierte Umgebung von SBSSCN ist beim Laden in Pathtracer nicht sichtbar
* [3D-Ansicht] Fehler in der Konsole beim Drehen einer deaktivierten Umgebung
* [3D-Ansicht] Specular level wird nicht korrekt angewendet
* [3D-Ansicht] Specular edge color funktioniert bei Verwendung von Eclair rasterizer nicht
* [3D-Ansicht] Vom Benutzer hinzugefügtes Material wird nicht auf Standard-Szenen angewendet
* [3D-Ansicht]&#x200B;[Baker] Die Farbe des Materials ist zu dunkel, wenn sie einmal überschrieben wurde oder wenn ein &quot;Color&quot;-Baker verwendet wird
* [3D-Ansicht]&#x200B;[Baker] Keine Material-Farbe aus FBX Datei
* [Baker] Material-Farben in FBX werden nicht korrekt erkannt
* [Baker] Die Option &quot;recompute\_Tangenten&quot; ist in Exporten von JSON-Vorgaben immer &quot;false&quot;.
* [Baker] CLI: Absturz, wenn derselbe Baker nacheinander durch die JSON-Datei ausgeführt wird
* [Baker] Das Aktualisieren des Parameters &quot;Farbgenerator&quot; funktioniert nicht für &quot;Graustufen&quot;
* [Inhalt] Zu Pfaden maskieren: Fehler bei nicht quadratischen Verhältnissen
* [Inhalt] PBR-Rendering-/Symbolrenderer: Falsche Specular-Lappenfunktion
* [Inhalt] Pfade zum Spline: Legen Sie die &quot;Ausgabegröße&quot; standardmäßig auf &quot;Relativ zum übergeordneten Element&quot; fest.
* [Inhalt] Punktliste: Punkte sind nicht in der richtigen Reihenfolge, wenn die Textur der Daten nicht quadratisch ist
* [Inhalt] Spline-Mapper: 1px Leitungsstörung in zufälligen Fällen
* [Inhalt] Spline-Mapper: gedehnt UVs in einigen Fällen, wenn die Thickness 0 ist
* [Graf] Absturz beim Löschen der Ausgabe eines Funktions-Untergraphen
* [Graf] Der Farbtyp des Eingabeknotens kann in schreibgeschützten Paketen geändert werden.
* [Graf] Die primäre Eingabe kann in schreibgeschützten Paketen geändert werden.
* [Eigenschaften] Die Farbe des Farbvorschau-Widgets stimmt nicht mit dem sRGB-Schaltflächenstatus überein
* [Szene] Eine OBJ Datei, die größer als 2 GB ist, kann nicht geladen werden.
* [UI] Die Dockingstatus von Console und Dependency Manager werden nach einem Neustart nicht wiederhergestellt

### 15.0.3

*(veröffentlicht am 23. Oktober 2025)*

**Fest:**

* [Inhalt] Die Vorschauausgabe von Spline-Werkzeuge-Knoten wird standardmäßig nicht angezeigt
* [Graf] Absturz beim Löschen der Ausgabe eines Funktions-Untergraphen

### 15.0.2

*(veröffentlicht am 18. September 2025)*

**Hinzugefügt:**

* [3D-Ansicht/OpenGL] Entfernen Sie den auf den ausgewählten Mesh angewendeten Drahtgitter-Effekt
* [3D-Ansicht] Erlaubt die Verwendung der Taste &quot;F&quot;, um sich auf einen markierten Mesh zu konzentrieren, wenn der Fokus auf den Szene-Browser gesetzt wird.
* [3D-Ansicht] Rendern wird beim Ändern des Normalen-Map-Format nicht aktualisiert
* [BakersCLI] Hinzufügen einer Option zum Steuern der Größe des Oberflächencaches
* [BakersCLI] Umbenennen der Option &quot;use\_cache&quot; in &quot;keep\_meshes\_in\_cache&quot;
* [UI] Symbol &quot;Aktualisieren&quot; für 3D-Szenen in der Bibliothek

**Fest:**

* [3D-Ansicht] Absturz beim Zuweisen eines Material-Knotens zu einer Multi-Material-Szene
* [3D-Ansicht] Graf, der aus Textur-Eingaben erstellt wurde, wird immer in 3D-Ansicht angezeigt, unabhängig von den Voreinstellungen.
* [3D-Ansicht] Falsche Verwendung bei einer QuickInfo für das Kennzeichen &quot;In 3D-Ansicht angezeigt&quot; in einem bestimmten Fall
* [3D-Ansicht] Viele USD beim Überschreiben bestimmter Szenen
* [3D-Ansicht] Schatten-Artefakte bei Verwendung von Versatz auf einer ebenen Szene im Raster
* [3D-Ansicht] Einige bestimmte Szenen sind bei Verwendung des OpenGL-Renderers nicht sichtbar
* [3D-Ansichten] Das Dialogfeld, das zum &quot;Auswählen des Ziel-Substance-Grafen&quot; verwendet wird, hat immer das Symbol &quot;Ausstehender Graf&quot;
* [3D-Ansicht] Das Kontextmenü des Viewports wird für bestimmte Szenen nicht angezeigt.
* [3D-Ansicht] Kennzeichen &quot;In 3D-Ansicht angezeigt&quot; werden beim Wechseln von Szenen in einem bestimmten Fall nicht gelöscht.
* [3D-Ansicht] Ausgewaschene Farbe in der 3D-Ansicht bei Verwendung von Adobe ACE Farbmanagement
* [3D-Ansicht]&#x200B;[Linux] Mehrere Szenen werden im OpenGL-Renderer schwarz dargestellt
* [3D-Ansicht]&#x200B;[Auswahlbrowser] Pfeiltasten verschieben die Szene an der Wurzel
* [BakerCLI] Einige Parameter können nicht überschrieben werden.
* [Baker] Artefakte in der Ausdehnung bei Verwendung von normalen Bakern mit Antialiasing
* [Baker] Baking-Prozess wurde in CLI abrupt gestoppt, während eine große Anzahl von UDIM in 4K Baking geführt wurde
* [Baker] Absturz beim Verschieben des Bakers in der Liste der Baker in einem bestimmten Fall
* [Baker] Formatauswahl wechselt von .surface zu .dds
* [Baker] Einfrieren beim Baking führ einer großen Anzahl von UDIM bei 4K
* [Baker]&#x200B;[macOS] Absturz beim Baking der Textur-Übertragung mit Antialiasing
* [Inhalt] Punktliste: Punkte sind nicht in der richtigen Reihenfolge, wenn die Textur der Daten nicht quadratisch ist
* [Inhalt] Farbpalette anzeigen: Interne Knoten werden mit zu hoher Auflösung berechnet
* [Daten] Absturz beim Umbenennen der Ausgabe, um die Phantom-Ausgabe in der Instanz zu korrigieren
* [Engine] Entfernung: Die Luminanz der Eingabemaske wurde geändert
* [FxMap] $Kachelung hat keine Auswirkungen, wenn sich das FX-Map in einem Untergraph befindet
* [Graf] Ungenaue Suche liefert irrelevante Ergebnisse
* [Python-Editor] Geladene Skripte werden nicht sitzungsübergreifend erneut geöffnet

### 15.0.1

*(veröffentlicht am 22. Juli 2025)*

**Hinzugefügt:**

* [3D-Ansicht] Erlaubt die Textur USD Meshs, die displayColor und keine Material-Bindungen aufweisen.
* [3D-Ansicht] Erstellen Sie nicht automatisch ein Material pro Mesh ohne Material-Bindung.
* [3D-Ansicht] Umbenennen von &quot;Konvergenz-Pixelproben&quot; in &quot;Samples&quot;
* [3D-Ansicht] Benennen Sie den Parameter &quot;UV-Skalierung aktiviert&quot; in &quot;Physische Größe vom Graf aktivieren&quot; um.
* [3D-Ansicht] Verkleinern Sie die Intensität des Versatzes entsprechend dem Parameter &quot;Kachelung&quot;.
* [3D-Ansicht/OpenGL/Iray] Hinzufügen einer Meldung im Viewport, wenn die Standardumgebung deaktiviert ist
* [Baker] Verwenden Sie Symbole für Schaltflächen, um Zeilen in der Renderliste &quot;Baker&quot; neu anzuordnen
* [Voreinstellungen] Fügen Sie eine Option hinzu, um den standardmäßigen 3D-Ansicht-Renderer zu definieren
* [Eigenschaften] Verwenden Sie für &quot;Auf Standard zurücksetzen&quot; die erstellten Standardwerte, falls vorhanden.

**Fest:**

* [3D-Ansicht] Artefakte an einer bestimmten Szene, wenn sie mit OpenGL gerendert werden
* [3D-Ansicht] Die Standardumgebung ist nicht deaktiviert, wenn eine USD 3D-Szene-Ressource geladen wird, die eine enthält.
* [3D-Ansicht] Das Anzeigen des Kontextmenüs des Viewports dauert in großen Szenen mehrere Sekunden
* [3D-Ansicht] &quot;Emissive-Intensität&quot; ist 0, wenn nicht USD Material nur mit &quot;Emissive-Farbe&quot; überschrieben werden
* [3D-Ansicht] Rot- und Blaukanäle werden in einer 8-Bit-Textur ausgetauscht, die als Umgebung verwendet wird
* [3D-Ansicht] RMB-Drag&amp;Drop funktioniert nicht konsistent aufgrund von Rechtsklick-Register
* [3D-Ansicht] &quot;Nur anzeigen&quot; für Untermenge blendet den übergeordneten Mesh aus
* [3D-Ansicht] Die Standarddateien, die aus einer Szene geladen werden, werden mit einer falschen Grundfarbe angezeigt
* [3D-Ansicht] Die Eigenschaft &quot;UV-Skalierung&quot; wird zurückgesetzt, wenn von OpenGL zu einem anderen Renderer und zurück gewechselt wird
* [3D-Ansicht]&#x200B;[Iray] Renderings sind oft verschwommen und verpixelt
* [Baker] Artefakte bei Verwendung von Diffusion auf einer AMD-GPU
* [Baker] Baking schlägt mit einigen Szenen für andere UV-Satz als 0 fehl
* [Baker] &#39;Übertragene Textur&#39;: Die Liste &quot;UV-Satz&quot; berücksichtigt nicht die Option &quot;Niedrig-Hoch-Poly verwenden&quot;.
* [Baker] Die Auswahl der UV-Kacheln wird immer auf &quot;Alle&quot; zurückgesetzt
* [Graf] Absturz beim Löschen eines Knotens im Kontext
* [Mac OS]&#x200B;[3D-Ansicht] Falsche Renderauflösung auf Mac-Displays
* [Parameter] Geänderte Parameter werden bei der ersten Anzeige nicht stilisiert
* [UX] Deaktivierte Elemente im Dropdown-Menü sind nicht sichtbar

### 15.0.0

*(veröffentlicht am 15. Juli 2025)*

**Hinzugefügt:**

* [3D-Ansicht] Brandneuer Renderer mit Raster- und Pathtracer-Modi
* [3D-Ansicht] Hinzufügen eines Auswahlwerkzeugs, um ein Objekt in der 3D-Szene auszuwählen
* [3D-Ansicht] Neue Option &quot;Szene mit Ebenen exportieren...&quot; hinzufügen im Menü &quot;Szene&quot;
* [3D-Ansicht] Hinzufügen neuer Symbolleistenschaltflächen
* [3D-Ansicht] Fügen Sie die Möglichkeit hinzu, zwischen mehreren Kameras in einer USD Szene zu wechseln.
* [3D-Ansicht] Fokussierung auf das ausgewählte Objekt zulassen, wenn F im Viewport gedrückt wird
* [3D-Ansicht] Generieren eines Substance-Compositing-Grafen aus einem bestehenden Material zulassen
* [3D-Ansicht] Erlaubt das Senden eines SBS Comp-Grafen in der 3D-Ansicht und weist seine eindeutige Ausgabe der Umgebung/Panorama-Nutzung zu.
* [3D-Ansicht] Löschen der aktuellen Auswahl durch Drücken der Escape-Taste
* [3D-Ansicht] Anzeigen importierter 3D-Szenen mit Texturen
* [3D-Ansicht] X- und Y-Texturen-Wiederholungssteuerungen unterscheiden
* [3D-Ansicht] Aktivieren/Deaktivieren von Schatten
* [3D-Ansicht] Boden-Ebene aktivieren/deaktivieren
* [3D-Ansichten] Fügen Sie im Menü &quot;Materials&quot; die Option &quot;Entfernen&quot; nur für die Materials hinzu, die manuell hinzugefügt wurden und nicht verwendet werden.
* [3D-Ansicht] Entfernen Sie im Menü &quot;Materialien&quot; die Aktion &quot;Alle entfernen&quot;.
* [3D-Ansicht] Macht exportierte USDZ-Dateien eigenständig
* [3D-Ansicht] Die Renderereigenschaften dauerhaft festlegen, wenn der Renderermodus gewechselt wird.
* [3D-Ansicht] Beibehalten der bestehenden Material-Eingaben beim Überschreiben eines Materials
* [3D-Ansicht] Neuanordnen von Eigenschaften der Kamera
* [3D-Ansicht] Aktionen entfernen &quot;Kamera/Screenshot speichern...&quot; und &quot;Kamera/Screenshot in Zwischenablage kopieren&quot;
* [3D-Ansicht] Menüaktion &quot;Material/Alle neu erstellen&quot; entfernen
* [3D-Ansicht] Entfernen Sie das Präfix &quot;Standard&quot; der Beschriftung der standardmäßigen Kamera.
* [3D-Ansicht] Legen Sie die Menüaktion &quot;Auf Standardwert zurücksetzen&quot; als letzte in der Material-Eingabeeigenschaft Hamburger-Menü
* [3D-Ansicht] Tastaturbefehle
* [3D-Ansicht] Unterstützung von Schatten und translucency in Echtzeit
* [3D-Ansicht] Unterstützung von MaterialX-Shadern aus einer importierten USD Szene
* [3D-Ansicht / OpenGL] Benennen Sie den Parameter &quot;UV-Skalierung aktiviert&quot; in &quot;Physische Größe vom Graf aktivieren&quot; um.
* [3D-Ansicht / Post-Effekte] Blüte
* [3D-Ansicht / Post-Effekte] Tiefe des Feldes
* [3D-Ansicht / Post-Effekte] Farbtonzuordnung
* [3D-Ansicht/Szenenbrowser] Zulassen, dass die Szeneneigenschaften angezeigt werden, wenn Sie das Material im SzeneBrowser auswählen
* [3D-Ansicht / Spaltenbrowser] Blenden Sie die Szene &quot;Material&quot; aus.
* [3D-Ansicht / Szene-Browser] Fett formatieren die USD Primitive, die von einer vordefinierten Entität gesteuert werden
* [Baker] Hinzufügen eines Kontextmenüs in der Strukturansicht mit den Aktionen &quot;Alle auswählen&quot;/&quot;Auswahl aufheben&quot;
* [Baker] Fügen Sie eine Option hinzu, um die bitangene Interpolation zu steuern.
* [Baker] Horizontaler Splitter in der Benutzeroberfläche hinzufügen
* [Baker] Fügen Sie das UDIM-Makro standardmäßig im Ausgabenamen hinzu, wenn die Szene udim ist
* [Baker] Neuberechnung der Tangente zulassen
* [Baker] Umbenennen eines Bakers ohne Verknüpfungen zulassen
* [Baker] Ändern der Standardgröße des mittleren Bereichs
* [Baker] Eingabe-Textur für UDIM-Arbeitsablauf
* [Baker] 2D-Ansichten-Maps-Listenreihenfolge mit Bakern-Renderlistenreihenfolge abgleichen
* [Baker] Das Baking führend Fenster modal gestalten
* [Baker] Verwalten von Tonzuordnungsparametern
* [Baker] Tangentialraum-Plug-in-Auswahl entfernen
* [Baker] Speicherstatus &quot;aktiviert&quot; oder &quot;deaktiviert&quot; für Baker beim Speichern einer Vorgabe
* [Baker] Material standardmäßig im Widget &quot;Auswählen&quot; auswählen
* [Baker] Legen Sie die Standardausrichtung der Textur &quot;Normale Ausgabe&quot; relativ zur Voreinstellung fest.
* [Baker] Stellen Sie die UV-Kacheln standardmäßig auf Alle ein.
* [Baker] WordSpaceDirection add option FromTexture/FromValue
* [Baker] Welt in Tangente: die Standardeingabe auf &quot;von Textur&quot; setzen
* [SBSBaker] Erstellen einer Option zur Steuerung der Backend-Reihenfolge
* [SBSBaker] Verbessern der Verwendung des StringList-Arguments
* [SBSBaker] Umbenennen von &quot;match\_source\_instance&quot; in &quot;match\_Mesh\_name&quot;
* [SBSBaker] Umbenennen von &quot;Submesh&quot; in &quot;GeomSubset&quot;
* [SBSBaker] Umbenennen in substance3d\_Baker
* [Inhalt] Hinzufügen der Form &quot;Hemisphere&quot; zu Generatorknoten, die Quadrantenformen legt
* [Interop] Unterstützung des GLTF-Dateiformats
* [Interop] Unterstützung des PLY-Dateiformats
* [Interop] Unterstützung des STL-Dateiformats
* [Library] Vereinheitlichte QuickInfos für elementare Knoten
* [Mac] Unterstützung für MacIntel-Plattform beenden
* [Nodes] Hinzufügen von Richtungs-Tooltips für elementare Knoten
* [Parameter] Schließen Sie den Abschnitt &quot;Attribute&quot; standardmäßig.
* [Parameter] Der Benutzer kann Standardwerte für Basisparameter für neue Instanzen angeben.
* [Voreinstellungen] Baker: Fügen Sie eine boolesche Option hinzu, um den Tangente-Speicherplatz pro Fragment zu berechnen.
* [Voreinstellungen] Entfernen Sie die Plug-ins für den Tangente-Speicherplatz
* [Voreinstellungen] Speichern Sie die Voreinstellungen pro Nebenversion von SD (XX.X).
* [VFX] Update Boost auf 1.85.0
* [VFX] Aktualisieren der MacOS-Mindestversion auf 12.0
* [VFX] Update OpenColorIO auf 2.4.2
* [VFX] Update OpenColorIO auf 2.4.x
* [VFX] Update OpenExr auf 3.3.x
* [VFX] Update Qt auf 6.5.8

**Fest:**

* [3D-Ansicht] Texturen in exportierten USD Szenen werden nicht korrekt angewendet
* [3D-Ansicht] [UDIM] UDIM-Graphausgaben können nicht in 3D-Ansicht angezeigt werden, wenn die automatische Anzeige beim Öffnen des Grafen in den Graf-Einstellungen deaktiviert ist
* [Baker] &#39;Glätten.&#39; und &quot;Durchschn. Die Zellen von Normalen für nicht zutreffende Baker sind leer und bearbeitbar.
* [Baker] Die Aktion &quot;Aktualisieren&quot; verwendet ein Raytracing-Backend, wenn sie in den Einstellungen deaktiviert ist
* [Baker] Baker wurden nach einem Fehler während des Vorgangs &quot;Alle durch Baking erzeugte Map aktualisieren&quot; als ausgelastet blockiert.
* [Baker] Absturz bei mehr als 180 UDIM beim Baking der OpenGL-Positionszuordnung auf einem bestimmten Mesh
* [Baker] Absturz beim mehrmaligen Öffnen des Dialogfelds &quot;Baking-Modellinformationen&quot; in einer Zeile (nur macOS)
* [Baker] Beim Export von JSON-Vorgaben wird der Wert &quot;udim&quot; durch &quot;1001&quot; ersetzt, wenn er auf &quot;Alle&quot; festgelegt wurde
* [Baker] Speicher wird unter Linux nicht korrekt erkannt
* [Baker] Fehlende Zuordnungseingabeabhängigkeit löst keine Warnung und/oder Blockrendering aus
* [Baker] Keine Fehlerbezeichnung, wenn der Ausgabename leer ist
* [Baker] Der Wechsel von der High-Poly-Mesh-Datei hat keine Auswirkungen
* [Baker] Ziel-Baker ist standardmäßig nicht ausgewählt, wenn die Aktion &quot;Rebake&quot; verwendet wird
* [Engine] Entfernung: sichtbarer &quot;Schnitt&quot; in einigen Situationen
* [Engine] Fx-Map: Negative Farben werden nicht unterstützt, wenn die Bittiefe 8 Bit beträgt (nur GPU-Engine)
* [Lokalisierung] Die Zeicheneingabe wechselt im Knotenmenü von Japanisch zu Lateinisch zurück
* [Sicherheit] Sicherheitslücke, die beim Analysieren von USDC-Dateien außerhalb des gültigen Bereichs auftritt
* [Sicherheit] Out-of-Bound WRITE Vulnerability II, beim Analysieren von NEF-Dateien
* [Sicherheit] Sicherheitslücke beim Lesen außerhalb des gültigen Bereichs III beim Analysieren von DNG-Dateien
* [Voreinstellungen] UX-Probleme in den Projekteinstellungen für schreibgeschützte Projekte
* [Ressourcen] Beim Öffnen von FBX werden nicht mehrere UV-Satz angezeigt
* [UI] Überlappende Beschriftungen in der Statuszeile
* [UI] QuickInfos zum Dropdown-Menü &quot;Link-Erstellungsmodus&quot; werden nicht angezeigt.

## Version 14

### 14.1.2

*(veröffentlicht am 15. April 2025)*

**Hinzugefügt:**

* [Graf] Verwenden Sie das Standard-GPU-Engine, um Miniaturansichten für den aktuellen Graf zu generieren
* [Library] Verwenden Sie das Standard-GPU-Engine, um Miniaturansichten für die Library zu generieren

**Fest:**

* [Graf] Verbindungen können in einigen Fällen im Verbindungserstellungsmodus &quot;Standard&quot; nicht verschoben werden
* [Inhalt] Artefakte in der MLV-Filterausgabe in einem bestimmten Fall
* [Inhalt] Atlas Splitter/Streuung: Nur die erste Zelle wird korrekt gezeichnet (nur macOS + GPU-Engine)
* [Inhalt] Weiche Abschrägungen: -Format ist absolut 32f
* [Inhalt] Fasern 1: visuelle Artefakte bei der Konvertierung in Normalen-Map
* [Inhalt] RT AO, Schatten, Gebeugte Normale werden in einigen Fällen falsch gerendert
* [Baker] Bei Menüelementen mit Untermenüs fehlt ein Rand auf der rechten Seite des Textes.
* [MacArm]&#x200B;[sbsrender] Falsches CPU-Engine, wenn GPU-Engine nicht gefunden wird
* [Mac/Linux]&#x200B;[sbsrender] Falsches Standard-GPU-Engine

### 14.1.1

*(veröffentlicht am 20. Februar 2025)*

**Hinzugefügt:**

* [Graf] Knotenausrichtungswerkzeuge: Tastaturbefehle wieder einsetzen, Stapelung standardmäßig aktivieren
* [MDL] Warnen Sie Benutzer, dass &quot;MDL-Diagramm&quot; in einer zukünftigen Version veraltet sind.
* [Voreinstellungen] Warnen Sie Benutzer, dass &quot;Plug-ins für benutzerdefinierte Tangenten&quot; in einer zukünftigen Version veraltet sind.

**Fest:**

* [2D-Ansicht] Zentrierte Pixelkoordinaten anstelle von oben links anzeigen
* [Inhalt] Anisotropes Kuwahara-Graustufen: Cooker-Warnung für fehlende Variable &quot;ignore\_alpha&quot;
* [Content] Cooker-Warnungen in einigen Schmutz-Nodes
* [Inhalt] Kochfehler für fehlenden Parameter im Knoten &quot;Auto-Tonwertkorrektur&quot;
* [Inhalt] Kochfehler in der Konsole beim Rendern von Miniaturansichten einiger Pakete
* [Inhalt] Kantenkerbe: Kochwarnung in der Konsole
* [Inhalt] MLV-Farbe: Anschnittfarbe, obwohl in einem bestimmten Fall &quot;Keine Kachelung&quot; verwendet wurde
* [Inhalt] Maske zu Pfaden: Pfade können zu viele, zu wenige oder in bestimmten Fällen von null Länge sein
* [Inhalt] PBR-Rendering v1: Einige Graf des Dienstprogramms sind in der Bibliothek gelegt
* [Inhalt] Streuung auf Spline: Ein Muster wird gezeichnet, obwohl kein Spline-Eingang vorhanden ist
* [Parameters] Beschriftung &quot;Phantom value&quot; beim Einfügen des Listenparameters mit nicht übereinstimmendem Index
* [UI] Absturz beim Schließen von Designer durch die Aktion &quot;Beenden&quot; im macOS-Dock (nur macOS)
* [UI] Breitenpfade in Shader-Eigenschaften werden nicht auf die Textur des Docks beschnitten

### 14.1.0

*(veröffentlicht am 14. Januar 2025)*

**Hinzugefügt:**

* [2D-Ansichten] Anheftete Pixelanzeige im Informationsfenster hinzufügen
* [API] Legt die Knotenboxgröße in der Szene Graphansicht bei.
* [Inhalt] &#39;Material Height Überblendung&#39;: Ausgabe für &quot;Height Mask&quot; hinzufügen
* [Content] &#39;Path Scheitelpunkt Processor&#39;: Schaltfläche &quot;Funktion bearbeiten&quot; für Parameter &quot;Funktion pro Vertex&quot; verwenden
* [Inhalt] Automatische Tonwertkorrektur: Nicht verwendete Parameter bereinigen, Beschriftungen und QuickInfo anpassen
* [Inhalt] Maske auf Pfade v2
* [Inhalt] Neuer Mittelwert des Knotens mit der geringsten Abweichung (MLV)
* [Inhalt] Neuer mittlerer Filterknoten
* [Inhalt] Farbe quantisieren: Option &quot;Nächste Filterung&quot; hinzufügen
* [Inhalt] Spline Bridge-Liste: Hinzufügen zufälliger Spline-Offset-Parameter
* [Inhalt] Spline-Werkzeuge: Neuer Spline-Knoten (quadratisch)
* Triangle Grid [Inhalt]: Dreiecksänderungsverfahren und Verwendung von Schleifen
* [Inhalt] Knoten &quot;Neue Streuung-Splines auf Splines&quot;
* [Cooker] Leg des Basisparameters &quot;Pixelverhältnis&quot; als statische Variable &quot;$pixelratio&quot;
* [CrashReport] Neues Berichtsfenster für Absturz integrieren
* [Engine] Fügen Sie die Vulkan/Metal-Version des Blend-Engine hinzu.
* [Graf] Materialmodi: Verbindung ohne Verwendung zulassen, wenn ein einzelner Link ausgewählt ist
* [Graf] Material-Link: Standardverbindungen zulassen, wenn die Verbindung nicht mehrdeutig ist
* [Graf] Knotenausrichtungswerkzeuge: horizontale/vertikale Verteilungen hinzufügen, linke/rechte/obere/untere Ausrichtung festlegen und gestapelte Knoten unterstützen
* [Bibliothek] Textfarbe in Kontextmenüs korrigieren
* [Parameter] Kopieren von Parametern von einem Knoten in einen anderen
* [Eigenschaften] Alle zurücksetzen: Entfernen Sie das Bestätigungs-Popup-Fenster.
* [Ressourcen] Legen Sie im Dialogfeld &quot;Bitmap verknüpfen&quot; das Format auf &quot;Alle Formate&quot; fest.
* [Suche] Hinzufügen einer Möglichkeit zum Aktivieren/Deaktivieren eines rekursiven Modus
* [Suche] Fügen Sie eine Möglichkeit hinzu, die Fuzzy-Suche zu aktivieren/deaktivieren
* [Suche] Bei der Aktivierung von Node Finder über den Tastatur-Tastaturbefehl immer den Fokus auf das Suchbegrifffeld anzeigen und festlegen
* [Suche] Filteroption erneut bearbeiten
* [Tastaturbefehle] Zuweisung der Tasten &quot;V&quot;, &quot;H&quot; und &quot;S&quot; zulassen
* [Drittanbieter] Upgrade auf Qt 6.5.7
* [UX] Modale Dialogfelder sollten nicht minimierbar sein.
* [UX] Horizontalen Bildlauf im Warndialogfeld entfernen

**Fest:**

* [Inhalt] Abgeflachte Kante: Das Normalformat wird von der globalen Voreinstellung nicht beeinflusst.
* [Inhalt] Der Knoten &quot;Farbe in Maske&quot; ignoriert Alpha nicht
* Richtungsabstand [Inhalt]: Falsches Ergebnis, wenn die Eingabe ein vertikales Bildverhältnis aufweist
* [Inhalt] Flood Fill Mapper: Warnung bei fehlender Variable ausgelöst
* [Inhalt] Histogramm Berechnen: Das Ergebnis ist 16-mal so, wie es sein sollte
* [Inhalt] RT-Kaustik funktioniert nicht bei nicht quadratischer Auflösung
* [Inhalt] Spline Bridge-Liste: Falsches Ergebnis bei Verwendung von Start-/End-Versätzen
* [Inhalt] Spline-Auswahl: Der Ausgangs-Spline-Betrag kann größer sein als der Eingangs-Spline-Betrag.
* [Inhalt] Spline-Warp erzeugt ein schwarzes Ergebnis mit SSE-Engine
* Triangle Grid [Inhalt]: Kachelung ist nicht korrekt
* Triangle Grid [Inhalt]: Kachelung in einem bestimmten Fall unterbrochen
* [Daten] Absturz beim Ändern der Identifizierung der Graf-Eingabe in einem bestimmten Fall
* [Funktionsknoten] Lange Werte werden in Fließkommazahl-Graf überlappend angezeigt.
* [Fx-Map] Absturz bei der Anzeige von Quadrant-Knoteneigenschaften
* [Graf] [UDIM] Mit einer Bildlaufleiste in der UDIM-Liste werden 1.1 1.2 Einträge angezeigt.
* [Graf]&#x200B;[Shortcuts] Der mit einem Tastaturbefehl erstellte Knoten wird nach der Knotenduplizierung nicht auf dem bestehenden Link platziert.
* [Eigenschaften] Falsche Parameteranzeige, wenn der Wert ungültig ist
* [Publish] Gegenseitige Abhängigkeiten führen beim Veröffentlichen eines Pakets zu einer Endlosschleife.
* [Publish] Unbeaufsichtigter Fehler bei Verwendung der Aktion &quot;Publish&quot; für ein Paket mit entladener Abhängigkeit
* [UI] Widget &quot;Übergeordnete Größe&quot; wird nicht korrekt angezeigt, wenn es erweitert wird, und kann die Benutzeroberfläche blockieren (nur macOS)
* [UI] Das Hauptfenster liegt in einigen Fällen hinter anderen Anwendungen (nur Windows)

### 14.0.2

*(veröffentlicht am 10. Oktober 2024)*

<b>Hinzugefügt:</b>

* [Funktionsknoten] Verbessern der Textausrichtung innerhalb von Graf
* [MacOS] Installation auf BigSur-Version (11.0) erneut zulassen
* [Windows] Installation unter Windows 10 19H2 erneut zulassen

<b>Fest:</b>

* [Bitmap] Malen-Striche auf Bitmap-Ressourcen markieren das Hostpaket nicht als geändert.
* [Function Graf] Absturz beim Schließen des Pakets mit Function Graf, der einen Instanzknoten hostet
* [Funktions-Graf] Absturz beim Rückgängigmachen von zwei Sample-Farbknoten-Änderungen in einer Zeile

### 14.0.1

*(veröffentlicht am 24. September 2024)*

<b>Hinzugefügt:</b>

* [Engine] Update auf Substance Engine 9.1.4
* Triangle Grid [Inhalt]: Dreiecksänderungsverfahren und Verwendung von Schleifen

<b>Fest:</b>

* [API] Ungeladene Plug-ins können nicht erneut geladen werden
* [Inhalt] Histogramm Berechnen: Das Ergebnis ist 16-mal so, wie es sein sollte
* Triangle Grid [Inhalt]: Kachelung ist nicht korrekt
* [Daten] Absturz beim Ändern der Identifizierung der Graf-Eingabe in einem bestimmten Fall
* [Engine] Abstandsknoten erzeugt Artefakte bei Verwendung sehr niedriger Pixelgrößen
* [Engine] Falsches Ergebnis eines Distanzknotens mit 8K-Auflösung auf SSE2-Engine
* [Funktionsknoten] Lange Werte werden in Fließkommazahl-Graf überlappend angezeigt.
* [Graf]&#x200B;[Shortcuts] Der mit einem Tastaturbefehl erstellte Knoten wird nach der Knotenduplizierung nicht auf dem bestehenden Link platziert.
* [Eigenschaften] Falsche Parameteranzeige, wenn der Wert ungültig ist

### 14.0.0

*(veröffentlicht am 30. Juli 2024)*

<b>Hinzugefügt:</b>

* [Inhalt] Neuer anisotroper Kuwahara-Filter
* [Inhalt] Neuer Knoten &quot;Weiche Abschrägung&quot;
* [Inhalt] Neuer Knoten der Krümmung Smooth v2
* [Inhalt] Neuer Richtungsabstand
* [Inhalt] Neue Histogramm-Werkzeuge: Berechnen, Ausgleichen, Rendern
* [Inhalt] Neue ID für Maskenknoten
* [Inhalt] Neuer Knoten Normal Nicht kombinieren
* [Inhalt] Neue Palettenknoten: Erstellen, Anwenden, Ändern, Anzeigen
* [Inhalt] Neuer Knoten &quot;Farbe quantisieren&quot;
* [Inhalt] Nicht einheitliche Richtungsverzerrung: Festlegen des Standardwerts für die Intensitätszuordnung auf 1
* [Content] Hinzufügen des Suffixes &quot;Color&quot; oder &quot;Grayscale&quot; zu allen Knotenbeschriftungen, die diese Versionen aufweisen
* [Inhalt] Veraltetes &quot;White Rauschen&quot; nur &quot;White Rauschen Fast&quot; beibehalten
* [Inhalt] Veralteter Knoten &quot;Negate Fließkommazahl1&quot; im Substance-Funktions-Graf
* [Inhalt] Benennen Sie &quot;Farbe quantisieren&quot; in &quot;Farbe quantisieren (einfach)&quot; um.
* [2D-Ansichten] Zeigt Werte im Informationenbedienfeld für Pixel außerhalb des Bereichs 0-1 an.
* [Engine]&#x200B;[Text] Neues Kerning für einige Schriftarten
* [Graf] Verbessern Sie die Invalidierungszeit bei der Bearbeitung umfangreicher Untergraph mit der In-Kontext-Edition
* [Linker] Bitmaps in SBSASM nicht duplizieren
* [Parameters] Fügen Sie ein neues Funktions-Widget für alle Eingabeparameter-Typen hinzu.
* [Eigenschaften] Verbessern der Anzeige geerbter Parameter
* [UX] Verbesserte Trackpad-Unterstützung (nur Mac)
* [UX] Modernisierung des Schwenkens beim Erreichen des Graf-Rands bei der Auswahl
* [UX] Entfernen der Funktion &quot;High DPI deaktivieren&quot;
* [Branding] Neues Branding für Splash Screen und Fenster &quot;Info&quot;
* [Verlaufs-Map] Fügen Sie eine Möglichkeit hinzu, alle Tasten und eine Schleife zu verschieben
* [Library] Alle Standardfilter auf Satzschreibweise umstellen
* [API] Hinzufügen einer Methode zum Rahmen eines bestimmten Knotens im Graphansicht-Viewport
* [API] Add-Methode zum Öffnen einer Paketressource in ihrem Editor (z. B. ein Substance-Graf in der Graphansicht)
* [API] Add-Methode zum Auswählen einer Paketressource im Explorer (z. B. ein Substance-Graf)
* [API] Hinzufügen von Methoden zum Abrufen und Festlegen des Graf-Typs eines Substance-Compositing-Grafen
* [Drittanbieter] Empfehlungen für VFX-Plattformen 2023 befolgen
* [Drittanbieter] Empfehlungen für VFX-Plattformen 2024 befolgen
* [Drittanbieter] Update Boost auf 1.82.0 + USD auf 23.08
* [Drittanbieter] NGL-Aktualisierung auf 1.38
* [Drittanbieter] Update OpenColorIO auf 2.3.x
* [Drittanbieter] Update OpenExr auf 3.2.x
* [Drittanbieter] Update OpenSubdiv auf 3.6.x
* [Drittanbieter] Update Python auf 3.11.x
* [Drittanbieter] Update Qt auf 6.5.x
* [Drittanbieter] Aktualisieren Sie gcc auf 11.2.1
* [ThirdParty] Update glibc auf 2.28
* [ThirdParty] Update libstdc++ ABI auf C++11 one
* [Dokumentation] Neue Seite &quot;Glossar&quot;

<b>Fest:</b>

* [Baker] Absturz beim Rückgängigmachen einer Szene, deren Dateiname geändert wurde
* [Baker] Absturz beim Speichern der Voreinstellung &quot;Baker&quot; in JSON-Datei
* [Inhalt] &quot;Streuung auf Spline&quot;: Alphaparameter für Eingabebild gelegt
* [Inhalt] &quot;Sampler Color anordnen&quot;: Expression &quot;missing visibleif&quot;
* [Inhalt] Anisotropes Rauschen: Negativer Wert für X/Y-Betrag führt zu falschem Ergebnis
* [Inhalt] Anisotropes Rauschen: Problem mit der Kachelung bei Verwendung des ungeraden Werts als X-Wert und ohne Smoothness
* [Inhalt] Funktion &quot;Normale Verteilung&quot;: falsch platzierte max() kann zu NaN führen
* [Inhalt] RTAO, Bent Normal und RT Shadows funktionieren auf einigen Plattformen nicht ordnungsgemäß.
* [Inhalt] Überblendung der Formaufteilung: OpenGL-Normalen-Map werden nicht korrekt überblendet
* [Inhalt] Unzulässiger Speicherplatz nach dem Präfix &quot;Multi&quot; in den Knotenbeschriftungen
* [Abhängigkeiten] Absturz beim Verschieben von Graf innerhalb oder zwischen Paketen
* [Engine] Genauigkeitsfehler in Verkrümmungsknoten, die sich auf die Steigung-Weichzeichnerknoten auswirken
* [Engine] SBSAR-Ebene in SD kann SBSAR mit SBSASM-Inhalt > 2 GB nicht lesen
* [Funktion Graf] Falsches Ergebnis für 0^n
* [Graf] Option &quot;Knotengröße anzeigen&quot; ist falsch beschriftet
* [Graf] Absturz beim Kopieren eines übergeordneten Kommentars in einen anderen Graf
* [Graf] Einfrieren beim Alt-Ziehen eines Punktknotens
* [Graf] Bei der Knotensuche können in einigen Fällen offensichtliche Übereinstimmungen fehlen.
* [Graf] Leistungsproblem beim Bearbeiten eines mehrmals instanziierten Funktions-Grafen mit geöffnetem Supergraph
* [Graf] Zu viele Ungültigkeiten beim Erstellen einer Ausgabe
* [Sicherheit] ICO analysiert Schreibfehler außerhalb des gültigen Bereichs
* [Sicherheit] Nicht verwendete Bildformate verwerfen
* [Parameter] Der Bitmap-PKG-Ressourcenpfad sollte nicht bearbeitbar sein.
* [Parameter] Probleme beheben, die damit zusammenhängen, dass der Parameter eines Wertprozessors gelegt/als Stapel gelegt wird
* [Parameter] Zeichenfolgenparameter werden ignoriert, wenn ein Stapel gelegt wird.
* [Eigenschaften] Leistungsproblem beim Bearbeiten eines mehrmals instanziierten Funktions-Grafen mit geöffneten Eigenschaften
* [SVG] Bearbeitungen an Formen werden nicht auf gerasterte Bilder angewendet
* [UI] Beheben einiger Fehler/Inkonsistenzen mit scrollbaren Widgets (nur Windows)
* [UI] Inkonsistente Reihenfolge der 3D-Szene-Dateiformate in Import-/Exportlisten
* [UI] Fensteraktionen werden in der Benutzeroberfläche dupliziert
* [Versionskontrolle] Das Skript &quot;perforce.py&quot; funktioniert nicht unter Python 3

## Version 13

### 13.1.2

*(veröffentlicht am 16. April 2024)*

<b>Hinzugefügt:</b>

* [Graf] Duplizierte Knoten nicht auf dem Originalknoten platzieren
* [Graf] Verbessern der Ausrichtung von Kommentaren, die an Knoten angehängt sind
* [Graf] Verbessern der Kommentarbewegung
* [Graf] Einrasten/duplizierte Rahmen und Kommentare an den Raster senden
* [Rahmen] Einrasten neuer Rahmen und Kommentare zum Raster
* [Inhalt] &quot;Krümmung glatt&quot;: In der Beschreibung einen Hinweis zur Unterstützung von Kachelungen hinzufügen
* [3DView]&#x200B;[Iray] Zuweisung der int-Ausgabe zum enum-Parameter zulassen
* [AxF] Hinzufügen von Eigenschaften zum Klarlack-Modell
* [AxF] Verbessern des Fehlermanagements beim Export
* [AxF] Verbessern der GLSLFX und MDL-Material für die &quot;SVBRDF&quot; Darstellung, wie sie in einer AxF-Datei gespeichert ist
* [AxF] Entfernen der Eigenschaft &quot;CC No Refraction&quot; aus der Vorlage &quot;AxF to AxF&quot;
* [AxF] Umbenennen von Eigenschaften &quot;properties.has\_xxx&quot; in &quot;properties.has\_xxx&quot;
* [AxF] Aktualisieren Sie die Vorlage, um alle Eigenschaften einzubeziehen, die von unseren SVBRDF verwendet werden.

<b>Fest:</b>

* [3D-Ansicht] Absturz beim Zurücksetzen eines Int MDL-Parameters, der einer MDL-Enumeration zugeordnet ist
* [3D-Ansicht] Falsche Widgets für SVBRDF Shader-Eigenschaften, wenn das Material nach dem Ändern der 3D-Szene zurückgesetzt wird
* [3D-Ansicht] Falsche Widgets für SVBRDF Shader-Eigenschaften, wenn kein Graf angewendet wird
* [3D-Ansicht] Schaltfläche &quot;Umgebung anzeigen&quot; ist für neue Ansichten ohne standardmäßige SBSSCN-Datei deaktiviert.
* [3D-Ansicht] Beim Wechsel vom Iray- zum OpenGL-Renderer wird eine Graphausgabe getrennt
* [AxF] Die Fresnel-Variante wird nicht von Graphausgabe aktualisiert
* [AxF] Beschriftungen von AxF Shader-Eigenschaften werden inkonsistent formatiert
* [AxF] Warnung vor unveränderten Ressourcen wird nur in der Konsole angezeigt
* [Inhalt] &quot;Nicht einheitlich&quot; wird nicht konsistent in alle Knoten geschrieben
* [Inhalt] Streuung auf Spline: Fehlende Muster bei Brückenzweigen
* [Inhalt] Spline Mapper: Einfrieren beim Festlegen eines negativen Segmentbetrags
* [Inhalt] &#39;Symmetrie&#39;: Beschriftungen fehlen und sind inkonsistent.
* [Graf] Vorhandene Kommentare werden leicht versetzt
* [Sicherheit] Sicherheitslücke bei RAS-Datei beim Analysieren von Lesevorgängen außerhalb des gültigen Bereichs

### 13.1.1

*(veröffentlicht am 8. Februar 2024)*

<b>Hinzugefügt:</b>

* [AxF] Hinzufügen von booleschen Eigenschaften hasClearCoat, hasSheen usw.
* [AxF] Fehlende Eigenschaften hinzufügen
* [AxF] Importieren von EP-SVBRDF zulassen
* [AxF] Umbenennen von Eigenschaften in &quot;anisotropic&quot;, &quot;fresnel&quot; und &quot;fresnel variant&quot;
* [AxF] Update auf AxF-Editing 1.0.0
* [Graf] Bei Mausposition einfügen, wenn innerhalb der Graphansicht
* [UX] Height des Rahmens vergrößern und Textfeld &quot;Beschreibung&quot; des Kommentars
* [UX] Konzentrieren Sie sich beim Erstellen von Rahmen, Kommentaren oder Nadeln auf Texteditionsfelder.

<b>Fest:</b>

* [AxF] Die Zuordnungswerte für &quot;Specular-Farbe&quot; sind beim Export falsch
* [AxF] Vorschau und Texturen werden im Dialogfeld &quot;AxF importieren&quot; nicht korrekt angezeigt
* [AxF] Eigenschaft &quot;CC No Refraction&quot; wird in der Vorlage &quot;AxF to AxF&quot; nicht korrekt injiziert
* [Inhalt] &quot;Flood Fill in Position&quot; ist in der Bibliothek nicht vorhanden.
* [Inhalt] &#39;Platterkreis&#39;: Negative &quot;Pattern Amount&quot;-Werte führen zu sehr langen und intensiven Berechnungen
* [Inhalt] &#39;Spline Merge-Liste&#39;: Falsche Eingabefolge
* [Abhängigkeiten] Die Abhängigkeit wird ihrer Kopie neu zugeordnet, nachdem sie als Kopie gespeichert wurde
* [Rahmen] Die Schaltfläche &quot;HTML-Markup aktivieren&quot; ist nicht aktiviert, wenn die Verwendung rückgängig gemacht wird.
* [Rahmen] Die Auswahl eines Rahmens und seines Inhalts mit dem Auswahlrechteck führt dazu, dass der gesamte Rahmen verschoben wird, während er automatisch erweitert wird
* [Graf] Kommentare, die aus übergeordneten Kommentaren dupliziert wurden, werden immer am Ursprung des Grafen platziert
* [Graf] Zeilenumbruch in &quot;Kommentar&quot; ist bei der Erstellung härter
* [Publish] Festlegen des Standardpfads für die SBSAR-Veröffentlichung im Ordner &quot;Meine Dokumente&quot;
* [SBSAR] Durch Wiederholen des SBSAR-Ladevorgangs ist es editierbar und die Daten können verloren gehen.

### 13.1.0

*(veröffentlicht am 12. Dezember 2023)*

<b>Hinzugefügt:</b>

* [Rahmen] Automatisch erweitern
* [Rahmen] Regeln ändern, um zu definieren, wann ein Objekt zu einem Rahmen gehört
* [Rahmen] Deaktivieren der Textskalierung für die Beschreibung von Rahmen
* [Rahmen] Größe an Inhalt anpassen
* [Rahmen] Neuer Standard-, Hover- und Auswahlstatus
* [Rahmen] Einrasten zu großem Raster
* [Rahmen] Support-HTML für Rahmen Beschreibung
* [Rahmen] Aktualisieren von Interaktionszonen
* [Rahmen] Visuelles Seitenverhältnis aktualisieren
* [Graf] Erstellen Sie den Knoten in der Mitte des sichtbaren Links anstelle der Mitte des Links.
* [Graf] Anzeigen von Eigenschaften eines Elements, wenn es das einzige Element ist, für das Eigenschaften verfügbar sind
* [Graf] Option &quot;Skalierung&quot; für Kommentare im Graf entfernen
* [Graf] Einrasten Knoten auf dem Haupt-Raster beim Kopieren/Einfügen
* [UX] Fuzzy-Suche im Knotenmenü und in der Bibliothekssuche zulassen
* [UX] Schleife der Knoten-Menüliste erstellen
* [AxF] Unterstützung des AxF-Exports
* [AxF] Deaktivieren von AxF unter Linux
* [API] Legen Sie die Eigenschaft &quot;Visible if&quot; für Graf-Parameter, -Eingaben und -Ausgaben mithilfe der Python-API fest.
* [API] Legen Sie die Reihenfolge der Graf-E/A mithilfe der Python-API fest.
* [Abhängigkeiten] Update Boost auf 1.80.0
* [Abhängigkeiten] Update OpenSubdiv auf 3.5.x
* [Abhängigkeiten] Aktualisieren Sie gcc auf 11.2.1 - Iray/MDL C++20-Problem
* [Abhängigkeiten] Aktualisieren Sie FBX SDK auf 2020.3
* [Abhängigkeiten] NGL auf 1.35.0.20 aktualisieren
* [Farbmanagement] Unterstützung für OCIO ICC-Displays hinzufügen
* [Ebenen] Möglichkeit zum Zurücksetzen des Histogramms hinzufügen
* [Python] Warnen Sie Benutzer, wenn QtForPython nicht importiert werden kann
* [2D-Ansicht] Speichern des Status der Ansichtsoptionen
* [3D-Ansicht] Fügen Sie dem Mesh-Info-Shader die Positionstechnik hinzu.
* [Exportieren] Hinzufügen einer Schaltfläche &quot;Einstellungen speichern&quot;, um Änderungen an den Exportoptionen zu speichern

<b>Fest:</b>

* [3D-Ansicht] Einer Eingabe vom Typ Textur\_2d eines MDL-Materials kann keine Textur zugewiesen werden.
* [AxF] Graf-Identifizierungen in der Vorlagenliste können leer sein.
* [AxF] Das Vorlagenfeld für Substance-Graf ist standardmäßig leer.
* [Inhalt] Atlas Scatter: Fehlverhalten in bestimmten Fällen
* [Inhalt] Flood Fill Mapper: leere Ausgabe, wenn alle Formen die gleiche Box-Größe haben
* [Content] FloodFill zur Positionierung: Ungenauigkeiten in einigen Situationen
* [Inhalt] Falsche &quot;Specular&quot;-Ausgabe im Knoten &quot;BaseColor/Metallic/Rauheit-Konverter&quot;
* [Inhalt] &quot;Auf Pfad maskieren&quot; funktioniert nicht in nicht quadratischen vertikalen Bereichen
* [Inhalt] Fehlende Beschreibung für Eingabewert, Graustufeneingabe, Eingabefarbe und Ausgabeknoten
* [Inhalt] Fehlende Beschreibung für Set- und Sequenzknoten
* [Inhalt] Formaufteilung: Ungenauigkeitsartefakte in der Ausgabe von &quot;Splatter data 2&quot;
* [Engine] Booleans in Wertprozessoren werden immer als &quot;False&quot; ausgewertet (nur Apple Silicon)
* [Explorer] Die Reihenfolge der Symbolleistenschaltflächen ist zwischen den Betriebssystemen inkonsistent.
* [Rahmen] Knoten nicht erfassen, wenn ein Rahmen mit dem STRG-Modifizierer verschoben wird
* [Verlaufs-Map] Alle Optionen zurücksetzen sollte auch das Verlauf-Widget zurücksetzen
* [GraphRender] Einige Knoten werden beim Anpassen im Vorschaumodus schwarz gerendert
* [Graf] Die Vorschau für &quot;Eingabewert&quot; bleibt auf &quot;Falsch&quot; hängen, wenn der boolesche Standardwert angepasst wird (nur Apple Silicon)
* [Graf] Punktknoten in der Nähe des Rahmens werden vom Rahmen nicht verschoben
* [Interoperabilität] Symbol &quot;Erneut senden&quot; wird nach dem Senden an Substance 3D Stager nicht aktualisiert
* [MDL] Die Rauheit kann in Knoten, in denen dieser Parameter verfügbar ist, nicht geändert werden.
* [MDL] Ungültige Verbindungen in der Vorlage &quot;AxF zu Metallische Rauheit&quot;
* [UI] Fenster &quot;Ausgaben exportieren&quot; kann minimiert werden (nur Windows)
* [UI] Bilder werden im Bildschirm &quot;Info&quot; verpixelt angezeigt, wenn die Anzeigeskalierung verwendet wird
* [UI] Knotenausrichtungswerkzeuge in der Graf-Symbolleiste erstellen mehrere Rückgängig-Schritte

### 13.0.2

*(veröffentlicht am 27. Juli 2023)*

<b>Hinzugefügt:</b>

* [Function Graf] Add $getPhysicalSize, Systemvariable
* [Startbildschirm] Unterstützung für das Öffnen SBS Dateien per Drag &amp; Drop
* [Inhalt] Spline Mapper/Spline Flow Mapper : Parameter &quot;Nicht-quadratische Korrektur&quot; hinzufügen

<b>Fest:</b>

* [Startbildschirm] Startbildschirm nicht anzeigen, wenn eine Datei von einer anderen Software gesendet wird
* [Startbildschirm] Falscher Status für das Designer-Symbol in der Windows-Symbolleiste
* Atlas Splitter [Inhalt]: Die Beschreibung ist falsch
* [Inhalt] Falscher Referenzwert in &quot;Linear zu sRGB (Luminanz)&quot;
* [Inhalt] Das Werkzeug zur Anzeige von Zahlen unterstützt keine nicht quadratischen Auflösungen
* Punktliste [Inhalt]: Der Parameter &quot;Punktzahl&quot; hat einen falschen Mindestwert.
* [Inhalt] Form-Schlagschatten: Der Schatten kann verschwinden, wenn die Kachelung deaktiviert ist
* [Inhalt] Spline (Poly Quadratic): Falsche Vorschau-Tangenten und Thickness in nicht korrigierten nicht quadratischen Auflösungen
* [Inhalt] Spline (Poly Quadratic): Punktbeschriftungen werden bei Verwendung der Start-/Endoptionen von Connect nicht ausgeblendet
* [Inhalt] Spline Bridge (Liste): Der Parameter &quot;Nicht-quadratische Korrektur&quot; hat keine Auswirkungen
* [Inhalt] Spline Cubic: Der Parameter &quot;Nicht-quadratische Korrektur&quot; hat keine Auswirkungen auf die Vorschauausgabe
* [Inhalt] Spline Mapper: Falsches Rendering, wenn der Spline eine sehr kleine Thickness hat
* [Inhalt] Spline-Knoten: Umgekehrte Alpha-Zeichenbeschreibung in der Spline-Code-QuickInfo
* [Inhalt] Spline-Knoten: Der Parameter &quot;Nicht-quadratische Korrektur&quot; hat keine Auswirkungen auf die Vorschauausgabe
* [Inhalt] Spline-Rendering: Das Ausgabeformat ist absolut 32F.
* [Inhalt] Spline-Rendering: Ausgabe wird im Bereich [0, 1] eingespannt
* [Inhalt] Spline-Beispiel-Thickness: Spline kann in negative Werte subtrahiert werden
* [Inhalt] Spline-Auswahl: Splines werden standardmäßig mit einem einzelnen Segment geschlossen
* [Absturz]&#x200B;[Cooker] Absturz beim Laden bestimmter Graf
* [Absturz]&#x200B;[UI]-Absturz beim Aktivieren von Menüs nach dem Laden des Pakets vom Startbildschirm
* [API] Link &quot;Benutzerdokumentation&quot; in der Skriptreferenz ist veraltet
* [Eigenschaften] Wertprozessor kann auf einem gesperrten Graf nicht geöffnet werden.
* [Publish] Pakete mit MDL-Diagrammen können nicht veröffentlicht werden
* [UI] &quot;Mein Konto verwalten...&quot; ist im Hilfemenü deaktiviert
* [UI] Fehlende Einträge im Hilfemenü beim Öffnen von Designer durch eine Datei

### 13.0.1

*(veröffentlicht am 27. Juni 2023)*

<b>Hinzugefügt:</b>

* [Inhalt] Spline (Poly Quadratic), Punktliste: Namen von Punkten in der Vorschau hinzufügen
* [Inhalt] Spline Mapper: Hinzufügen eines Parameters, um den Mittelpunkt des Zylinderprofils zu verschieben
* [DotNode] Sortiert die Liste der Eingabeportale alphabetisch.

<b>Fest:</b>

* [Inhalt] Falsches Ergebnis in mehreren Spline-Knoten bei Verwendung der einheitlichen Verteilung
* [Inhalt] Geringfügige Fehler in den QuickInfos der Spline- und Path-Knoten
* [Inhalt] Quad Transformieren on Path: Die Standardwerte p01 und p10 werden umgeschaltet
* [Inhalt] Quad Transformieren: das Ergebnis in einer bestimmten Situation falsch ist
* [Inhalt] Spline Circle: Das Ergebnis &quot;Richtung spiegeln&quot; ist falsch, wenn keine einheitliche Verteilung verwendet wird
* [Inhalt] Spline Circle: Tangenten sind beim Anpassen der Spiral- und Größenparameter falsch
* [Inhalt] Spline-Flusszuordnung: schwarze Streifen ergeben sich bei Verwendung hoher Spiralleistung in Spline Circle
* [Inhalt] Spline Mapper/UV Mapper: Hintergrundfarbe funktioniert nicht
* [Inhalt] Spline Mapper: Das Basis-Height ist 0, was zu einer Übersteuerung führt
* [Inhalt] Spline Mapper: Spline-Height wird durch einen Eingangsmultiplikator modifiziert, auch wenn dieser Eingang nicht angeschlossen ist
* [Inhalt] Spline Mapper: Splines-Extremitäten, die auf eine Bildkante treffen, werden nicht zugeordnet
* [Inhalt] Spline Mapper: UV-Skalierung Y hat keine Auswirkungen, wenn eine Nicht-Ebene-Form verwendet wird
* [Inhalt] Spline Mapper: Z-Kämpfen beim Rendern überlappender Splines desselben Heights
* [Inhalt] Spline Poly Quadratic: Das Ergebnis &quot;Richtung spiegeln&quot; ist falsch, wenn keine einheitliche Verteilung verwendet wird
* [Inhalt] Spline-Rendering: Gelenke werden nicht konsistent über Spline-Stil-Optionen hinweg behandelt
* [Inhalt] Spline-Rendering: letztes Segment wird nicht gezeichnet
* [Inhalt] Spline-Rendering: Nicht-quadratische Korrektur wird nicht richtig angewendet
* [Inhalt] Die UV Mapper-Farbe wird in der Bibliothek zweimal angezeigt
* [DotNode] Der einrasten Bereich für die Verbindung wird nach dem Deaktivieren des Textskalierungslimits nicht aktualisiert.
* [DotNode] Erstellung über Kontextmenü ist unterbrochen
* [DotNode] Die Position des Eingabeportalnamens wird nach dem Rückgängigmachen/Wiederholen einer Namensänderung nicht angepasst.
* [GraphRender] Zu viele Ungültigkeiten beim Ändern eines Funktions-Grafen
* [Graf] Die Position des Transformations-Widgets wird visuell nicht korrekt aktualisiert
* [Lokalisierung] &quot;Soft Range&quot; und &quot;Hard Range&quot; sind nicht in MDL-Diagrammen lokalisiert.
* [Parameter] Aufeinander folgende Textänderungen werden nicht im Verlaufs-Stapel protokolliert.
* [Parameter] Hitbox zum Verschieben von Graf-Eingabeparametern in der Liste ist unzuverlässig
* [Eigenschaften] Ein einfacher Klick wird als doppelter Klick auf ein Spin-Box-Widget bei großen Projekten betrachtet
* [Publish] Die Reihenfolge der im Paket enthaltenen Ressourcen wird im veröffentlichten Element nicht beibehalten.

### 13.0.0

*(veröffentlicht am 6. Juni 2023)*

<b>Hinzugefügt:</b>

* [Graf] Portalknoten
* [Onboarding] Neuer Startbildschirm
* [Inhalt] Spline-Knoten (kubisch)
* [Inhalt] Spline-Knoten (Poly Quadratic)
* [Inhalt] Spline Circle-Knoten
* Knoten &quot;Punktliste&quot; [Inhalt]
* [Inhalt] Spline Bridge-Knoten (2 Splines)
* [Inhalt] Spline Bridge-Knoten (Liste)
* [Inhalt] Spline-Append-Knoten
* [Inhalt] Spline-Auswahlknoten
* [Inhalt] Knoten &quot;Spline Merge-Liste&quot;
* [Inhalt] 2D-Spline-Transformieren Knoten
* [Inhalt] Spline-Warp-Knoten
* [Inhalt] Spline-Beispiel-Height-Knoten
* [Inhalt] Spline-Beispiel-Thickness
* [Inhalt] Spline-Renderknoten
* Streuung [Inhalt] im Spline-Farbknoten
* [Inhalt] Streuung auf dem Spline-Graustufenknoten
* [Inhalt] Spline Mapper-Farbknoten
* [Inhalt] Spline Mapper Graustufen-Knoten
* [Inhalt] Spline Bridge Mapper-Farbknoten
* [Inhalt] Spline Bridge Mapper Graustufen-Knoten
* [Inhalt] Spline-Flow-Mapper-Knoten
* UV-Zuordnungs-Farbknoten [Inhalt]
* [Inhalt] Knoten &quot;UV Mapper Grayscale&quot;
* [Inhalt] Knoten &quot;Pfade zu Splines&quot;
* [Inhalt] Knoten &quot;Masken zu Pfaden&quot;
* [Content] Paths 2D Transformieren Nodenode
* [Inhalt] Knoten &quot;Pfade Polygon&quot;
* [Inhalt] Knoten &quot;Pfade in Vorschau anzeigen&quot;
* [Inhalt] Knoten &quot;Pfade verformen&quot;
* [Inhalt] Pfade Knoten auswählen
* [Inhalt] Pfade Scheitelpunkt Prozessorknoten
* [Content] Paths Scheitelpunkt Processor Simple node
* [Inhalt] Quad Transformieren auf Pfad-Node
* [Inhalt] Raytraced Ambient occlusion v2
* [Inhalt] Raytraced Bent Normal v2
* [Inhalt] Raytraced Shadows v2
* [Engine] Update auf Version 9
* [Engine] Schleifenknoten in Funktions-Grafen
* [Engine] Hinzufügen des Volltonmodus zum Verlauf
* [Engine] Atomic pow() node im Function Graf
* [Engine] Hinzufügen von Optionen zum Einschließen von Rändern (Klemmen an Kante/Wiederholen) im Knoten Sampler
* [Engine] Nächstliegendes Sampling im Knoten &quot;Verformen und Richtungsverzerrung&quot;
* [Engine] Hinzufügen eines &quot;Punch-Through-Alpha&quot;-Modus zum Scharfzeichnungsfilter für Farbeingaben
* [Engine] FxMap: Halbkugelmorphlet
* [Engine] Atomic Get/Set-Vorgänge in Funktions-Grafen
* [Engine] Funktionen: Verwenden Sie die genaue Funktion von log/log2/exp, 2pow - Vereinheitlichen Sie die Funktionen zwischen Herd und Engine
* [Engine] Hinzufügen eines Parameters &quot;Intensitätsversatz&quot; zum Filter &quot;Richtungsverzerrung&quot;
* [API] Unterstützung der Vorgabenverwaltung für Compositing-Graf
* [Functions] Ändern des Eingabenamens für Funktions-elementare Knoten
* [Lokalisierung] Portugiesisch (Brasilien), Italienisch (Italien) und Spanisch (Spanien) hinzufügen
* [Lokalisierung] Respektregel &quot;Sprache (Land)&quot; in der Liste der Sprachen
* [Vorgaben] Deaktivieren der Bereiche &quot;Vorschau&quot; und &quot;Vorgaben&quot; in den Graf-Eigenschaften bei Verwendung der kontextbezogenen Bearbeitung
* [Substance-Graf] Ende der Unterstützung für Substance-Graf

<b>Fest:</b>

* [3D-Ansicht] Anzeige langer Zeichenfolgen in der Szene-Statistik ist abgeschnitten (nur macOS)
* [API] Das Modul &quot;structure::structure&quot; ist weiterhin in der API-Referenz enthalten.
* [API] Punktknoten in MDL-Diagrammen haben keine Definition und keine Eigenschaften
* [API] Falsches Verhalten beim Festlegen des Parameters für Funktionsknoten
* [Content] 3D Voronoi und 3D Voronoi Fractal Nodes erzeugen eine Kochwarnung
* [Engine] Der Parameter &quot;Offset der Intensitätszuordnung&quot; hat keine Auswirkungen auf Graustufendaten im SSE2-Engine
* [Explorer] Graf-E/A kann gelöscht werden.
* [Graf] Bitmap wird ignoriert, wenn sie in Instanzen verwendet wird
* [Graf] Falsche Punktknotenposition beim Erstellen eines Knotens von einem Knoten
* [Graf] Falscher Fokus im Dialogfeld &quot;Parameter Gelegt&quot; bei Verwendung der Eingabetaste
* [Graf] Falsches Ergebnis beim Histogrammscan mit Bitmap bei der Kontextbearbeitung
* [Lokalisierung] Beheben verschiedener Schnittprobleme
* [Parameters] Absturz beim Löschen eines Eingabeparameters
* [Publish] Graf in Ordnern werden in den Stammordner des veröffentlichten Pakets verschoben
* [Resources] Absturz beim Aktualisieren einer geladenen Ressource auf der Festplatte
* [VisibleIf] Beheben von Regressionen in der Bewertung der bedingten Sichtbarkeit

## Version 12

### 12.4.1

*(Freigegeben: 30. März 2023)*

**Hinzugefügt:**

* [Cooker]&#x200B;[Graf] EXIF-Transformations-Tags in der JPEG-Datei berücksichtigen
* [Sicherheit] Upgrade auf USD 23.02
* [Sicherheit] Entfernen Sie die Unterstützung für den Import von Dateiformaten in Collada (.date)
* [Substance-Modelle] Warnung vor dem Ende der Lebensdauer von Substance-Modellgrafiken in der nächsten Hauptversion

**Fest:**

* [3D-Ansicht]&#x200B;[ASM] Coating-Rauheit-Artefakt bei Verwendung von CoatNormal
* [Inhalt] Parameter &quot;Mit Verlauf gefüllte Zellen&quot; des Alveolus-Knotens ist invertiert
* [Inhalt] Eingabe Anzahl der Multiswitch-Knoten ist nicht fest
* [Inhalt] Kochwarnung im Knoten Scratches Generator Normal
* [Daten] Absturz beim manuellen Laden des Pakets nach Rückgängigmachen des vorherigen Ladens
* [Daten] Absturz beim schnellen Rückgängigmachen mehrerer Graf-Vorgänge bis zum Laden des Pakets

### 12.4.0

*(Freigegeben: 31. Januar 2023)*

**Hinzugefügt:**

* [3D-Ansichten] Hinzufügen aller Optionen im Menü &quot;Anzeige&quot; als Symbolleistenschaltflächen
* [API] Hinzufügen von Aktionen zu Graphansicht-Symbolleisten zulassen
* [API] Erstellen, Bearbeiten und Bewerten eines Substance-Modelldiagramms über die API zulassen
* [Farbmanagement] Verbessern der Qualität Baking geführt 3D-LUTs im ACE
* [Dokumentation] Beispielprojekte für Substance-Compositing-Graf
* [Dokumentation] Beispielprojekt für Funktions-Graf
* [Explorer] Verschieben von Graf und Ressourcen von einem übergeordneten Element zu einem anderen zulassen, ohne Widgets zu schließen oder zu ungültig zu machen
* [Verlaufseditor] Wählen Sie die angeklickte Nadel aus, wenn Sie den Verlaufseditor anzeigen
* [Graf] Option zum Hinzufügen einer Option zum Auswählen aller untergeordneten Knoten im Kontextmenü eines Knotens
* [Graf] Bereinigen Sie das Graf-Tool, um nicht verwendete Graf in allen Knotentypen und Eigenschaften-Grafen zu erkennen und zu entfernen
* [Graf] Transformieren der Bildeingabe in Farb-/Graustufendarstellung
* [Parameter] Sperre für Ganzzahl2-Widgets hinzufügen
* [Parameter] Einfache Formeln können als Parameter eingegeben werden
* [Substance-Modell] Umschalten zwischen Werten und Symbolen für Wertknoten
* Schaltfläche [UI] zum Generieren eines zufälligen Werts, wenn ein zufälliger Seed erforderlich ist
* [UI] Im Szene-Browser ist das fokussierte Element nicht hervorgehoben.
* [UX] Zurücksetzen von Schiebereglerbereichen, wenn ihr Wert zurückgesetzt wird

**Fest:**

* [API] SDProperty.getDefaultValue() gibt fast immer None zurück.
* [3D-Ansicht] Der Eigenschaftswert &quot;DirectX Normal&quot; wird nicht für alle Renderer freigegeben
* [3D-Ansicht] Anzeige der Szene-Statistiken wird gedehnt, wenn der Viewport klein ist
* [3D-Ansicht] Drahtgitter-Anzeigeeigenschaft wird nicht gespeichert.
* [Inhalt] Die Parameter für die radiale Weichzeichnungsfarbe haben keine Auswirkungen auf den Alphakanal
* [Lokalisierung] Zusätzliche Schieberegler und Schaltflächen werden in den OpenGL-Eigenschaften der Umgebung angezeigt.
* [MDL]&#x200B;[Substance-Modell] Absturz beim Löschen gelegt Knoten
* [Voreinstellungen] Die Datei Default\_config wird nie neu erstellt, wenn sie gelöscht wird
* [Substance-Modell] Absturz-Neuanordnungsparameter, der nicht auf Instanzebene angezeigt wird

### 12.3.1

*(Freigegeben: 24. November 2022)*

**Hinzugefügt:**

* [3DView] Optimiertes Rendering für Szenen mit vielen Materialien
* [3DView] Anzeigen der Ausgaben eines Substance-Modells, wenn es aus dem Explorer gezogen wird
* [Lizenz] Bereinigen Sie ältere Systeme für Linux-Benutzer
* [Onboarding] Hintergrundtransparenz aktualisieren
* [Substance-Modelle] Warnung in Graphansicht anzeigen, wenn Eingabe und Ausgabe dieselbe Identifizierung verwenden

**Fest:**

* [3D Assets] &quot;Hilfe > Substance 3D Assets&quot; zielt fälschlicherweise auf Creative Cloud Desktop unter Linux
* [3D-Ansicht] Material werden nicht erstellt, wenn Mesh geladen wird.
* [3D-Ansicht] Liste der Materialien wird geöffnet, wenn das Substance-Modelldiagramm im Viewport abgelegt wird
* [Explorer] Die Auswahl mit der Tastatur kann nicht gelöscht werden, wenn ein Substance-Modelldiagramm enthalten ist
* [Explorer] Absturz beim Öffnen des Kontextmenüs des Material-Elements einer Mesh-Ressource in Mac
* [Graf] Instanzen, deren Eingabebild von Werten abhängen, erzeugen ein falsches Ergebnis in nachfolgenden Knoten.
* [Graf] Falsches Ergebnis bei Verwendung einer Kette von Untergraphen mit aktivierter kontextbezogener Bearbeitung von Graf
* [MDL] Absturz beim Laden eines MDL-Diagramms, das auf einen Compositing-Graf mit veralteten Ausgaben verweist
* [MDL] Textur 2D-Knoten funktioniert nicht mehr.
* [Onboarding] Beschnittene und nicht lokalisierte Texte
* [Onboarding] Fenster werden beim Starten der App durch Öffnen einer Datei nicht korrekt angezeigt
* [Voreinstellungen] Der Bildcache ignoriert den vom Benutzer festgelegten Speicherort für temporäre Dateien
* [Eigenschaften] Änderungen in Vorschau-/Vorgabenfenstern werden im Rückgängig-Stapel zusammengeführt
* [Tastaturbefehl] Tastaturbefehl, der auf veralteten Nodes zugewiesen wurde, verursacht Konflikte und kann nicht bereinigt werden.
* [Substance-Modelle] Absturz beim Schließen eines Pakets nach Ausführung bestimmter Aktionen
* [Substance-Modelle] Instanzknoten und Links aus verlagert Paketen werden nicht korrekt aktualisiert
* [Substance-Modelle] Wenn Sie das Löschen von Untergraphen rückgängig machen, werden Instanzknoten und Links nicht konsistent aktualisiert
* [Substance-Modelle] Der Wert steigt beim transformieren Node plötzlich zu schnell an
* [UI] Die Warnsymbole für die Eigenschaft &quot;Sichtbar, wenn&quot; enthalten keine QuickInfo.
* [UI] Der Bildinformationstext im Viewport der 2D-Ansicht ist zu dunkel
* [Rückgängig] Verschieben eines Positions-Widgets im Vorschaumodus speichert alle Zwischenwerte

### 12.3.0

*(Freigegeben: 6. Oktober 2022)*

**Hinzugefügt:**

* [Allgemein] Onboarding-Bereich zur Aufnahme neuer Benutzer
* [Allgemein] Neues Fenster zur Verbesserung der Auffindbarkeit neuer Funktionen
* [Substance-Modell] Unterstützung von untergeordneten Grafen und Instanzen
* [Substance-Modell] Unterstützung für freigelegte Parameter sichtbar, wenn
* [Substance-Modell] Hinzufügen von Unterstützung für Ausgabeknoten
* [Substance-Modell] Kurvenversatzknoten
* [Substance-Modell] Kurvenwiederherstellungsknoten
* [Substance-Modell] Kurvenglättungsknoten
* [Substance-Modell] Unterteilungsknoten für Kurven
* [Substance-Modell] Graft-Knoten
* [Substance-Modell] Knoten &quot;Szene filtern&quot; aktualisieren
* [Substance-Modell] Nicht-elementare Knoten im Knotenmenü sichtbar machen
* [Substance-Modell] Fügen Sie die Aktion &quot;Verweis öffnen&quot; im Kontextmenü eines Instanzknotens hinzu
* [Substance-Modell] Hinzufügen einer &quot;View in 3DView&quot;-Aktion im Kontextmenü von Knoten, die an 3DView gesendet werden können
* [Substance-Modell] Zeigt automatisch die Eigenschaften eines Knotens an, nachdem er gelegt wurde
* [Substance-Modell] Fenster &quot;Neues Substance-Modelldiagramm&quot; mit Vorlagenliste erstellen
* [UI] Verbessern der Konsistenz von Bildspeicheroptionen in 2D-Ansicht und 3D-Ansicht
* [UI] Benennen Sie &quot;Link > 3D-Mesh&quot; im Kontextmenü des Explorers in &quot;Link > 3D-Szene&quot; um.
* [UI] Layout zurücksetzen wird jetzt auf alle schwebenden Fenster angewendet
* [UI] Verwenden Sie die Beschriftung &quot;Ausgaben in 3D-Ansicht anzeigen&quot; in Kontextmenüs für Graf
* [Library] Unterstützung von nicht atomaren Substance-Modelldiagrammen
* [SBSAR] Beschreibung der Support-Graphausgaben im SBSAR
* [Shader] Stellen Sie den Standardwert für den Tessellation-Faktor für alle Shader auf 1 ein.
* [UI] Leg des Widgets &quot;2 Schaltflächen&quot; für boolesche Parameter
* [Engine] Update auf Version 8.6.4
* [Steam] Optimierter Build für Apple Silicon Chipsatz (Apple M1 / M2)

**Fest:**

* [UI] Beheben von Skalierungsproblemen für Bildschirme mit hoher DPI
* [UI] &#39;$(udim)&#39;-Vorlage fehlt in der Liste im Baking-Fenster
* [UI] Absturz bei der Anzeige des Knotenmenüs am rechten Rand des Bildschirms (nur macOS)
* [UI] Erweiterungsschaltfläche im Menü &quot;3D-Ansicht&quot; ist nicht sichtbar
* [UI] Erweiterungsmenü der Graf-Symbolleiste ist unvollständig
* [UI] Falscher Parameter-Widget-Wert nach Rückgängigmachen der Aktivierung des harten Bereichs
* [3D-Ansicht] Die nicht standardmäßige Shader-Einstellung geht bei Irays von einer Sitzung zu einer anderen verloren
* [Baker] Absturz beim Laden eines Baking führend Fensters mit einer Szene ohne Mesh
* Absturz [Function] beim Kopieren einer Instanz in den referenzierten Graf
* [Funktion] Mögliche Absturz bei der Knotenbearbeitung beheben
* [Globalization] Italic ist nicht immer korrekt auf Japanisch/Koreanisch/Chinesisch deaktiviert
* [Graf] Falsche Fallback-Identifizierung für neue MDL- und Substance-Modelldiagramme
* [Graf] Geerbte Parameter, die von Werten gesteuert werden, werden manchmal falsch berechnet
* [GraphRender] Absturz beim Wechseln von Enginen beim Berechnen von hochauflösendem Graf (nur macOS)

### 12.2.1

*(Freigegeben: 04. August 2022)*

**Fest:**

* [Graf] Falsche Ergebnisse beim Ändern der übergeordneten Größe des Grafen
* [Absturz] Absturz beim Berechnen von Substance Compositing-Graf mit sehr hoher Auflösung
* [Absturz] Absturz, wenn beim Laden des Pakets nicht genügend Arbeitsspeicher zur Verfügung steht
* [Absturz] Absturz bei Verwendung der Klammer in den Anmerkungen des freigelegten Parameters in einem Substance-Modelldiagramm
* [Absturz] Verbessern der Stabilität beim Rendern von Substance-Compositing-Grafen
* [Iray] Update auf Version 2021.1.6

### 12.2.0

*(Freigegeben: 19. Juli 2022)*

**Hinzugefügt:**

* [Apple] Unterstützung für natives Apple-Chip (M1) (nur Creative Cloud-Version)
* [Substance model graph] Knoten-QuickInfos in Graphansicht anzeigen
* [Diagramm des Substance-Modells] Anzeigen der Knoten-QuickInfos in der Bibliothek
* [Substance model graph] Hinzufügen eines Kontextmenüeintrags zu Vorschauknoten
* [Diagramm des Substance-Modells] Benutzer können Tastaturbefehle für die Knotenerstellung erstellen
* [UI] Hinzufügen der Option &quot;Ausgabe in 2D-Ansicht anzeigen&quot; im Kontextmenü des Compositing-Grafen
* [UI] Aufteilen der Einstellung &quot;Automatische Anzeige von Ausgaben&quot; in 2D-Ansicht-/3D-Ansicht-spezifische Einstellungen
* [UI] Hinzufügen eines Dropdown-Pfeils und einer QuickInfo zur Schaltfläche &quot;Ausgabe anzeigen&quot; in der Symbolleiste &quot;2D-Ansicht&quot;
* [UI] Elemente im Bedienfeld &quot;Informationen&quot; des Explorers umformulieren und neu ordnen
* [Farbmanagement] Hinzufügen von &quot;Linear Adobe RGB (1998)&quot; und &quot;Adobe RGB (1998)&quot; Export-Farbräumen für Adobe ACE
* [Farbmanagement] Hinzufügen des &quot;Linear Adobe RGB (1998)&quot;-Arbeitsfarbraums für Adobe ACE
* [Farbmanagement] Unterstützung für OCIO ICC-Displays hinzufügen
* [Farbmanagement] Ausblenden des Adobe RGB-Arbeitsfarbraums in den ACE
* [Farbmanagement] Verbessern der Qualität Baking geführt 3D-LUTs im ACE
* [Farbmanagement] Verwenden Sie das neue GPU-Backend im 3D-Viewer
* [Lokalisierung] Vollständige Aktualisierung der koreanischen Sprache
* [Engine] Update auf Version 8.6.0
* [Graf] Weisen Sie eine Standard-Graf-Identifizierung zu, wenn diese Eigenschaft leer bleibt.
* [Library] Deaktivieren von QuickInfo-Hyperlinks für Nicht-Instanzknoten
* [NewProject] Standardauflösung aktualisieren
* [Vorlagen] CLO-Vorlage hinzufügen
* [API] Leg der defaultParentSize-Eigenschaft für SDSBSCompGraph-Objekte
* [Abhängigkeiten] Aktualisieren Sie Alembic auf Version 1.8.3
* [Abhängigkeiten] Aktualisieren von AXF auf Version 1.9.0
* [Abhängigkeiten] Update Boost auf Version 1.76
* [Abhängigkeiten] Update FBX Version 2020.2.1
* [Abhängigkeiten] Aktualisieren Sie Iray auf Version 2021.1.0
* [Abhängigkeiten] Update OpenColorIO Version 2.1.1
* [Abhängigkeiten] Update OpenEXR auf Version 3.1.5
* [Abhängigkeiten] Update TBB auf Version 2020.3
* [Abhängigkeiten] Update USD auf Version 0.22.3
* [Entfernen] Deaktivieren Sie die Post-Effekte-Funktion (Yebis)
* [Entfernen] Entfernen des Befehls &quot;Rendern auf der Artstation speichern&quot; aus dem Menü &quot;3D-Ansicht&quot;

**Fest:**

* [Substance-Modelle] Beim Aufheben der Belichtung wird der auf freigelegte Parameter eingestellte Hartbereich gespeichert
* [Substance-Modelle] Identifizierung ist auf Konstantknoten nicht benutzerfreundlich
* [Substance-Modelle] Verbessern der Suche basierend auf Knotenkompatibilität
* [UI] Die Reihenfolge des Untermenüs &quot;Neu&quot; ist für Ordnerressourcen falsch
* [UI] Die Standardgröße des Hauptfensters ist sehr klein
* [UI] Symbolleisten sind nicht von der Option &quot;Layout zurücksetzen&quot; betroffen
* [UI] Sichtbarer Transparenz-Raster auf dem Schriftenressourcen-Symbol im Explorer
* [Cooker] In MDL-Diagramm instanziierte Compositing-Grafen werden immer vollständig wiederhergestellt.
* [Graf] Absturz beim Einfügen eines von einem Graf mit leerer Identifizierung kopierten Knotens
* [MDL] Absturz beim Schließen eines bestimmten MDL-Diagramms
* [Leistung] Anwendung reagiert nicht, wenn sehr große Pakete geladen werden
* [Ressourcen] 3D-Szene-Ressource kann in einem bestimmten Fall importiert werden.

### 12.1.1

*(Freigegeben: 7. Juni 2022)*

**Fest:**

* [Content] Die Ressource &quot;bluenoise\_256&quot; hat in einigen Knoten das Attribut &quot;colorspace&quot; definiert.
* [Inhalt] Knoten &quot;Größe abrufen&quot; werden nicht in der Bibliothek angezeigt und die Graustufenversion ist falsch bezeichnet
* [Inhalt] Der Parameter &quot;Random Color Seed&quot; in 2D Voronoi-Knoten hat keine Auswirkungen
* [SBSRender] Exportieren eines Grafen in EXR erzeugt nicht die gleiche bpc wie Designer
* [Substance-Modelle] &quot;Gamma-Typ&quot; sollte nicht in den Eigenschaften des freigelegten Parameters angezeigt werden
* [Substance-Modelle] Absturz bei Verwendung von Klammern in freigelegte Parameter-Anmerkungen

### 12.1.0

*(Freigegeben: 26. April 2022)*

**Hinzugefügt:**

* [Main] Neue Inhalte für Material-Graf
* [Main] Materialien an Stager senden
* [Main] Unterstützung von USD
* [Main] Verbessern der Fehlerberichterstattung in der Benutzeroberfläche
* [Main] Szenen-Management-Knoten für Modelldiagramme
* [Inhalt] Weitere Optionen zu 3D-Perlin-Rauschen hinzufügen (Kachelung, Absolut...)
* [Inhalt] Neuer 3D-Ridge-Rauschen-Fraktalknoten
* [Inhalt] Neuer Versatzknoten für 3D-Textur
* [Inhalt] Neuer Knoten &quot;3D-Textur-Position&quot;
* [Inhalt] Neuer Knoten &quot;3D-Textur rendern&quot;
* [Inhalt] Neuer Knoten &quot;3D-Textur rendern&quot;
* [Inhalt] Neuer Knoten &quot;3D-Textur Vorzeichenbehaftetes Abstandsfeld&quot;
* [Inhalt] Neuer Knoten für automatisches Freistellen
* [Inhalt] Neue Beschleunigungsfunktionen
* [Inhalt] Neue Extend Shape-Knoten
* [Content] Neue Schmutz Maps
* [Inhalt] Neuer Knoten für ungleichmäßige Drehung
* [Inhalt] Neuer Tabellenfilter für summierte Bereiche
* [Inhalt] Neuer Kachel-Zufallsgenerator 2
* [Inhalt] Neuer Triangle Grid-Mustergenerator
* [Inhalt] Neue Version des Knotens &quot;Graustufen quantisieren&quot;
* [Inhalt] Neue Voronoi und Voronoi Fraktal Rauschen (2D/3D)
* Schwellenwert [Inhalt]: Vergleichsmodus &quot;Unterer&quot; und &quot;Unterer und gleicher&quot; hinzufügen
* [Inhalt]&#x200B;[3D-Ansicht] Fügen Sie einen Mesh hinzu, der für die Anzeige von Stoffen in den ausgelieferten Ressourcen geeignet ist.
* [Substance-Modelle] Neuer Knoten &quot;Gruppeninstanzen erweitern&quot;
* [Substance-Modelle] Neuer Fuse-Knoten
* [Substance-Modelle] Neuer Knoten Umbenennen
* [Substance-Modelle] Neuer übergeordneter Knoten
* [Substance-Modelle] Neuer Set Pivot-Knoten
* [Substance-Modelle] Update auf SDK 1.6.0
* [UI] Verbessern des Verhaltens des Knotenmenüs bei Fehlklick
* [UI] Öffnen Sie Untergraph auf derselben Registerkarte, auch wenn sie angeheftet sind
* [UI] Schaltfläche &quot;Nadel entfernen&quot; in der Titelleiste des Bedienfelds &quot;Explorer&quot;
* [UI] Speichern Sie die Option &quot;Nicht mehr anzeigen&quot; auf dem Begrüßungsbildschirm in allen Versionen
* [ThirdParty] Upgrade Qt (und QtForPython) auf 5.15.8
* [Drittanbieter] Upgrade von Python auf 3.9.9
* [Drittanbieter] Upgrade von OpenSSL auf 1.1.1m
* [3D-Ansicht] Zeigt den Raster im Viewport an, wenn der Helfer &quot;Achse&quot; aktiviert ist.
* [Automatisierung] Bereitstellen des Absbaker-Befehlszeilentools mit Designer
* [Farbmanagement] Implementieren eines neuen GPU-Backends für Adobe ACE
* [Cooker] Fügen Sie eine Option hinzu, um ein Paket ohne Zeitstempel zu kochen
* [Graf] Hinzufügen von Abzeichen im FxMap-Graf
* [Library] Neuen Filter für Easings-Funktionen hinzufügen
* [Player] USD
* [Eigenschaften] Hinzufügen eines Warnfehlers für den Parameter &quot;PKG-Ressourcenpfad&quot; eines Bitmap-Knotens, wenn die Ressource nicht gefunden wird
* [Substance Engine] Upgrade auf 8.4.1
* [Yebis] Warnen Sie den Benutzer, dass Yebis-Post-Effekte in der nächsten Version entfernt werden.
* [Dokumentation] Neue Seite &quot;Warnungen und Fehler&quot;
* [Dokumentation] Neue Seite mit Beschreibungen der Vererbung in Substance-Compositing-Grafen
* [Dokumentation] Abschnitt &quot;Iray&quot; aktualisieren
* [Dokumentation] Abschnitt &quot;MDL-Diagramme&quot; aktualisieren

**Fest:**

* [UI] Beschneidungsprobleme in den QuickInfos für Vorlagen im neuen Graf-Fenster
* [UI] Schwer lesbarer weißer Text in Knoten bei Verwendung des Dunkelmodus in macOS
* [UI] Layoutproblem in einigen Dialogfeldern
* [UI] Beim Erstellen eines Substance-Funktions-Grafen im Explorer wird eine Warnmeldung angezeigt, die abgeschnitten ist.
* [UX] Der Farbwähler bewegt sich bei jeder neuen Öffnung nach unten
* [UX] Das Fenster des Verlaufseditors bewegt sich bei jedem Start nach oben
* [UX] Paketeigenschaften werden nicht automatisch für geladene Graf angezeigt
* [Inhalt] Flood Fill Mapper: Falsche Eingabeauswahl in einem bestimmten Fall
* Flood Fill [Inhalt]: Anschnittbereich in Schaltflächen für boolesche Parameter
* [Inhalt] Falscher Bereich für den Parameter &quot;Erster Lichtwinkel&quot; des Knotens &quot;Mehrere Winkel&quot; bis &quot;Normal&quot;
* [Substance-Modelle] Eigenschaften des Knotens zeigen Identifizierung anstelle der Beschriftung an
* [Substance-Modelle]&#x200B;[3D-Ansicht] Aktualisierungsproblem beim erneuten Öffnen eines Projekts
* [Substance-Modelle]&#x200B;[3Dview] Aktualisierungsproblem bei Verwendung der Drahtgitter-Vorschau
* [Parameter] Absturz beim Löschen von Graf-Eingaben in schneller Abfolge in einem bestimmten Fall
* [Parameters] Absturz beim Zurücksetzen eines Instanzparameters beim Bearbeiten der Referenzbeschreibung
* [Bitmap] Die UDIM-Erkennung wird nicht für Bitmapdateien ausgelöst, die im Graf abgelegt wurden
* [Graf] Bitmap-/SVG-Knoten werden nicht ungültig, wenn die Ressource nach dem Laden des Pakets auf der Festplatte geändert wird.
* [GraphRender] Speicherleck, wenn die Substance-Graf-Bewertung abgebrochen wird
* [Localization] Die Zeichenfolge &quot;Alle Maps für diese Ressource erneut erstellen&quot; wird nicht lokalisiert angezeigt.
* [MDL] Freigelegte Parameter initialisiert auf 0, wenn der Eingang mit einem nicht verbundenen Punktknoten verbunden ist
* [Voreinstellungen] QuickInfos werden auch dann angezeigt, wenn sich der Cursor in einem leeren Bereich befindet
* [Eigenschaften] Durch Rückgängigmachen einer Änderung des Farbraumwerts wird der Standardwert in einem bestimmten Fall festgelegt
* [Text] Der Schriftartwechsel kann nicht rückgängig gemacht werden, um eine fehlende Schriftartenressource zu erhalten

## Version 11

### 11.3.3

*(Freigegeben: 1. Februar 2022)*

**Fest:**

* [Substance-Modelle] Bereiche können in einigen Fällen verloren gehen
* [Substance-Modelle]&#x200B;[Exportieren] Die Skalierung variiert je nach Dateityp.
* [Substance-Modelle]&#x200B;[Exportieren] Mesh werden dupliziert.

### 11.3.2

*(Freigegeben: 25. Januar 2022)*

**Hinzugefügt:**

* [Dokumentation] Abschnitt &quot;Iray&quot; aktualisieren

**Fest:**

* [Substance-Modelle] Paket, das Substance-Graf enthält, kann nicht veröffentlicht werden
* [Substance-Modelle] In bestimmten Fällen kann ein Modelldiagramm nicht exportiert werden.
* [Substance-Modelle] Konsistentere Parameterbereiche
* [MDL] Absturz beim Exportieren der MDLE-Datei
* [MDL] Falsche MDL-Datei generiert, wenn ein MDL-Diagramm Punktknoten enthält, die mit Freigelegte Parameter verbunden sind
* [2D-Ansicht] Optimieren der Anzeige von Malwerkzeugen
* [Inhalt] Inkonsistente Einrichtung von Parametern für die Ausgabegröße in den Quell-Grafen der Vorlage
* [Eigenschaften] Beschriftungen von Soft-/Hard-Bereichen sind im Eigenschaftenfenster für die gelegt Knoten der MDL- und Substance-Modelle falsch
* [Vorlagen] Aktualisieren Sie die Standardwerte der Eingaben in der Vorlage &quot;Sampler-Filter&quot;

### 11.3.1

*(Freigegeben: 13. Dezember 2021)*

**Hinzugefügt:**

* [Graf] Hinzufügen einer Warnung beim Löschen eines Grafen, der in einem anderen Graf/Paket verwendet wird

**Fest:**

* [UI] Der Farbeditor ist zu klein, wenn ein bestimmtes UI-Layout verwendet wird
* [UI] Absturz beim Aktualisieren der Liste der zuletzt verwendeten Vorlagen
* [UI] Falsche Markierung in den Voreinstellungen für Tastaturbefehle
* [UI] Die Größe des Hauptfensters ist nach dem Neustart einer Sitzung in einem Fenster zu klein (nur macOS)
* [UI] Maximiertes Dock wird beim Beenden nicht minimiert (nur Windows)
* [UI] Fehlender Platz in der Tooltip [3DView]-Achse des Parameters &quot;Lichter in Ausgabebild&quot; in der 3D-Ansicht ist zu klein, wenn der Begrenzungsrahmen der Szene dünn ist
* [UI] Stilproblem bei einigen Texten in den Projekteinstellungen für die französische Sprache
* [Substance-Modelle] Auf freigelegten Parametern Beschränkt werden nicht sitzungsübergreifend gespeichert
* [Substance-Modelle] Der Shift-Modifizierer ist nach Verwendung des Node-Preview-Tastaturbefehl weiterhin aktiviert
* [Substance-Modelle] Einige gelöschte Knoten verbleiben im exportierten SBSM
* [Substance-Modelle] Zielknoten der Auswertung akkumulieren und werden nicht gelöscht[API] Absturz beim Rendern des Kurvenknotens, welche Eigenschaften über API festgelegt wurden
* [Baker] Widget &quot;Material-Farbe&quot; ist nicht sichtbar und funktioniert nicht wie erwartet
* [Content] PBR-Rendering-Node: Interne Berechnung wird nicht mit der Auflösung des Knotens ausgeführt
* [Funktions-Graf] Meldungen, die die erwarteten Typen anzeigen, sind in einigen Fällen falsch
* [Graf] Eingabe relativ zur Eingabe: geerbte Parameter sind bei verbundenen Instanzen falsch
* [MDL] Substance-Grapheninstanzen werden in MDL-Diagrammen nicht zuverlässig aktualisiert
* [Publish] Fehler beim Veröffentlichen von Graf, der zirkuläre Abhängigkeiten enthält.
* [Tastaturbefehle] Umschalt+Leertaste sollte kein zuweisbarer Tastaturknoten-Tastaturbefehl sein.
* [Vorlagen] Das Ausgabeformat benutzerdefinierter Vorlagen wird ignoriert.

### 11.3.0

*(Freigegeben: 24. November 2021)*

**Hinzugefügt:**

* [Substance-Modelle] Hinzufügen von QuickInfos für Knotenparameter
* [Substance-Modelle] Anzeigen des Ergebnisses eines Zwischenknotens im Overlay im 3D-Viewport zulassen
* [Substance-Modelle] Verbessern der Anzeige von Basis
* [Substance-Modelle] Behalten Sie die Hierarchie der Objekte beim Exportieren eines Substance Model-Diagramms nach .fbx bei
* [Substance-Modelle] Unterstützung mehrerer Materialien beim FBX/OBJ-Export aus dem Substance Model-Diagramm
* [Substance-Modelle]&#x200B;[Content] Partikel Node
* [Substance-Modelle]&#x200B;[Inhalt] Generativer Transformieren Knoten
* [Substance-Modelle]&#x200B;[Inhalt] Organic Pattern node
* [Substance-Modelle]&#x200B;[Inhalt] Partikeln vom Instanzknoten
* [Substance-Modelle]&#x200B;[Inhalt] Partikel Pruning-Knoten
* [Substance-Modelle]&#x200B;[Inhalt] Drehknoten
* [Substance-Modelle]&#x200B;[Inhalt] Shell-Knoten
* [Substance-Modelle]&#x200B;[Content] Projektion Node
* [Substance-Modelle]&#x200B;[Inhalt] Knoten &quot;Kurven zuschneiden&quot;
* [Substance-Modelle]&#x200B;[Inhalt] Kurve aktualisieren Sampler-Knoten
* [Substance-Modelle]&#x200B;[Inhalt] Mesh Sampler-Knoten aktualisieren
* [Substance-Modelle]&#x200B;[Inhalt] Knoten &quot;Jitter aktualisieren&quot;
* Schaltfläche [UX] zum Maximieren der aktuellen Ansicht
* [UX] Fenster &quot;Neuer Graf&quot; aktualisieren
* [UX] Option &quot;Player herunterladen&quot; im Menü &quot;Extras&quot; hinzufügen und mit &quot;Player suchen&quot; aggregieren
* [UX] Hinzufügen des Eintrags &quot;Alle schließen&quot; zum Dateimenü
* [UX] Konsistente Groß- und Kleinschreibung im gesamten Hauptmenü anwenden
* [UX] Automatische Anzeige der Eigenschaften von duplizierten Graf-Elementen
* [UX] Hinzufügen von Schaltflächen in der Kommentarsymbolleiste, um die konstante Bildschirmgröße für Rahmen/Grafen/Nadeln zu deaktivieren
* [UX] Schaltflächen zum Kopieren von Versionsinformationen in die Zwischenablage im Dialogfeld &quot;Info&quot;
* [Materials] Eingaben relativ zu Eingängen
* [Inhalt] Option &quot;Kachelung&quot; auf 3D-Perlin-Rauschen hinzufügen
* [Inhalt] Neuer Prozessknoten für Diffusionen
* [Inhalt] Neue PBR-Rendering-Knotenversion
* [Interoperabilität] Empfangen von SBS und SBSAR von Sampler
* [Interoperabilität] SBSM an Stager senden
* [3D-Ansicht] Fügen Sie eine Option hinzu, um Rückseiten-Ausblendung zu deaktivieren.
* [3D-Ansicht] Fügen Sie eine Option hinzu, um den Tangente-Speicherplatz des Scheitelpunkts anzuzeigen
* [Explorer] Markieren Sie Graf im Explorer, wenn Sie auf den Hintergrund der Graphansicht doppelklicken
* [Explorer] Entfernen Sie die Option &quot;Durchsuchen&quot; in Kontextmenüs.
* [Baker] Veraltete Baker ausblenden
* [Farbmanagement] Unterstützung für OCIO v2-Konfigurationsdateiregeln hinzufügen
* [Library] Umbenennen von Kategorien nach Grafen
* [Voreinstellungen] Automatische Deaktivierung der CPU in den Voreinstellungen für die Iray-Hardware, wenn unterstützte CUDA-GPU erkannt wird

**Fest:**

* [Substance-Modelle] Absturz auf Mac bei Verwendung der Option &quot;as sudb&quot; auf .fbx
* [Substance-Modelle] Absturz beim Exportieren nach SBSM in einem bestimmten Fall
* [Substance-Modelle] Exportfehler beim Exportieren von freigelegten Parametern, die nie erstellt wurden
* [Substance-Modelle] Zufälliger Absturz beim Öffnen eines Grafen, der sich auf mehrere .fbx-Dateien bezieht
* [Substance-Modelle] Bereiche werden in den Widgets der freigelegte Parameter nicht dynamisch angewendet
* [Substance-Modelle] Option &quot;Mesh neu laden&quot; funktioniert nicht für Ressourcen, die im Graf &quot;Substance-Modelle&quot; verwendet werden
* [Substance-Modelle] Szenen werden in einem bestimmten Fall nicht in einer verfügbaren 3D-Ansicht angezeigt
* [UI] Der Bereich &quot;Deaktivieren&quot; ist in den Material-Optionen zu groß
* [UI] Stilproblem im Dialogfeld &quot;Paketdatei nicht gespeichert&quot;
* [UI] Die Tabulatortaste muss zweimal gedrückt werden, um zwischen Werten zu navigieren
* [UI] Das Zoomen mit der Maus und Ziehen wird zwischen 3D-Ansicht und anderen Viewporten umgekehrt
* [UI] Das Laden eines bereits geöffneten SBS mithilfe der Liste &quot;Zuletzt verwendete Dateien&quot; löst fälschlicherweise die Aufforderung &quot;Paket nicht gefunden&quot; aus.
* [UI]&#x200B;[macOS] Falsches Standard-UI-Layout nach dem Starten der Anwendung
* [UI] Pakete können nicht im Stammverzeichnis eines Laufwerks gespeichert werden (nur Windows)
* [Graf] Die Option &quot;Automatisch in 2D-Ansicht anzeigen&quot; ist in einem bestimmten Fall inkonsistent
* [Graf] Option &quot;Open Reference&quot; ist für SBSAR-Instanzknoten verfügbar
* [Graf] Eigenschaften der Nadel werden nur angezeigt, wenn ein Element erstellt wird.
* [Graf] Regeln für Nadeln-Zeichenfolgen werden inkonsistent erzwungen
* [Graf] Absturz beim Speichern eines leeren Grafen
* [3D-Ansicht] Anisotropy angle ist im ASM-Shader invertiert
* [3D-Ansicht] ASM-Shader: Linearisierungsprobleme mit SSS-bezogenen Karten
* [3D-Ansicht] Fehlerhaftes OpenGL-Rendering nach dem Schließen zusätzlicher 3D-Ansichten in einem bestimmten Fall
* [3D-Ansicht] Die vordefinierten Kameras sind in der 3D-Ansicht mit einigen .fbx-Dateien nicht korrekt.
* [MDL] &quot;Knoten hinzufügen&quot; aus dem Kontextmenü funktioniert nicht für MDL-Diagramm
* [MDL] Fehler: Die Verbindung des Knotens schlägt fehl, wenn float2.x-Komponenten und Ähnliches verwendet werden (SD 11.1.2)
* [MDL] Absturz beim Öffnen der Datei specific.sbs
* [MDL] Szene-Einheiten pro Meter im Iray, die beim Start der Rendersitzung nicht festgelegt wurden
* [MDL] Einfrieren beim Anpassen eines Meldungsknotens im MDL-Diagramm
* [MDL] Reihenfolge der Parameter im exportierten MDL-Code
* [Explorer] Leerer Ressourcenordner wird erstellt, nachdem die Ressourcenerstellung abgebrochen wurde.
* [Explorer] Nur das erste Element eines Pakets kann an das Ende der Liste verschoben werden.
* [Inhalt] RT Bent Normal und RT AO lösen die Berechnung von Knoten in verschachtelten Graf aus
* [Eingabeknoten] Bitmap in Eingabeknoten wird bei einer UDIM-Änderung nicht aktualisiert
* [Iray] Es wird viel Zeit in Anspruch genommen, wenn versucht wird, eine Substance-Modelle-Szene mit vielen Instanzen anzuzeigen.
* [Voreinstellungen] Leere Zeile beim Abbrechen des Hinzufügens einer Projektdatei
* [Python-Editor] Die Option &quot;Schließen&quot; bleibt nach dem Schließen des letzten Skripts aktiviert und enthält weiterhin seinen Namen æ

### 11.2.2

*(Freigegeben: 28. September 2021)*

**Hinzugefügt:**

* [Eigenschaften] Hinzufügen neuer Graf-Typen für Aufkleber, Atlanten, Umgebungslichter und leichte Texturen

**Fest:**

* [UI] Falsches Schnittstellenlayout nach dem Starten der Anwendung
* [Stabilität] Beheben Sie Absturz, wenn Sie den Energiesparmodus unter Windows beenden und Bildschirme anschließen/trennen.
* [3D-Ansicht] Das Erstellen einer Datenressource aus der Substance Model Graph-Szene hat keine Auswirkungen auf die 3D-Szene
* [Überblendung] Enumerationswerte fehlen, wenn der Füllmethode gelegt wird
* [Exportieren] Der Szene-Export von Substance-Modellen führt zu duplizierter Geometrie
* [MDL] Absturz beim Öffnen einer bestimmten SBS
* [Mesh] Absturz beim Verknüpfen von bestimmtem Mesh mit fehlerhafter Geometrie
* [Substance-Modelle] Der Export schlägt fehl, wenn der Standardwert des freigelegten Parameters außerhalb des Soft-Range liegt

### 11.2.1

*(Freigegeben: 27. Juli 2021)*

**Hinzugefügt:**

* [Substance-Modell] Update auf Version 1.0.3
* [Substance-Modell] Vervollständigen und verbessern Sie die Dokumentation der Substance-Modelldiagramme
* [Substance-Modell] Protokolle in der Konsole anzeigen
* [Substance-Modell]&#x200B;[ScatterOnCurves] Ändern des Standardwerts für Abstand
* [Substance-Modell]&#x200B;[ScatterOnCurves] Entfernen des nicht benötigten Parameters &quot;HalfSpaceOddEven&quot;
* [Substance-Modell]&#x200B;[Transformieren] Aktualisieren des Soft-Range der Euler-Drehung
* [Publish] Einstellungen im Publish-Fenster speichern
* [Publish] Warnen Sie den Benutzer, wenn mindestens eine Abhängigkeit nicht gespeicherte Änderungen enthält
* [Publish] Feld &quot;Dateipfad&quot; initialisieren
* [Publish] Visuelles Feedback während der Veröffentlichung hinzufügen
* [Interoperabilität] Hinzufügen des Befehls &quot;An Player senden&quot; zum Menü &quot;Senden an&quot;
* [Interoperabilität] Vereinfachen Sie den Arbeitsablauf zum Senden/erneuten Senden an Sampler und Painter
* [API] Fügen Sie SDApplication.getVersion() hinzu, damit die Version der Hostanwendung abgerufen werden kann.
* [Explorer] Hinzufügen einer &quot;Öffnen&quot;-Aktion zu den Diagrammelementen des Substance-Modells
* [Graf] Deaktivieren Sie die Aktionen &quot;In 3D-Ansicht anzeigen&quot; für Phantom-Instanzknoten

**Fest:**

* [Substance-Modell] Absturz beim Löschen einer Sequenz
* [Substance-Modell] In einigen Fällen werden die Grundlagen nicht korrekt gezeichnet
* [Substance-Modell] Fehler beim Exportieren bestimmter Projekte
* [Substance-Modell] Material-Zuweisung beim Öffnen eines Projekts mit aktiviertem Iray
* [Substance-Modell] Der minimale Bereich funktioniert unter bestimmten Umständen nicht richtig
* [Substance-Modell]&#x200B;[Primitiv] Die erste Stufe der Unterteilung in der Icosphäre funktioniert nicht
* [Substance-Modell]&#x200B;[RandomFloat] Korrigieren Sie den Fall, dass Min >= Max.
* [3D-Ansicht] Absturz beim Ziehen und Ablegen von Karten
* [3D-Ansicht] Gelegt Zeichenfolgen in MDL-Materialien verwenden das Farbraum-Widget
* [3D-Ansicht]&#x200B;[Baker] Übergeordnete Objekte werden nicht korrekt behandelt.
* [3D-Ansicht] Warnmeldung zum Verwendungsnamen &quot;heightScale&quot; für ältere .glslfx-Dateien
* [Inhalt] Kochwarnungen im Knoten &quot;Höhenextrusion&quot;
* [Inhalt] RT-Strahlungsknoten wird nicht in der Bibliothek angezeigt
* [Inhalt] RT-Schatten: Warnmeldungen zum Kochen in der Konsole
* [Graf] Absturz beim Öffnen einer Datei mit einigen deaktivierten Knoten
* [Graf] Der Punktknoten funktioniert im MDL-Diagramm nicht ordnungsgemäß, wenn ein Link ausgewählt wird
* [Graf] Die Graphansicht wird nach dem erneuten Laden eines Pakets nicht automatisch erneut geöffnet
* [Interoperabilität] Fehlerdialogfeld bei Auswahl von &quot;Herunterladen...&quot; beim Senden an den Player
* [Interoperabilität] Das erneute Löschen aller Ausgaben führt zu API-Fehlern.
* [Interoperabilität] Das erneute Schließen unmittelbar nach dem Schließen der Zielanwendung führt zu API-Fehlern
* [Explorer] [Graf] Nach dem erneuten Laden eines Pakets ist der erste geöffnete Graf nicht der erste Graf des Pakets.
* [Explorer] Neue Graf in einem Paket werden je nach Typ nicht auf die gleiche Weise platziert.
* [Explorer] Ein Substance-Modelldiagramm oder eine Szene-Ressource kann nicht geöffnet werden, nachdem sie in den Explorer verschoben wurde
* [Explorer] Absturz/Einfrieren beim Verschieben eines Substance-Modelldiagramms in die Pakethierarchie
* [Library] SBSAR-Dateien verbleiben am Speicherort für temporäre Dateien.
* [Library] XML-Dateien verbleiben im Speicherort für temporäre Dateien.
* [Player] Material hat keine Auswirkungen auf die 3D-Ansicht, wenn die Sprache auf Japanisch festgelegt ist
* [Player] Substance Player-Download-Link ist veraltet
* [Farb-Widget] Das Farbeditor-Fenster wird an den oberen Rand des Bildschirms verschoben.
* [Iray] Behebung des Ladens des Iray-Moduls unter Windows, wenn das App-Verzeichnis Nicht-ASCII-Zeichen enthält
* [Voreinstellungen] Das MDL-Bedienfeld wird im Projekt zweimal angezeigt
* [API] FxMap-Knoten unterstützen getPropertyGraph() nicht.

### 11.2.0

*(Freigegeben: 23. Juni 2021)*

**Hinzugefügt:**

* [Branding] Substance Designer wird zu Adobe Substance 3D Designer
* [Substance Models] Neue Substance-Modellgrafiken zur Erstellung prozeduraler 3D-
* [Inhalt] Neue HDR hinzufügen. Umgebungs-Map
* [Inhalt] Neuer Knoten Gebogenes Normal
* [Inhalt] Neuer RT-Ambient occlusion-Knoten
* [Inhalt] Neuer RT-Kaustikknoten
* [Inhalt] Neuer RT-Kaustikknoten
* [Inhalt] Neuer RT-Bestrahlungsknoten
* [Inhalt] Neuer Knoten &quot;RT Shadows&quot;
* [Interoperabilität] Element an Painter senden startet Painter und fügt das Element der Bibliothek hinzu oder aktualisiert es (Adobe Substance 3D erforderlich).
* [Interoperabilität] Element an Sampler senden startet Sampler und fügt das Element der Bibliothek hinzu oder aktualisiert es (Adobe Substance 3D erforderlich).
* [Interoperabilität] Durchsuchen Sie Ihr Asset in Adobe Bridge und starten Sie Bridge am Speicherort des Assets (erfordert ein Adobe Substance 3D-Abo).
* [ASM] Unterstützung des neuen Adobe Standard Materials (ASM) in Substance-Grafen und MDL-Diagramm
* [ASM] ASM-Vorlagen hinzufügen
* [ASM] OpenGL-Shader für ASM hinzufügen
* [ASM] ASM-Shader als Standard-Shader festlegen
* [Allgemein] Aggregieren aller temporären Dateien in das vom Benutzer festgelegte temporäre Verzeichnis
* [Allgemein] Neuer Befehl &quot;Kopie speichern unter&quot;
* [Allgemein] Menü &quot;Datei aktualisieren&quot;
* [Allgemein] Menü &quot;Hilfe aktualisieren&quot;
* [Publish] Neues Veröffentlichungsfenster
* [Publish] Fügen Sie in den Einstellungen die Option hinzu, um die SBS beim Veröffentlichen einer Sbsar-Datei nicht zu speichern
* [Eigenschaften] Hinzufügen eines Felds vom Typ &quot;Graf&quot; zu den Eigenschaften &quot;Graf&quot;
* [Eigenschaften] Ordnen Sie die Eigenschaften von Grafen relevanter an
* [Branding] Fenster &quot;Neues Info&quot;
* [Branding] Anwendungsstil aktualisieren
* [GLSLFX] Label zu Techniken hinzufügen
* [GLSLFX] Möglichkeit hinzufügen, die Kennzeichnung eines GLSLFX Shader festzulegen.
* [Metadaten] Hinzufügen von Metadaten zu den Paketressourcen
* [Metadaten] Metadaten-Edition für Graf, Eingaben, Ausgaben und Ressourcen zulassen
* [Lokalisierung] Neue Übersetzungen in Deutsch, Französisch und vereinfachtem Chinesisch
* [UX] Zoom in der 3D-Ansicht bei Ziehen mit der Maus umkehren
* [AXF] Update auf Version 1.8.0
* [Protokolle] Hinzufügen installierter Plug-ins zu den Protokollen
* [VFX] ACE 1.2 OpenColorIO Konfiguration hinzufügen
* [Python-API] Hinzufügen einer Methode zum Abfragen des in den Einstellungen angegebenen TMP-Verzeichnisses
* [Python-API] Hinzufügen einer isModified-Methode zu SDPackage, um zu überprüfen, ob ein Paket gespeichert ist
* [Python-API] Hinzufügen einiger Farbkonvertierungsmethoden zu SDColorManagementEngine
* [Python API] Löschen von Kommentarobjekten (Grafen, Nadeln, Rahmen, ...)
* [Python API] Gelegt Physische Größe-Eigenschaft für Grapheninstanz-Knoten
* [Python-API] Gelegt Speichern einer Kopie als
* [Python-API] SDPackageMgr.savePackage-Methode reparieren
* [Python-API] Liste der ausgewählten Graf-Objekte abrufen
* [Python-API] Einführung neuer Methodennamen für die Arbeit mit der Auswahl von Grafen
* [Python-API] Plug-ins können dem zuerst erstellten Bedienfeld &quot;Explorer&quot; keine Aktionen hinzufügen

**Fest:**

* [Parameter] Negative Werte bei Dropdown-Parametern von Ganzzahl1 führen zu inkongruentem Verhalten in der Instanz.
* [Parameter] Problem beim Erhöhen eines Werts auf einem Winkel-Widget
* [Graf] Zeitprobleme bei der Anzeige der Ausgabe in der 2D- oder 3D-Ansicht.
* [Internationalisierung] Einige bestimmte Zeichen werden in Identifizierungen in Leerzeichen konvertiert.
* [Voreinstellungen] Die Dateibezeichnung &quot;Benutzerprojekt&quot; wird nicht aus dem Japanischen Kamera bewogen
* [Python-API] RecursionError beim Ausführen der SDUIMgr.getCurrentGraphSelectedNodes()-Methode
* [Python-API] SDApplication.getPath(SDApplicationPath.InstallationDir) gibt nichts zurück.
* [Python-API] SDSBSARExporter sendet keine Benachrichtigungen zum Speichern von Dateien

### 11.1.2 (2021.1.2)

*(Freigegeben: 17. März 2021)*

**Fest:**

* [Bibliothek] Miniaturansichten werden nicht konsistent aktualisiert
* [Content] Die Eigenschaft &quot;Pixelverhältnis&quot; der Graf &quot;Vektormorph&quot; ist auf &quot;Gedehnt (absolut)&quot; festgelegt.
* [Inhalt] Bitmaps, die in Malwerkzeugen verwendet werden, werden im Knotenmenü angezeigt
* [Inhalt] NaN-Ausgabe für flache Farbeingabe im Knoten &quot;Auto-Tonwertkorrektur&quot; mit Gleitkomma-Präzision
* [Engine]&#x200B;[SSE2] &#39;Mitten in Eingabebild&#39;-Wert, der nicht 0,5 ist, führt zur Ausgabe von 1,0
* [Miniaturansicht] Eingabe-Map werden auf 256 herunterskaliert
* [UI] Elementare Knoten-QuickInfos haben falschen Zeilenumbruch

### 11.1.1 (2021.1.1)

*(Freigegeben: 10. Februar 2021)*

**Fest:**

* [3D-Ansicht] Renderproblem bei der Verwendung von SBS, die auf Normalen-Map hohe Frequenzen aufweisen
* [3D-Ansicht] Bilder werden nicht angewendet, wenn die Ausgabeeigenschaft &quot;Component&quot; nicht auf RGBA oder RGB festgelegt ist
* [3D-Ansicht] Szenen werden in bestimmten Situationen nicht korrekt geladen
* [UI] Eingabefeld &quot;Textur-Datei&quot; im Pinsel-Editor wird vertikal skaliert
* [UI] Nadel- und Dock-Schaltflächen verschwinden von der Registerkarte, wenn die aktive Registerkarte geschlossen wird
* [Baker] Falsches Ergebnis, wenn der globale Bbox-Wert für hohe Poly-Mesh den Ursprung der Szene nicht enthält
* [Farbmanagement] Die Eigenschaft &quot;sRGB Grundfarbe Textur Material&quot; wird im Status der benutzerdefinierten Szene nicht überschrieben.
* [Console] Die Protokollmeldung &quot;Verfügbare GPUs&quot; listet die GPUs nicht auf und wird nach dem Zufallsprinzip angezeigt
* [Console] Falsche Zeichenfolge bei Verwendung des Batch-Exports protokolliert
* [Inhalt] Der Parameter &quot;Normales Eingabeformat&quot; des Atlas Splitters wirkt sich auf den roten Kanal anstelle des grünen aus
* [Cooker] Absturz- oder NaN-Ausgabe bei Verwendung von \*.surface-Bitmaps in SBSAR
* [Engine] Die Ausgabewerte der Verlaufsumsetzung außerhalb des Bereichs werden in einer Schleife auf 0 umgeschaltet, wenn das Ausgabeformat einen Bereich von 0 bis 1 aufweist
* [Parameter] Min-/Max-/Standard-Schieberegler passen sich im Leg-Parameterfenster nicht automatisch an
* [SBSAR] Absturz beim Importieren einiger SBSAR
* [SVG] Absturz beim Abbrechen des Ressourcenimports

### 11.1.0 (2021.1.0)

*(Freigegeben: 28. Januar 2021)*

**Hinzugefügt:**

* [Volltonfarben] Unterstützung von Pantone-Farben in Designer
* [Graf] Deaktivieren von Knoten
* [3D-Ansicht] Exportieren von tessellierten Meshs aus dem Viewport
* [Internationalisierung] Japanische Version aktualisieren
* [3D-Ansicht] Optimieren Sie die Speicherauslastung, wenn kein Iray verwendet wird
* [Python-API] Fügen Sie die Methode SDResource.delete() hinzu, um eine SDResource zu löschen.
* [Python-API] Unterstützung für Volltonfarben zur Python-API hinzufügen
* [Python-API] Neuer Rückruf, der ausgelöst wird, wenn ein Paket geschlossen wird
* [2D-Ansicht] Konvertieren der Pinseldatenbank aus SQLite in das Json-Format
* [2D-Ansicht] Verbessern der Renderleistung und -zuverlässigkeit (CPU-Berechnung)
* [Library] Option &quot;Muster ausschließen&quot; in den Projekteinstellungen hinzufügen
* [Library] Benennen Sie &quot;Muster ausschließen&quot; in &quot;Dateierweiterungen ausschließen&quot; in den Projekteinstellungen um.
* [UX] &quot;?&quot; entfernen in Fenstertitelleisten auf Windows
* [UX] Bewegen Sie den Tastaturbefehl von Strg+E zu &quot;Referenz öffnen&quot;, wenn die kontextbezogene Bearbeitung deaktiviert ist.
* [Baker] Vorschaucache löschen, wenn ein Baker in der Baking-Liste gelöscht wird
* [Leistung] Verbessern des Image-Cache-Budgets für Hardware mit GPU mit gemeinsam genutztem Speicher
* [Voreinstellungen] Anpassen des Werts &quot;GPU-Cache-Grenze&quot; an den verfügbaren Speicherpool
* [Eigenschaften] Physische Größe-Attribut auf Knoteninstanz anzeigen
* [Scripting] Externes Skripterstellungssystem als veraltet markieren
* [Freigeben] Entfernen der Funktionen &quot;Auf Substance share exportieren&quot;

**Fest:**

* [Content] Inkonsistente E/A-Reihenfolge auf Material-Nodes
* [Inhalt] Primäre Eingabe auf Warp-Knoten ist inkonsistent
* [Inhalt] Beheben Sie Cooker-Warnungen vom Knoten &quot;Radial-Weichzeichner&quot;.
* [Exportieren] Batch-Export mit CPU-Engine verwendet VRAM zur Bestimmung des Speicherbudgets
* [Exportieren] Exportieren in einen Pfad, der nicht vorhanden ist, erstellt die Ordner
* [Export] Das Arbeitsspeicherbudget ist zu niedrig, wenn Batch-Export verwendet wird
* [2D-Ansicht] Artefakte / Streifenbildung beim Kopieren von HDR in die Zwischenablage
* [2D-Ansicht] Exportieren von Bildern aus Ressourcen exportiert immer 8 Bit
* [3D-Ansicht] Iray: Ändern des Normalwerts mit dem Editor gibt ein seltsames Ergebnis
* [3D-Ansicht] Iray: Das Deaktivieren des normalen Kanals führt nicht zum richtigen Ergebnis
* [Library] Filterungen per URL funktionieren nicht richtig
* [Library] Ressourcen, die einem aus der Bibliothek ausgeschlossenen Muster entsprechen, können nicht manuell importiert werden.
* [Baker] Das Umbenennen eines Bakers hat keine Auswirkungen auf seinen Eintrag in der Datenvorschauliste
* [Explorer] Verlust der Synchronisierung zwischen Explorer- und Graf-Daten
* [Funktion Graf] Absturz beim Festlegen von Funktionsknoten mit nicht übereinstimmendem Ausgabetyp als Ausgabe
* [MDL] SBS Instanzknoten haben keine Vorschau, geben 0 aus und lösen keine Graf-Berechnung aus.
* [Python API] Die Eigenschaft &quot;editor&quot; des Eingabeparameters kann nicht geändert werden.
* [Python] Das Zurücksetzen des Layouts setzt von Python erstellte Docks nicht korrekt zurück
* [Ressourcen] 32-Bit-PSD-Dokument kann nicht verknüpft/importiert werden.

## Version 10

### 10.2.2 (2020.2.2)

*(Freigegeben: 17. Dezember 2020)*

**Hinzugefügt:**

* [3D-Ansicht] Wiederherstellen der in einer Szene-Ressource gespeicherten Kamera-Position
* [Graf] Entfernen Sie &quot;Eingabeknoten&quot; im Kontextmenü für FXMap und Wertprozessor

**Fest:**

* [Content] Inkonsistente E/A-Reihenfolge auf Material-Nodes
* [Inhalt] PBR-Rendering: fehlerhafte IBL-Probenahme für den Specular-Beitrag
* [Inhalt] PBR-Rendering: Einige Pixel sind immer transparent.
* [Inhalt] PBR-Rendering: UV-Ausgabe ist für die Zylinderform nicht korrekt
* [Inhalt] Der Parameter &quot;Musterspezifisch&quot; des Splatter Circular hat keine Auswirkungen
* [MDL] Absturz beim Erstellen und Verbinden eines Knotens
* [MDL] Absturz beim Duplizieren eines color[]-Array-Konstruktors mit angeschlossenem gelegt Werteingang
* [MDL] Absturz beim erneuten Verbinden einer ungültigen Verbindung
* [MDL] Exportierte MDLs haben duplizierte Parameter
* [MDL] Freigelegte Parameter werden nicht in eine MDL-Datei exportiert.
* [Parameter] Ein Knotenparameter kann im SBS in einem bestimmten Fall zweimal definiert werden.
* Absturz [Parameters] beim Abrufen des Ausgabetyps des Function-Grafen eines Parameters
* [Parameter] Absturz bei Auswahl der Option &quot;gelegt Parametereingabe bearbeiten&quot;, wenn keine übereinstimmende Eingabe vorhanden ist
* [3D-Ansicht] Die Verwendung von &quot;Umgebung&quot; wird vom OpenGL-Renderer nicht korrekt berücksichtigt
* [3D-Ansicht] IOR ist 0 und muss in einem bestimmten Fall zurückgesetzt werden
* [3D-Ansicht] UVs von Plane/Plane Hi-res sind versetzt
* [Bitmap] Absturz beim Abbrechen des Ressourcenimports
* [Bitmap] Absturz beim Erstellen eines neuen Bitmap-Knotens mit einem nicht unterstützten Dateityp
* [Abhängigkeiten] Absturz beim Rückgängigmachen von &quot;Verlagre&quot; zum Lösen einer Phantom-Instanz
* [Function Graf] Absturz beim Öffnen von Function Graf für einen Parameter
* [Verlaufseditor] Verschieben von Reglern und Tasten protokolliert zu viele Aktionen im Verlaufs-Stapel
* [Lizenz] Absturz beim Analysieren einer ungültigen license.key-Datei
* [SBSAR] SBSAR-Instanzknoten können nicht aus der Bibliothek erstellt werden, wenn sich gelegt Graf in Ordnern befinden.

### 10.2.1 (2020.2.1)

*(Freigegeben: 04. November 2020)*

**Fest:**

* [Allgemein] Absturz beim Verlassen des Windows-Ruhemodus
* [Allgemein] Absturz beim Rückgängigmachen nach dem Laden einer 3D-Szene-Ressource
* [Engine] Artefaktlinien werden in der Ausgabe des Knotens &quot;Entfernung&quot; in Direct3D angezeigt
* [Engine] Absturz bei der Auswahl des Verlaufs-Map-Knotens in einem aktualisierten Graf
* [Engine] Keine Warnung, wenn im Kompatibilitätsmodus von Engine v7 ein anderer Standardwert als 0 eingegeben wird
* [3D-Ansicht] Bei &quot;Alle entfernen&quot; bleiben Mesh mit vordefinierten Materialien ohne angewendetes Material zurück.
* [3D-Ansicht] &quot;Szene zurücksetzen&quot; entfernt alle Texturen aus dem Mesh in Iray
* [3D-Ansicht] OpenGL: Das Ändern des Standardwerts eines Samplers in einer .glslfx-Datei wird in der Benutzeroberfläche nicht korrekt dargestellt
* [3D-Ansicht] Rote und schwarze Pixel am rechten Rand von OpenGL-gerenderten Bildern
* [Abhängigkeiten] Fehlende Abhängigkeiten vom Typ &quot;Andere&quot; können nicht verlagert werden.
* [Abhängigkeiten] Absturz beim Beenden, wenn die Abhängigkeitsanzeige geöffnet ist
* [Graf] Absturz beim Duplizieren eines Phantom-Instanzknotens
* [Graf] Kontextabhängige Bearbeitung ist über Tastenanschlag verfügbar, wenn sie in den Voreinstellungen deaktiviert ist
* [UI] Das Warnfenster &quot;Player suchen&quot; hat einen falschen Titel.
* [UI] Der Aktivierungsassistent hat ein falsches Verhalten.
* [Explorer] Paketdateien können unter Windows immer bearbeitet werden
* [MDL] Absturz beim Laden von Graf aus einer Vorversion mit jetzt ungültigen Verbindungen
* [Eigenschaften] Standardfarbe für Eingabeknoten wird beim Rückgängigmachen nicht aktualisiert
* [SBSRender] ICC-Profile von injizierten Bitmaps werden nicht verwendet.

### 10.2.0 (2020.2.0)

*(Freigegeben: 12. Oktober 2020)*

**Hinzugefügt:**

* [Inhalt] Knoten &quot;Querschnitt&quot; hinzufügen
* [Inhalt] Hinzufügen der Funktion &quot;Cross product vec2&quot; zu functions.sbs
* [Inhalt] Hinzufügen des Werteknotens &quot;Größe abrufen&quot;
* [Inhalt] Hinzufügen der Funktion &quot;Orthogonal vec2&quot; zu functions.sbs
* [Content] Hinzufügen von Durchschnittfunktionen zu functions.sbs
* [Inhalt] Filter &quot;Schwellenwert hinzufügen&quot;
* [Inhalt] Farbabgleich: Hinzufügen einer Maskeneingabe, um anzugeben, wo der Filter angewendet werden soll
* [Inhalt] Tile Generator/Sampler: neue Optionen zur Steuerung der Mustergröße hinzufügen
* [Content] PBR-Rendering-Knoten mit Standardwert für Bildeingaben aktualisieren
* [Parameter] Fügen Sie Warnsymbole hinzu, um Probleme in Instanzparametern hervorzuheben
* [Parameter] Sichtbare If-Anweisungen für Ein-/Ausgänge ignorieren, die Parameter enthalten, auf die eine Funktion angewendet wurde
* [Parameter] Verbessern der UX für die Gruppenzuordnung
* [Parameter] Nachbearbeitung der Art, wie ein einzelner Parameter gelegt wird
* [Parameter] freigelegte Parameter hervorheben
* [Parameter] Verbessern Bereinigung nicht verwendeter Parameter
* [Engine] Kurvenknoten: neue Option zur Ausgabe der Kurvendarstellung (Textur)
* [Engine] Standardwerte für Eingabebilder
* [Engine] Distanzknoten: neue Entfernungsmodi (Entfernungen Manhattan und Chebyshev)
* [Engine] Verlaufsknoten: Neuer Interpolationsmodus für natürlichere Farbmischung
* [UX] Einige Parameter sind jetzt abhängig von anderen Parametern ausgegraut
* [UX] Akzeptieren Sie 6-stellige RGB-Farben im Hexadezimalfeld des Farbwählers
* [UX] Vermeiden Sie, Kommentareigenschaften anzuzeigen, sobald sie ausgewählt sind
* [UX] Relevante Gruppen anzeigen, wenn mit dem Schreiben eines Gruppennamen begonnen wird
* [UX] Graphausgaben für Tastaturbefehl in Reexport
* [UX] Aussehen aller Dropdown-Textfeld-Kombinationsfelder anders als in regulären Kombinationsfeldern
* [GraphRender] Zeigen Sie Knoten-Miniaturansichten nacheinander an, nicht nur, wenn sie alle berechnet werden.
* [GraphRender] Verbessern der Abbruchverzögerung beim Rendern von Grafen
* [GraphRender] Verbessern der Genauigkeit der Rendering-Fortschrittsleiste
* [Miniaturansichten] Automatische Miniaturansichten (Symbol)-Berechnung
* [Miniaturansichten] Überarbeitung der UX, um einem Paket eine Miniaturansicht (Symbol) hinzuzufügen
* [Voreinstellungen] GPU-Raytracing standardmäßig für neue Benutzer aktivieren
* [Voreinstellungen] 3DView / OpenGL / Qualität: Schieberegler zum Ersetzen der Sampleanzahl durch eine intuitivere Auswahlliste
* [Baker] Verbessern der Leistung von Nachbearbeitungsprozessen
* [Farbmanagement] Anzeigen des aktuellen Arbeitsfarbraums im Dialogfeld &quot;Voreinstellungen&quot;.
* [Iray] Automatisch in den CPU-Modus wechseln, wenn keine kompatible GPU vorhanden ist
* [Leistung] Verbessern Sie die Reaktionszeit, um den Knoten zu berechnen, an dem wir interessiert sind (jetzt zuerst berechnet).
* [Python-API] Neue Methode addActionToExplorerToolbar zum Hinzufügen von Symbolen zur Symbolleiste des Explorers
* [Ressourcen] Upgrade auf FBX 2020.0.1
* [iRay] Update auf Iray 2020.1.0
* [API] Hinzufügen von Python-Zugriff auf Farbmanagementeinstellungen und -eigenschaften

**Fest:**

* [Graf] Das Ändern der übergeordneten Größe oder UV-Kachel bricht das aktuelle Rendering nicht ab
* [Graf] Absturz beim Verschieben einer Ausgangsverbindung und anschließendem Drücken von Alt+LMB
* [Graf] Absturz beim Verschieben von Verbindungen im Material- oder Compact-Materialmodus
* [Graf] Eingabeknoten können keine Vorschau der Bitmapressourcen anzeigen
* [Graf] Knotenkompatibilität bei Instanzen unterbrochen
* [Graf] Zu viele Graf werden ungültig, wenn ein Knotenparameter geändert wird
* [Inhalt] Die Ausgabeform &quot;Shape Extrude&quot; wird in bestimmten Fällen gespiegelt: neue Version erforderlich, alte Version ist veraltet
* [Inhalt] Falsches Ergebnis bei Verwendung der benutzerdefinierten Farbvariation im Knoten &quot;Farbabgleich&quot;
* [Inhalt] Das Größenverhältnis x x/y in der Atlas Scatter hat den entgegengesetzten Effekt.
* [Inhalt] Das Größenverhältnis x x/y in der Formaufteilung hat den entgegengesetzten Effekt
* [3D-Ansicht] Absturz beim Rückgängig-Vorgang nach dem Laden einer Szene-Ressource aus einem Paket
* [3D-Ansicht] Benutzerdefinierte Umgebung wird nicht in SBSSCN gespeichert, wenn der Pfad Alias mit Sonderzeichen enthält
* [3D-Ansicht] Das Wechseln des Normalformats in den Material-Einstellungen führt zu gespiegelten Zuständen
* [UI] Schaltflächentext &quot;Als primär festlegen&quot; fließt vom Anzeigebereich über.
* [UI] Die Position des Hauptfensters wird beim Arbeiten im Fenstermodus nicht korrekt wiederhergestellt
* [UI] Text in der Statusleiste wird versetzt, wenn das Fenster im Vollbildmodus angezeigt wird oder wenn der Text in die Nähe des Bildschirmrandes gezogen wird
* [Iray] Absturz mit der Meldung &quot;Ungültiges Tag&quot; beim Wechseln zwischen Renderern
* [Iray] Sichtbare Flächen auf nicht-opaken Flächen
* [Vorgaben] Absturz beim Anwenden von Vorgaben in Instanzen einiger Substance Source-Graf
* [Vorgaben] falscher Name nach Rückgängigmachen auf SBS-Instanz
* [Rendern] Falsches Rendering beim Anpassen eines Parameters im Vorschaumodus
* [Baker] Das Aktualisieren mehrerer durch Baking erzeugte Map führt zu Warnungen, die einige Baking führte blockieren.
* [Cooker] Das Anpassen von SBSAR-Knoten in SBS Instanzen führt zu einer 0-Ausgabe von der Instanz
* [Explorer] Benutzerdefinierte Aliase werden nicht weitergegeben, wenn &quot;Speichern und im Substance Player öffnen&quot; verwendet wird
* [Verlaufseditor] Absolute Farbauswahl wirkt sich nicht auf alle ausgewählten Tasten aus

### 10.1.3 (2020.1.3)

*(Freigegeben: 11. Juni 2020)*

**Hinzugefügt:**

* [Inhalt] Parameter &quot;Matte Color&quot; im Knoten &quot;Sicher Transformieren Graustufen&quot; Gelegt
* [Inhalt] PBR-Rendering: Option &quot;Hintergrundeingabe&quot; hinzufügen
* [Inhalt] Panorama Lichtknoten: neue Option zum Aufnehmen der Farbe aus dem Hintergrundbild
* [Parameter] Ausblenden von Parametern mit dem Flag &quot;not-supported&quot; aus der Liste der Gelegt Parameter

**Fest:**

* [3D-Ansicht] Absturz beim Wechseln benutzerdefinierter Mesh in einem bestimmten Fall
* [3D-Ansicht] Normalformat ist beim Start immer DirectX
* [Content] 3D Worley Rauschen: Artefakt bei Verwendung eines hohen Raster-Größenwerts rendern
* [Inhalt] Die Überblendung von Knoten ist falsch.
* [Inhalt] PBR-Rendering: Cooker-Warnung entfernen
* [Inhalt] PBR-Rendering: result enthält in einigen Fällen negative Farben
* [Cooker] Cacheinjektionsproblem bei Instanzknoten mit mehreren Ausgaben
* [Explorer] Absturz beim Schließen eines Pakets, das ein angezeigtes MDL-Diagramm enthält
* [Graf] 2 Durchgang Kochen: Knotentypänderung löst keine Wiederherstellung aus
* [Graf] Absturz beim Löschen von Eingaben während der Verwendung der Verbindung
* [Graf] Verknüpfungsendpunkte können in einen leeren Bereich verschoben werden.
* [MDL] Absturz beim Abbrechen des MDL-Exports vom MaterialX-Graf
* [MDL] Fehler beim Abbrechen des Exports nach MDLE
* [Vorgaben] Absturz auf der Registerkarte &quot;Vorgaben&quot; nach Änderung des Parametertyps in der Vorgabe
* [Ressourcen] Material-Liste ist leer im Kontextmenü für Graf für Mesh, die als Nicht-UDIM verknüpft sind

### 10.1.2 (2020.1.2)

*(Freigegeben: 27. April 2020)*

**Hinzugefügt:**

* [Inhalt] Alchemist-Filtervorlage hinzufügen
* [Inhalt] PBR-Rendering: Parameter hinzufügen, um die Intensität der Diffus-/Specular-Schatten zu steuern
* [Inhalt] Shape Light-Knoten: Positionsparameter der Kamera hinzufügen
* [News] Der Stil &quot;Pfeil&quot; der Gruppe wird bei der ersten Anzeige des Fensters beschädigt
* [Baker] Fügen Sie den Z-Tastaturbefehl zur 2D-Ansicht hinzu, um das Bild bei 1:1 anzuzeigen.
* [Project] Alias $(PROJECT\_DIR) in der Liste ausblenden
* [Explorer] Benutzerdefinierte Ressource für Ressourcen, die keine Datei auf dem Datenträger sind, nicht erstellen

**Fest:**

* [Player] Fehlende Aliase beim Laden SBS Paketen melden
* [Player] Zeigt den Wert für Zufallsverteilung in der Dezimalbasis an.
* [Player] Alle Umgebungs-Map im Substance Designer enthalten
* [Player] Absturz beim Beenden in macOS High Sierra
* [Player] Pakete, die sbs:// verwenden, können nicht geladen werden.
* [Content] 3D Worley Rauschen: Artefakt bei Verwendung eines hohen Raster-Größenwerts rendern
* [Content] Die Eingabe &quot;größer als Null&quot; im Knoten &quot;Welle&quot; wird nicht verwendet.
* [Inhalt] Flächenlicht: Welt-Raum-Positionsmodus funktioniert nicht
* [Inhalt] Sphäre Licht: Innenbeleuchtungsposition funktioniert nicht richtig
* [Baker] Absturz beim Baking führ mit dem Fenster &quot;Baking&quot;, während ein &quot;Alle durch Baking erzeugte Map aktualisieren&quot; ausgeführt wird
* [Baker] Baking schlägt bei Optix für AO von Mesh mit &quot;Niedrig bis Hoch&quot; mit einem Normalen-Map fehl
* [Baker] Die Auflösung der Vorschau der UVTiles entspricht nicht der Bildschirmgröße
* [3D-Ansicht] Zugewiesene Bitmaps werden beim Laden einer MDL überschrieben, wenn der Standardwert nicht Textur2d ist.
* [3D-Ansicht] Widgets für Materialien-Eigenschaften ändern sich, nachdem eine Eigenschaft zurückgesetzt wurde
* [3D-Ansicht] Globale Voreinstellung Normalformat funktioniert nicht mehr
* [MatX] Bibliothek: Die Kategorie &quot;MaterialX-Graf&quot; zeigt nicht alle verfügbaren Knoten an.
* [MatX] Das Kontextmenü eines benutzerdefinierten Grafen kann leere Unterordner im Ordner &#39;Knoten hinzufügen&#39; enthalten
* [SBSAR] Primäre Eingabe wird auf die erste Eingabe in der Liste zurückgesetzt
* [Library] Es ist nur der erste Graf aus SBSAR mit mehreren Grafen enthalten.
* [CustomGraph] Graf, die nicht Teil des aktuellen Knotentyps sind, werden in einigen Fällen automatisch erstellt
* [Iray] Der Parameter &quot;Tiefe&quot; der Box-Projektion funktioniert nicht ordnungsgemäß.
* [Voreinstellungen] Verbessern des Layouts in den Projekteinstellungen
* [Parameter] Absturz beim Verschieben eines Positions-Widgets nach dem Löschen eines Parameters
* [UI] Absturz beim Ändern der Verwendungshierarchie im Ausgabeknoten
* [Graf] Absturz bei Verwendung eines Auswahlfelds für einen Kommentar und eines gekennzeichneten Knotens

### 10.1.1 (2020.1.1)

*(Freigegeben: 10. April 2020)*

**Fest:**

* [3D-Ansicht] Die Speichernutzung ist zu hoch, wenn an einem Compositing-Graf gearbeitet wird
* [Inhalt] Unerwartete Formen in nicht quadratischer Ausgabe von &#39;Polygon&#39;-Knoten
* [Inhalt] PBR-Rendering: Orthografische Kamera funktioniert bei Verwendung einer nicht quadratischen Auflösung nicht korrekt
* [Inhalt] PBR-Rendering: Wirbelndes Bokeh erhöht die Helligkeit des Bildrands
* [Farbmanagement] Der Farbwähler im Dialogfeld &quot;Neue Bitmap&quot; ist nicht farbverwaltet.
* [Farbmanagement] Farbwähler in Malen- und Vektorwerkzeugen in der 2D-Ansicht sind nicht farbverwaltet.

### 10.1.0 (2020.1.0)

*(Freigegeben: 9. April 2020)*

**Hinzugefügt:**

* [Shortcuts] Shortcuts-Manager für Knotenerstellung
* [Content] Neuer PBR-Rendering-Knoten
* [Inhalt] Neuer FXAA-Filter
* [Inhalt] Neuer Hald CLUT-Filter
* [Inhalt] Gelegt Filterungen in &#39;Zuschneiden&#39;-Knoten
* [3D-Ansicht] Verbessern der Shader-Parameter / Arbeitsablauf für die Zuweisung von Texturen
* [3D-Ansicht] Neuer unbeleuchteter Shader
* [3D-Ansicht] Hinzufügen eines &quot;Skalaren Nullwerts&quot; zu den Versatz-Shadern
* [3D-Ansicht] Fügen Sie eine Option hinzu, um die Auflösung des Viewports herunterzuskalieren, wenn &quot;Hohe DPI&quot; aktiviert ist.
* [3D-Ansicht] GLSLFX: Erlaubt das Festlegen von GUI-Informationen für Sampler (Standard, Min, Max, guiMin, guiMax, guiStep, guiWidget, guiName, guiGroup).
* [3D-Ansicht] Fügen Sie &quot;Ladezustand mit Mesh...&quot; hinzu. im Menü &quot;Szene&quot;
* [3D-Ansicht] Hinzufügen der im älteren Farbmanagementmodus transformieren ACE Ausgabe
* [Baker] Neue Sampling-Methode in AO, Krümmung, Biegung Normal, Thickness Baker
* [Baker] Neue Normalisierungsoptionen in den Bakern Height und Thickness
* [Farbmanagement] Integrieren von Adobe-ACE (Adobe Color Engine)
* [Farbmanagement] Hinzufügen von Optionen zum Festlegen des Standardverhaltens, wenn das ICC-Profil fehlt
* [Parameter] Konsistente Inkrementierung der Regler für Substance Painter
* [Verpacken] Bundle so viele Qt dlls wie möglich für Python-Skripte
* [Projekt] Deaktivieren Sie die Einstellungen für schreibgeschützte Projektdateien, und stellen Sie diesen Status klar
* [Voreinstellungen] Ausblenden spezifischer unklarer Einstellungen für Reaktionszeiten und Zeiträume für Berechnungen
* [UI] Pow2 umbenennen -> 2Pow
* [Eigenschaften] Anzeige der Compositing-Graf-Eigenschaften optimieren
* [AXF] Aktualisierung auf AXF SDK 1.7.1

**Fest:**

* [3D-Ansicht] Umgebungslichtparameter sind nicht sichtbar, obwohl sie aktiviert sind
* [3D-Ansicht] glslfx: Das Farb-Widget ist immer ein vec3 ohne Alpha
* [3D-Ansicht] Umgebungs-Map-Set aus einer Ressource wird nicht in der Szene-Ressource gespeichert
* [3D-Ansicht] Iray: Umgebungslicht wird bei der Szene in Punktlicht umgewandelt.
* [3D-Ansicht] glslfx: Das Farb-Widget ist immer ein vec3 ohne Alpha
* [Parameter] Die URL des Instanzpakets ist in der Attributgruppe nicht korrekt.
* [Parameters] Absturz beim leg von Parametern
* [Parameter] Symbole werden in den Parametern von Kurvenknoten nicht korrekt ausgerichtet.
* [Parameter] Die Knotenzeichenfolge &quot;Text&quot; wird nur im Vorschaumodus angezeigt, wenn sie gelegt wird.
* [Parameters] Absturz beim Umbenennen eines Eingabeparameters, der in der &#39;Visible If&#39;-Anweisung verwendet wird
* [Parameters]-Absturz beim Löschen eines Levels-Knotens, der in einem seiner Parameter eine Funktionsgruppe enthält
* [UI] Warnsymbol in der Liste &quot;Eingabeparameter&quot; wird über einer bestehenden Schaltfläche platziert
* [UI] Warnungen werden für das richtige Eingabeparameter-Element in einem bestimmten Fall nicht gelöscht.
* [UI] Verhindern Sie die &quot;Ist Mesh UDIM?&quot; Popup, das angezeigt wird, wenn sich die Mesh-UVs ausschließlich in der Kachel [0,1] befinden.
* [UI] Dropdown-Listen mit Vorgaben können mit dem Mausrad bei einfachem Mauszeiger verschoben werden
* [UI] Option &quot;Berechnung der Ausgabe(en)&quot; in Graf-Attributen ist falsch benannt
* [MDL] Absturz beim Platzieren einer SBS Graf-Ressource in einem MDL-Diagramm
* [MDL] SBS mit Bildeingabe funktioniert nicht ordnungsgemäß.
* [MDL] Falsche Textur- und Verwendungsnamen
* [Graf] Die Gruppe und Verwendung der Eingabewerte werden im Link-Erstellungsmodus &quot;Material&quot; ignoriert.
* [Graf] Eingabewerte verwenden den Standardwert anstelle der Eingabedaten für Booleans.
* [Baker] Falsche Normale im Welt-Raum-Normale-Baker unter Verwendung einer Tangente-Normalen-Map in bestimmten Fällen
* [Baker] Übermäßige Speichernutzung beim Baking führ mit geöffnetem Vorschaufenster
* [Vorgaben] Beschädigte Vorgabe macht Rendering-Absturz
* [Vorgaben] Boolesche Wert-Parameter aus alter SBS ist von der Vorgabe nicht betroffen
* [Library] Ressourcen aus dem ersten geöffneten Paket werden im Floating-Menü zur Knotenerstellung aufgeführt.
* [Publish] Veröffentlichung auf SBSAR gibt Fehlercode 13 in SBSCooker auf macOS zurück
* [Publish] Veraltete Argumentwarnung in SBSCooker beim Veröffentlichen in SBSAR
* [API] Die Metadaten können nicht von einem Paket abgerufen werden, das aus einer .sbsar-Datei-Datei stammt
* [Exportieren] Im Legacy-Modus wird die Farbraumoption für bestimmte Ausgaben auf die Standardeinstellungen zurückgesetzt
* [2D-Ansicht] &quot;In Zwischenablage kopieren&quot; berücksichtigt nicht den Status &quot;Farbmanagement&quot;
* [Unix] Designer ignoriert Systemsignale
* [Library] Einige Filter in der Library funktionieren aufgrund Kamera bewogen Tags nicht richtig
* [Herd] Quadratische Wurzel negativer Zahlen sollte 0 anstelle von NaN zurückgeben
* [2D-Ansicht] Rote und blaue Kanäle werden ausgetauscht, nachdem der erste Malen-Strich rückgängig gemacht wurde
* [Console] Zu viele Warnmeldungen in der Konsole &quot;QPixmap::scaled: Pixmap ist NULL-Pixelmap&quot;
* [Inhalt] &quot;Glühen in Form&quot;: Kochwarnung
* [Abhängigkeiten] Das Zuweisen eines Grafen, der sich in einem anderen Paket befindet, zu einem Mesh erzeugt keine Abhängigkeiten.
* [Iray] Material-Eigenschaften werden nach dem Wechsel der Geometrie inaktiv

## Version 9

### 9.3.3 (2019.3.3)

*(Freigegeben: 14. Februar 2020)*

**Hinzugefügt:**

* [Batch-Tools] Versand OCIO Standardprofilen mit Batch-Tools

**Fest:**

* [Inhalt] Atlas Scatter: Probleme bei der Verwendung von zufälliger Farbe/Normal in einigen Situationen

### 9.3.2 (2019.3.2)

*(Freigegeben: 04. Februar 2020)*

**Hinzugefügt:**

* [SBSRender] Unterstützung für das Hinzufügen von Farbmanagement

**Fest:**

* [Inhalt] Linearer sRGB-Knoten zu ACEScg: E/A-Beschriftungen sind falsch
* [Inhalt] ACEScg zu sRGB-Knoten: Ausgabebeschriftungen sind falsch
* [Inhalt] Panorama Lichtknoten: Temperaturbereich einstellen
* [Graf] Schwerer Leistungsabfall und Einfrieren beim Anpassen eines verschachtelten Grafen mit aktivierter Option &quot;Kontextabhängige Bearbeitung&quot;
* [Graf] Absturz beim Löschen mehrerer Knoten in FX-Map
* [Vorstellungen] Der Designer-Prozess kann nach dem Beenden lebendig bleiben

### 9.3.1 (2019.3.1)

*(Freigegeben: 27. Januar 2020)*

**Fest:**

* [Graf] Schwerer Leistungsabfall und Einfrieren beim Anpassen eines verschachtelten Grafen mit aktivierter Option &quot;Kontextabhängige Bearbeitung&quot;
* [Graf] Von [0, 99] kann kein enum-Wert in Ganzzahl1 tweak eingegeben werden.
* [Graf] Kommentar wird nicht verschoben, wenn der zugehörige Rahmen verschoben wird
* [Graf] Eingabenamen fehlen auf benutzerdefiniertem Instanzknoten
* [Graf] Miniaturansichten können beim Laden von Graf gerendert werden, auch wenn die entsprechende Option in den Voreinstellungen deaktiviert ist
* [2D-Ansicht] Negatives Alpha zeigt Checker unabhängig von der Anzeigeoption an
* [2D-Ansicht] Die Konvertierung von 32f in 8bits schlägt mit hohen Werten fehl.
* [2D-Ansicht] Verzerrung oben/links und &quot;Platz erstellen&quot; legen einige Koordinaten auf große Werte in Vorwärtstransformationsmatrizen fest
* [2D-Ansicht] UVs aller Mesh-Objekte werden nur auf &quot;0&quot;-UV-Sätzen angezeigt
* [Inhalt] Abgeflachte Kante: Der angular-Modus funktioniert nicht ordnungsgemäß auf der Kachelung
* [Inhalt] Flood Fill zu Verlauf: Der Bildwert der Steigung wird nicht in der Mitte der Form aufgenommen
* Funktion [Inhalt]; &quot;Gleichberechtigungs-Boolesche Wert&quot; ist kaputt
* [Baker] Artefakte bei Verwendung der automatischen Tonzuordnung im Baker &quot;Krümmung aus Mesh&quot; in bestimmten Fällen
* [Baker] Absturz im DXR beim Baking, während kein Material ausgewählt ist
* [Baker] Leistungsproblem in der 2D-Ansicht bei Aktivierung der &quot;Info&quot;
* [Engine] Die Funktion &quot;Pow&quot; gibt bei Verwendung eines sehr niedrigen Eingangswerts und eines hohen Exponenten auf einem SSE2-Engine riesige Werte aus.
* [Engine] Absturz bei Verwendung einer hohen JPG-Komprimierung in Bitmap-Ressourcen
* [Engine] Wertprozessor gibt falschen $size-Wert zurück, wenn er sich in einem Untergraph befindet
* [Parameter] Bei Auswahl eines Instanzknotens mit hoher Parameteranzahl wird ein leeres Popup angezeigt.
* [Parameters] Der Wert der Ganzzahl wird in Dropdown-Parameterelementen nicht angezeigt.
* [Parameter] Die Schaltfläche &quot;Bearbeiten&quot; der Transformationsmatrix ist im Vorschaumodus nicht verfügbar.
* [Cooker] $size im ValueProcessor ist falsch, wenn innerhalb einer Grapheninstanz
* [Cooker] Die Ausgabegröße ist falsch, wenn der Wert-Link über einen Punktknoten an einen elementare Knoten übergeht
* [UI] Schaltfläche zum Anzeigen aller Elemente in der unteren Leiste &quot;2D-Ansichten&quot; ist nicht sichtbar
* [UI] Die Vorschau ausgewählter RGB-Werte zeigt bei Verwendung des Farbmanagements falsche Zahlen an
* [Exportieren] 16f RGBA-Bilder werden als Graustufen exportiert
* [3D-Ansicht] Kann keine OBJ mit mehreren Leerzeichen importieren
* [Farbmanagement] OCIO wird beim Veröffentlichen von SBSAR nicht berücksichtigt.
* [Farb-Widget] Farbschieberbereiche können in einem bestimmten Fall exponentiell erweitert werden
* [Dok] Der Abschnitt &quot;paramValue&quot; ist in der Sbs-Formatreferenz unvollständig
* [MDL] Farb-Widget in SBSAR-Instanzen ist nicht korrekt
* [Vorgaben] Absturz beim Aktualisieren von Vorgaben in einem bestimmten Fall
* [PSD] FreeImage-Fehler beim Laden von PSD-Dateien aus aktuellen Versionen von Photoshop
* [Ressourcen] Absturz beim Rückgängigmachen der Bitmapverknüpfung direkt in Graf
* [SVG] SVG-Knoten werden bei Verwendung der Vektorwerkzeuge nicht automatisch aktualisiert

### 9.3.0 (2019.3.0)

*(Freigegeben: 19. Dezember 2019)*

**Hinzugefügt:**

* [Allgemein] Support-Farbmanagement mithilfe OpenColorIO Konfigurationsdatei
* [Vorgaben] Verbessern der Vorgaben-Verwaltung
* [Vorgaben] 2D-Ansicht-Gizmos und Vorschau-Schieberegler synchronisieren
* [Vorgaben] Wiederherstellen von Vorschauwerten beim Wechseln in den Vorschaumodus
* [Vorgaben] Beibehalten des Vorschaumodus beim Bearbeiten anderer Knoten, Ressourcen oder Graf
* [Vorgaben] Rückgängig funktioniert reibungslos, wenn Sie zwischen den drei Vorgaben-Registerkarten navigieren
* [Vorgaben] Ermöglicht das Zurücksetzen von Parametern auf den Standardwert des Grafen oder den Wert der Vorgabe im Vorschaumodus.
* [Vorgaben] Verbesserung des Anheftens von Parametern
* [Vorgaben] Importieren/Exportieren aller Vorgaben eines Grafen in eine Datei
* [Baker] Neue Krümmung vom Baker des Meshs basierend auf dem Raytracing
* [Baker] Fügen Sie die Option &quot;Boden-Ebene&quot; in &quot;AO&quot; vom Baker des Meshs hinzu.
* [Baker] Fügen Sie die Option &quot;Match by Name&quot; hinzu, um die Rückseite in &quot;AO from Mesh&quot; Baker zu ignorieren
* [Inhalt] Neuer Atlas Scatter-Knoten
* [Inhalt] Neue Farbraum-Konvertierungsknoten und -funktionen (ACEScg)
* [Content] Verbessern der Namenskonsistenz für Knoten mit Farb-/Graustufenversionen
* [Graf] Verbessern der Leistung im Vorgabenvorschaumodus
* [Graf] Fügen Sie $(colorspace) Makro hinzu, um Graphausgaben zu exportieren Option
* [Parameters] Wenn ein Parameter auf &quot;unvisible&quot; gesetzt ist, blenden Sie das zugehörige Gizmo in der 2D-Ansicht aus.
* [Graf] Fügen Sie beim leg von Parametern nicht &quot;Parametereingabegruppe&quot; als Präfix hinzu.
* [Parameter] Hinzufügen einer QuickInfo für &quot;VisibleIf&quot; in Graf-Parametern
* [AXF] AXF SDK auf Version 1.6 aktualisieren

**Fest:**

* [Linux] Designer wird auf CentOS 8 aufgrund eines Qt-Plattformladefehlers nicht gestartet.
* [Linux] WARNUNG: Die Freetype-Bibliothek wurde aus der SD-Anwendung entfernt: Benutzer mit CentOS-Version &lt;= 7.5 müssen sie manuell installieren.
* [AxF] Absturz beim Importieren von Dateien, die mit neueren AxF-Versionen erstellt wurden
* [2DView] Von einer Ressource gespeiste Pinsel-Texturen werden nicht angewendet.
* [2DView] Absturz beim Ändern der Eingaben von instanziertem Graf mit Positionsanpassung
* [3DView] Absturz beim Abbrechen des Ladevorgangs... Aktion
* [3DView] Option &quot;Farbraum hinzufügen&quot; für Emissions-Texturen in GLSLFX Shadern
* [Baker] Karten, die über Ressourcen zugeführt werden, werden beim Baking ignoriert.
* [Baker] Optionen für &quot;Welt-Raumrichtung&quot; sind falsch gesperrt
* [Bitmap] EXR Bitmaps mit Fließkommawerten werden als Schwarz dargestellt
* [Inhalt] Flood Fill zu indizieren: Formerkennung schlägt in einem bestimmten Fall fehl
* [Inhalt] Freistellen: Sampling-Problem, wenn der Zuschneideknoten eine niedrigere Auflösung als die Eingabe hat
* [Allgemein] Absturz beim Schließen von Designer beim Generieren der Bibliothek
* [Graf] Bitmapknoten spiegeln die Komprimierung der zugeordneten Bitmap nicht wider
* [Graf] Der Cache wird nicht gelöscht, wenn die Knotenminiaturansichten nach dem ersten Rendern gelöscht werden
* [Graf] Knotengröße wurde fälschlicherweise ungültig gemacht
* [Graf] Absturz, wenn in einigen Fällen die Eingangsverbindungen an einem Knoten des Pixelprozessors geändert werden
* [MDL-Diagramm] Fehler beim Wiederherstellen eines Funktionsaufruf-Standardwert
* [Eigenschaften] Die Schaltflächen &quot;Bearbeiten&quot; und &quot;Transformationsmatrix&quot; in Matrixparametern sind verwirrend.

### 9.2.3 (2019.2.3)

*(Freigegeben: 26. November 2019)*

**Hinzugefügt:**

* [MacOS] Beglaubigen Sie der Software, die neuen MacOS Catalina-Verteilungsanforderungen zu folgen

**Fest:**

* [Baker] Absturz beim Baking mit einer Skew-Map-Ressource mit einer ungültigen Verknüpfung
* [Baker] Andere UV-Satz als 0 werden bei Embree nicht berücksichtigt.
* [Baker] &quot;Bent normals aus Mesh gibt falsche Ergebnisse mit anderen UV-Sätzen als 0 aus DXR aus
* [Baker] Die Parameter &quot;UV-Satz&quot; werden beim erneuten Öffnen des Fensters &quot;Baking&quot; auf den Wert &quot;0&quot; zurückgesetzt.
* [Baker] &quot;Position&quot; gibt ein schwarzes Bild mit anderen UV-Sätzen als 0 aus.
* [Inhalt] Smart Auto Tile: Probenahme in 8k
* Atlas Splitter [Inhalt]: Die Formerkennung schlägt in einigen Fällen fehl, der Genauigkeitsparameter sollte gelegt werden
* [Content] Pow gibt in einigen Fällen nicht den richtigen Wert zurück.
* [Inhalt] Flood Fill zu indizieren: Falsches Ergebnis bei Veröffentlichung in SBSAR
* Absturz beim Laden des ersten SBS der Sitzung
* [Library] Die Einstellung &quot;Ressourcen standardmäßig in der Library anzeigen&quot; wird für Ressourcen ignoriert, die direkt in das Bedienfeld &quot;Explorer&quot; importiert werden
* [Console] Unerwartete Meldung in der Konsole bei Verwendung des Knotenmenüs
* [Parameter] Ein einzelner Eintrag in der Ausgabenverwendungsliste kann nicht entfernt werden.
* [3DView] Die Szene wird nicht korrekt neu geladen, wenn die Szene-Datei auf dem Datenträger geändert wird[Graf] Die Filterung im Knotenmenü ist falsch, wenn die Werteausgaben verwendet werden.

### 9.2.2 (2019.2.2)

*(Freigegeben: 23. Oktober 2019)*

**Fest:**

* [Graf] Die Filterung des Knotenmenüs ist falsch, wenn Value-Ausgaben verwendet werden
* [Graf] Absturz bei der Anzeige des Knotenmenüs
* [Graf] Suchwerkzeug wird angezeigt, wenn Shift-Tastaturbefehl verwendet wird
* [Graf] Absturz beim aufeinander folgenden Starten von Knotenmenüs aus der Verbindung der Werteingabe
* [Graf] Kommentare, die lange Zeichenfolgen enthalten, werden beschnitten
* [Graf] Die Flow-Markierung ist falsch, wenn ein Knoten mit dem Menü &quot;Ziehen aus Verbindung&quot; erstellt wird
* [Graf] Absturz beim Entfernen aller Graf-Elemente aus der Szene beim Laden eines anderen Grafen
* [Graf] Absturz bei der Verwendung zum Erstellen eines Knotens bei der Verwendung von &quot;Klicken und Ziehen aus Verbindung&quot;
* [Graf] Absturz bei Verwendung des Tools &quot;Node Finder&quot;
* [Graf] Die Farbe der Ausgabe-Nadel ist im Modus &quot;Material kompakt&quot; falsch
* [Cooker] Knoten hinter Knoten mit mehreren Ausgängen werden nicht korrekt aktualisiert
* [Cooker] Problem mit Value-Ausgaben und Passthrough-Knoten
* [Cooker] Wertprozessor gibt falsche Ergebnisse aus, wenn nur ein Get-Knoten verwendet wird
* [Inhalt] Der Knoten &quot;Kontrast/Luminanz&quot; gibt einen Alpha-Wert von 1,0 aus.
* [Inhalt] Vorlage &quot;Studio Panorama&quot; hat keine Beschreibung
* [Inhalt] Flood Fill zu indizieren: Falsches Ergebnis, wenn die Eingabe eine Umbruchform enthält
* [Inhalt] &quot;HDR. Zusammenführen&quot;: Die Berechnung der internen Exposition ist nicht korrekt
* [Punktknoten] Absturz bei Verwendung einer Ebene und eines Punktknotens
* [Abhängigkeits-Manager] Die Aktion &quot;Gehe zu&quot; funktioniert nicht mehr.
* [PSD] Absturz beim Rückgängigmachen des Löschens mehrerer Knoten, die im PSD-Exporteur enthalten waren
* [UI] Absturz beim Schließen des Grafen über das Menü &quot;Fenster&quot; und beim erneuten Öffnen, während ein Benutzer angeheftet ist
* [Verlaufseditor] Die Schaltfläche &quot;Taste entfernen&quot; ist zu groß
* [Engine] Genauigkeitsproblem mit sqrt() acos() und asin()
* [Baker] AO Vom Mesh: Der Schieberegler &quot;Überstreichungswinkel&quot; hat einen falschen Wertebereich, wenn er optimiert wird

### 9.2.1 (2019.2.1)

*(Freigegeben: 20. September 2019)*

**Hinzugefügt:**

* [Vorlagen] Hinzufügen von Standard-Eingabeknoten zu Specular/Glanz und anderen Vorlagen
* [Vorlagen] Vorlage für PBR-Anisotropie hinzufügen
* [3D-Ansicht] Automatische Clipebene über weite Entfernungen vergrößern
* [3D-Ansicht] PBR beschichtet: Ändern des Standardwerts für die Coat normal-Vererbung
* Atlas Splitter [Inhalt]: Hinzufügen der Option für die Funktion &quot;Auto-Freistellung&quot;
* [Knotenmenü] Keine Filterknoten ohne Eingabe

**Fest:**

* Atlas Splitter [Inhalt]: Einige Ausgaben werden bei Verwendung der Option &quot;Auto-Freistellung&quot; nicht korrekt zugeschnitten
* [Inhalt] Material Height Überblendung: Kochfehler in Zusammenhang mit nicht vorhandenem Parameter
* [Inhalt] &quot;Flächenlicht&quot;: Pattern UV Mode funktioniert nicht richtig
* [Content] &quot;Height to Normal World Unit&quot;: Eingang wird auf 16 Bit erzwungen
* [Inhalt] Unerwartete Formen bei Verwendung des angular-Knotens &quot;Abgeflachte Kante&quot; ohne Kachelung auf kleinen Formen
* [Library] Symbole für SBSAR sind in der Bibliothek nicht sichtbar
* [Library] Verwenden von &quot;\&quot; für die Filterung-URL funktioniert nicht mehr
* [Library] Bei Filterwerten wird Groß- und Kleinschreibung unterschieden
* [Library] Suchfilter funktioniert nicht, wenn &quot;Compositing&quot; aktiviert ist
* [Baker] Wenn Sie auf bestimmte Zellen doppelklicken und die Änderung schließen, werden sie auf falsche Werte zurückgesetzt.
* [Baker] Der Backend-Statustext im Fenster Baker zeigt immer &quot;GPU-Beschleunigung : enable&#39;
* [Cooker] Absturz beim Verarbeiten einer &quot;Hochstapler&quot;-Abhängigkeit in einem Graf
* [Cooker] Graustufen-Konvertierung hat falsche Ausgabegröße, wenn Wert verwendet wird
* [Explorer] Absturz bei der Verarbeitung von &quot;Publish auf Freigeben&quot;
* [Graf] Absturz beim Öffnen eines bestimmten Pakets
* [MDL] Absturz bei Verwendung des Wirf-Operators
* [Vorlagen] Die Identifizierungen für die Ausgabe sind in der mit PBR beschichteten Vorlage nicht korrekt.

### 9.2.0 (2019.2.0)

*(Freigegeben: 29. August 2019)*

**Hinzugefügt:**

* [Inhalt] Neue Formen für &quot;Panorama Light&quot;
* [Inhalt] Neuer Filter &quot;Panorama-Nadir Patch&quot;
* [Inhalt] Neuer Filter &quot;Panorama-Nadir Extract&quot;
* [Inhalt] Neuer Filter &quot;Panorama-Horizont begradigen&quot;
* [Inhalt] Neuer Filter &quot;Panorama-Drehung&quot;
* [Inhalt] Neuer Knoten &quot;Panoramaposition&quot;
* [Inhalt] Neuer Knoten &quot;Panorama Physical Sun and Sky&quot;
* [Inhalt] Neue Knoten &quot;Panoramaverläufe&quot;
* [Inhalt] Neuer HDR. Zusammenführungsfilter
* [Inhalt] Neuer Filter &quot;HDR. Vorschau&quot;
* [Inhalt] Neuer Filter &quot;Color Temperature Adjustment&quot;
* [Inhalt] Neuer &#39;Blackbody&#39;-Knoten
* [Inhalt] Neuer Belichtungsfilter
* Menü zur Knotenerstellung [UI]: Anzeigen und Verwalten von Favoriten im Menü
* [UI] Hinzufügen/Entfernen eines Knotens aus den Favoriten aus dem Knotenerstellungsmenü
* Menü zur Knotenerstellung [UI]: Das Menü beim Klicken auf/Ziehen eines Links in einer Ausgabe aufrufen
* Menü zur Knotenerstellung [UI]: den Inhalt nach dem aktuellen Auswahltyp filtern
* [3D-Ansicht] Support-Anisotropie
* [3D-Ansicht] Effekt &quot;Beschichtung unterstützen&quot;
* [3D-Ansicht] Support-Volumenstreuung
* [Graf] Punktknoten
* [Graf] Optimieren des Graf-Renderings durch Zwischenspeichern von Kochergebnissen
* [Voreinstellungen] Ändern Sie den Standardwert für die Begrenzung der Kochgröße auf 8192.
* [Voreinstellungen] Fügen Sie einen Schalter hinzu, um die neue Funktion der Tabulatortaste zu aktivieren/deaktivieren.
* [API] Add SDResource.getPackage()-Methode
* [Iray] Update auf NVIDIA Iray RTX 2019.1.3 SDK (317500.3714)
* [Explorer] Erlaubt das Verknüpfen beliebiger Dateitypen als Ressource im Paket.
* [GradientNode] Drücken Sie ESC, um die Auswahl des Verlaufs abzubrechen.
* [Parameter] Automatische Groß-/Kleinschreibung bei Identifizierungen entfernen
* [Project] Fügen Sie eine Option hinzu, um anzugeben, ob Graf und Ressourcen standardmäßig &quot;In der Bibliothek sichtbar&quot; sind.
* [Vorgaben] Automatische Nadel geänderter Parameter

**Fest:**

* [MDL] Modul kann aufgrund eines Problems mit dem Parametertyp nicht exportiert werden
* [MDL] Gelegt int ist beim Laden nicht sichtbar
* [MDL] Absturz beim MDL-Export
* [MDL] Absturz beim Ändern der Farbe eines Material-Oberflächenknotens
* [MDL] void MDLGraphNodeControllerSelector::updateSelectorCurrentMember(const DataMessage&amp; msg) ist beschädigt
* [Graf] Falsche Link-Thickness in der Graf-Anzeige
* [Graf] Beim Anpassen von Parametern werden zu viele Ungültigkeiten ausgelöst.
* [Graf] Absturz beim Schließen eines Pakets, während zwei Fenster davon geöffnet sind, und bei Verwendung der kontextbezogenen Bearbeitung
* [Funktions-Graf] Beim Schließen der Funktionsansicht wird keine Warnung angezeigt.
* [3D-Ansicht] Absturz bei der 3D-Ansicht-Initialisierung, wenn die Kamera-Projektion als &quot;orthografisch&quot; als Standardzustand der Szene festgelegt ist
* [3D-Ansicht] Post-FX DOF-Aufenthalte in Iray aktiviert
* [2D-Ansicht] Pinselauswahlfenster verschwindet beim Ändern der Pinselgröße
* [2D-Ansicht] Informationenbedienfeld: werden mit einem bestimmten Layout beschnitten
* [2D-Ansicht] Das Bild wird versetzt, wenn das Hauptfenster minimiert und wiederhergestellt wird.
* [Baker] Auswahlliste &quot;Aus Ressource&quot; wird nicht richtig gefiltert
* [Baker] Absturz beim Verketten von Farb-Map aus Mesh- und Normalen-Map aus Mesh-Bakern auf Embree
* [Baker] Krümmung pro Scheitelpunkt Baking führt zu schweren Artefakten
* [Explorer] UDIM-Ressourcen können nicht per Drag-and-Drop in den Explorer importiert werden
* [Explorer] Explorer-Fenster wird beim Verknüpfen von Meshs und Schriften nach dem Verknüpfen ungewöhnlicher Dateiformate nicht korrekt gefiltert
* [Explorer] Ressourcen sind sichtbar, wenn &quot;In Bibliothek anzeigen&quot; auf &quot;Nein&quot; für den Graf festgelegt ist
* [Inhalt] Die Eingaben &quot;Pow&quot; und &quot;clip&quot; sind nicht in der richtigen Reihenfolge.
* [Inhalt] RGBA Merge-Knoteneingaben sind nicht beschriftet
* [Cooker] Ungültige Verbindungen von numerischen Werten werden trotzdem ausgewertet
* [Cooker] Assert beim Verbinden einer Bildeingabe mit einem Eingabewert
* [UI] Der Maus-Cursor bleibt in bestimmten Fällen im Zustand &quot;Skalieren&quot; hängen
* [UI] Beim Rechtsklick in der Paketansicht wird unter Linux nicht das richtige Menü angezeigt
* [Abhängigkeiten] Der Dateipfad der temporären Ressourcen ist nicht korrekt.
* [Abhängigkeiten] Warnung zu fehlenden Bitmapressourcen bleibt nach der Verschiebung aktiv.
* [Bibliothek] Einige Miniaturansichten werden nicht generiert.
* [Library] MDL-Dateien werden in der Bibliothek angezeigt
* [Parameters] Absturz beim leg von Parametern
* [Parameter] Absturz nach dem Neuerstellen eines neuen Elements in der Dropdown-Liste
* [Export] Fehler beim Export von 8K-Stapeln
* [Vorgaben] Absturz beim Anwenden einer Vorgabe mit booleschen Werten in SBS Instanzen
* [Scripting] Der Begrüßungsbildschirm wird weiterhin angezeigt, wenn das Befehlszeilenargument &quot;—quit&quot; verwendet wird.

### 9.1.3 (2019.1.3)

*(Freigegeben: 19. August 2019)*

**Fest:**

* [Baker] Absturz in DXR, wenn die Seitenverhältnisse von Baking-Ausgabe und Skew-Map nicht übereinstimmen
* [Baker] &#39;Ambient occlusion Vom Baker des Meshs gibt falsche Ergebnisse mit Optix oder DXR aus, wenn ein Normalen-Map verwendet wird
* [Baker] Baker &quot;Krümmung&quot; gibt falsche Ergebnisse aus, wenn die Einstellung &quot;Pro Scheitelpunkt&quot; verwendet wird
* [Baker] Fehlermeldungen geben das Backend an, das fehlgeschlagen ist, anstatt die Fehlerursache anzugeben
* [Baker] Absturz bei der Verarbeitung eines Detailzuordnungs-Bakers ohne High-Poly-Mesh
* [Baker] Schrägzuordnung scheint sich nicht auf die gesamte Ausgabe zu auswirken, wenn DXR aktiviert ist
* [Inhalt] mg\_lecks: Typo in Parametername
* [Content] &quot;Shape&quot; gibt eine Kochwarnung zurück
* [Inhalt] Polygon 1 und 2 unterstützen keine zufälligen Funktionen
* [Inhalt] Polygon 1 und 2 können weniger als 3 Seiten haben
* [Inhalt] &quot;Normal&quot; bis &quot;Height HQ&quot; funktioniert nicht korrekt in nicht quadratischen
* [Parameter] Ganzzahl Eingabeparameter: In der Dropdown-Liste werden die Werte nicht angezeigt

### 9.1.2 (2019.1.2)

*(Freigegeben: 2. Juli 2019)*

**Fest:**

* [3D-Ansicht] Der Datenexport mit aktivierter Tiefe des 3D-Ansicht sieht falsch aus
* [3D-Ansicht] Alphakanal von PSD-Bildern ist falsch, wenn Render speichern verwendet wird
* [3D-Ansicht] PNG und PSD werden unterbrochen, wenn die Option &quot;Render speichern&quot; mit Iray verwendet wird
* [3D-Ansicht] Das DDs-Format funktioniert beim Speichern des Renderings nicht
* [Graf] Knoten werden versetzt, wenn Sie Rechts- und Linksklick kombinieren und auf bestimmte Weise ziehen
* [Graf] Das Ändern einer Funktionsinstanz aktualisiert das Knotenergebnis nicht mehr.
* [Graf] Absturz bei der Anzeige des Menüs &quot;Leertaste&quot;
* [Inhalt] Form-Extrudieren: Qualitätsproblem, wenn die Form keine Drehung hat
* [Inhalt] Der Shape-Schlagschatten (und Graustufen) erzeugt keinen Schatten ohne H- und V-Kachelung
* [Inhalt] Normales Problem beim Freistellen von Materialien
* [Baker] JSON-Baker-Vorgaben werden nicht korrekt geladen
* [Baker] Absturz beim Baking führ großer Mesh mit Optix oder DXR (jetzt kann es aufgrund von unzureichendem Vram fehlschlagen, aber es wird nicht Absturz)
* [Bitmap-Editor] Bitmap-Malwerkzeuge versetzen Striche und zeichnen im Strichbegrenzungsrahmen neu
* [Bitmap Editor] Fehlerhafte Bitmap-Malwerkzeuge in OSX
* [UI] Einige Schaltflächenmenüs sind kaum erreichbar
* [UI] Absturz beim Ziehen und Ablegen einer Baker-Instanz
* [SVG] Eingebettete SVG-Bearbeitungswerkzeuge sind unzuverlässig
* Absturz [Parameters] beim Anwenden einer Vorgabe mit booleschen Parametern in einer SBSAR-Instanz
* [Netzwerk] Absturz, wenn ein Fehler in einer SSL-verschlüsselten Verbindung aufgetreten ist

### 9.1.1 (2019.1.1)

*(Freigegeben: 28. Mai 2019)*

**Hinzugefügt:**

* [PythonIntegration] Speichern und Wiederherstellen des Plug-In-Manager-Status
* [Voreinstellungen]&#x200B;[Abhängigkeiten] Fügen Sie eine Option hinzu, um festzulegen, wie der Abhängigkeitsdateipfad gespeichert wird.
* [Inhalt] Flood Fill Mapper: Option &quot;An Formrahmen anpassen&quot; hinzufügen

**Fest:**

* [Inhalt] Flood Fill Mapper: &quot;Drehung Auto-Skalierung&quot; bewirkt das Gegenteil
* [Inhalt] Die Eingabe für &quot;Luminanz\_offset\_map&quot; wird von &quot;Flood Fill Mapper Color&quot; nicht verwendet.
* [Inhalt] Der Flood Fill &quot;Graustufen-Knotenzuordnung&quot; generiert Stepping-Artefakte.
* [Inhalt] Höhenextrusionen können nicht veröffentlicht werden.
* [Parameter] Eingebettete Vorgaben in SBSAR werden nicht in Designer geladen
* [Baker] Der Name des Bakers wird in der Liste &quot;Baker&quot; nicht korrekt angezeigt
* [3D-Ansicht] &quot;Ausgaben in 3D-Ansicht anzeigen&quot; funktioniert nicht für Werte
* [Cooker] Absturz beim Korrigieren eines falschen Parametertyps
* [API] SDResource.setInputPropertyFromId-Funktion funktioniert nicht auf SDSBSCompGraph-Eingabeparametern
* [Updater] einige SBS können in 2019 nicht aktualisiert werden
* [Explorer] Absturz beim Importieren einer bestimmten .obj-Datei
* [PythonIntegration] Backslashes werden bei der Initialisierung von PYTHONPATH unter Windows nicht richtig maskiert
* [UI]-Werteproblem mit einigen Schiebereglern in Bakern
* [Linux] Designer kann unter CentOS &lt; 7.6 nicht ausgeführt werden.

### 9.1.0 (2019.1.0)

*(Freigegeben: 09. Mai 2019)*

**Hinzugefügt:**

* [API] Fügen Sie der SDPackageMGR.loadUserPackage()-Methode den Parameter &quot;updatePackages&quot; hinzu, um zu steuern, ob die Updater beim Laden angewendet werden sollen oder nicht.
* [API] Möglichkeit zum Trennen einer SDC-Verbindung hinzufügen
* [API] Klasse SDSBSARExporter hinzufügen, um ein SDPackage zu veröffentlichen
* [API] Fügen Sie eine SDHistoryUtils-Klasse hinzu, um rückgängig zu machende Befehle zu verwalten
* [API] Hinzufügen einer Graustufen-Eingabeknoten-Definition im Substance Compositing-Graf (sbs::compositing::input\_grayscale)
* [API] Value Eingabeknoten-Definition in Substance Compositing Graf hinzufügen (sbs::compositing::input\_value)
* [API] SDProperty.isFunctionOnly()-Methode hinzufügen
* [API] Unterstützung für benutzerdefinierten Eingabeparameter auf SDSBSCompNode hinzufügen
* [API] Fügen Sie der SDPackageMGR.loadUserPackage()-Methode den Parameter &quot;reloadIfModified&quot; hinzu, um zu steuern, ob ein Paket bei einer Änderung neu geladen werden muss.
* [API] SDPackageMgr.getPackages()-Methode hinzufügen
* [API] Hinzufügen der Möglichkeit zum Abrufen/Hinzufügen/Entfernen von Stammpfaden aus SDModuleMgr
* [API] Abrufen des Puffers &quot;pixel&quot; und der Tonhöhe einer SDTexture
* [API] Abrufen des Zeigers des MainWindow
* [API] Benutzerdefinierte Menüs im Hauptmenü erstellen
* [API] Erstellen benutzerdefinierter DockWidgets im Hauptfenster zulassen
* [API] Verwenden von Objektnamen zum Suchen von Menüs in Symbolleisten
* [API] Bereitstellung eines Systems zur Verwaltung von Anwendungsbenachrichtigungen für die API
* [PythonIntegration] Fügen Sie eine Standard-Umgebungsvariable hinzu, um nach Python-Plug-ins zu suchen
* [PythonIntegration] Hinzufügen von Textsuche und Ersetzen zum Python-Editor
* [PythonIntegration] Instanziieren von Python-Plug-ins beim Start
* [PythonIntegration] Berücksichtigung der PYTHONPATH-Umgebungsvariable
* [PythonIntegration] Erstellen von Symbolleisten in Graf-Widgets zulassen
* [PythonIntegration] Unterstützung von Python-Threads
* [PythonIntegration] Plug-in-Manager hinzufügen (im Menü &quot;Extras&quot;)
* [Inhalt] Normale Vektordrehung: Hinzufügen einer optionalen Bildeingabe, um den Winkel zu steuern
* [Inhalt] Neuer Min/Max-Filter
* [Inhalt] Neuer Filter &quot;Flood Fill zu Index&quot;
* [Inhalt] Neuer Filter &quot;Flood Fill Mapper&quot;
* [Inhalt] Neuer Atlas Splitter-Filter
* [Inhalt] Verbesserung des Planaren Tri-Filters
* [Inhalt] Neuer Non Uniform Directional Warp-Filter
* [Inhalt] Neue Multi-Richtungsverzerrung
* [Inhalt] Neuer Datenfilter
* [Engine] Fxmap: Neues Muster &quot;Abstufung mit Versatz&quot;
* [Engine] Unterstützung für die Verarbeitung einheitlicher Werte (Neuer Wertprozessor)
* [3D-Ansicht]&#x200B;[Baker] Verbessern der Leistung OBJ Laders
* [3D-Ansicht] Die Ebenenabstände des Kameras-Clips erhöhen
* [Voreinstellungen] Hinzufügen von Einstellungen für Baker
* [Graf] Schnellere Invalidierung durch Vermeiden von Zeichenfolgenvergleichen
* [MDL] Unterstützung von MDL-Arrays
* Verbesserungen an der Benutzeroberfläche für die Auswahl von [UI]-Enginen
* [Iray] Upgrade auf Iray SDK 2018.1.4
* [Abhängigkeitsmanager] Verwenden Sie den &quot;letzten Pfad&quot;, wenn eine Ressource verlagert wird.
* [Kochen] Unterstützung von Boolesche Wert-Labels im Unterschrank hinzufügen
* QT 5.12.2 integrieren

**Fest:**

* [Graf] Verbindungen werden unterbrochen, wenn der Name der Eingabe geändert wird
* [Graf] Beim Anpassen von Parametern werden zu viele Ungültigkeiten ausgelöst.
* [Graf] Die Aktion &quot;In Zwischenablage kopieren&quot; funktioniert nicht, wenn wir mit der rechten Maustaste auf ein Abzeichen klicken
* [Graf] Das Verschieben eines Rahmens mit Alt wird nicht in der SBS-Datei gespeichert.
* [MDL] Farbprofil wird im MDL-Editor nicht automatisch aktualisiert
* [MDL] Absturz beim Exportieren eines Moduls, das ein bestimmtes Setup enthält
* [MDL] Fehler beim Exportieren eines MDL-Diagramms, das ein LightProfile oder eine MBSDF-Ressource enthält.
* [UI] Verknüpfungen werden nicht mehr in Kontextmenüs angezeigt
* [UI] Gleitendes Fenster wird nach einem Neustart andockfähig
* [Scripting] Abbrechen-Option funktioniert nicht im Python-Editor
* [Skripterstellung] &quot;Yes to all&quot;-Option im Speichermenü funktioniert nicht
* Die Dropdown-Liste [Parameter] wird nach dem Kopieren nicht korrekt angezeigt
* [Explorer] Verlagernd Ressourcen sollten standardmäßig den zuletzt verlagert Pfad öffnen.
* [Bibliothek] Der Inhalt der Bibliothek wird beim Wechsel von einer Version zu einer anderen immer neu erstellt.
* [Library] Importierte Bitmaps werden beim Speichern ungültig.
* [Iray] Der Tangente-Speicherplatz wird nicht korrekt berechnet/falsche Normalzuordnung
* [Funktion] Absturz oder Fehler beim Erstellen eines neuen Grafen aus der Auswahl
* [API] Standardwert von Eigenschaften ist nicht definiert

## Version 8

### 8.3.4 (2018.3.4)

*(Freigegeben: 12. April 2019)*

**Hinzugefügt:**

* [Inhalt] Normaler Transformieren/Material Transformieren: Fügen Sie eine Option hinzu, um die Transformation &quot;Skalieren&quot; und &quot;Neigen&quot; zu aktivieren

**Fest:**

* [Inhalt] Der Wirbelfilter funktioniert nicht ordnungsgemäß, wenn zufällige Funktionen in Parameterfunktionen verwendet werden
* [Inhalt] Normaler Transformieren/Material Transformieren: Normal wird nach einer Skalierungstransformation nicht normalisiert
* [Inhalt] Wirbel gibt falsche Ergebnisse aus, wenn der Betrag zufällig ist
* [Graf] Absturz beim Ziehen einer Ausgabe mit gedrückter Umschalttaste und anschließendem Umschalten auf Strg-Ziehen
* [Graf] Absturz beim Bearbeiten von Teilungspunkten
* [Graf] Leistungseinbußen bei der Anzeige von Knotenkennzeichen
* [Skripterstellung] Die Verwendung benutzerdefinierter Aktionen kann nach 30 Sekunden einen Absturz verursachen
* [Voreinstellungen/Projekte] Aktivierte Skripte aus allen Projekten sollten ausgeführt werden (im Abschnitt &quot;Skripterstellung&quot;).
* [MDL] Absturz beim Verknüpfen eines MDL-Diagramms mit einem anderen MDL-Diagramm
* [Parameter] Knoten werden nicht aktualisiert, nachdem der Graf auf einen zufälligen Startwert für einen freigelegte Parameter festgelegt wurde
* [PSD] Das Zuweisen von Farbknoten ändert die Größe der Ebenenminiaturen, das Zuweisen eines Graustufenknotens ändert sich nicht
* [API] Unbehandelte Ausnahme mit SDNode.getPropertyValueFromId()

### 8.3.3 (2018.3.3)

*(Freigegeben: 19. Februar 2019)*

**Fest:**

* [Inhalt] PBR-Basismaterial-Ausgaben haben nicht den richtigen Gruppennamen

### 8.3.2 (2018.3.2)

*(Freigegeben: 19. Februar 2019)*

**Hinzugefügt:**

* [Baker] Fügen Sie eine Beschriftung hinzu, die die aktuelle Suffixeinstellung für &quot;Nach Name abgleichen&quot; angibt.

**Fest:**

* [Graf] Absturz beim Bearbeiten von Teilungspunkten
* [Graf] Ungültigkeitsproblem, wenn die Bittiefe des Eingabeknotens geändert wird
* [Graf] Optionen zur Berechnung von Miniaturansichten funktionieren nicht mehr
* [Graf] Unter dem Breadcrumb wird ein leerer Bereich mit einem bestimmten UI-Layout angezeigt.
* [Graf] Verknüpfungsstil ist im Kontext falsch
* [Graf] Miniaturansichten werden in Funktions-/MDL-Grafen auf Hi DPI-Bildschirmen nicht korrekt angezeigt
* [Inhalt] Überblendung der Formaufteilung: Keine Option zum Angeben der Normalen-Map-Format
* [Inhalt] Rechtschreibfehler in der QuickInfo zur lineare Interpolation
* [Inhalt] Der normale Transformieren verarbeitet die Spiegelungs- und Neigungstransformation nicht richtig
* [Inhalt] Farbverlauf axial, radial, kreisförmig unterstützen keine zufälligen Funktionen
* [Inhalt] Radialer Verlauf funktioniert nicht korrekt in nicht quadratischen
* [API] output\_Exporter.sbs muss immer aktualisiert werden, wenn das export\_output-Skript verwendet wird
* [API] Absturz nach Verwendung des Skripts export\_output
* [API] Fehler beim Festlegen des numerischen Werts von Anmerkungen für Compositing-Graf-Eingaben.
* [Explorer] Zufälliger Absturz beim Speichern eines Projekts
* [Explorer] Kann SBS mit Großbuchstabenerweiterung nicht öffnen
* [UI] Fenstergröße &quot;Neue Substance&quot; ist nicht dauerhaft
* [UI] Kontextmenü in der Funktionsinstanz stimmt nicht mit dem Compositing-Graf überein
* [Baker] Absturz beim Öffnen der Baker auf einem bestimmten Mesh
* [Baker] Falsche Berechnung für DXR Baker, wenn UVs einen 0 Ordinatenwert haben
* [Updater] Absturz beim Abbrechen des Updaters
* [3D-Ansicht] Die UVs der Sphere Primitive werden um 1 Einheit versetzt.
* [Cooker] Zufälliger Dithering beim Kochen von Bitmaps
* [Player] Schaltflächen zur Fenstersteuerung sind klein
* [Player] Schaltflächensymbole sind defekt

### 8.3.1 (2018.3.1)

*(Freigegeben: 20. Dezember 2018)*

**Hinzugefügt:**

* [API] Add SDConnection.getOutputProperty() and SDConnection.getOutputPropertyNode()
* [API] Dokument über alle Ressourcendefinitionen hinzufügen
* [API] SDSBSCompNode-Anmerkungseigenschaft &quot;visibleif&quot; zur Konsistenz in &quot;visible\_if&quot; ändern

**Fest:**

* [Graf] Wenn Sie die TAB-TASTE ein zweites Mal drücken, wird das Knotenmenü nicht geschlossen
* [Graf] Datenabzeichen funktionieren in einigen Situationen nicht richtig
* [Graf] Schreibgeschützte Pakete können geändert werden.
* [Baker] Die Fortschrittsleiste agiert beim Laden einer sehr seltsamen High-Poly-Mesh
* [Baker] Artefakte auf Mesh mit nach innen gerichteten Normalen
* [Baker] Baker-Ausgabe und Parameter-Widget können nicht entfallen
* [Explorer] 3D-Ressourcen werden beim Öffnen eines Pakets geladen
* [CmdLineArgs] &quot;—news hide\_changelog:true&quot; funktioniert nicht mehr.

### 8.3.0 (2018.3.0)

*(Freigegeben: 05. Dezember 2019)*

**Hinzugefügt:**

* [Graf] Hinzufügen eines Breadcrumbs beim Bearbeiten von untergeordneten Grafen/Funktionen
* [Graf] TAB als Tastaturbefehl hinzufügen, um das &quot;Knotenmenü&quot; zu starten
* [Graf] Knotenmarkierung für übergeordnete Auswahlknoten
* [Graf] Fügen Sie Strg+E als Tastaturbefehl hinzu, um die Pixelprozessor-Funktion und Untergraphen zu öffnen.
* [Graf] Verbinden Sie den neuen Knoten mit der ersten sichtbaren Ausgabe des ausgewählten Knotens.
* [Graf] Knoten &quot;Abzeichen&quot; hinzufügen
* [Graf] Hinzufügen einer Warnung auf Kompositionsknoten über Kennzeichen
* [Graf] Fügen Sie die Möglichkeit hinzu, einen Knoten anhand seines Namens, seiner Attribute oder seiner UID zu suchen.
* [API] Erstellen und Ändern von Daten zulassen
* [API] Exportieren von SDPackage und SDMDLGraph in MDL-Modul zulassen (siehe SDMDLExporter)
* [API] Abrufen aller Knoten, Enumerationen und Strukturdefinitionen zulassen (siehe SDModuleMgr)
* [3D-Ansicht] Wechseln zu Cubemaps für den OpenGL-Renderer
* [3D-Ansicht] Exportieren eines linearen HDR-Bildes beim Speichern in .exr oder .hdr
* [Baker] Integration DXR Raytracing-Technologie
* [Iray] Iray SDK 2018.1 integrieren
* [Engine] SSE (CPU)-Engine-Unterstützung für HDR-Gleitkommabildverarbeitung
* [Engine] Fügen Sie eine Befehlszeilenoption (—gpu x) hinzu, um das dem Substance-Engine zugeordnete GPU-Gerät anzugeben.
* [Inhalt] Neuer PBR-Rendering-Knoten
* [UI] Registerkarten und Titelleiste überarbeiten
* [Abhängigkeitsmanager] Aktualisierung der Abhängigkeitsliste verhindern, wenn Benutzeraktionen keine Abhängigkeiten betreffen

**Fest:**

* [Graf] Absturz beim instanziieren eines Grafen in sich selbst
* [Graf] Duplizierter Knoten ist nicht ausgewählt.
* [Graf] Computing-Problem bei Verwendung derselben Knoteninstanz in 2 verschiedenen MDL-Diagrammen
* [Graf] Die Z-Taste sollte die Szene in der Mitte des Ansichtsfeldes zentrieren.
* [Graf] Farbraum in den Verbindungsregeln ignorieren, wenn Material-Link verwendet wird
* [Graf] Vermeiden Sie das Öffnen von Ausgaben in der 3D-Ansicht, wenn Sie einen Graf in conli öffnen
* [Graf] Das Einfügen von Knoten ist langsam, wenn &quot;Neuen Knoten öffnen&quot; aktiviert ist
* [3D-Ansicht] Assert beim Ziehen und Ablegen eines bestimmten Meshs
* [3D-Ansicht] UV-Skalierung aktiviert funktioniert nicht auf dem Höhen-Map
* [Inhalt] Tri-Planar: Verschiedene Probleme in Bezug auf Achse und transformieren
* [Inhalt] Steigung Weichzeichnen Graustufen: eine der Samples nicht die richtige Füllmethode hat, wenn min oder max verwendet wird
* [Inhalt] Verlauf linear 2 falsch Ergebnis bei niedriger Auflösung
* [API] SDPackage.findResourceFromUrl() kann auch Ressourcen abrufen, die sich in einem anderen SDPackage befinden.
* [API] SDPackage.getChildrenResources() gibt immer das erste Element im nicht rekursiven Modus zurück.
* [API] [Dokumentation] Aufzählungen, Strukturen im Ordner &quot;generiert&quot; werden in der Dokumentation nicht wiedergegeben
* [UI] Die 2D-Ansicht sollte nicht eingeschränkt werden.
* [Verlauf] Absturz beim Auswählen auf Mac
* [Explorer] Absturz beim Schließen und erneuten Öffnen eines Grafen
* [Mac] Farbwähler funktioniert nicht auf mehreren Bildschirmen
* [Parameter] Drehfeld für Parameter der Ganzzahl funktioniert nicht
* [Cooker] Absturz beim Erstellen bestimmter Knoten unter OSX 10.13
* [Kurvenfilter] Tasten und Kontrollpunkte können mit einem Wert von -0,0 oder einem merkwürdigen Wert von &quot;fast null&quot; im Kurveneditor enden.
* [2D-Ansicht] Positions-Widget ist für Graf von sbsar nicht verfügbar
* [PSD] Ebenenproblem nach Export mit Abhängigkeiten

### 8.2.2 (2018.2.2)

*(Freigegeben: 04. Oktober 2019)*

**Fest:**

* [Inhalt] Der Formschatten funktioniert nicht ordnungsgemäß, wenn die Kachelung deaktiviert ist
* [Inhalt] Flutfüllung in Zufallsgrau/Farbe funktioniert in einigen Fällen nicht richtig
* [Inhalt] Flood Fill ist nicht korrekt in nicht quadratisch
* [Inhalt] Flood Fill zu Farb-/Graustufendarstellung funktioniert nicht
* [Inhalt] QuadTransform ist in der CPU zackig
* [Inhalt] Sternform gibt eine Kachelung &quot;Keine Kachelung&quot; aus
* [Inhalt] Shape Splatter Überblendung Farbausgabe absolut 32f Bittiefe
* [Inhalt] Die Shape Splatter Überblendung Color kann lange berechnet werden, wenn ihr Format nicht auf 32F festgelegt ist
* [Graf] Absturz beim Verknüpfen eines Bildes als Eingabe einer Fx-Map, während die Iterate-Eigenschaften angezeigt werden
* [Graf] Das Timing scheint beim Bearbeiten von Graf im Kontext falsch zu sein
* [Graf] Zufälliger Absturz beim Speichern von Graf
* [Graf] Materialmodi funktioniert nicht mit sbsar
* [3D-Ansicht] Die Material-Zuweisung wird nicht korrekt wiederhergestellt.
* [3D-Ansicht] Einige Einstellungen für die 3Dview-Statusdatei werden nicht korrekt geladen
* [2D-Ansicht] Alpha-Anzeige immer schwarz
* [2D-Ansicht] Die Schaltfläche &quot;Bild in Graustufen anzeigen&quot; funktioniert nicht für Bilder mit Alpha
* [UI] Abhängigkeitsmanager-Lawn beim Start, auch wenn er nicht in Mac aktiviert ist
* [UI] Einige Schaltflächen führen Aktionen aus, auch wenn die Maus außerhalb des Fensters losgelassen wird
* [API] Absturz beim Versuch, ein Arrayelement außerhalb des Bereichs des Arrays zu halten, aus dem er stammt
* [MDL-Diagramm] Knotenvorschau auf dem Kopf
* [MDL-Diagramm] Versatz des Vorschauknotens ist anders als in der 3DView
* [Konsole] Die Leistung wird sehr langsam, wenn die Konsole viele Meldungen enthält.
* [Console] Qt-Warnungen beim Starten von Designer unter CentOS
* [FX-Map] Absturz beim Löschen von Verknüpfungen zwischen Eingaben und FX-Map
* [Funktionen] Ein Zeichenfolgentypknoten kann nicht als Ausgabe in der Funktionsressource festgelegt werden.
* [Voreinstellungen] Das Menü &quot;Voreinstellungen&quot; enthält keinen Fokus. Der Benutzer kann beim Scrollen versehentlich einen Wert ändern.
* [FX-Map] Eingabebild Index-Kombinationsfeld wird beim Hinzufügen/Entfernen von Eingaben nicht korrekt aktualisiert
* [Abhängigkeiten] Absturz beim Löschen von UDIM-Ressourcen, die in einem Graf verwendet werden
* [API] SDLocationContext.getCurrentGraph() gibt immer null zurück.
* [Publish] Falsche URL für Substance Player-Downloadseite

### 8.2.1 (2018.2.1)

*(Freigegeben: 17. August 2018)*

**Hinzugefügt:**

* [UI] Fügen Sie eine Nachricht in der Taskleiste hinzu, wenn die Kontextbearbeitung aktiviert ist
* [Voreinstellungen] Umformung der Optionsbeschriftung &quot;Im Kontext bearbeiten&quot;

**Fest:**

* [Graf] Einfügen ohne Link-Tastaturbefehl funktioniert im Compositing-Graf nicht
* [Graf] Die Invalidierung ist sehr lang, wenn die Kontextbearbeitung aktiviert ist
* [Graf] Absturz beim Verknüpfen von Knoten
* [Graf] Neuverknüpfen von Absturz
* [Graf] Absturz bewegt Rahmen
* [Graf] Absturz beim Wechseln von UVTile im Graf und Mesh ist nicht mehr udim
* [Graf] Absturz bei Verwendung von Strg+z nach dem Einfügen von Knoten
* [Graf] Übergeordnete Knoten auswählen ist sehr langsam
* [Baker] Durch Verschieben von Karten nach oben/unten kann der Benutzer die Größe der Zeile ändern
* [Baker] Pfad zum Speichern oder Laden der Voreinstellung wird nie gespeichert
* [Baker] Käfig wird auch dann verwendet, wenn er nicht im Fenster &quot;Baking&quot; ausgewählt wurde
* [Baker] Verzerrungskorrektur funktioniert nicht richtig
* [Baker] Sehr langsame Performance, wenn ein negativer UV-Bereich angezeigt wird
* [Baker] Durch Klicken auf die Schaltfläche Abbrechen wird das Laden des Meshs nicht abgebrochen.
* [Baker] Mit einem Käfig kann nicht Baking geführt werden, wenn die Skew-Map leer ist und auf &quot;true&quot; festgelegt ist
* [Inhalt] Flood Fill ist in 4K langsam
* [Inhalt] Funktion &quot;Linear zu sRGB&quot; ist defekt
* [Inhalt] Kachel Zufälliger Graustufen-Hintergrund wird von einem float4 anstelle eines float gesteuert, verhindert Kochen
* [Inhalt] Formaufteilung: Position/Vektorzuordnungsvervielfacher funktioniert nicht richtig
* [Skripterstellung] Strg + o funktioniert nicht im Python-Editor
* [Scripting] Der Python-Editor fragt auch nach dem Schließen immer wieder nach
* [Skripterstellung] Einfrieren beim Erstellen mehrerer neuer Skripte
* [UI] Symbole in der Bibliothek sind verpixelt
* [UI] Standardmäßig schwebende Bedienfelder verhalten sich nicht korrekt.
* [Explorer] Absturz beim Importieren eines Meshs unter CentOS
* [Explorer] UDIM-Mesh wird zweimal geladen
* [Cooker] Kein Timing für Knoten im Kontext
* [Cooker] Stapel-Überlauf beim Kochen
* [Lizenz] Fehlerhafte Authentifizierung mit gültigen Anmeldedaten
* [Lizenz] Gleitende Lizenz wurde mehr als einmal für denselben Benutzer gemeldet.
* [3D-Ansicht] Der V-Standardwert des UV tile-Materials ist falsch
* [3D-Ansicht] Leistungsrückgang gegenüber 2018.1.x
* [Voreinstellungen] Absturz bei der Verwendung einer Konfigurationsdatei von einem Server
* [Library] Absturz Löschen eines Filters innerhalb der Library
* [SVG] Abhängigkeitsproblem bei Verwendung des Alias
* [Ebenen] 32-BitHDRBitmaps bringen den Leveleditor zum Blinzeln, während die Widgetposition verschoben wird
* [PSD] Das Fenster für die verknüpfte Import-PSD wird zweimal angezeigt
* [Iray] Szene wird aktualisiert, wenn eine deaktivierte Anzeige geändert wird
* [MDL] Absturz beim Löschen aller Knoten einer MDL-Vorlage
* [Engine] Riesiger Versatzbetrag in FX-Map kann SD einfrieren
* Crashpad-Abstürze beim Start
* Python-Umgebungsvariable macht Designer beim Start zum Absturz

### 8.2.0 (2018.2.0)

*(Freigegeben: 19. Juli 2018)*

**Hinzugefügt:**

* [UI] Neue Formatvorlage
* [UI] Neue Regler
* [UI] Schwebende Fenster wirklich schwebend machen
* [UI] Layout des Fensters &quot;Voreinstellungen&quot; ändern
* Bibliothek [UI]: Filterleiste herausnehmen
* Bibliothek [UI]: Auswahlauswahlanzeigeüberlagerung entfernen
* [UI] Hinzufügen einer Meldung in der Taskleiste, wenn die Anwendung ein Paket automatisch speichert
* [UX] Eigenschaften: Menüs &quot;function&quot; und &quot;reset to default&quot; zusammenführen
* [Inhalt] Neue Formaufteilungsknoten (+ Begleitfilter)
* [Inhalt] Hinzufügen von Flood Fill zu Farb-/Graustufenfiltern
* [Inhalt] Unterstützung für neue Flood Fill: Stützformen mit Löchern
* [Inhalt] Flood Fill zu Verlauf: Hinzufügen der Steigung- und Winkelbildeingabe
* [Inhalt] Optimieren des Filters &quot;Auto-Level&quot;
* [Inhalt] Neuer Formextrusionsfilter
* [Inhalt] Material Transformieren: Unterstützung für gedrehte Normalen-Map hinzufügen
* [Inhalt] Neue Filter &quot;Normale Vektordrehung&quot; und &quot;Normale Transformieren&quot;
* [Inhalt] Normal normalisieren: die Ergebnisqualität zu verbessern.
* [Inhalt] Neuer Transformieren Trapezfilter
* [Inhalt] Neuer Quad Transformieren-Filter
* [Inhalt] Halbkugelmuster zum Formknoten hinzufügen
* [Inhalt] Hinzufügen neuer Farbverläufe mit Steuerelementen in der 2D-Ansicht
* [Inhalt] Hinzufügen der UV-Ausgabe zum Knoten &quot;Cube GBuffers&quot;
* [Graf] Rahmen: Titeltext ignorieren, der größer als das Auswahlfeld für den Rahmen ist
* [Graf] Unterstützung für in der Kontextausgabe von untergeordneten Grafen hinzufügen (experimentell)
* [Graf] Das Erstellen von Rahmen/Kommentar sollte sich auf den Knoten unter dem Cursor auswirken, wenn RMB verwendet wird
* [Graf] Rahmen: Titeltext ignorieren, der größer als das Auswahlfeld für den Rahmen ist
* [Graf] Vorhandene Registerkarte wiederverwenden, wenn eine bereits geöffnete Funktion geöffnet wird
* [Graf] Erstellen Sie eine neue Registerkarte, wenn &quot;Open Reference&quot; verwendet wird.
* [Graf] Funktion: keine Funktionseigenschaften anzeigen, wenn auf den Hintergrund geklickt wird
* [Parameter] Schaltfläche &quot;Leg&quot; aus fxmap-Grafen entfernen
* [Parameter] Ebene: Schaltfläche &quot;Umkehren&quot; hinzufügen
* [Parameter] Erweitern Sie die Gruppe &quot;Eingabeparameter&quot; beim Erstellen eines neuen Eingabeparameters.
* [Eigenschaften] Fügen Sie die Paket-URL-Informationen in den Graf-Attributen hinzu
* [Eigenschaften] Erhöhen Sie die Größe des Beschreibungsfelds für Ausgabeknoten
* [Eigenschaften] Erlaubt die Eingabe von &quot;Pro Pixelfunktion&quot; des Pixelprozessors auch für schreibgeschützte Pakete.
* [Skripterstellung] Neue Python-API/neuer Python-Editor (erste Iteration)
* [Baker] Optimieren des Geometrietransfers während des Renderns
* [3D-Ansicht] Wechsel zum OpenGL-Kernprofil
* [3D-Ansicht] Unterstützung von Tesselation/Versatz auf Mac
* Funktionsressource: Listen-Bildeingaben in Samplerknoten

**Fest:**

* [Graf] Absturz beim Verknüpfen eines Knotens mit einem anderen
* [Graf] Das Abrufen von Variablen in der Zufallswert-Startfunktion des Grafen funktioniert nicht
* [Graf] Absturz beim Ziehen und Ablegen von Rauschen in einem Graf
* [Graf] Absturz beim Öffnen eines bestimmten Grafen
* [Inhalt] Das Ergebnis unterscheidet sich zwischen Kachelzufälliger Farbe und Graustufen
* [Inhalt] Kachel zufällig: Ergebnisänderungen beim Ändern des &quot;Symmetrie-Zufallsmodus&quot;
* [Inhalt] Edge Detect funktioniert nicht mit nicht quadratischen Auflösungen
* [Baker] Artefakte beim Baking führ von Krümmungen mit einem UDIM-Mesh
* [Baker] Ambient occlusion-Map vom Mesh wird bei Verwendung einer Normalen-Map invertiert
* [Baker] Die Liste der UV-Satz sollte auf verfügbare UV-Satz beschränkt werden.
* [Explorer] Absturz beim Löschen von Ressourcen während des Bakings
* [Transformieren2D] Absturz beim leg der Parameter &quot;Mip-Map&quot; und &quot;Hintergrundfarbe&quot;
* [Transformieren2D] Fehlverhalten beim leg einer Transformieren Mipmap-Stufe
* [PSDExport] PSD Exporter exportiert Graustufen 32F nicht korrekt
* [2D-Ansicht] Histogramm-Berechnung funktioniert nicht mit 16F-Knoten
* [PSD] Verknüpftes PSD ist defekt
* [Cooker] Funktion im Parameter &quot;outputsize&quot; wird nicht korrekt ausgewertet
* [Export] Der Ausgabepfad für den Export sollte mit dem Paketpfad übereinstimmen.
* [Export] Der Exportpfad wird nicht mit einem leeren Muster gespeichert
* [Vorlagen] Fehlende Gruppe für Position in Painter-Vorlage
* [Help] Befehlszeilenhilfe zeigt in Mac keine —news an
* [Abhängigkeiten] Das doppelte Exportieren nach dem Ändern eines Ordnernamens funktioniert nicht

### 8.1.2 (2018.1.2)

*(Freigegeben: 31. Mai 2018)*

**Hinzugefügt:**

* [3D-Ansicht] Einstellung des Standard-Lichtzustands in den Projekteinstellungen zulassen
* [Versionskontrolle] Entfernen Sie die Zeitüberschreitung von 30s beim Aufruf der Python-Skripte

**Fest:**

* [Content] Fraktalsumme Basis: Falsches Ergebnis mit der dritten Ebene (neuer Graf wurde hinzugefügt)
* [Inhalt] 3D Perlin Rauschen Fraktal wird auf 32 Bit erzwungen
* [Inhalt] Verlauf Linear 3 gibt bei Verwendung einer ungleichmäßigen Größe nicht das richtige Ergebnis.
* [Inhalt] Normal Sobel unterstützt keine Optionen zur Kachelung
* [Inhalt] Checker\_1 ist auf 8 Bit gezwungen
* [Inhalt] Multiangle to Normal: interne Berechnung
* [Inhalt] Stripe-Muster unterstützt keine negativen &quot;Shift&quot;-Werte (Engine-Absturz)
* [MDL] Absturz beim Öffnen eines bestimmten MDL-Projekts
* [MDL] MDL-Diagramm wird nach einem Closed/Reopen-Vorgang nicht berechnet
* [Exportieren] Ausgaben nicht zugewiesener Graf werden mit dem Stapelwerkzeug exportiert
* [Exportieren] Beim Exportieren von C16F in EXR wird Graustufenbild erzeugt
* [Baker] Neigungsfunktionen sind in der Benutzeroberfläche beim Baking führ mit einem Käfig nicht deaktiviert
* [Baker] Absturz, wenn der Käfig keinen entsprechenden UV-Satz hat
* [Cooker] bscooker: Kochfehler in Zusammenhang mit &quot;blend\_switch.sbs&quot;
* [Cooker] Veröffentlichter Graf wird nicht korrekt gerendert
* [Engine] Transformation 2D: Maskenfarbe ist nicht korrekt
* [Explorer] Absturz beim erneuten Importieren eines FBX Meshs
* [Color Widget] Graustufen-Farbwähler wählt nur den roten Kanalwert aus
* [3D-Ansicht] Verwendung &quot;textcoordN&quot; funktioniert nicht mehr
* [Iray] Normalen-Map wird zweimal für Dielektrika angewendet

### 8.1.1 (2018.1.1)

*(Freigegeben: 12. April 2018)*

**Hinzugefügt:**

* [3D-Ansicht] Standardbereich des &quot;Tesselierungsfaktors&quot; auf [0, 16] setzen

**Fest:**

* [3D-Ansicht] Seltsames visuelles Artefakt mit bestimmter AMD-GPU
* [3D-Ansicht] Einfrieren mit bestimmten AMD-GPUs
* [3D-Ansicht]&#x200B;[Baker] Generierte Normale von .obj haben harte Kanten in der UV-Naht
* [3D-Ansicht] Absturz bei der Berechnung von sphärischen Oberwellen
* [Baker] Ressource kann nicht als &quot;eingebettet&quot; festgelegt werden
* [Baker] Absturz beim Baking
* [Baker] Das Baking von zwei verschiedenen Kartenversionen vom UDIM-Mesh ist unterbrochen
* [Baker] Absturz beim Wechseln zwischen kontextabhängigem und nicht kontextabhängigem Graf
* [Baker] Wenn der gleiche Baker zweimal verwendet wird, werden sie synchronisiert
* [Baker] Das Umbenennen des Makros $(custom) verhindert ein ordnungsgemäßes Baking
* [Baker] Das Aktualisieren einer durch Baking erzeugte Map sollte die Benutzeroberfläche blockieren.
* [Baker] Alle durch Baking erzeugte Map aktualisieren erstellt leere Ressourcen.
* [Baker] Durch Drücken der &quot;Eingabetaste&quot; zur Bestätigung eines Parameterwerts wird der hohe Poly-Wert entfernt.
* Tile Generator [Inhalt]: Fehler &quot;Drehung zufällig&quot;, wenn X- und Y-Betrag unterschiedlich sind
* [Inhalt] Einige Schmutz Maps enthalten Phantom-Instanzen
* [Inhalt] Cube 3d: Verwenden von Zufallsfunktionen in Parametern führt nicht zu einem erwarteten Ergebnis
* [Inhalt] Fraktale Rauschen werden nicht korrekt gerendert, wenn die Quadratische Ausbreitung deaktiviert ist
* [Inhalt] Zellen 2 und Zellen 4 verhalten sich nicht korrekt, wenn die Quadratische Ausbreitung deaktiviert ist
* [Graf] Beim Aktualisieren einer Subsar-Instanz wird ein Phantom-Graf erstellt.
* [Graf] Zuweisung durch Rechtsklick sollte das Untermenü &quot;UV tiles&quot; für Nicht-UDIM-Mesh nicht anzeigen
* [Graf] Der erneut veröffentlichte Unterabschnitt wird nicht korrekt aktualisiert.
* [Graf] Knoten werden bei Ressourcenänderungen nicht korrekt ungültig.
* [Cooker] Der Parameter &quot;Premult-Alpha-Überblendung&quot; wird nicht korrekt von sbsar abgerufen.
* [Cooker] Pegelfilter klemmt Werte nicht, wenn sie in einem SBSAR gekocht werden
* [Cooker] Impliziter transformieren wird vor FX-Map-Knoten ausgeführt
* [Explorer] Durch Drücken der Entf-Taste auf einem Paket wird der Benutzer gefragt, ob er es löschen möchte
* [Explorer]&#x200B;[Baker] Problem Verlagert
* [Kurve] Zufälliger Absturz beim Bearbeiten von Tasten im Kurveneditor
* [MDL] Gamma-Typ wurde nicht korrekt für die benutzerdefinierte Verwendung festgelegt
* [Parameters] Absturz, der einen Parameter mit derselben Identifizierung wie eine bestehende Eingabe legt
* [Eigenschaften] Die Verwendung der Ausgabe wird ohne Berücksichtigung der Groß-/Kleinschreibung bearbeitet

### 8.1.0 (2018.1.0)

*(Freigegeben: 09. März 2018)*

**Hinzugefügt:**

* [Baker] Optimieren des Bakings mit hohen Poly-Werten
* [Baker] Verbessern des Ergebnisses bei Nähte für den Baker von Krümmungen
* [Baker] Baking Maps für UDIM-basierten Mesh
* [Baker] Hinzufügen einer dedizierten 2D-Ansicht im Fenster &quot;Baker&quot;
* [Graf] Unterstützung für UDIM
* [Graf] Optimieren der Leistung von Cookern
* [Graf] Verbessern der Generierungsgeschwindigkeit von Knoten-Miniaturansichten
* [Graf] Knotencache nur für geöffnete Graf beibehalten
* [Graf] Fügen Sie die Symbolleiste im Compositing-Graf hinzu, um den Miniaturansichtserstellungsmodus zu steuern.
* [3D-Ansicht] Hinzufügen eines Geometriecaches zum Optimieren der Anzeige von High-Definition-Meshs
* [3D-Ansicht] Unterstützung UDIM-Anzeige (aktuelle Kachel anzeigen)
* [3D-Ansicht] Abgerundeten Cube mit einheitlicher Topologie aktualisieren
* [3D-Ansicht] Vermeiden Sie es, ständig Szene zu sparen
* [Inhalt] Hinzufügen von 3D-Rauschen (Perlin, Perlin Fraktal, Worley, Simplex)-Knoten
* [Inhalt] Knoten &quot;3D-Volumenmaske hinzufügen&quot;
* [Inhalt] Knoten &quot;3D Linear gradient&quot; hinzufügen
* [Content] Knoten &quot;3D-Cube-Puffer&quot; hinzufügen (nützlich zur Vorabvisualisierung von 3D-basierten Knoten)
* [Inhalt] 3D-Knoten &quot;Planare Projektion&quot; hinzufügen
* [Inhalt] Radialen Weichzeichnungsfilter hinzufügen
* [Parameter] Anzeige der Bildeingabe-/-ausgabeeigenschaften in den Eigenschaften des Grafen
* [Parameter] Edition des Ressourcenpfads zulassen
* [Engine] Unterstützung von bis zu 8K-Texturen mit dem CPU (SSE2)-Engine
* [Engine] Graustufen-Konverter darf HDR. Gewichte für HDR. Engine verwenden
* [Voreinstellungen] Fügen Sie eine Option hinzu, um die automatische Konvertierungsknotenerstellung zu deaktivieren.
* [Voreinstellungen] Legen Sie die Standardkomprimierung für png auf &quot;Beste Geschwindigkeit&quot; fest.
* [UI] Unterstützung für HTML-Link in den Graf-Eigenschaften
* [UI] Die Schaltflächen &quot;Ja/Nein/Abbrechen&quot; im Dialogfeld zur Speicherbestätigung zentrieren
* [Explorer] Mesh-Hierarchieanzeige verbessern
* [Iray] Iray SDK 2017.1.4 integrieren

**Fest:**

* [Baker] Durch Hinzufügen eines Makros im Ausgabenamensfeld wird es nicht an der Cursorposition hinzugefügt
* [Baker] Es werden keine Materials in der Liste angezeigt, wenn das Objekt kein Material enthält.
* [Baker] Durch Drücken der Eingabetaste zum Bestätigen der Baker-Parameter wird ein Dropdown-Menü geöffnet.
* [Baker] Baking führend Texturen sollten keine Befehle im Stapel &quot;Rückgängig&quot; generieren.
* [Baker] Absturz, der eine Transferierte Textur aus Mesh Baking führe, ohne eine Textur anzugeben
* [Explorer] &quot;Speichern unter&quot; sollte den vorhandenen Dateinamen anstelle des ersten Ressourcennamens verwenden.
* [Explorer] Falsches Verhalten beim Ziehen und Ablegen einer Ressource von einem Paket in ein anderes
* [Explorer] Mit der rechten Maustaste sollten die Daten nicht in den Eigenschaften geöffnet werden.
* [Explorer] Symbol von Szenen hat nicht den richtigen Hintergrund
* [Graf] Strg + D funktioniert unter Linux nicht
* [Graf] Mehrfachverknüpfungsfunktion kann manchmal nur einen Link schließen
* [Graf] Strg+Umschalt+D sollte nur externe Links entfernen, keine internen Links
* [Graf] Verknüpfung zwischen Graustufen und Farbe ist nicht korrekt
* [3D-Ansicht] Eine Ressource kann nicht als env-Map festgelegt werden.
* [3D-Ansicht] Mesh-Info-Shader zeigt Ergebnisse nicht im richtigen Farbraum an
* [Parameter] Nicht exponierbare Parameter können weiterhin mit STRG+P exponiert werden.
* [Parameter] Textfelder werden beim Rückgängigmachen/Wiederholen nicht korrekt aktualisiert
* [Inhalt] Artefakte in Schmutz Map 003
* [Inhalt] Die primäre Graustufeneingabe des Vektors erscheint falsch.
* [Cooker] sbscooker generiert einen Fehler, wenn eine Ressource fehlt
* [Kochen] Absturz mit Stapel-Überlauf, wenn die Knotenkette zu lang ist
* [UI] Schaltfläche &quot;Beenden&quot; in der Lizenzverwaltung funktioniert nicht

## Version 7

### 7.2.5 (2017.2.5)

*(Freigegeben: 19. Februar 2018)*

**Hinzugefügt:**

* [Content] Tippfehler in function.sbs
* [Inhalt] Reduzieren des Standardbereichs von Perlin-Rauschen und Gaußschem Rauschen
* [3D-Ansicht] Anpassen des Standardbereichs für den Parameter &quot;Height skalieren&quot;
* [AXF] Aktualisieren von MDL-Vorlagen

**Fest:**

* [3D-Ansicht]&#x200B;[Baker] Normale werden nicht neu berechnet, wenn das Modell keine Normalen hat
* [Graf] Nicht-quadratische Bitmapressource ist leer, sobald sie instanziieren wurde
* [Inhalt] Perlin Rauschen liefert ein anderes Ergebnis zwischen CPU und GPU-Engine

### 7.2.4 (2017.2.4)

*(Freigegeben: 08. Februar 2018)*

**Hinzugefügt:**

* [AXF Import] Geben Sie die Filtermethode für Eingabebitmaps an.
* [2D-Ansicht] Ändern Sie nicht das Bildverhältnis in der 2D-Ansicht, wenn die Physische Größe aktiviert ist.

**Fest:**

* [Library] Absturz beim Aktivieren/Deaktivieren des Pfads in den Voreinstellungen
* [Baker] Bei der Namensübereinstimmung werden einige Mesh mit bestimmten Namen ignoriert
* [Inhalt] Der Filter &quot;In gerader Linie vorfassen&quot; entfernt Alphakanal

### 7.2.3 (2017.2.3)

*(Freigegeben: 19. Januar 2018)*

**Fest:**

* [Content] Typ im Knoten &quot;PBR Basecolor Validate&quot;
* [Inhalt] Der Störungsparameter wurde in Zellen 2 unterbrochen.
* [Inhalt] Zellen 3 wird invertiert, wenn bestimmte Werte in Parametern verwendet werden
* [Inhalt] Polygon 2: Visuelle Artefakte mit bestimmten Einstellungen
* [Inhalt] Tile Generator-Graustufen sind standardmäßig in 8 Bit.
* [Inhalt] Mustergenerator: musterspezifischer zufälliger Parameter funktioniert nicht
* [Inhalt] Formzuordnung: zufällige Funktionen können nicht verwendet werden, um Mustergröße, Radius, Breite usw. zu steuern
* [Inhalt] Polygon 2: zufällige Funktionen können nicht verwendet werden, um den Seitenwert zu steuern
* [Inhalt] Einige Rauschen/Pattern-Generatoren generieren Warnmeldungen in der Konsole.
* [Inhalt] Nicht-quadratisch-Transformieren-Graustufen generiert eine falsche Pixelgröße
* [Inhalt] Der Wirbelfilter berücksichtigt nicht den Kachelung-Modus
* [Graf] Ziehen und Ablegen der Bitmap-Ressource in den Eingabeknoten &quot;Bild&quot; funktioniert nicht mehr
* [Graf] STRG+R (neu laden) funktioniert nicht mehr
* [Graf] Problem bei der Verwendung von Rahmen in einem anderen Rahmen
* [Graf] Absturz beim Verschieben von Rahmen, die Nadeln enthalten
* [Graf] Die Instanz &quot;Form (veraltet)&quot; wird beim Speichern in &quot;Form&quot; transformieren
* [Baker] Absturz bei Verwendung von nicht leistungsfähigen 2 Bildern
* [Baker] Farbe aus Mesh: Polygroup, Submesh ID gibt immer ein schwarzes Bild zurück
* [Baker] AO vom Mesh: Verdeckungsabstand wird unabhängig vom Eingangswert auf 1 geklemmt
* [Iray] Absturz wechselt zu Iray
* [Iray] Der Wert der Kachelung sollte die Höhe der Skalierungsintensität beeinflussen.
* [Iray] Iray auf Windows-Computer, auf dem VCCOMP110.dll nicht vorhanden war, kann nicht geladen werden.
* [3D-Ansicht]&#x200B;[Baker] UVs können nicht von einem aus Modo exportierten Objekt decodiert werden
* [3D-Ansicht] Die Intensität des Versatzes zwischen Opengl und Iray ist nicht konsistent
* [3D-Ansicht] Die Intensität der Versatz-/Parallaxe-Verdeckung ist doppelt so hoch wie sie sein sollte
* [2D-Ansicht] Offset bei Anzeige von Alpha-Bild
* [Cooker] Konstantenparameter ($Kachelung) wird nicht gefunden, wenn er in einer Grapheninstanz verwendet wird
* [Cooker] Falsche Auswertung von Variablen in verketteten Instanzen
* [Parameter] Der Bitmap-PKG-Ressourcenpfad sollte nicht bearbeitbar sein.
* [Parameter] Parameter in derselben Gruppe sind unsichtbar, wenn nur ein Parameter die Sichtbarkeit &quot;false&quot; hat.
* [PSD] Eine PSD-Datei kann nicht aus einem Ordner importiert/verknüpft werden, der mit Sonderzeichen benannt ist
* [Funktionen] Parameter in Funktionen sollten keine Sichtbarkeitsoption haben.
* [LicenseService] Ausnahme beim Abrufen von Informationen über Knoten
* [UI] Wenn Sie Text im Beschreibungsfeld auswählen, bleibt er hervorgehoben.

### 7.2.2 (2017.2.2)

*(Freigegeben: 23. November 2017)*

**Fest:**

* [Inhalt] Tippfehler in &quot;Richtung ...&quot; Nodes
* [Inhalt] Verschiedene Tippfehler
* [Inhalt] Kachel Sampler ist auf &quot;Absolut 32 Bit&quot; festgelegt
* [Inhalt] Formzuordnung: sichtbare Artefakte an der Formbegrenzung in einigen Fällen
* [Inhalt] Die Parameter &quot;Kachelung&quot; und &quot;Nicht-quadratische Erweiterung&quot; in Polygon 1 sind fehlerhaft.
* [Inhalt] &quot;Random Seed&quot; und &quot;Non-Square Expansion&quot; funktionieren auf anisotropen Rauschen nicht
* [Inhalt] Beschädigte &quot;Shape&quot;-Instanz in einigen Schmutz Maps
* [3D-Ansicht] UV-Skalierung wird nicht angewendet, wenn die Height-Skala 0 ist
* [3D-Ansicht] Reflexion mit Shader-Blinn funktioniert nicht mehr
* [2D-Ansicht] Das Informationsfenster weist ein fehlerhaftes Layout auf.
* [Graf] Problem beim Steuern der Ausgabegröße mit einer Funktion für eine verknüpfte Bitmap, die in einem Graf instanziiert wird
* [Function] Graf nicht ungültig, wenn ein Link gelöscht wird
* [Bibliothek] Favoriten funktionieren nicht
* [PSD-Export] Der Inhalt der PSD-Datei ändert sich jedes Mal, wenn ein Export abgeschlossen ist
* Absturz [Verlauf] beim Bearbeiten von Tasten im Verlaufseditor
* [Vorlagen] Positionszuordnung für Substance Painter-Vorlagen ist falsch
* [AxF] Falsches physisches Height
* [MDL] UVW-Skalierung von der Physische Größe ist in MDL-SBS invertiert
* [Baker] $custom funktioniert nicht mehr
* [Voreinstellungen] Absturz beim Start auf Mac

### 7.2.1 (2017.2.1)

*(Freigegeben: 20. Oktober 2017)*

**Fest:**

* [Engine] Absturz beim Rendern von Text mit GPU-Engine
* [Inhalt] Kachel Sampler: Zeilen-/Spalten-ID funktioniert nicht ordnungsgemäß mit nicht quadratischen Elementen
* [Inhalt] Kachel Sampler Color: Die Farbparametrisierung ist falsch
* [Inhalt] Kachel Sampler: falscher Standardwert für den Betrag des X-/Y-Musters
* [Export] Exportierte PSD enthalten keine Metadaten

### 7.2.0 (2017.2.0)

*(Freigegeben: 19. Oktober 2017)*

**Hinzugefügt:**

* [Inhalt] Fügen Sie Flutfüllungen und zugehörige Filter hinzu (konvertieren Sie Schwarz und weiße Maske in Farbverläufe, zufällige Farben usw.).
* [Inhalt] Fügen Sie neue Rauschen, Schmutz Maps und Mustergeneratoren hinzu, die nicht quadratische Formate unterstützen (alte Versionen werden als &quot;Legacy&quot; markiert).
* [Inhalt] Neues Splatter Circular mit viel mehr Funktionen hinzugefügt
* [Inhalt] Neuen Scratches-Generator hinzufügen
* [Inhalt] Filter &quot;Wirbel hinzufügen&quot;
* [Inhalt] Histogramm hinzufügen - Auswahl
* [Inhalt] Sternmuster hinzufügen
* [Inhalt] Formenzuordnungsfilter hinzufügen
* [Inhalt] Hinzufügen des Vektormorphen-Filters
* [Inhalt] Verlauf linear 3 hinzufügen
* [Inhalt] Kachel zufällig/Tile Generator: Symmetrie hinzufügen (h+v, h, v)
* Tile Generator [Inhalt]: Hinzufügen mehrerer Bildeingaben
* [Inhalt] Benennen Sie &quot;RGB-A Merge&quot; in &quot;Alpha Merge&quot; um.
* [2D-Ansicht] Switch-Node-Ausgabe wird mit der Taste C angezeigt
* [2D-Ansicht] Optimieren des Histogramms/Informationslayouts je nach Anzeigeverhältnis
* [2D-Ansichten] Hinzufügen einer Schaltfläche zum Aktivieren/Deaktivieren der Kachelung
* [3DView] Optimieren der Berechnung von sphärischen Obertönen
* [3D-Ansicht] PBR-Shader aktualisieren, um Fibonacci-Sampling anstelle von Hammersley zu verwenden
* [3D-Ansicht] Fügen Sie eine Option hinzu, um den aktuellen Status der Szene als Standard zu speichern.
* [3D-Ansichten]&#x200B;[Baker] Serialisieren von Daten in einem vom Menschen lesbaren Format
* [Baker] Hinzufügen von Vorgaben für Export/Import (JSON)
* [Publish] Erstellen Sie das Subsar-Archiv als nicht fest
* [Publish] Speichern Sie das Bild/die Miniaturansicht des Grafen in der Unterleiste
* [Publish] Anzeigen einer Fortschrittsleiste, wenn ein Paket veröffentlicht wird
* [Abhängigkeiten] Zeigen Sie die SBS-Datei an, die eine Abhängigkeit im Fenster &quot;Fehlende Abhängigkeit&quot; anfordert.
* [Abhängigkeiten] Berichtsfenster: grünes Symbol angezeigt, wenn das Problem behoben wurde
* [Abhängigkeiten] Fügen Sie eine Option hinzu, um die benutzerdefinierten Abhängigkeiten des Pakets im Paket-Explorer zu öffnen.
* [Voreinstellungen] Fügen Sie eine Option hinzu, um den Standardstatus der Szene in den Projekteinstellungen festzulegen
* [Voreinstellungen] Fügen Sie eine Option hinzu, um den Pfad für die Bibliothek zu aktivieren/deaktivieren
* [Graf] Fügen Sie eine Option hinzu, um einen Screenshot (im Maßstab 1:1) des Grafen zu erstellen
* [Graf] Entfernen der QuickInfo vom Hintergrund von Compositing-Grafen
* [Scripting] Hinzufügen von onBeforeFileLoaded- und onAfterFileLoaded-Rückrufen
* [Engine] Hinzufügen eines Basisparameters, um den Pixelverhältnismodus anzupassen
* [Console] Verbessern der Konsolenleistung
* [Parameter] Widget &quot;Neue Position (XY)&quot;
* [Iray] Upgrade auf Iray SDK 2017.1
* [PSD] Speichern Sie den Status des PSD-Widgets als Text statt als Binärdatei
* [Bibliothek] Verwenden Sie Miniaturansichten von &quot;sbsar&quot;, wenn sie vorhanden sind
* [Explorer] Benennen Sie &quot;Abhängigkeiten&quot; um. Eintrag in &quot;Abhängigkeitsverwaltung&quot;
* AxF-Dateien > Importieren

**Fest:**

* [MDL] MDL-Modul kann nicht exportiert werden, wenn die Textur mit einem freigelegte Parameter verbunden ist
* [MDL] Versuchen Sie, die Abhängigkeit für MDL-Zeichenfolgenvariablen (konstanter Knoten) zu registrieren.
* [MDL] Absturz nach dem Schließen des Pakets
* [MDL] Absturz beim Verbinden eines Float 3 mit einem Farbknoten
* [MDL] kann die Knotenbibliothek nicht öffnen, wenn ein Verknüpfungsknoten in einem Rahmen freigegeben wird
* [MDL] Absturz bei Verwendung einer Datei-Textur
* [MDL] Abhängigkeitsverhalten registriert zu viele Operanden
* [Graf] Namen der Verbindungen werden nach der Bearbeitung in FX-Map deaktiviert
* [Graf] Absturz beim Rückgängigmachen
* [Graf] Seltsames Verhalten bei Verknüpfungen zwischen Knoten
* [Graf] Ausgeblendete Knoten Streuung und Lösen, wenn Rückgängig
* [Graf] Funktionsinstanzen werden nicht aktualisiert, wenn der Verweis geändert wird
* [Versionskontrolle] Das Paket wird neu geladen, wenn eine benutzerdefinierte Aktion der Versionskontrolle ausgelöst wird.
* [Versionskontrolle] Deaktivierte Versionskontrolle-Arbeitsbereiche sind weiterhin im Kontextmenü eines Pakets verfügbar.
* [Versionskontrolle] Benutzerdefinierte Aktion entfernen entfernt sie nicht aus dem Kontextmenü eines Pakets
* [Eigenschaften] Die Parametervorschau wird bei Verwendung des Gizmos nicht aktualisiert
* [Iray] Max. Zeitanzeigeproblem
* [Iray] Problem mit der Option zum Anhalten
* [Baker] Absturz beim Baking führ, UV in SVG mit koreanischer/japanischer Übersetzung zu konvertieren
* [Baker] Das Ändern des Pfads nach einem ersten Baking funktioniert nicht
* [PSD-Exporteur] Problem rückgängig machen
* [PSD] Ordner und Ebenen sind in Photoshop CS5 gesperrt
* Der Farbcursor [UI] ist immer auf Weiß festgelegt, wenn der Knoten &quot;einheitliche Farbe&quot; erstellt wird.
* [UI] Beim Öffnen einer vorhandenen Registerkarte sollte diese angezeigt werden, anstatt sie zu duplizieren.
* [Vorgaben] Absturz beim Ändern des in einer Vorgabe verwendeten Parametertyps
* [3D-Ansicht] Sampler mit gleicher Verwendung werden zusammengeführt
* [2D-Ansicht] Pixelinformationen funktionieren nicht bei Bildern, deren Auflösung keine Potenz von 2 ist
* [Library] Problem beim Umbenennen von Filtern
* [Daten] Verschiedene Tippfehler in SBS Dateien korrigieren
* [Parameter] Level Node - Problem mit automatischer Präzision
* [Voreinstellungen] Die Schaltflächen für Vorlagenverzeichnisse sollten für &quot;Standardprojekt&quot; deaktiviert sein.

### 7.1.4 (2017.1.4)

*(Freigegeben: 2. Oktober 2017)*

**Hinzugefügt:**

* [Baker] Fügen Sie die Krümmung vom Mesh zurück.
* [Neue Versionsprüfung] Fügen Sie eine Befehlszeilenoption hinzu, um die Prüfung auf eine neue Version zu deaktivieren (—news hide\_changelog:true).
* [Skripterstellung] Qprocess-Zeitüberschreitung deaktivieren

**Fest:**

* [Baker] Die Material-Farbe kann in UV zu SVG nicht geändert werden
* [UI] kann die Graphansicht nicht mit einem Radklick schließen
* [Inhalt] Einige Rauschen sind in 8 Bit anstelle von 16 Bit angegeben.
* [Inhalt] Krümmung Glätten führt zu falschen Ergebnissen, wenn die Kachelung deaktiviert ist
* [Text] Absturz beim Ändern der Größe bestimmter Schriftarten

### 7.1.3 (2017.1.3)

*(Freigegeben: 31. August 2017)*

**Fest:**

* [3D-Ansicht] Absturz beim Anzeigen von 3D-Ansichtsoptionen in Mac 10.10.5
* [3D-Ansicht] Textinformationen werden in der 3D-Ansicht nicht angezeigt, wenn der Bildschirm &quot;Hohe Auflösung&quot; verwendet wird
* [3D-Ansicht] Globale Voreinstellungen für OpenGL/DirectX werden beim Zurücksetzen des Materials nicht berücksichtigt
* [Inhalt] Height normal: Normal wird bei Verwendung von Sobel-Sampling umgekehrt
* [Inhalt] Ambient occlusion (hbao\_2) verhält sich nicht korrekt, wenn er auf nicht quadratisch festgelegt ist
* [Inhalt] Die Eingaben der Maskengenerator erfolgen nicht in der gleichen Reihenfolge wie die Eingaben des Mesh-Datenzusammenführers.
* [2D-Ansicht] Histogramm: Auswahlinformationen werden bei einer Bildänderung nicht aktualisiert
* [2D-Ansicht] Histogramm: Informationen zum verwendeten Bereich werden für Graustufenbild nicht angezeigt
* [Vorgaben] Absturz beim Umbenennen einer Vorgabe eines Grafen, der in einem anderen Graf verwendet wird
* [Graf] X und Y werden in der Symbolleiste &quot;Übergeordnete Größe&quot; invertiert

### 7.1.2 (2017.1.2)

*(Freigegeben: 03. August 2017)*

**Fest:**

* [Inhalt] Probleme mit der Filterung in den Filtern &quot;Smart Auto Tile&quot; und &quot;Crop Grayscale&quot;
* [Inhalt] Bibliotheksfilter berücksichtigen die OpenGL/DirectX-Voreinstellung nicht
* [Inhalt] SBSAR kann nicht mit nicht\_square\_transformieren kochen
* [Inhalt] Panoramaform: Hotspot wird im RGB-Kanal gespiegelt
* [Inhalt] Kachel Sampler: Die Parametrisierung der Positionsfarbe ist nicht normalisiert.
* [Inhalt] Kachel Sampler: Muster sind unsichtbar, wenn die Kachelung deaktiviert ist
* [Graf] Der Schalter $normal\_map\_format funktioniert nicht, wenn das Menü &quot;Library/Space Bar&quot; verwendet wird
* [Graf] Falsches Format im Bitmapknoten beim Ziehen und Ablegen einer RGBxxF-Ressource.
* [Baker] Farbe aus Mesh mit Material-Farbe ist defekt
* [3D-Ansicht] jede Änderung in der 3D-Ansicht generiert Aktionen im Rückgängig-Stapel
* [Abhängigkeiten] Absturz, wenn einem Graf in der benutzerdefinierten Bibliothek Ressourcen fehlen.
* [Iray] Absturz beim Start unter OSX ist älter als 10.11

### 7.1.1 (2017.1.1)

*(Freigegeben: 18. Juli 2017)*

**Hinzugefügt:**

* [Baker] Hinzufügen einer Aktion &quot;Zurücksetzen&quot; für Ressourcenfelder
* [Baker] Verwenden Sie Schwarz, wenn keine Scheitelpunkt-Farbe gefunden wird.
* [Vorgaben] Ausblenden des Vorgabe-Widgets in Instanzen, wenn keine Vorgaben verfügbar sind
* [Voreinstellungen] Entfernen Sie die Option &quot;binormal durch Fragment berechnen&quot; in den Projekteinstellungen (jetzt wird diese Option im Tangente Rahmen-Plug-in behandelt).
* sbsupater.exe Anpassungen

**Fest:**

* [Baker] Das Fehlersystem funktioniert nicht mehr.
* [Baker] Optionen Serialisierung: alte Schlüssel bleiben erhalten
* [Baker] Absturz beim Ändern des Namens eines Bakers
* [Baker] Benutzeroberflächenfehler
* [Inhalt] Farbabstimmungsfilter - Unterschied zwischen CPU/GPU
* [Inhalt] Einige GrungeMaps geben 8-Bit-Bilder statt 16 Bit aus.
* [Graf] Absturz bei Verwendung des X &quot;Links wechseln&quot; auf dem FX-Map-Knoten
* [3D-Ansicht] Zufälliger Absturz beim Öffnen von 3D-Ansicht
* [3D-Ansicht] Binormal werden immer durch Fragment berechnet, unabhängig von der Tangentialraum-Plug-in
* [Updater] XML-Fehler bei Verwendung einer bestimmten Schriftart
* [Cooker] Modulo mit negativer Zahl gibt nicht dasselbe Ergebnis zurück wie das Engine
* Problem mit der Benutzeroberfläche von [UI] bei Verwendung des Auswahlverlaufs auf einem Bildschirm mit hoher DPI
* [MDL] Farbknoten behält seinen Wert nicht bei
* [Verpackung] Mikkt Unreal Tangentialraum-Plug-in fehlt

### 7.1.0 (2017.1.0)

*(Freigegeben: 29. Juni 2017)*

**Hinzugefügt:**

* [Baker] Neue Benutzeroberfläche
* [Baker] Speichern Sie einen Mesh-Cache mit hoher Auflösung, bis das Baker-Fenster geschlossen wird.
* [Baker] Fügen Sie eine Option hinzu, um eine Verzerrungsverformung mithilfe einer Graustufenmaske zu korrigieren.
* [Baker] Unterstützung von Bakern mit hoher Poly-Zahl und niedriger Poly-Zahl aus Meshs
* [Baker] Das Fenster &quot;Baker&quot; nicht modal machen
* [Baker] Speichern Sie den Status in einer .sbs-Datei in einem vom Menschen lesbaren Format
* [Parameter] Kopieren/Einfügen von Parametern von einem Graf in einen anderen
* [Parameter] Fügen Sie eine Option hinzu, um einen einzelnen Eingabeparameter zu kopieren (und anschließend einzufügen).
* [Parameter] Entfernen Sie die Funktionsschaltfläche für den Parameter &quot;Farbmodus&quot;.
* [Parameter] Bearbeiten/Speichern/Anzeigen eingebetteter Parametervorgaben
* [Parameter] Erlaubt dem Benutzer, Parameterattribute zu kopieren, wenn ein Paket gesperrt ist.
* [3D-Ansichten] Die 3D-Ansichtseinstellungen der letzten Sitzung werden nicht mehr in der Registrierung gespeichert.
* [3D-Ansicht] Neue 3D-Ressource aus aktueller Szene erstellen
* [3D-Ansicht] Speichern Sie den 3D-Ansichtsstatus nicht mehr von einer Sitzung zu einer anderen in der Registrierung.
* [3D-Ansicht] Zusammenführen der Menüs &quot;Szene&quot; und &quot;Geometrie&quot;
* [3D-Ansicht] Separate sRGB-Konvertierung vom Fragment-Shader (Sie müssen Ihre benutzerdefinierten Shader aktualisieren!)
* [3D-Ansicht] Hinzufügen einer Option zum Erstellen einer neuen 3D-Ressource aus dem aktuellen Status
* [3D-Ansicht] Verbessern der Fehlermeldung, die generiert wird, wenn #include einen Shader-Code nicht erreichen
* [3D-Ansicht]&#x200B;[Explorer] Erstellen von 3D-Szenen aus Grundformen
* [3D-Ansicht] Richtige Zeilennummer anzeigen, wenn die GLSL-Shader-Kompilierung fehlgeschlagen ist und der Code #include Direktiven enthält
* [Graf] Die Größe eines Rahmens kann von allen Ecken/Rändern aus geändert werden
* [Graf] Speichern Sie die Informationen zur übergeordneten Größe auf der Ressource des Grafen anstelle der lokalen Registrierung.
* [Graf] Optimierung der Generierungsgeschwindigkeit der Knoten-Miniaturansichten
* [Graf] Leg des Speichercachebudgets in den Voreinstellungen
* [Graf] Hinzufügen der Option &quot;Zurücksetzen und in 3D-Ansicht anzeigen&quot; auf den Knoten
* [Inhalt] PBR-Konverter: Neue Arnold 4/5-, Corona 1.6- und Renderman-Vorgaben hinzufügen
* [Inhalt] Optimieren des AutoLevel-Knotens und Unterstützen HDR Eingaben
* [Inhalt] HBAO-Filter optimieren, wenn GPU-Optimierung deaktiviert ist, 16 Samples hinzufügen
* [Cooker] Ausgabe der nicht unterstützten SVG-Funktion in das Protokoll
* [Cooker] Verwerfen Sie nicht alle SVG-Ressourcen, wenn nur eine Funktion nicht unterstützt wird
* [UI] Größe des Beschreibungsblocks erhöhen
* [UI] Hinzufügen von Dateipfadinformationen zu Grapheninstanzen
* [Funktionen] Hinzufügen von &quot;Open Reference&quot; zu Funktionsinstanzen
* [Functions] Zeigt die Liste der Funktions-Grafen an, wenn .sbs per Drag &amp; Drop in einen Funktions-Graf verschoben wird
* [Explorer] Erstellen neuer 3D-Ressourcen aus primitiven Elementen
* [Engine] Variable $Kachelung hinzufügen
* [Kurve] Hinzufügen von Optionen zum horizontalen/vertikalen Spiegeln der Kurve
* [Farbmanagement] ICC-Profil auf Bitmaps lesen
* [Exportieren] Fügen Sie &quot;Label&quot;, &quot;Group&quot; und &quot;User Data&quot; in der Makro-Liste Muster hinzu.
* [Voreinstellungen] Fügen Sie die Möglichkeit hinzu, den Pfad für Temp-Dateien zu ändern
* [Dok] Hinzufügen des Formats &quot;MDL-Diagramm&quot; zur Dokumentation zum SBS

**Fest:**

* [Graf] Cacheproblem: Anzeigen von Ausgaben in der 3D-Ansicht funktioniert nicht mehr
* [Graf] Cache leeren
* [Graf] Generierungsanforderungen für Knoten-Miniaturansichten werden nicht abgebrochen, wenn der Graf für ungültig erklärt wird
* [Graf] Lösungsprobleme nach Verwendung von F5
* [Graf] Graphansicht fehlt beim Start
* [Graf] Das Ändern eines Parameters erzeugt einen mehrfachen Renderaufruf.
* [Graf] Absturz bei Verwendung einer benutzerdefinierten Vorlage, die durch Baking erzeugte Map enthält
* [Graf] Absturz bei verknüpften Graf in einer Knotenfunktion
* [3D-Ansicht] Paralleles Laden von Chaos mit ProgressManager
* [3D-Ansicht] Rendern mit Image bei benutzerdefinierter Auflösung im nicht vollen Rahmen
* [3D-Ansicht]&#x200B;[Iray] Material-Definition wird nicht beibehalten.
* [2D-Ansicht] Histogramm ist auf LDR-Bildern leer
* [2D-Ansicht] Anzeigeproblem bei aktiviertem Kachelung-Modus
* [MDL] Parameter nicht gelegt
* [MDL] Absturz beim Verschieben einer MDL von einem Paket in ein anderes während des Renderns
* [MDL] Fragen Sie nicht, wo die MDL zugewiesen werden soll, wenn Sie auf einen Graf doppelklicken.
* [Baker] Absturz beim Baking einer bestimmten .obj-Datei
* [Baker] Transferierte Textur aus Mesh/Normal führt zu einem falschen Ergebnis
* [Transformation 2D] Kann die Pfeiltasten nicht verwenden, um den Offset im 2D-transformieren Knoten zu ändern
* [Transformation 2D] Artefaktproblem mit niedriger Auflösung
* [Updater] Aktualisierungsbericht wird nicht angezeigt, wenn Strg+o/open verwendet wird
* [Eigenschaften]&#x200B;[Format] Einige Zeichen werden in UserTags zweimal mit Escapezeichen versehen
* [Bitmapknoten] Strg Z funktioniert nicht bei 2D-Ansichten
* [Voreinstellung] Nicht verwendeter leerer Bereich auf der Registerkarte &quot;Aliase&quot;
* [Installationsprogramm] Die Installation einer früheren Version funktioniert nicht beim ersten Mal
* Dropdownliste [Parameter]: Wenn einige Leerzeichen auf den letzten Wert gesetzt werden, friert SD unendlich ein
* [UI]&#x200B;[MAC] &quot;Info zum Substance&quot; zeigt Iray-Informationen an
* [SVG] Absturz beim Importieren einer bestimmten SVG
* [Inhalt] HBAO-Filter: Der Parameter &quot;Radius&quot; verhält sich in Abhängigkeit von der Auflösung anders (ein neuer hbao\_2.sbs wurde hinzugefügt, der alte hbao.sbs ist jetzt veraltet).

## Version 6

### 6.0.4

*(Freigegeben: 21. Juni 2017)*

**Fest:**

* [Graf] Absturz mit X-Tastaturbefehl
* [Graf] Absturz nach dem Löschen einer Verknüpfung zwischen Knoten
* [Graf] Löschen eines Teilungspunkts führt zu SD-Absturz
* [Inhalt] Typo in mg\_surface\_brush
* [Inhalt] Geringere Qualität auf HBAO als 6.0.2
* [Library] Die Symbole benutzerdefinierter Filter werden nicht gespeichert.
* [Explorer] Absturz beim Öffnen einer 3D-Ressource, die auf eine fehlende Datei verweist
* [Baker] Textur vom Mesh übertragen wird gespiegelt, wenn die Option &quot;Normal&quot; aktiviert ist

### 6.0.3

*(Freigegeben: 1. Juni 2017)*

**Hinzugefügt:**

* [Exportieren] Speichern Sie die Physische Größe als dpi in exportierten Texturen
* [2D-Ansicht] Anzeigen der Matrixparameterbeschriftung im Menü &quot;Transformation&quot;

**Fest:**

* [Inhalt] Kachel Sampler: Die Parametrisierung der Positionsfarbe ist nicht normalisiert.
* [Inhalt] Freistellen: Phantom Graf im Pixelprozessor
* [Inhalt] Panoramaform: Hotspot wird im RGB-Kanal gespiegelt
* [Inhalt] HBAO-Filter kann eine negative Auflösung generieren
* [Inhalt] Farbabgleich-Filter wird in einigen Situationen falsch gerendert
* [Inhalt] &quot;Vormultipliziert in gerade&quot; entfernt Alphakanal
* [Inhalt] Tippfehler in verschiedenen Beschriftungen
* [Graf] Bittiefe-Informationen werden reduziert, wenn die DPI-Skalierung auf 125,1520 oder 175 % eingestellt ist
* [Graf] Wenn eine Auswahl, die einen Rahmen enthält, eingefügt wird, wird der nicht ausgewählte Rahmen
* [Graf] Wenn eine Auswahl einen Kommentar enthält, werden die eingefügten Elemente im Graf verschoben.
* [Graf] Problem mit Teilungspunkten
* [Graf] Einige Nadel-Verbindungen werden beim Zeigen mit der Maus nicht einrasten
* [Graf] Graphansicht fehlt beim Start
* [Export] Fehlende Bitmaps nach Export
* [Exportieren] Exportiert die Abhängigkeiten nicht in der Dampfversion.
* [Baker] Absturz mit Mesh, der zu viele UV-Satz enthält
* [Baker] UV Map Baker Absturz beim Baking von Meshs ohne UV-Satz
* [Engine] Sampler-Fehler mit Fxmap+HDR.
* [Engine] Absturz mit hochauflösenden JPEG-Bildern
* [2D-Ansicht] Widget fehlt in 2D-Ansicht Transformieren, wenn Kachelung-Vorschaumodus aktiviert ist
* [3D-Ansicht] Grapheninstanz mit benutzerdefinierter Verwendung wird nicht korrekt an die 3D-Ansicht gesendet
* [Voreinstellungen] Falscher Pfad für mikktspace.dll
* [Explorer] Wenn Sie eine Bitmapressource in ein Paket verschieben, wird das Menü &quot;link/embed&quot; geöffnet.
* [Parameters] Absturz bei Verwendung von &quot;Kachelung&quot; als Parametername
* [MDL] keine farbigen Verknüpfungen zwischen Knoten
* [Linker] Pixelprozessor: Falsche Generierung von GLSL-Shadern
* Problem mit der Bittiefe von [Cooker]

### 6.0.2

*(Freigegeben: 17. März 2017)*

**Hinzugefügt:**

* [Engine] Integrieren des neuesten Engine mit der JPEG-Dekomprimierungsoptimierung

**Fest:**

* [Inhalt] Klon-Patch funktioniert nicht mehr
* [Inhalt] Die Height-Ausgabe ist nicht Teil der Material-Gruppe in Vorlagen.
* [MDL] Absturz beim Löschen einer Grapheninstanz
* [MDL] Keine Warnung zwischen in Konflikt stehenden Knoten
* [MDL] Benutzerlose Warnmeldungen beim Exportieren
* [Kurve] Adressierungsparameterexponierung sollte nicht verfügbar gemacht werden können.
* [Engine] Absturz beim Importieren eines SBSAR, der eine HDR Bitmap enthält
* [Textknoten] Die Schriftspezifikation generiert eine ungültige XML-Datei.
* [Verlaufseditor] Werte werden nicht korrekt eingespannt
* [3D-Ansicht] Absturz bei Verwendung einer benutzerdefinierten (hochauflösenden) HDRi-Umgebung

### 6.0.1

*(Freigegeben: 03. März 2017)*

**Hinzugefügt:**

* [Baker] Verbessern des Fortschrittsaufgaben-Managements
* [Baker] Ändern der Fehler-QuickInfo, wenn kein Mesh ausgewählt ist
* [Eigenschaften] 3DView Post Effect-Parameter sollten deaktiviert sein, wenn &quot;Post Process&quot; in den Voreinstellungen deaktiviert ist
* [Lizenz] Geben Sie einen benutzerdefinierten Pfad für die Lizenz für Substance Designer 6 an.
* [Verlauf] Deaktivieren Sie den Regler &quot;Präzision&quot;, wenn kein Verlauf ausgewählt wurde.
* [Cooker] Fehlende Ressource in der Bildeingabe ignorieren, um Fehler beim Kochen zu verhindern
* [3D-Ansicht] Veränderung der Handhabung von Specular-Reflexionen Lecks
* [Graf] Weitere Parameter für die Kompatibilität mit Engine v6 hinzufügen

**Fest:**

* [Baker] Normalen-Map aus Mesh (Welt-Raum) wird auf der Y-Achse gespiegelt
* [Baker] Beim Baking eines Meshs ohne UV kann kein Fehler gemeldet werden.
* [Baker] Durchschnittliche Normalwerte funktionieren nicht
* [Baker] SD-Absturz beim Baking führ von AO mit einem bestimmten Mesh
* [Baker] Das Ausgabeformat wird nicht richtig wiederhergestellt
* [Text] Benutzerdefinierte Schrift funktioniert nicht im Player
* [Text] Warnung zu ungültiger Schrift beim erneuten Öffnen eines Pakets mit Schrift in Ressourcen
* [Text] Texteingabe funktioniert nicht im Vorschaumodus
* [Text] Schriftartparameter kann gelegt werden.
* [Text] Einfrieren/Absturz beim Erstellen einer Funktion im Textparameter
* [Text] Absturz beim leg der Schriftgröße
* [2D-Ansicht] Der Zoomfaktor wird bei Verwendung der Taste &quot;F&quot; nicht korrekt angezeigt
* [2D-Ansicht] Das Bild wird verschoben, wenn die Größe geändert wird
* [2D-Ansicht] Diskontinuität bei der Anzeige der Kachelung
* [2D-Ansicht] Transformations-Guizmo ist im Vorschaumodus nicht sichtbar/bearbeitbar
* [3D-Ansicht] Physische Größe von PBR Parralax Shader nicht berücksichtigt
* [3D-Ansicht] Die Einstellung der Aktualisierungsrate wird von einer Sitzung in eine andere nicht korrekt wiederhergestellt
* [Graf] multiangle\_to\_normal verhindert Veröffentlichung
* [Graf] Die Ausgabegröße des Pow-Filters ist gesperrt
* [Graf] .sbsar-Dateien können nicht instanziieren werden
* [Kurve] Benutzeroberfläche beschnitten
* [Kurve] Die Zahlenanzeige wird leicht beschnitten.
* [Kurve] Widget verschwindet, wenn die Größe der Symbolleiste geändert wird
* [Inhalt] Der Glühknoten ist defekt.
* [Inhalt] Kachel Sampler: Muster sind unsichtbar, wenn die Kachelung deaktiviert ist
* [Inhalt] MG Mask Builder - Kontrastparameter für invertierte Krümmungen
* Color Equalizer [Inhalt]: benutzerdefinierte\_farbe\_variationsgruppenparameter nicht verbunden
* [Inhalt] Klon-Patch: Ausbesserungsbereich nicht sichtbar, wenn er in Ecken positioniert wird
* [Explorer] Das erneute Laden eines Pakets, während seine Abhängigkeit geöffnet ist, unterbricht das Abhängigkeitspaket.
* [Explorer] Eine 32-Bit-PSD-Ressource kann nicht importiert werden.
* [Publish] Fehler beim Kochen (ERR:No-Vererbung (absolut))
* [Verlauf] Der Verlauf sollte als Linear angezeigt werden, wenn sRGB deaktiviert ist
* [Transformation2D] Offset-Eindruck beim Verschieben eines Guizmo mit Achse-Einschränkung
* [Parameter] Mausfokus wird durch Dropdown gestohlen
* [Engine] Keine Kachelung hat keine Auswirkungen auf den Distanzknoten auf dem GPU-Engine
* [Exportieren] Absturz beim Exportieren von Ausgaben als TGA
* [MDL] Exportvorgabe funktioniert nicht

### 6.0.0

*(Freigegeben: 14. Februar 2017)*

<b>Hinzugefügt:</b>

* [Engine] Neuer Kurvenknoten
* [Engine] Neuer Textknoten
* [Engine] 16f/32f Bittiefe Compositing
* [Engine] Instanziieren für GPU FX-Maps
* [Engine] Funktion log2 hinzufügen
* [Baker] 8k-Map-Baking
* [Baker] Baking nach Material / &quot;Textursatz&quot;
* [Baker] Anzeige einer Lademeldung, wenn die Bitmapausgabe codiert/auf die Festplatte geschrieben wird
* [Baker] Hinzufügen einer Abbruchoption während des Bakings
* [Verlaufsknoten] Hinzufügen globaler Anpassungen für mehrere ausgewählte Tasten
* [Verlaufsknoten] Optionen der Option &quot;Verlaufsauswahl vereinfachen&quot;
* [Graf] Fügen Sie eine Option hinzu, um die übergeordnete Standardgröße zu ändern
* [Graf] Tiefe der Bildpixel unter dem Knoten anzeigen
* [Voreinstellungen] Globale Voreinstellungen für DirectX/OpenGL
* [Voreinstellungen] Verwenden von Registerkarten in den Voreinstellungen/in der Projekt-Benutzeroberfläche
* [Voreinstellungen] Parameter MaxTextureSize in den &quot;3DView&quot;-Voreinstellungen entfernen
* [Voreinstellungen] Kurze Hilfe zum automatischen Speichern anzeigen
* [Voreinstellungen] Bildformatoptionen Gelegt
* [Voreinstellungen] Fügen Sie eine Option hinzu, um die Umgebungs-Map standardmäßig in der 3D-Ansicht auszublenden
* [Voreinstellungen] Hinzufügen einer Option für die Alpha-Standardoption des Normalen-Map-Filters
* [2D-Ansicht] Fügen Sie die Möglichkeit hinzu, von den Grenzen der Textur wegzuschwenken.
* [2D-Ansicht] Interpretation des X/Y-Verhältnisses der Physische Größe
* [3D-Ansicht] Verbesserte Textur
* [3D-Ansicht] Deaktivieren Sie Post-Effekte standardmäßig (um Absturz bei geringer GPU zu verhindern).
* [MDL-Diagramm] Verwalten des Parameters &quot;Ausgeblendete Fahne auf Iray&quot;
* [MDL-Diagramm] Erlaubt, den Konstruktor &#39;Material()&#39; als Stammknoten festzulegen.
* [MDL-Diagramm] Erstellen SBS Grapheninstanz-Knotenvorschau
* [Inhalt] Neue Filter für Scanverarbeitungen hinzufügen
* [Inhalt] Neue Einstellungsfilter hinzufügen (Beschränk-, Pow- HDR. Bereichsanzeige)
* [Inhalt] Blaue Rauschen hinzufügen (schnelle Annäherung)
* [Inhalt] Hinzufügen neuer Formeffekte (Leuchten, Schlagschatten, Kontur)
* [Publish] Fügen Sie die Aktion &quot;Als vorherigen exportieren&quot; hinzu, um das zuletzt ausgewählte Paket erneut zu veröffentlichen.
* [Publish] Verbessern der SBSAR-Generierung bei Verwendung von Bitmaps mit hoher Auflösung
* [Publish] Benutzer beim Veröffentlichen oder Hochladen auf Share vor einer nicht &quot;relativ zum übergeordneten Element x1&quot;-Graf-Einstellung warnen
* [Eigenschaften] Attribut &quot;Physische Größe&quot; auf SBS Grafen hinzufügen
* [Parameter] Entfernen von Funktionsaktionen für PKG-Ressourcenpfade
* [Parameter] Popup-Fenster &quot;Vorschauwerte geändert&quot; entfernen

<b>Fest:</b>

* [Graf] Die Speichernutzung wächst regelmäßig, wenn das Kontextmenü geöffnet wird
* [Graf] [In SSE2] Die Knoten des Polygons zeigen keine Formen an, wenn der Parameter &quot;Skalierung&quot; negativ ist
* [Graf] Absturz beim Wechsel von &quot;Ganzzahl&quot; zu &quot;Fließkommazahl&quot; auf einem freigelegte Parameter
* [Graf] Wenn Sie Knoten verschieben, während ein Teilungspunkt ausgewählt ist, werden die Knoten neu berechnet.
* [Graf] &quot;Rückgängig&quot; wird von &quot;Teilungspunkten&quot; nicht unterstützt.
* [Graf] Leere QuickInfo, die angezeigt wird, wenn die Beschreibung des Grafen nicht druckbare Zeichen enthält
* [MDL-Diagramm] Absturz beim Löschen des aktuellen Knotens, der in der Eigenschaftenansicht angezeigt wird
* [MDL-Diagramm] MDL-Diagramm, die die Material()-Konstruktorfunktion als Stamm verwenden, werden in der 3D-Ansicht nicht korrekt dargestellt.
* [MDL] MDL-Modul kann nicht exportiert werden, wenn ein bedingter Operator mit einem einheitlichen booleschen leg-Parameter verwendet wird
* [MDL] Absturz beim zweimaligen Laden einer MDL-Diagramm-Vorlage
* [MDL-Archiv] Material, die eine Textur verwenden, werden nicht ordnungsgemäß verwaltet.
* [3D-Ansicht] Iray-Material wird nicht geändert, wenn sich der Stammknoten des MDLGraph ändert
* [3D-Ansicht] zufälliger Absturz beim Schließen der 3D-Ansicht, während ein Mesh geladen wird
* [3D-Ansicht] Yebis wird nach dem Speichern des Renderings nicht wieder aktiviert
* [3D-Ansicht] Beim Speichern des Renderergebnisses der PSD-Szene wurde eine ungültige Grafikdatei generiert.
* [3D-Ansicht] Punktlicht 1 leuchtet nicht
* [UI] Der Erkennungsbereich von Kontrollkästchen ist in den Parametern &quot;Baker vom Mesh&quot; zu breit.
* [UI] Ästhetisches Problem in den Parametern &quot;Baker vom Mesh&quot;
* [Mac] Das Öffnen von SD durch Doppelklick auf einen SBS sendet keine Ausgabe an die 3D-Ansicht
* [Mac] [Iray] Fotoreales Rendern von Cluster funktioniert nicht auf MacOS
* [Engine] Atan2(0, 0) macht das Engine zum Absturz
* [Engine] Kritisches Synchronisierungsproblem
* [Baker] Automatische Normalisierung für Height-Baker kann nicht deaktiviert werden
* [Parameter] beim Konvertieren von Graustufen in RGBA sollte Alpha 255 sein
* [Funktionen] Es ist möglich, eine Funktion als Ausgabeknoten festzulegen, auch wenn sie nicht kompatibel ist.
* [Export] Ungültige Abhängigkeiten nach dem Exportieren eines Pakets mit PSD-Ressourcen
* [Konsole] Das Löschen der Konsole führt zum SD-Absturz

## Version 5

### 5.6.2

*(Freigegeben: 08. Februar 2017)*

**Fest:**

* [Voreinstellungen] Standard-Shader wird nicht berücksichtigt.
* [3D-Ansicht] Absturz, wenn der Standard-Shader zur Laufzeit geändert wird
* [Engine] $size-Problem erhalten

### 5.6.1

*(Freigegeben: 17. Januar 2017)*

**Hinzugefügt:**

* [3D-Ansicht] 100 cm als Grundgröße festlegen
* [Inhalt] Fügen Sie &quot;Image Input Filterung&quot; zu &quot;Splatter Circular&quot; und &quot;Splatter&quot; hinzu
* [Baker] &quot;Krümmung vom Mesh&quot; Konsolenwarnungen unter &quot;Kanal-Sanitätsprüfung für Mesh&quot; hinzufügen

**Fest:**

* [3D-Ansicht] Verschwinden, wenn abgedockt
* [Graf] Die Verlaufs-Map-Parameter &quot;Rauschen&quot; und &quot;Precision&quot; funktionieren nicht mehr.
* [3D-Ansicht] ALT+R funktioniert nach dem Speichern des Renderings nicht
* [Baker] Absturz &quot;Krümmung vom Mesh&quot; mit einigen ZBrush-Meshs

### 5.6.0

*(Freigegeben: 15. Dezember 2016)*

**Hinzugefügt:**

* [Inhalt] Neuer Filter &quot;AO (Horizon Base Ambient occlusion)&quot; hinzugefügt
* [Inhalt] Neuer Filter &quot;Height-Überblendung&quot; hinzugefügt
* [Inhalt] Neuer Filter &quot;Height zu Normal (Welteinheiten)&quot; hinzugefügt
* [Inhalt] Neuer Filter &quot;Material Height Überblendung&quot; hinzugefügt
* [Inhalt] Neuer Filter &quot;Snow Cover&quot; hinzugefügt
* [Inhalt] Neuer Filter &quot;Wasserstand&quot; hinzugefügt
* [Inhalt] Neuer Filter &quot;Farbabgleich&quot; hinzugefügt
* [Inhalt] Neuer Filter &quot;Histogramm-Scan (ungleichmäßig)&quot; hinzugefügt
* [Voreinstellungen] [UI] Fügen Sie in den Voreinstellungen eine Option hinzu, um die High-DPI-Erkennung zu deaktivieren
* [3d View] Option &quot;Kamera zurücksetzen&quot; hinzufügen
* [Iray] Integrieren von Iray SDK 2016.2 für Pascal-Architekturunterstützung
* [Graf] Hinzufügen der Option &quot;Knoteninformationen in die Zwischenablage kopieren&quot; im Kontextmenü

**Fest:**

* [MDL] Alg Material Root wird für exportierte Voreinstellung nicht entfernt
* [MDL-Diagramm] Verknüpfungen für fehlende Ressource werden nicht im MDL-Diagramm gelöscht.
* [Library] Erstellen eines neuen Filters erstellt zwei Grundbedingungen
* [Library] Ordner filtert den Inhalt der Bibliothek nicht mehr
* [Baker] Statusleiste wird angezeigt und deaktiviert.
* [Baker] Nicht vorhandene Käfig-Ressource verhindert das Baking
* [Content] Verschiedene Fehler in &quot;Functions.sbs&quot;
* [Exportieren] Dateiformat wird immer auf png zurückgesetzt
* [UI] Problem mit der Skalierung der Substance Designer-Benutzeroberfläche
* [Graf] Absturz beim Verschieben der Originalverpackung einer Grapheninstanz
* [Voreinstellungen] Wenn die standardmäßigen Shader-/Tangente-Plug-ins/... nicht gefunden werden, verwenden Sie die im Standardprojekt definierten
* [Parameter] Schieberegler sind in Mac zu präzise
* [Explorer] 3D-Mesh von einem Ordner in einen anderen verschieben beschädigt diese Ressource
* Das Schließen des Fensters beendet den SD-Prozess nicht
* Das Dialogfeld zum Öffnen von Dateien zeigt keine Dateien mit dem Filter &quot;Alle Formate&quot; an

### 5.5.3

*(Freigegeben: 28. Oktober 2016)*

**Fest:**

* [Regal] Absturz beim Erstellen des Ordners
* [Baker] World\_Space\_Direction funktioniert nicht mehr

### 5.5.2

*(Freigegeben: 18. Oktober 2016)*

**Hinzugefügt:**

* [MDL-Diagramm] Übergeben Sie SBS Standardwerte für den Graf an SBS Graf-Knoteninstanz in MDL-Diagramm
* [MDL] Support Drag &amp; Drop für SBSAR-Graf
* [Iray] Upgrade auf SDK 2016.1.6 (261500.16187)
* [sbsrender] Optimieren Sie die Speicherverwaltung von sbsrender, um die Player-Leistung anzupassen
* [3D-Ansicht] Erlaubt, dass die Widget-Größe kleiner als die obere Menüleiste ist
* [Konsole] Kopieren einiger Zeilen in die Zwischenablage zulassen

**Fest:**

* [Player] Absturz bei der Wiedergabe eines Pakets direkt in Designer durch die &quot;Wiedergabe-Schaltfläche&quot;
* Popup-Fenster [Startup] zeigt fehlende Datei nvcuvid.dll an
* [Environment init] Das Doppelklicken auf eine .sbs-Datei lädt sie nicht in SD
* [Exportieren] Exportieren mit dem Absturz &quot;Abhängigkeiten&quot;
* [MDL] Synchronisierungsproblem zwischen einem Graf und seiner Instanz
* [MDL] sbsar-Instanzknoten geben Textur\_return anstelle von Werten aus.
* [Iray-3D-Ansicht] Im Iray-Renderer wird der &quot;Height-Kanal&quot; nicht richtig aktualisiert, wenn Sie den Höhen-Map ändern
* [Iray > 3D-Ansicht abgedockt] &quot;Kamera > Render speichern&quot; funktioniert nicht, nachdem die App in der Windows-Taskleiste ausgeblendet wurde
* [Mac Iray] NVIDIA GPU wird von Iray nicht mehr erkannt
* [Baker] Transferierte Textur aus Mesh-Absturz beim Baking von Nicht-POT-Texturen
* [Absturz] Absturz beim Exportieren eines Grafen auf dem Substance share
* [Graf] Absturz beim Auswählen einer Phantom-Instanz
* [3D-Ansicht] Die orthografische Kamera kann im Iray-Modus nicht verschoben werden (Einzoomen oder Auszoomen)
* [UI] Der Farbwähler verwaltet die Anzeige mit hohem DPI-Wert nicht
* [Graf] (MacOS 10.11.06) Unendliche Berechnung mit Multi-Material-Mischknoten
* [Graf] Inhalt des Grafen kopieren/einfügen ==> in den Inhalt einfügen und auch eine Referenz auf diesen Graf
* [Graf] Mehrere Multi-Material-Überblendungen in Szene, es automatisch die falschen Ausgaben auswählen
* [Graf] Metal-Edge Wear blockiert PC
* [Bibliothek] In den SBSAR-Dateien wird &quot;S&quot;-Logo anstelle von Miniaturen angezeigt.
* [Bibliothek] Ordner in .sbsar werden in der Bibliothek angezeigt

### 5.5.1

*(Freigegeben: 08. September 2016)*

**Hinzugefügt:**

* [Iray] Hinzufügen des &quot;IQ&quot;-Modus für Cloud-Rendering
* [Iray] Update auf Iray SDK 2016.1.5

**Fest:**

* [MDL] Die Anzeige in 3D-Ansichten funktioniert zum ersten Mal nicht ordnungsgemäß.
* [MDL] Farbverlauf\_Interpolation\_linear wird nicht mit dem vollständigen Pfad exportiert
* [MDL] Der neu erstellte Rahmen unten rechts ist genau mit dem zugehörigen Knoten ausgerichtet.
* [MDL] Die Miniaturansicht des Root-Materials wird in einigen Fällen nicht aktualisiert
* [MDL] Absturz beim Löschen aller Knoten und Wiederholen
* [MDL] Langsame Bewegungen im Graf im Vergleich zum Substance-Grafen
* [MDL] MDL-Modul kann aufgrund des IOR-Parameters nicht exportiert werden
* [MDL] Angezeigte Parameter entsprechen nicht dem ausgewählten Knoten
* [3D-Ansicht] MDL-Material aus einem MDL-Diagramm wird nicht zurückgesetzt, wenn der Stammknoten gelöscht wird
* [3D-Ansicht] Standard-Kamera-Framing geht nach dem Laden des Meshs von fbx verloren
* [3D-Ansicht] Beim Wechsel zu Iray wird die Zuweisung der Textur nicht beibehalten
* [Iray] Warnmeldung von Iray beim Verschieben der Kamera
* [Iray] Absturz beim Wechsel zu Iray
* [Iray] VCA-Kennwort wird nicht gespeichert
* [Graf] Absturz beim Löschen von Knoten
* [Graf] Drücken der STRG-TASTE zum Kopieren des Links funktioniert nicht mit Materialmodus
* [Graf] Absturz beim Löschen des Ausgabeknotens in einem Instanzknoten-Material
* [Baker]&#x200B;[3D-Ansicht] High-Definition-Mesh kann nicht geladen werden
* [Mac]&#x200B;[3D-Ansicht] Absturz beim Wiederherstellen von abgetrennten Fenstern auf dem sekundären Monitor
* [Parameter] Ein Wert kann in einem Spinbox-Edit nicht bearbeitet werden, ohne das Suffix zu entfernen
* [UI] Verwenden Sie &quot;Abbrechen&quot; beim Schließen von SD sollte Nachrichtenfeld stoppen
* Absturz beim Öffnen von zwei 3D-Ansichten
* Absturz in Alg::Scripting::Engine bei Verwendung einer großen Anzahl von VisibleIf-Bedingungen
* Dateien werden durch automatisches Speichern gelöscht, wenn eine .algautosave-Datei vorhanden ist

### 5.5.0

*(Freigegeben: 25. August 2016)*

<b>Hinzugefügt:</b>

* Substance Designer ist jetzt unter Linux verfügbar
* Neuer MDL-Editor (Material Definition Language)
* [Baker] Neue Krümmung vom Mesh Baker
* [Library] Verwenden Sie SVG-Symbole anstelle von Bitmapdateien
* [Library] Fügen Sie eine Option hinzu, um das Ergebnis nach MDL, Compositing, Funktion und Fxmap zu filtern.
* [Graf] Erweitern Sie &quot;Neuen Knoten anzeigen&quot;, um kopierte/eingefügte/duplizierte Knoten anzuzeigen.
* [Neues Dokument] Erstellen eines Widgets für die Vorlagenauswahl beim Erstellen eines neuen MDL-Diagramms
* [3D-Ansicht]&#x200B;[Iray] Anzeige des Rendermodus + VCA-Knoten neben &quot;Iterationen/Uhrzeit&quot;
* [3D-Ansicht] Verbessern der Menüleistung &quot;Material&quot; beim Öffnen
* [3DView]&#x200B;[Baker] Update auf FBX SDK 2017
* [3D-Ansichten] Sie können Rendering-Informationen (Auflösung, Iterationen usw.) ein- bzw. ausblenden. im Anzeigemenü der 3D-Ansicht
* [Iray] Leg der Tesselierungsparameter zurück zur Bearbeitung der Szene
* [Project] Automatisch generierte Alias für das Projektdateiverzeichnis hinzufügen
* [Project] Geben Sie in den Projekteinstellungen die Textur der Standardumgebung an.
* [Inhalt] Neues Studio HDRi hinzugefügt
* [Inhalt] Hinzufügen eines nicht quadratischen transformieren Knotens zur Bibliothek
* SD mit einer bestimmten .sbscfg-Datei starten

<b>Fest:</b>

* [Graf] Eingaben werden nicht automatisch mit Ausgaben derselben Verwendung verbunden.
* [Graf] Eingänge des eingefügten Knotens sind nicht korrekt angeschlossen
* [Graf] Durch Deaktivierung sollte auch ein Knoten unter der Maus ausgewählt werden
* [Graf] Knoteneinfügung stellt nicht die Verbindung zu allen Verknüpfungen her
* [Baker] Falsche Diffusion im Krümmung-Baker
* [Baker] &quot;Transferierte Textur aus Mesh&quot;-Absturz, wenn HD-Mesh keine UVs enthält
* [UI] Funktionssymbol für Parameter wird nicht geändert, wenn eine Funktion definiert ist
* [UI] QuickInfos für Parameter werden ausgeschnitten
* [3D-Ansicht] mehr als 1000 Lichter in der Szene
* [3D-Ansicht] GLSL Lambert Shader verwalten die srgb-Textur nicht richtig
* [3D-Ansicht] Fehlende Parameter der Kachelung beim Anschluss von Stoffen in Irays
* [Iray] Der voreingestellte Export von mdl funktioniert nicht, wenn Leerzeichen im Namen
* [Iray] Untergliederungsparameter werden nicht berücksichtigt.
* [Parameter] Die Parameter-Identifizierung wird nicht mehr angezeigt.
* [Parameter] Absturz beim Ändern der Ressourcen-URL von der &quot;Von Ressource...&quot; Aktion
* [Parameter] Falsche Konvertierung von und Zeichen
* [Explorer] Ein Doppelklick auf einen &quot;großen&quot; Graf kann ihn oft nicht in der Graphansicht öffnen
* [Explorer] Eingebettete SVG werden im Explorer als fehlend angezeigt
* [Explorer] Absturz beim Umbenennen eines Elements mit dem Zeichen &quot;&amp;&quot;
* [Inhalt] Die Kachelung &quot;Verlauf 1&quot; ist falsch, wenn eine 90/180°-Drehung verwendet wird
* [Perforce] Die Integration funktioniert anscheinend nicht, wenn sich der Arbeitsbereich im Stammverzeichnis der Festplatte befindet
* [Daten] Für Knoten generierte UID sind nicht eindeutig.
* [Voreinstellungen] Das Hinzufügen eines Alias für HDD-Root führt zu Pfadfehlern in sbsprj
* [MEMORY LEAK] Einige QDialoge werden nicht zerstört, wenn sie geschlossen werden

### 5.4.0

*(Freigegeben: 29. April 2016)*

**Hinzugefügt:**

* Link zum Substance Store hinzufügen
* [UI] Unterstützung für hohe DPI-Auflösungen
* [UI] Neuanordnung von Registerkarten zulassen
* [3D-Ansicht] Exportieren des Renderings in ArtStation zulassen
* [3D-Ansicht] Hinzufügen des Standard-Shaders in der Liste Shader
* [Graf] Zeigt den Ressourcennamen über dem Bitmapknoten an.
* [Graf] Verbessern der Auflistungsreihenfolge des Leertaste-Suchmenüs
* [Baker] Neuer Baker &quot;Position vom Mesh&quot;
* [Baker] Neue Einstellung &quot;Normalen-Map&quot; für den Baker &quot;Textur übertragen&quot;
* [Baker] Neue Einstellung &quot;Tangente&quot; und &quot;Binormal&quot; für Welt-Raum-Normale Baker
* [Skripterstellung] Erlaubt die Ausführung von Skripten während der Aktionen &quot;Speichern&quot;, &quot;Exportieren&quot; und &quot;Publish&quot;
* [Abhängigkeiten] Fügen Sie je nach Auswahl eine Option zum Reduzieren/Erweitern hinzu.
* Es wurde eine Warnung zu Konflikten mit Shellerweiterungen hinzugefügt.

**Fest:**

* Absturz beim Beenden
* Substance Designer-Prozess kann nach dem Beenden noch ausgeführt werden
* [Iray] Die Ausgaben werden beim Wechseln des Renderers nicht an mdl-Material gesendet
* [Inhalt] Mustergenerator: Musterrotation zufällig sollte die Form nicht drehen

### 5.3.5

*(Freigegeben: 06. April 2016)*

**Fest:**

* [2D-Ansicht] Die Menüoption &quot;Transformation 2D Rechtsklick&quot; ist auf jedem Knoten verfügbar.
* [2D-Ansicht] Transformations-2D-Gizmo nach dem Löschen des Transformationsknotens noch bearbeitbar
* [3D-Ansicht] Der Umgebungspfad sollte nicht in den Umgebungsparametern angezeigt werden.
* [3D-Ansicht] Parameter für Post-Effekte werden nicht in 3D-Ressourcen gespeichert
* [3D-Ansicht] Symbolleistenmenü verhält sich nicht wie ein normales Menü
* [Voreinstellungen] Der &quot;Engine-Cache-Grenzwert&quot; kann nicht höher als 4095 eingestellt werden
* [Voreinstellungen] Das Festlegen eines Standard-Shaders wird nicht berücksichtigt.
* [Iray] Farbparameter werden nicht korrekt abgerufen.
* [Iray] Zurücksetzen der MDL-Material-Farben
* [Iray] Bitmaps werden nicht zusammen mit der MDL-Vorgabe exportiert
* [Iray/Mac] Das Ändern der Größe von 3D-Ansichten macht Mac Workstation-Absturz
* [Graf] PSD-Dokument kann nicht exportiert werden
* [Graf] Falsche angezeigte Knotengröße
* [Graf der Funktion] Das Eingabebild des Beispielknotens kann nicht bearbeitet werden, wenn nur ein Bild angeschlossen ist
* [Engine] Absturz beim Berechnen des Fxmap-Grafen
* [Engine OGL] Fehler beim Generieren des Pixelprozessors
* [Farbverlauf] Die Farbverlaufsauswahl funktioniert nicht auf Mac
* [PSD] 8-Bit-Bild wurde nicht korrekt in 16-Bit konvertiert
* [Parameter] Histogramm-Widget auf Ebene hat nicht dasselbe Height in Farbe und Graustufen
* [Konsole] Durch Klicken auf eine Zelle wird die Ansicht horizontal gescrollt.
* [Explorer] Verlagert 3D-Ressourcen werden in der 3D-Ansicht nicht korrekt geöffnet

### 5.3.4

*(Freigegeben: 16. Januar 2016)*

**Fest:**

* [Iray] Tangente/binormal werden nicht korrekt berücksichtigt
* [Explorer] Das Paket ist als unmittelbar nach dem Öffnen zu speichern markiert
* [3D-Ansicht] IBL Diffuse Reflexion ist zu stark
* [3D-Ansicht] Absturz beim Ziehen und Ablegen eines 8-Bit-Bildes von Explorer in 3D-Ansicht
* Bewerbungs-Abstürze seit 2016 Januar 1

### 5.3.3

*(Freigegeben: 10. November 2015)*

**Hinzugefügt:**

* [Inhalt] Hinzufügen von &quot;White Rauschen Fast&quot; (je nach Pixelprozessor)
* [Inhalt] Hinzufügen von &quot;Offset global horizontal/vertikal&quot; auf Musterelementen

**Fest:**

* Absturz beim Erstellen einer neuen Substance in einigen Situationen
* [Baker] Absturz, wenn durch Baking erzeugte Map den Graf aktualisieren
* [Baker] OBJ von zbrush sollten den Dateinamen für &quot;Mit Namen abgleichen&quot; verwenden.
* [Parameters] Absturz beim Rückgängigmachen/Wiederholen/Rückgängigmachen im Graf function
* [Graf] Teilungspunkte werden nicht an der richtigen Position eingefügt

### 5.3.2

*(Freigegeben: 30. Oktober 2015)*

**Hinzugefügt:**

* [Inhalt] Hinzufügen von Filterungen für die Mustereingabe auf Tile Generatoren

**Fest:**

* [3D-Ansicht] Fokuspunkt nicht korrekt initialisiert
* [3D-Ansicht] Falsche ferne Clipebene beim mehrmaligen Umschalten von 3D-Mesh-Ressourcen
* [3D-Ansicht] Kurzes Rendering-Artefakt beim Laden eines Meshs
* [3D-Ansicht] Umgebungs-Map ist schwarz, wenn die Datei nicht gefunden werden kann -> Fallback auf Standard-Envmap
* [3D-Ansicht] Absturz nach Verwendung eines benutzerdefinierten Breiten-/Längengradbilds
* [3D-Ansicht] Absturz beim Laden einer bestimmten OBJ-Datei
* [3D-Ansicht] Automatisches Laden von Meshs funktioniert nicht richtig
* [Iray] Textur kann nicht auf externem MDL zugewiesen werden
* [Iray] Nach Zurücksetzen des Materials können dem Kanal der Anisotropie keine Texturen zugewiesen werden
* [UI] Windows Popup-Menü wird angezeigt, wenn die rechte Maustaste nach dem Verschieben in 3DView losgelassen wird
* [2D-Ansicht] Das Info-Tool gibt nicht den Farbwert des Pixels unter dem Cursor zurück
* [Baker] Graustufenbilder werden als indiziert im Tag-Format gespeichert
* [Graf] Bei der Anzeige von Ausgaben in der 3D-Ansicht sollten die Kanäle zurückgesetzt werden, bevor die Ausgaben an die 3D-Ansicht gesendet werden.
* [Parameter] Der Name der Param-Eingabe ist leer, wenn er von &quot;Gelegt Knotenparameter&quot; gelegt wird
* [Leistungen] Legen Sie den onSubstanceCallbackProfileEvent-Rückruf NUR auf dem Engine fest, wenn Zeitmessungen aktiviert sind.

### 5.3.1

*(Freigegeben: 21. Oktober 2015)*

**Hinzugefügt:**

* [3D-Ansichten] Zeigt den Namen des Meshs in der Szene/Bearbeitung anstelle von &quot;Entität&quot; an.
* [3D-Ansicht] Auf Standardfarbe zurücksetzen, wenn eine neue 3D-Ansicht geöffnet wird
* [3D-Ansicht] Fokus-Kamera beim Wechsel von der Szene zur Grundform
* [3D-Ansicht] Die Renderauflösung wird angezeigt, wenn eine benutzerdefinierte Viewport verwendet wird.
* [Iray] Anpassen der Darstellung der Unterteilungsparameter
* [Iray] Ausgabe von Iray-Protokollinformationen in das SD-Protokoll
* [Baker] OBJ richtig lesen, um die Übereinstimmung nach Namen kompatibel zu machen

**Fest:**

* [3D-Ansicht] Falsche Anzeige von Meshs mit einer anderen Skala als 1,0
* [3D-Ansicht] Die automatische Berechnung in der Nähe der Clipebene funktioniert bei großen Objekten nicht gut
* [3D-Ansicht] Drahtgitter-Modus zeigt zu dicke Verdrahtungen an
* [3D-Ansicht] Fenster zum Speichern des Renderings wird nicht angezeigt, wenn Post-Effekte deaktiviert sind
* [3D-Ansicht] Absturz beim Wechseln der Geometrie
* [3D-Ansicht] &quot;QOpenGLWidget: Die Meldung &quot;Nicht initialisiertes Widget aktuell&quot; im Protokoll kann nicht erstellt werden.
* [3D-Ansicht] Die Beleuchtung wird nicht berechnet, wenn die Umgebungs-Map geändert wird, während Iray ausgeführt wird
* [3D-Ansicht] Absturz bei der Anzeige von 3D-Mesh
* [3D-Ansicht] Sehr schlechte OpenGL-Leistungen nach dem Einsatz von Iray
* [3D-Ansicht] Clipebenen nicht korrekt berechnet
* [3D-Ansicht] Durch Ändern der Umgebungs-Map wird die 3D-Ansicht nicht aktualisiert.
* [3D-Ansichten] Texturen werden bei Änderung des Grafen nicht aktualisiert
* [3D-Ansicht] GLSLFX ausgeblendeten Aufnehmer werden weiterhin im Auswahlmenü angezeigt.
* [3D-Ansicht] Material beim Öffnen der Mesh-Ressource nicht ordnungsgemäß wiederhergestellt
* [3D-Ansicht] RAM/VRAM-Speicherverlust beim Öffnen verschiedener Mesh und Zuweisen mehrerer Graf zu diesen
* [3D-Ansicht] Der Fokus berücksichtigt die Brennweite nicht
* [Iray] nvcuvid.dll fehlt (Deinstallieren Sie die vorherige Version, um die Meldung zu entfernen)
* [Iray] Dialogfeld &quot;Export der Vorgabe&quot; &quot;...&quot; nicht das Dialogfeld öffnen
* [Iray] Refraktion/Streuung funktioniert nicht korrekt im physischen\_diffuse\_Specular
* [Iray] Standard-MDL kann nicht gefunden werden (Magentafarbe)
* [Iray] Schließen Sie die Standard-Texturen nicht an das mdl-Material an, um den Wertmodus im Material &quot;Bearbeiten&quot; zu aktivieren.
* [Iray] Das Deaktivieren wird nicht ausgelöst, wenn eine Textur aktualisiert wird
* [Baker] Normaler Baker im Weltraum wird als Schwarz dargestellt.
* [Baker] Absturz beim Baking von Normalen-Map mit abgedockter 3D-Ansicht
* [Baker] Das Baking mit der Methode &quot;Eingebettet&quot;, während ein ungültiger Pfad für &quot;link&quot; festgelegt ist, verhindert das Speichern der Ressource
* [Baker] Beim Baking mit der &quot;Embedded&quot;-Methode und Ändern des Dateiformats wird die Dateierweiterung auf dem Datenträger nicht geändert.
* [Baker] Zufällige Namen für eingebettete Ressourcen haben alle einen XXX..-Namen
* [Baker] Mehrere Objekte in .obj werden nicht korrekt importiert
* [Inhalt] Material-Überblendung: Grundfarbausgabe wird nicht ausgeblendet, wenn Kanal deaktiviert ist
* [Inhalt] Weiß\_Rauschen und abgeleitete Bilder werden bei 8k nicht korrekt gerendert
* [Graf] Langsame Darbietungen am Graf
* [Graf] Absturz beim Ziehen und Ablegen des Funktionselements aus der Bibliothek in den Graf &quot;Funktion&quot;
* [Graf] &quot;Ausgaben in 3D-Ansicht anzeigen&quot; sollte nur die sichtbare Ausgabe des Knotens in der 3D-Ansicht senden.
* [Voreinstellungen] Standardbenutzer\_Projekt hat leeres &quot;Namensuffix&quot; für die Funktion &quot;Baker nach Name suchen&quot;.
* [Engine] Color -> Graustufen-Konvertierung führt zu Präzisionsverlusten
* [Konsole] Konsole/Protokoll wird durch viele Meldungen verschmutzt
* [Freigeben] Absturz beim Freigeben eines Pakets
* [UI] QuickInfo bleibt über dem Menü &quot;Zuletzt verwendete Dateien&quot; hängen
* Absturz beim Beenden

### 5.3.0

*(Freigegeben: 1. Oktober 2015)*

<b>Hinzugefügt:</b>

* [3D-Ansicht] Nvidia-Iray-Renderer hinzufügen
* [3D-Ansicht] Drehen der Umgebung mit STRG+UMSCHALT+RMB
* [3D-Ansicht] Rendern des 3D-Viewports mit einer benutzerdefinierten Auflösung (Ogl / Iray)
* [3D-Ansicht] Asynchrones Laden der Szene
* [3D-Ansicht] Die globale Szene im Szene-Browser anzeigen
* [3D-Ansicht] Deaktivieren Sie den Raster standardmäßig.
* [3D-Ansicht] Hinzufügen einer umgekehrten quadratischen Distanzdämpfung für Punktlichter
* [3D-Ansicht] Anzeigefarbparameter in RGB anstelle von RGBA
* [3D-Ansicht] Separate Beleuchtungs-/Kamera-/Umgebungseinstellungen
* [Freigeben] Verbesserungen für das Substance share-Upload-Fenster

<b>Fest:</b>

* [3D-Ansicht] Fehler bei der Normalisierung von PBR-Shadern
* [3D-Ansicht] Absturz beim Rechtsklick auf den Stammordner im Szene-Browser
* [3D-Ansicht] PBR-Shader : diffuse vs. spec Energieeinsparung und Punktlichter
* [3D-Ansicht] Mit &quot;Material/Zurücksetzen&quot; werden auch die Kanäle auf die Standardfarbe zurückgesetzt.
* [Baker] Position mit Bsphere-Normalisierung nicht zentriert
* [UI] Gleitender Windows-Status wird beim Schließen der Anwendung nicht gespeichert
* [Cooker] Kann nicht veröffentlicht werden, wenn sich das SBS in einem Pfad befindet, der ein Sonderzeichen enthält
* [Veröffentlichen] Wenn Sie nach der Veröffentlichung &quot;Enter&quot; in das Namensfeld drücken, wird das Dialogfeld abgebrochen.
* [Freigeben] Export sbs behält den Alias sbs:// nicht bei.

### 5.2.5

*(Freigegeben: 15. September 2015)*

**Hinzugefügt:**

* [Freigeben] Publish-Paket für Substance share
* [UI] Substance share-Link im Hilfemenü hinzufügen

**Fest:**

* [Cooker] &quot;Größe außerhalb des gültigen Bereichs&quot; ist ein Fehler anstelle einer Warnung.
* [Cooker] &quot;Untergraph-Ausgabe kann nicht gefunden werden&quot; ist ein Fehler anstelle einer Warnung.
* [3D-Ansicht] PBR Diffuse/spec bevorzugt Grundfarbe anstelle von Diffuse
* [3D-Ansicht] Kachelung funktioniert nicht ordnungsgemäß mit Tesselierungsschattierungen
* [Engine] Absturz beim instanziieren bestimmter sbsar-Dateien
* [Engine] Sizelog2-/pow2-Funktionen funktionieren nicht richtig
* [Engine] &quot;set&quot; in der Ausgabegröße funktioniert nicht
* [Engine] Die Mipmap-Stufe ist für negative Werte nicht eingeklemmt.
* [Inhalt] Ein Graf mit drei planaren Filtern kann nicht veröffentlicht werden.

### 5.2.1

*(Freigegeben: 27. August 2015)*

**Fest:**

* [Graf] Absturz beim Berechnen eines bestimmten SBSAR
* [Graf] Absturz beim instanziieren von fxmap mit mehreren Bildeingaben
* [Engine] Absturz mit sizelog2
* [Engine] Der Standardwert des Freigelegten Parameters wird bei DX10-Enginen ignoriert.
* [Library] Die Berechnung der Miniaturansichten ist beschädigt, wenn das Projekt einen ungültigen Alias enthält
* [Kochen] Stellen Sie &quot;unbekannt\_parameter&quot; und &quot;duplizierter Parameter&quot; als Warnung statt als Fehler ein.
* [Voreinstellungen] Engine-Cache-Limit ist bei 4095 MB blockiert
* Die Bezeichnung des Eingabeparameters [Function] wird als Identifizierung interpretiert

### 5.2.0

*(Freigegeben: 18. August 2015)*

**Hinzugefügt:**

* [Library] Fügen Sie in den Voreinstellungen eine Option hinzu, um PSD-Ebenen auszublenden/anzuzeigen
* [Parameter] Benutzerdaten dürfen in mehreren Zeilen vorliegen.
* [Graf] Fügen Sie eine Voreinstellungsoption hinzu, um Kommentare in konstanter Größe zu rendern
* [Graf] Fügen Sie eine Voreinstellungsoption hinzu, um die Anzeige neuer Knoten in 2D-Ansichten zu deaktivieren.
* [Performance] Steigerung der Pixelprozessor-Performance beim DX10-Engine
* [3D-Ansicht] Tessellation zu PBR-Shadern hinzufügen
* [3D-Ansicht] Hinzufügen einfacher Deckkraft zu PBR-Shadern (keine Sortierung nach Flächen)
* [Content] Vray/Corona/Redshift/Arnold-Ziele zum PBR-Konverterfilter hinzufügen (um Maps für diese Renderer zu konvertieren)
* [Inhalt] Fügen Sie dem normalen Kombinationsfilter die Technik &quot;Detailorientiert&quot; hinzu

**Fest:**

* Absturz beim Öffnen von SBS mit leerer Abhängigkeit
* Verknüpfung zu PSD-Ebenen wird nach dem erneuten Laden des Pakets unterbrochen
* [Funktionen] Verschachtelte Funktionen brechen die Typsicherheit
* [Funktionen] Beschriftungen und Gruppen und Beschreibungen werden nicht angezeigt.
* [Funktionen] Absturz beim Kopieren/Einfügen von einer gelöschten Funktion
* [Graf] Material-Link mit SBSAR-Grafen defekt
* [Graf] Wenn mehrere Bitmapknoten aus Ressourcen erstellt werden, wird der Knoten übereinander gestapelt.
* [Graf] Kommentarelement wird nicht an der richtigen Position erstellt, wenn ein untergeordnetes Element eines Knotens vorhanden ist.
* [Graf] Auswahl des Blockbereichs &quot;Lange Kommentare&quot;
* [Baker] Tangentialraum-Normalmap Baking führe auf Mac schwarz
* [Parameter] Visible If funktioniert nicht, wenn der Eingabename &quot;-&quot; enthält
* [Parameter] Der Schrittwert in Eingabeparametern wird ignoriert, wenn er unter 0,01 liegt.
* [Library] Tag &quot;Sichtbar in Bibliothek&quot; wird für sbsar nicht berücksichtigt

### 5.1.1

*(Freigegeben: 4. Juni 2015)*

**Hinzugefügt:**

* [Graf] Bei Verwendung von &quot;autoconnect&quot; den Abstand zwischen zwei Knoten reduzieren
* [Graf] Deaktivieren der automatischen Verbindung bei Verwendung von Drag &amp; Drop im Graf
* [Graf] Rahmen auf dem Raster einrasten
* [Graf] Knoteneinfügung über/auf ausgewählten Link für Material-Link deaktivieren
* [Voreinstellungen] Festlegen des Höchstwerts für die maximale Textur auf 8192
* [Inhalt] Hinzufügen von Symmetrie-Optionen zum Knoten &quot;Abgesicherter Transformieren&quot;

**Fest:**

* [Graf] Neuer Knoten wird auf dem Raster nicht einrasten
* [Graf] Das Austauschen von Verknüpfungen kann Schleifen/Absturz generieren.
* [Graf] Anzeigefehler, wenn Knotengröße/Timings deaktiviert sind
* [Baker] Absturz beim Baking führ mit einer Ressource, die denselben Namen wie die Szene verwendet
* [Baker] Der Standardressourcenname wird nicht aus der richtigen Projektdatei übernommen.
* [Engine] Problem mit der Pow2/log-Funktion
* [Engine] Fehler bei der Funktionsauswertung
* [Fxmaps] Absturz beim Zurücksetzen des Parameters auf die Standardeinstellung
* [FxMaps] Bewertung einer fehlerhaften Funktion
* [Voreinstellungen] Klicken auf Projektregisterkarte Absturz SD
* [3D-Ansicht] Benutzerdefinierte Verwendung wird in Kleinbuchstaben konvertiert
* [Parameter] Elemente in Dropdown-Listen können nicht neu angeordnet werden
* [Explorer] Absturz beim Verschieben eines Funktions-Grafen im Explorer

### 5.1.0

*(Freigegeben: 28. Mai 2015)*

**Hinzugefügt:**

* [Graf] Suchen/Anzeigen von Inhalten aus der Bibliothek über das Leertaste-Menü
* [Graf] Neuen Knoten anzeigen/öffnen
* [Graf] Linkumleitung (Alt+Umschalttaste)
* [Graf] Knotenübergeordnete auswählen
* [Graf] 2 Links austauschen (X)
* [Graf] Fügen Sie einen Knoten über einen Link mit Drag &amp; Drop ein.
* [Graf] Graf aus einer Knotenauswahl erstellen
* [Graf] Link löschen, wenn Alt + LMB auf einer Node-Nadel verwendet wird
* [Graf] Neuen Knoten nicht mit der Umschalttaste mit dem vorherigen verbinden
* [Graf] Hinzufügen einer Symbolleiste für Basisfilter
* [Graf] Verbessern des Rasters (einrasten- und Auflösungseffekt)
* [Graf] Verschieben Sie den Kommentar/Rahmen/die Nadel in das Kontextmenü.
* [Graf] Erstellen eines Knotens über einem markierten Link
* [Graf] Hinzufügen von Symbolen zu Funktionselementen
* [Graf] Ändern der Nadeln im Graf
* [Graf] Verwenden Sie die Umschalttaste, um die automatische Knotenverbindung zu deaktivieren.
* [Graf] Die ausgewählte Verknüpfung über die anderen Verknüpfungen ziehen lassen
* [Graf] Hinzufügen von Symbolen zu Fxmap-Knoten
* [Graf] Hinzufügen eines Schalters, um gekrümmte oder rechteckige Verknüpfungen zu zeichnen
* [Funktion] Unterscheiden Sie den verschiedenen Vektortyp im Funktions-Graf (Nadel-/Verknüpfungsfarben)
* [Funktionen] Hinzufügen von Symbolen auf Knoten und Anzeigen von Werten für Konstante / Satz / Abruf
* [Funktionen] Hinzufügen von Farben zum Knotentitel
* [Funktion] Verbessern der Leistung für die Funktionsauswertung (SSE-generierten Code verwenden)
* [Funktion] Warnung anzeigen, wenn der Knoten &quot;Set/Get&quot; leer ist
* [Baker]&#x200B;[Graf] Dither-Bitmap bei Konvertierung in 8bpc
* [Baker] Durchschnittliche Scheitelpunkt-Normale in OBJ Datei, wenn der Mesh keine
* [Baker] Übereinstimmung nach Name: Suffix als Trennzeichen verwenden
* [Parameter] Hinzufügen einer Option, um auf dem Farb-Widget zwischen RGB und HSV zu wechseln
* [Parameter] Schaltfläche &quot;Pipette hinzufügen&quot; im Farb-Widget
* [Library] Fügen Sie eine Kategorie für Basisinhalte hinzu (Kompositionsknoten, fxmap, Funktion...)
* [2D-Ansicht] Info: Anzeige im Bereich [0, 1] und HSV hinzufügen
* [3D-Ansicht] Hinzufügen von Mipmap-Unterstützung für die Umgebung
* [Abhängigkeiten] Nicht verwendete Abhängigkeiten mit dem Updater bereinigen
* [Updater] Speichern Sie Pakete nicht automatisch

**Fest:**

* [Absturz] beim Schließen des Pakets
* [Absturz] beim Öffnen des Abhängigkeitsmanagers für ein nicht gespeichertes Paket
* [Absturz] Beispiel-Farbfehler
* [Engine] Deadlock für FxMap-Kachelung-Region
* [Engine] Genauigkeitsproblem mit SSE-Engine mit Weichzeichner- und/oder Mischknoten
* [Engine] Berechnung wird nicht angehalten, wenn sie durch 0 geteilt wird
* [Explorer] Absturz beim Exportieren eines Pakets mit einer Abhängigkeit, wenn das Paket Abhängigkeitszyklen enthält
* [Explorer] Ziehen und Ablegen von Ressourcen funktioniert oft nicht
* [Baker] Baking geführt Normal wird schwarz gerendert, wenn es höher als 256\*256 ist
* [Baker] Wenn Sie ein Paket am selben Speicherort wie den Exportpfad speichern, wird der Pfad unterbrochen
* [Baker] Falscher Standardzielpfad, wenn das Paket noch nicht gespeichert wurde
* [Engine] Fehlerhaftes Pixelgrößenergebnis, wenn von der übergeordneten Funktion geerbt
* [Abhängigkeiten] Nicht verwendete Abhängigkeit wird nicht entfernt.
* [Abhängigkeiten] Absturz beim Öffnen des Abhängigkeitsfensters des Pakets, das Paketzyklen enthält
* [Graf] Auswahlrechteck werden in Abhängigkeit vom Zoom neu skaliert
* [Graf] Link &quot;einrasten&quot; nicht zur nächsten Eingabe/Ausgabe
* [Graf] Falscher Stapel beim Rückgängigmachen (kann Absturz generieren)
* [Graf] Mehrfachverbindung mit Strg funktioniert nicht, wenn die Nadel bereits angeschlossen ist
* [3D-Ansicht] Hintergrundfarbe wirkt sich auf die Farbe des Rasters aus
* [3D-Ansicht]&#x200B;[Graf] Ausgabeknoten mit Mehrfachnutzung wird nicht ordnungsgemäß an die 3D-Ansicht gesendet.
* [3D-Ansicht] Tesselation Shader: Kompilierungsfehler auf AMD-GPUs
* [2D-Ansicht] Nadel Systemproblem
* [Functions] Fehler bei der Funktionskompilierung (falls vorhanden)
* [Voreinstellungen] Suffix &quot;niedrig/hoch&quot; wird nicht korrekt aus sbsprj gelesen
* [Library] Wenn Sie einen Ordner per Drag &amp; Drop über einen anderen Ordner ziehen, wird er entfernt
* [Windows] Es können mehrere SD-Sitzungen ausgeführt werden.
* [Lizenz] Alte Lizenz wird nicht beibehalten.
* [Inhalt] Kantenerkennungs-Filterproblem

### 5.0.3

*(Freigegeben: 1. April 2015)*

**Hinzugefügt:**

* [Voreinstellungen]&#x200B;[Baker] Fügen Sie eine Option hinzu, um Tabs nach Scheitelpunkt oder Pixel zu berechnen, damit sie mit UE4 übereinstimmen.
* [Library] bilineare Filterungen für Miniaturen verwenden
* [Baker] Ermöglicht die Downskalierung des Fensters auf ein Height von weniger als 800 Pixel.
* [3DView] Ausgleichen der Umgebungs-Map-Belichtung/Normalisierung der Drehung, um konsistente Blitze zu erhalten
* Benennen Sie den Tastaturbefehl der Anwendung mit der Hauptversion

**Fest:**

* [Graf] Absturz beim Löschen einiger Phantom-Knoten
* [Graf] angedockter Knoten bleibt angedockt, wenn der Knoten dupliziert wird
* [Graf] Absturz beim Löschen von Knoten
* [Graf] Exportausgabeneinstellungen werden nicht pro Graf gespeichert
* [Graf] Ungültiger Knotenandockingstatus beim Löschen des Knotens
* [Baker] Fehler werden nicht mehr in einem Dialogfeld angezeigt
* [Baker] Fehlende Ressource wird im Fenster &quot;Baking&quot; nicht als fehlend angezeigt
* [Veröffentlichen] fehlgeschlagenes Fenster sollte nicht bearbeitbar sein
* [Veröffentlichen] SBSAR Falsches Ergebnis
* [3D-Ansicht] Mehrere Materials aus aktualisierten FBX-Meshs werden nicht ordnungsgemäß neu geladen.
* [3D-Ansicht] Diffuse SH kann in einigen Fällen in PBR-Shadern negative Werte erzeugen
* [2D-Ansicht] Die angezeigte Bittiefe für Ressourcenbilder beträgt immer 8 Bit.
* [Parameter] Parameter werden nicht immer in den Eigenschaften des Grafen angezeigt
* [Menü] &quot;Protokolldatei exportieren&quot;. action kann die log.txt-Datei nicht finden
* [BatchTools] Subsmutator-Fehler
* [Explorer] Das Laden von Paketen behält die Markierung bei
* [Eigenschaften] Absturz beim Löschen einer Funktion für einen enum-Parameter
* [Voreinstellungen] Mikkt Tangentialraum-Plug-in ist in user\_project nicht auf Standard festgelegt
* [Evaluierung/Aktivierung] Online kann unter Windows nicht ausgewertet/aktiviert werden
* Computing-Statusleiste verschiebt die Schnittstelle beim Aktualisieren
* Mehrere SD gleichzeitig starten
* Player-URL aktualisieren, wenn .exe nicht gefunden wird
* Dateiänderung auf Datenträger nicht richtig erkannt

### 5.0.2

*(Freigegeben: 17. März 2015)*

**Hinzugefügt:**

* [Library] Hinzufügen einer normalen Steuerung im Material\_adjustment\_blend
* [Library] Fülloption für &quot;Normal&quot; in Material hinzufügen\_color\_blend
* Upgrade auf Qt 5.4.1

**Fest:**

* [Absturz] OSX 10.9 und 10.10 in FreeImage
* [Absturz] Beim Öffnen einer FBX-Datei, die Elemente ohne Scheitelpunkt enthält
* [Graf] Drag-and-Drop-Probleme
* [Graf] Cache-Tastaturbefehl leeren ist defekt
* [Graf] TGA wird in SD schwarz/transparent angezeigt
* [Library] Triplanare Graustufen-Normaleingabe falsch
* [Library] Der Edge Detect Node funktioniert nicht ordnungsgemäß mit dem CPU-Engine
* [Parameter] Schiebereglerbereich für float2/3/4 falsch
* [Parameters] &quot;Leg Parameters&quot; zweimal ausführen Absturz Designer
* [Konsole] Die Größe wird nicht korrekt geändert.
* [Console] Duplizierung in der Kanalliste: View3D und 3DView
* [3DView] Die in glslfx definierte Parameterreihenfolge wird in der GUI nicht beibehalten.
* [Explorer] Absturz beim Aktualisieren fehlender Texturen auf der Festplatte
* [Funktion] Wert ändern und Bearbeiten führt zu Absturz
* [Baker] Absturz beim Öffnen des Bakings auf einer fehlenden 3D-Ressource
* [PSD] Psdparse-Absturz (MSVCR120.dll fehlt)
* [Info-Fenster] Fehlender Zeilenumbruch bei Steam-Version
* [SBS] Nicht verwendete neue Engine-Funktionen in SBS
* [Sbsar] Neue Funktionen werden in SD nicht unterstützt
* [Ui] Die Fortschrittsleiste wird nach Abschluss eines Exports mit Abhängigkeiten nicht gelöscht
* vcomp100.dll nicht gefunden beim Starten von SD auf einem neu installierten Windows 7

**Bekannte Probleme:**

* [Windows 8] Drag &amp; Drop funktioniert beim ersten Start nicht. Starten Sie SD neu, um es zu beheben.

### 5.0.1

*(Freigegeben: 05. März 2015)*

**Fest:**

* Fehler beim Exportieren von Bitmaps unter Windows behoben.

### 5.0.0

*(Freigegeben: 04. März 2015)*

**Hinzugefügt:**

* [Exportieren] Alphakanal für TGA und BMP verwerfen, wenn er vollständig undurchsichtig ist
* [3d View] PBR-Shader standardmäßig einstellen
* [2D-Ansicht] Wechseln Sie zur Bildanzeige als Alpha-Integriert.
* Größe: Hinzufügen einer Breiten-/Height-Sperre/Anzeigen von Werten in Dropdown-Listen
* [Abhängigkeiten] Neuer Abhängigkeitsmanager
* [Abhängigkeiten] zeigt die Knoteninstanz an, die einer Abhängigkeit entspricht.
* [Abhängigkeit] Öffnen Sie ein Abhängigkeitspaket im Paket-Explorer
* [Engine] Überblendung: Unterstützung des Parameters &quot;Deckkraft&quot; bei Verwendung einer Maske
* [Engine] Überblendung: Hinzufügen neuer Füllmethoden (Overlay, Screen, Softlight, Divide)
* [Engine] Überblendung: gerade Alpha-Überblendung
* [Engine] Neuer Dynamische Verlauf
* [Engine] Neuer Distanzknoten
* [Engine] Neuer Pixelprozessor
* [Engine] Fxmap: Unterstützung dynamischer Funktionen für Eingabebilder
* [Engine] Funktion Sampler: bilineare Probenahme unterstützen
* [Engine] Fxmap: Unterstützung bilinearer/nächster Filterungen für Eingabebilder
* [Engine] Fxmap: Unterstützung für gerades/vormultipliziertes Eingabebild Alpha
* [Baker] Fügen Sie eine Option hinzu, um die Geometrie anhand des Meshs zwischen Meshs mit niedriger und hoher Auflösung anzupassen.
* [Vorlagen] Erstellen einer Vorlagensubstanz für Substance Painter
* [Baker] Neue Textur Map vom Mesh Baker
* [Graf] Fügen Sie eine &quot;Kompatibilitätsprüfung&quot; hinzu, um Knoten hervorzuheben, die nicht mit dem vorherigen Engine kompatibel sind.
* [UI] Anpassungen des Hilfemenüs
* [Voreinstellungen] Stellen Sie Mikkt Tangentialraum-Plug-in als Standard ein (setzen Sie es in den Voreinstellungen auf Standard, wenn SD4 installiert ist)
* [Library] Neue HDR-Maps hinzufügen
* Neue Substance aus Vorlage
* Zu Qt5 wechseln
* Aktualisieren des Lizenzsystems auf SD5

**Fest:**

* [Nur Mac] Farbwählerproblem mit Retina-Display
* [Nur Mac] Ziehen Sie das Drag &amp; Drop-Symbol in der 3D-Ansicht unter Mac OS, um die Ansicht ebenfalls zu drehen
* [Baker] Das Baking einer Map ohne Ausgabeordner erzeugt eine leere Textur
* [Graf] Andockte Knoten im Rahmen bewegen sich seltsam
* [Parameter] Benutzerdefinierte Bibliothekspfade werden nicht aus sbsprj-Dateien geladen
* [3D-Ansicht] STRG+R zum erneuten Laden aller Shader löst auch das Zurücksetzen der 3D-Ansicht aus
* [3D-Ansicht] Umschlag Mipmap Height-Uniform-Schalter auf Standard beim Laden von Shader
* [3D-Ansicht] PBR-Shader: Diffuse vs. baseColor typo
* [Library] Nicht rekursiver Bibliothekspfad bricht verknüpfte Texturen in Paketen
* [Library] Umgebungs-Map zeigt keine .hdr-Datei an.
* [Explorer] &quot;Kopieren/Einfügen&quot; für den Stoff sollte nicht möglich sein.
* [Explorer] Rechtsklick auf die Option &quot;Einfügen&quot;, die auf einem Graf noch verfügbar ist
* [Funktion] QuickInfo des Samplers ist falsch
* [Graf] Im Kompaktmodus zeigen Instanzen nicht alle Verknüpfungsnamen an, wenn sie automatisch erweitert werden, um einen Graustufenkonverter hinzuzufügen
