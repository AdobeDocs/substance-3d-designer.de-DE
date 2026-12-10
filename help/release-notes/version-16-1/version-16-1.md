---
title: Version 16.1
description: Lesen Sie die Versionshinweise für Substance 3D Designer 16.1, um mehr über neue Funktionen, Verbesserungen und Fehlerbehebungen zu erfahren.
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '1737'
ht-degree: 0%
---

# Version 16.1

Diese Version 16.1 bietet ein brandneues Graf-Design für bessere Lesbarkeit, einen nativen MaterialX-Export für die Verwendung Ihrer Materialien in jeder kompatiblen Pipeline und den Import von Illustrator-Dateien zur Wiederverwendung Ihrer Vektorgrafiken direkt in Ihren Grafen. Außerdem werden neue Größenänderungsoptionen für Bitmaps eingeführt.

*Freigabedatum: 8. Dezember 2026*

<img src="./version-16-1.resources/version-16-1-banner.png" alt="Banner für Substance 3D Designer Version 16.1" style="margin-top: 32px; margin-bottom: 32px">


## Neues Graf-Design

Jeder Designer-Workflow basiert auf diesem Graf - und er hat jetzt ein völlig neues Aussehen erhalten!

Die Knoten, Verbindungen und Farben wurden neu gestaltet, damit die Graf **leichter lesbar sind**, unabhängig davon, ob Sie bereits Erfahrung mit der Navigation in großen Grafen haben oder gerade erst mit Designer beginnen. Materials zu bauen, hat noch nie so gut gefühlt.

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-graph-before-after.png" alt="Graf-Design in Designer 16.0 und 16.1" />

### Ein modernisierter Look

* **Knoten** verfügen jetzt über abgerundete Ecken, dünnere Ränder und klarere Titel.
* **Verbindungen** wurden neu gestaltet, einschließlich reduzierter, gruppierter und &#39;add input&#39;-Verbindungen.
* **Auswahl- und Hover-Status** wurden überarbeitet, sodass Sie immer wissen, womit Sie interagieren.
* **Deaktivierte, angedockte und leere Knoten** haben ein dediziertes Aussehen, das auf einen Blick identifiziert werden kann.
* Mit einer **aktualisierten Farbpalette** können Sie Knotentypen schnell voneinander unterscheiden, und die Farben des Elementstatus bleiben vollständig sichtbar, wenn sie verkleinert werden.

Das neue Design gilt für alle Grafen: Substance Graf, Funktions-Graf und FX-Map Graf.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-substance.png" alt="Neues Design für Substance-Graf" /><br><i>Substance Graf</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-function.png" alt="Neues Design für Funktions-Graf" /><br><i>Function Graf</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-fxmap.png" alt="Neues Design für FX-Map Graf" /><br><i>FX-Map Graf</i>
        </td>
    </tr>
</table>

### Reibungslosere Interaktionen

Die Suche wurde überarbeitet: Die [Suchleiste](../../interface/the-graph-view/node-finder/node-finder.md) ist jetzt **immer verfügbar** in der oberen rechten Ecke des Grafen, und die Fuzzy-Suche gibt relevantere Ergebnisse zurück.
Einige Verbesserungen der Lebensqualität beschleunigen auch die tägliche Bearbeitung von Graf:

* Mit Tastaturbefehlen hinzugefügte Knoten werden jetzt an der Cursorposition **&#x200B;**&#x200B;erstellt.
* Elemente werden beim Bewegen des Mauszeigers hervorgehoben, und Knoten, bei denen der Mauszeiger bewegt wird, werden über überlappenden Knoten angezeigt.
* Beim Framing mit der Taste &quot;`F`&quot; werden ausgewählte Verbindungen ignoriert und ausgewählte Knoten in den Mittelpunkt gestellt.
* Neue Rahmen können mit einer **zufälligen Farbe** erstellt werden.
* Halten Sie `Alt` gedrückt, wenn Sie ein Auswahlfeld zeichnen, um Rahmen aus der Auswahl auszuschließen.
* Die Option &quot;**Verbindung-Namen anzeigen**&quot; ist jetzt in FX-Map Graf verfügbar.


## MaterialX-Export

[MaterialX](https://materialx.org/) ist ein offener Standard für die Darstellung von Inhalten für Rich-Material- und Look-Development, der in vielen DCCs, Game-Enginen und Renderern unterstützt wird und über USD übertragbar ist.

Nach der [OpenPBR-Unterstützung, die in Designer 16.0](../version-16-0/version-16-0.md#openpbr-support) eingeführt wurde, können Sie Ihre Substance-Graf jetzt **als MaterialX-Materialien exportieren**. Erstelle dein Material einmal in Designer und bringe es mit nur wenigen Klicks in eine beliebige MaterialX-Pipeline.

<img style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-materialx-render.png" alt="Aus Designer als MaterialX exportierte und in anderen Anwendungen gerenderte Materialien" />

### Exportieren eines Grafen als MaterialX

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="50%" style="border: 0">
            <p>Klicken Sie im Explorer mit der rechten Maustaste auf einen Substance-Graf und wählen Sie <b>Als MaterialX exportieren</b> aus, oder öffnen Sie die neue <a href="../../compositing-graphs/export-materialx/export-materialx.md">Registerkarte für MaterialX</a> im Fenster "Ausgaben exportieren".</p>
            <p>Designer generiert eine <code>.mtlx</code>-Datei zusammen mit allen Texturen des Grafen:</p>
            <ul>
                <li>Wählen Sie einen <b>dedizierten Ordner</b> für die Textur Maps aus.</li>
                <li>Die Ausgaben werden <b> mit dem Materialmodell </b> des Grafen verglichen, sodass das exportierte Material gültig ist.</li>
                <li><b>Versatz</b> wird unterstützt.</li>
            </ul>
        </td>
        <td width="50%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-export-tab.png" alt="Als MaterialX exportieren im Kontextmenü des Explorers" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>Um Platz für die neue Registerkarte zu schaffen, wurden die vorhandenen Registerkarten des Fensters &quot;Ausgabe exportieren&quot; umbenannt: **Von Graf** ist jetzt **Texturen**, und **Stapel** ist jetzt **Stapel-Texturen**.

<img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-comp.png" alt="Aus Designer als MaterialX exportierte und in anderen Anwendungen gerenderte Materialien" />
<i>OpenPBR-Material in Designer gerendert, als MATX-Datei exportiert und dann in Autodesk Maya mit Arnold gerendert.</i>


## Import von Illustrator-Dateien

Vektorgrafiken direkt in Designer importieren. Adobe Illustrator-Dateien (`.ai`) können jetzt [&#x200B; als Bitmapressourcen &#x200B;](../../resources/ai-artboard-resource/ai-artboard-resource.md) verwendet werden, genau wie [Photoshop-Dokumente](../../resources/psd-resource/psd-resource.md).

Logos, Aufkleber, Etiketten, Muster... Arbeite an Projekten in Illustrator. Arbeite weiter mit Grafiken, die du für Materialvariationen verwenden kannst.

### Verknüpfen von Illustrator-Dateien

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p><a href="../../resources/importing-linking-and-new/importing-linking-and-new-resources.md#linked-resources">Verknüpfen</a> und <code>.ai</code> durch <b>Verknüpfen &gt; Illustrator-Datei</b> im Explorer oder ziehen Sie sie einfach per Drag &amp; Drop in den Explorer oder in den Graf.</p>
            <p>Wenn die Datei mehrere Zeichenflächen enthält, können Sie im Dialogfeld <b>Bilder auswählen</b> die benötigten auswählen. Jede Zeichenfläche wird zu einer eigenen Ressource, verschachtelt unter ihrer <code>.ai</code>-Datei im Explorer, und zwar auf die gleiche Weise wie Ebenen von Photoshop-Dokumenten.</p>
            <p>Die Option <b>Ebenen in Photoshop-Dokumenten anzeigen</b> im Abschnitt "Library" der <a href="../../interface/preferences-window/project-settings/project-settings.md">-Projekteinstellungen</a> gilt jetzt auch für Illustrator-Zeichenflächen.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-illustrator-explorer.png" alt="Illustrator Zeichenflächen im Explorer" />
        </td>
    </tr>
</table>

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-illustrator-select-artboards.png" alt="Dialogfeld &quot;Bilder auswählen&quot; mit den Zeichenflächen einer Illustrator-Datei" />

### Verwenden von Zeichenflächen in Grafen

Zeichenflächen werden in Bitmap-Knoten gerastert, die mit der **nativen Auflösung** der Zeichenfläche erstellt werden und sie im **Format des Knotens** rendern. In Kombination mit den neuen [Bitmap-Größenänderungsoptionen](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md#parameters) wird Ihre Grafik genau so platziert, wie Sie es möchten.

Da die `.ai`-Datei verknüpft ist, werden in Illustrator gespeicherte Änderungen in Designer automatisch **&#x200B;**&#x200B;neu geladen. So können Sie die Bearbeitung Ihrer Grafiken fortsetzen, ohne sie erneut zu importieren. Dasselbe gilt für Ebenen von Photoshop-Dokumenten.

>[!NOTE]
>
>Der Import von Illustrator-Dateien ist nur unter Windows und macOS verfügbar.


## Optionen zur Änderung der Bitmapgröße

Bitmaps entsprechen in den seltensten Fällen der Größe Ihres Grafen. Der Knoten [Bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) gibt Ihnen jetzt die vollständige Kontrolle darüber, wie eine Bitmap in die Ausgabe eingepasst wird, sodass Logos, Aufkleber und andere nicht quadratische Bilder ihre Proportionen beibehalten.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-stretch.png" alt="Bitmapknoten: Gedehnt Größenänderungsmodus" /><br><i>Dehn</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-keep-aspect-ratio.png" alt="Bitmapknoten: Seitenverhältnis-Größenänderungsmodus beibehalten" /><br><i>Seitenverhältnis beibehalten</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-no-resize.png" alt="Bitmapknoten: Kein Größenänderungsmodus" /><br><i>Keine Größenänderung</i>
        </td>
    </tr>
</table>
<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p>Für den Bitmap-Knoten sind neue Parameter verfügbar:</p>
            <ul>
                <li><b>Größenänderungsmodus</b> steuert, wie die Bitmap in der Ausgabe skaliert wird: <i>Dehn</i> füllt die Ausgabe vollständig aus (vorheriges Verhalten und Standardwert), <i>Seitenverhältnis beibehalten</i> skaliert die Bitmap so, dass sie an die Größe angepasst wird, während ihre Proportionen beibehalten werden, und <i>Keine Größenänderung</i> behält die Bitmap in ihrer Originalgröße bei.</li>
                <li><b>Ausrichtung</b> positioniert die Bitmap in der <i>Mitte</i> oder in der <i>oberen linken</i> Ecke der Ausgabe, wenn sie nicht gefüllt ist.</li>
                <li><b>Die Auffüllungsfarbe </b> füllt den leeren Bereich um die Bitmap aus.</li>
            </ul>
            <p>Der Parameter <b>Resize method</b> ermöglicht es Ihnen weiterhin, zwischen <i>Smooth</i> und <i>Nearest</i>-Filterungen zu wählen. Er ist deaktiviert, wenn keine Größenänderung erfolgt.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-fabric.png" alt="Stoffe" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>Bitmapknoten, die aus Photoshop-Ebenen und Illustrator-Zeichenflächen erstellt wurden, verwenden jetzt die Potenz von zwei Auflösungen, die der nativen Auflösung der Ebene bzw. Zeichenfläche entsprechen, wie dies bereits bei anderen Bitmaps der Fall ist.


## Andere Änderungen

### Bearbeiten von Vektorgrafiken

Die [Vektorbearbeitungswerkzeuge](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md) der SVG-Ressourcen wurden um verbesserte Form- und Pfadgeneratoren, neue Konstruktionsverhalten, verfeinerte Form- und Pfadmodifizierer und eine vollständige Unterstützung für das Sperren des Seitenverhältnisses von Stiften erweitert.

### Graf-Symbole

Graf-Symbole werden jetzt mit unseren neuen internen [3D-Renderern](../../interface/3d-view/3d-renderers/3d-renderers.md) für präzisere Vorschauen generiert. Wenn Sie mit dem Mauszeiger über das Symbol in den Eigenschaften zeigen, wird eine größere Vorschau angezeigt.


## Versionshinweise

### 16.1.0

*(veröffentlicht am 8. Dezember 2026)*

### Hinzugefügt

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

### Fehlerbehebungen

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
