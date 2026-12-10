---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/interface/3d-view.html"
breadcrumb-title: ""
description: Verwenden Sie die 3D-Ansicht in Substance 3D Designer, um eine Vorschau der Materialien auf 3D-Objekten anzuzeigen und die Lichtverhältnisse zu testen.
helpx_creative_field: ""
helpx_description: Designer > Interface > 3D view
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 3D-Ansicht
user-guide-description: ""
user-guide-title: ""
source-git-commit: 674869263a4c5baf7d33a619299035e974106518
workflow-type: tm+mt
source-wordcount: '3559'
ht-degree: 1%
---

# 3D-Ansicht

Anhand der 3D-Ansichten können Sie Ihre Materials mit benutzerdefinierten Meshs und gerenderten PBR-Materialien anzeigen und verstehen.<br>Wie bei allen Substance 3D Designer-Fenstern funktioniert es über Kontextmenüoptionen und Drag &amp; Drop-Vorgänge mit anderen Fenstern zusammen.

Die 3D-Ansicht bietet außerdem zwei Hauptmethoden zum Rendern von Materialien in 3D-Szenen:
* Schnelle Visualisierung in Echtzeit mit den Renderern **Rasterizer** und **OpenGL**
* Raytraced-Renderer von hoher Qualität mit **GPU-Pfadverfolgung**-Renderer

Weitere Informationen: [3D-Renderer](3d-renderers/3d-renderers.md)

+++ Das Andock der 3D-Ansicht

![3d-view.png](3d-view.resources/3d-view.png)

+++

## Interaktionen mit Viewporten

Im folgenden Abschnitt wird erläutert, wie Sie allgemeine Aktionen kurz durchführen, zusammen mit einem animierten GIF, um den Prozess zu veranschaulichen.

![Viewport navigation](3d-view.resources/3d-navigate.gif "Viewport navigation")

### Navigation

Die Kamera der 3D-Ansicht und die Umwelt können auf drei Arten manipuliert werden:

* <b>Orbit:</b> LMB+Ziehen
* <b>Balance</b>: MMB+Ziehen/Strg+RMB+Ziehen
* <b>Zoom</b>: Bildlauf mit Mausrad/RMB + Ziehen
* <b>Umgebung drehen:</b> ⇧+RMB+Ziehen
* <b>Fokus auf ausgewählten Mesh:</b> F (fokussiert auf die gesamte Szene, wenn keine Auswahl vorhanden ist)
* <b>Kreispunktlicht 1:</b> Strg+⇧+LMB+Ziehen
* <b>Punktlicht 1 näher zum Ursprung bzw. von diesem weg bewegen:</b> Strg+⇧+RMB+Ziehen
* <b>Kamera-Umlaufposition zurücksetzen:</b> R
* <b>Position und Eigenschaften der Umlaufbahn der Kamera zurücksetzen:</b> ⇧+R

Verwenden eines Trackpads (nur macOS)

* <b>Kreisen:</b> Wischen mit zwei Fingern
* <b>Schwenken:</b> ⇧+Wischen mit zwei Fingern
* <b>Zoom: </b>Zwei Finger zusammenziehen/⌘ + Zwei Finger wischen
* <b>Umgebung drehen:</b> ⇧+Wischen mit zwei Fingern

>[!NOTE]
>
> Zoomrichtung
> 
> Jede der Zoommethoden ist invers:
> 
> * Das Mausrad nach oben *zieht* die Szene näher
> * RMB und Ziehen nach oben *schiebt* die Szene weg
> 
> Die Zoomrichtung kann in den [Voreinstellungen](../../interface/preferences-window/preferences-window.md) umgekehrt werden.

### Auswählen und Fokussieren

Sie können mit Meshs direkt im Viewport interagieren:

<b>Halten Sie ⇧ gedrückt und klicken Sie auf LMB auf einem Mesh, um einen Mesh auszuwählen.</b> Ausgewählte Mesh werden blau umrandet.

<b>Drücken Sie F, um sich auf einen ausgewählten Mesh zu konzentrieren</b>. Wenn Sie einen Mesh fokussieren, wird die Kamera in den Rahmen verschoben und umkreisen sie.

<b>Klicken Sie auf RMB, während ein Mesh ausgewählt ist</b>, um auf seine Material-Aktionen in einem Kontextmenü zuzugreifen.

<b>Drücken Sie die Esc-Taste, um die Auswahl aufzuheben.</b> Der Cursor muss sich nicht auf dem Mesh befinden.

![3D-Ansicht - Fokus und Auswahl aufheben](3d-view.resources/sceneBrowser-focus.gif "3D-Ansicht - Fokus und Auswahl aufheben"){zoomable="yes"}

*Auswählen, Fokussieren, Auswahl aufheben*

![3D-Ansicht - Kontextmenü](3d-view.resources/sceneBrowser-contextualMenu.gif "3D-Ansicht - Kontextmenü"){zoomable="yes"}

*Auswählen, Kontextmenü*

>[!NOTE]
>
> Diese Aktionen sind für den veralteten [OpenGL](../../interface/3d-view/3d-renderers/3d-renderers.md)-Renderer nicht verfügbar.

### Ändern der Umgebungsbeleuchtung (IBL)

Designer funktioniert standardmäßig mit bildbasierter Beleuchtung (IBL). Eine Bitmap mit hohem Dynamikbereich wird zum Rendern der Umgebungsbeleuchtung verwendet.

Sie können diese Umgebung um Ihr 3D-Objekt drehen oder entweder voreingestellte oder benutzerdefinierte HDR-Lichtumgebungen laden. Bitte beachten Sie, dass Ihre HDR-Bilder eine äquirektanguläre Projektion verwenden und eine Genauigkeit von 32-Bit-Gleitkommazahlen haben sollten.

⇧+RMB+Ziehen <b> dreht die Umgebung </b> in der 3D-Ansicht.

Um eine präzise Drehung festzulegen, verwenden Sie <b>Umgebung > Bearbeiten</b> in der oberen 3D-Ansicht-Symbolleiste und ändern Sie den Schieberegler <b>Drehwinkel</b> im Eigenschaftenfenster.

Um eine voreingestellte HDR.-Lichtumgebung zu verwenden, klicken Sie in der [3D-Ansicht](../../interface/the-library/the-library.md) auf den Abschnitt <b> HDRI-Umgebungen</b> der <b>Bibliothekskategorie </b> und ziehen Sie dann eines der Symbole per Drag &amp; Drop in die 3D-Ansicht.

Um Ihre eigene, benutzerdefinierte HDR. light-Umgebung zu verwenden, importieren Sie ein HDR.-Bild, indem Sie die Datei per Drag &amp; Drop in ein Paket im Explorer-Fenster ziehen (<b>Verknüpfen</b> der Datei, wenn Sie dazu aufgefordert werden). Ziehen Sie dann die Ressource per Drag-and-Drop und wählen Sie <b>Breiten-/Längenpanorama</b> als Ziel aus.

### Punktlichter

Wechseln Sie zu <b>Lichtquellen > Eigenschaften bearbeiten</b>, um Punktlichter in Ihrer Szene umzuschalten.

Punktlicht 1 kann durch Halten von LMB oder RMB und Ziehen im Viewport im Beleuchtungsmodus um den Ursprung der Szene bewegt werden. <img src="3d-view.resources/image2020-9-17-10-30-37.png" width="24" />

Im Kamera-Modus <img src="3d-view.resources/image2020-9-17-10-31-32.png" width="24" />, Sie können auch vorübergehend in den Beleuchtungsmodus wechseln, indem Sie Strg+⇧ in Kombination mit den Maustasten gedrückt halten.

## Daten in 3D-Ansichten anzeigen

![Substance-Graphausgaben anzeigen](3d-view.resources/3d-material.gif "Substance-Graphausgaben anzeigen")

### Substance-Graphen

Sie können ganze Materials als komplettes Material in der 3D-Ansicht anzeigen. Dies ist die gängigste Arbeitsweise und passt die [Verwendungsattribute auf Ausgabeknoten](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) an die entsprechenden Textur-Slots des 3D-Materials an. Das bedeutet, dass Ihre Ausgaben richtig eingestellt werden müssen (mithilfe von Vorlagen wird dies sichergestellt) und dass Sie Material/Viewport Shader unterstützt ausgewählt haben.

Sie können alle Ausgaben eines Grafen anzeigen, indem Sie auf *RMB* in einem leeren Bereich in der [Graphansicht](../../interface/the-graph-view/the-graph-view.md) klicken und im Kontextmenü die Option **Ausgaben in 3D-Ansicht anzeigen** auswählen.

Sie können die Ausgaben eines Grafen auch anzeigen, ohne ihn öffnen zu müssen, indem Sie auf RMB auf einer Graf-Ressource im Dock [Explorer](../the-explorer-window/the-explorer-window.md) klicken und im Kontextmenü die Option **Ausgaben in 3D-Ansicht anzeigen** auswählen.

Alternativ zum Kontextmenü des Grafen können Sie dasselbe Ergebnis erzielen, indem Sie den Graf aus dem [Explorer](../the-explorer-window/the-explorer-window.md)-Dock in die 3D-Ansicht ziehen.

Wenn *einen Graf* lädt, werden seine Ausgaben standardmäßig automatisch in der 3D-Ansicht angewendet. Sie können dieses Verhalten in den [Voreinstellungen](../../interface/preferences-window/preferences-window.md) deaktivieren. Gehen Sie zu **Bearbeiten > Voreinstellungen > Graf > Allgemein** und deaktivieren Sie die Option **Ausgaben in 3D anzeigen, wenn Sie eine Option für Graf** öffnen.

>[!NOTE]
>
> **Mehrere Material-Steckplätze**
> 
> Wenn Sie benutzerdefinierte Meshs mit mehr als einem Material verwenden, werden Sie aufgefordert, den Steckplatz für das Material auszuwählen, dem das Material zugewiesen werden soll. Klicken Sie bei einer der oben genannten Methoden auf einen Steckplatz, um Ihre Auswahl zu bestätigen. Weitere Informationen zu Materialien und ihren Zuweisungen finden Sie unten im Abschnitt mit den Details.

![Anzeigen von Knoten und Graphausgaben in 3D-Ansichten](3d-view.resources/3d-channel.gif "Anzeigen von Knoten und Graphausgaben in 3D-Ansichten")

### Individueller Node/Graphausgabe

Sie können nur eine einzige Ausgabe in einem beliebigen verfügbaren Material-Kanal in der [3D-Ansicht](https://substance3d.adobe.com/) anzeigen. Dies wird weniger häufig verwendet, ist aber gut für die Vorschau von Schnelltests oder einzelnen Knoten ohne Ausgabe geeignet.

Sie können einen beliebigen Knoten anzeigen, nicht nur Ausgabeknoten, indem Sie mit der rechten Maustaste auf den Knoten in der [Graphansicht](../../interface/the-graph-view/the-graph-view.md) klicken und <b>In 3D-Ansicht anzeigen</b> auswählen. Ihnen wird eine Liste mit verfügbaren Kanälen angezeigt, denen der Knoten zugewiesen werden kann. Klicken Sie zum Bestätigen auf eine beliebige Option.

Sie können auch *RMB* verwenden, um einen beliebigen Knoten per Drag &amp; Drop aus der Graphansicht in die 3D-Ansicht zu ziehen. Ihnen wird eine Liste mit verfügbaren Kanälen angezeigt, denen der Knoten zugewiesen werden kann. Klicken Sie zum Bestätigen auf eine beliebige Option.

Sie können jede individuelle Graphausgabe anzeigen, indem Sie die Graf-Ressource im Dock [Explorer](../the-explorer-window/the-explorer-window.md) erweitern und diese Ausgabe mit *LMB* in die 3D-Ansicht ziehen. Ihnen wird eine Liste mit verfügbaren Kanälen angezeigt, denen der Knoten zugewiesen werden kann. Klicken Sie zum Bestätigen auf eine beliebige Option.

![Anzeigen von benutzerdefinierten 3D-Meshs](3d-view.resources/3d-mesh.gif "Anzeigen von benutzerdefinierten 3D-Meshs")

## Anzeigen (benutzerdefinierter) 3D-Szenen

Designer bietet eine Vielzahl an Meshs. Diese Meshs haben einheitliche, verwendbare UV-Koordinaten und dienen den meisten Szenarien für Kachelung-Texturen. Auch das Importieren und Anzeigen eigener 3D-Meshs ist möglich.\
Wählen Sie einen der standardmäßigen Mesh über das Dropdown-Menü <b>Szene</b> in der oberen Leiste aus.

Für benutzerdefinierte 3D-Szenen gehen Sie zum Abschnitt [Arbeiten mit 3D-Szenen](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md).

![Material-Eigenschaften ändern](3d-view.resources/3d-materials.gif "Material-Eigenschaften ändern")

## Shader-Eigenschaften ändern

In Designer sind standardmäßig einige verschiedene [Shader](../../learning-tutorials/essentials/glossary/glossary.md#s) verfügbar, und jeder Shader verfügt über Optionen, die über die reinen Textur-Kanäle hinausgehen. Sie können einzeln konfiguriert werden.

Beachten Sie, dass sich die Shader in den [3D-Renderern von Designer](../../interface/3d-view/3d-renderers/3d-renderers.md) unterscheiden, und beim Wechseln der Renderer werden nur die mit einer Bezeichnung &quot;Allgemein&quot; markierten Einstellungen übernommen.

Wechseln Sie zum Ändern des aktuellen Shader zum Menü **Materials** und öffnen Sie dann das Untermenü für das Material, das Sie bearbeiten möchten.

Um beispielsweise die Eigenschaft &quot;a Material&quot; für das Material &quot;`Default`&quot; in der Szene &quot;Plane (hi-res)&quot; anzupassen, navigieren Sie zu **Materialien > Standard > Eigenschaften bearbeiten**. Suchen Sie dann die Eigenschaft &quot;Material&quot; im Eigenschaften-Dock.

Schattierungen können mit den Aktionen &#39;Material zurücksetzen&#39; oder &#39;Auf Szene zurücksetzen&#39; im Untermenü zurückgesetzt werden. Wenn Sie Substance-Graphausgaben in der 3D-Ansicht angezeigt haben, müssen Sie sie erneut anwenden.

>[!NOTE]
>
> **Info über Tessellation**
> 
> Die Tessellation eines Meshs kann mithilfe des Parameters **Tessellation** im Popup-Fenster [Versatz](displacement/displacement.md#tessellation) angepasst werden.
> Die spezifische Eigenschaft, die von diesem Parameter gesteuert wird, hängt vom aktuellen 3D-Renderer ab:
> 
> * **Rasterizer/GPU-Pfadverfolgung:** Eigenschaft pro Objekt mit dem Namen **Ebene verbessern**. Wählen Sie ein `Mesh`-Objekt im [Szene-Browser &#x200B;](scene-browser/scene-browser.md) aus, um seine Eigenschaften anzuzeigen und direkt zu bearbeiten.
> * **OpenGL:** Eigenschaft pro Material mit dem Namen **Tessellation**. Wechseln Sie zu den [Material-Eigenschaften](#change-shader-properties), um sie direkt zu bearbeiten.

![Exportieren der Szene](3d-view.resources/3d-view-export-scene.gif "Exportieren der Szene")

## Szene exportieren

Erfahren Sie mehr über das Exportieren von 3D-Szenen in [dieser Seite](../../learning-tutorials/workflows/working-with-3d-scenes/exporting-scenes/exporting-scenes.md).

### Tessellierten Mesh exportieren (nur OpenGL-Renderer)

Sie können den Mesh aus <b>3D-Ansichten</b> in eine Datei in den Formaten <b>OBJ</b>, <b>FBX</b> oder <b>PLY</b> exportieren. Wenn der Versatz *Tessellation* aktiviert ist, wird die Unterteilung der Geometrie in den exportierten Mesh Baking geführt.

Die Scheitelpunkt-Normalen des Original-Meshs stimmen jedoch möglicherweise nicht mit seiner neuen verschobenen Form überein, was bedeutet, dass der verschobene Mesh möglicherweise nicht korrekt gerendert wird. Sie haben zwei Möglichkeiten, dies zu verwalten:

* Verwenden Sie den Mesh *Normalen-Map*, der die richtigen Normalen bereitstellt.
* *Berechnen Sie die Normalen des Meshs* beim Exportieren mithilfe der Mesh-Normal-Map erneut. Das bedeutet, dass diese Normalen in den exportierten Mesh Baking geführt werden und die Normalen-Map nicht mehr erforderlich ist.

Um den 3D-Ansicht-Mesh zu exportieren, gehen Sie zu <b>Szene > Tessellierten Mesh exportieren...</b>, legen Sie Ihre Auswahl bezüglich der Neuberechnung von Normalen fest, und wählen Sie dann einen Speicherort, einen Namen und ein Dateiformat für den exportierten Mesh aus.

>[!NOTE]
>
> Diese Funktion ist *nicht verfügbar* auf **macOS**.

>[!IMPORTANT]
>
> Einige Vorbehalte
> 
> Wenn der ursprüngliche Mesh über mehrere Material und/oder UV-Satz verfügt, werden diese *in ein* zusammengeführt.
> 
> Die Dauer des Exportvorgangs und die resultierende Dateigröße hängen von der Anzahl der Mesh-Dreiecke und dem *Tessellationen-Faktor* ab. Je nach integriertem Speicherpool der GPU können hohe Tessellation-Faktorwerte zu Instabilität führen.
> 
> Allerdings sollte die Pixelanzahl des tessellierten Meshs im *selben Bereich* liegen wie die Pixelanzahl der *Height*-Scheitelpunkt.
> 
> Ein Mesh mit höherer Dichte als der Höhen-Map kann bei Verwendung der <b>Phong</b>-Tessellation einen etwas glatteren Mesh bewirken. Sie sollten jedoch darauf achten, dass der Mesh zuerst mit den erforderlichen Höhen-Map-Details exportiert wird und dann bei Bedarf den exportierten Mesh in einer anderen Software verfeinert wird.

>[!WARNING]
>
> **TDR (nur Windows)**
> 
> Für diese Funktion muss die <b>Zeitüberschreitungserkennung und -wiederherstellung (TDR)</b> mit den empfohlenen Werten in [dieser Seite](https://experienceleague.adobe.com/de/docs/substance-3d-painter/using/technical-support/technical-issues/gpu-issues/gpu-drivers-crash-with-long-computations-tdr-crash) unserer Dokumentation übereinstimmen, wie in den [technischen Anforderungen](../../before-you-start/system-requirements/system-requirements.md) von Designer angegeben.

## Menüleiste

Die Menüleiste enthält 7 Menüs mit Optionen für die 3D-Ansicht. unten finden Sie eine Übersicht aller verfügbaren Optionen.

+++Szene
Das Menü <b>Szene</b> behandelt die angezeigte Geometrie (3D-Ressource) und die Zustände der 3D-Ansicht. 3D-Ressourcen geben nur den Mesh frei, die Szenen sind Lichter, Kamera und zugehörige Einstellungen und können den Mesh auch zusammen mit anderen Elementen enthalten.

![Mesh im Menü &quot;Szene&quot;](3d-view.resources/3d-view-meshes.png "Mesh im Menü &quot;Szene&quot;")



<b>Bearbeiten: </b>Lädt Szene-Optionen im Bereich [Eigenschaften](../../interface/properties/properties.md). Ermöglicht es Ihnen, die Sichtbarkeit des 3D-Mesh zu wechseln.

<b>Standardprimitive:</b> Zeigt einen der folgenden einfachen 3D-Mesh in der 3D-Ansicht an.

* Würfel

* Zylinder

* Hohlkasten

* Innerer Kasten

* Fläche

* Fläche (hochauflösend)

* Kugel

<b>Erweiterte Grundelemente:</b> Zeigt einen der folgenden 3D-Mesh in der 3D-Ansicht an.

* Tuch

* Mat.-Ball

* Abgerundeter Würfel

* Abgerundeter Zylinder

* Kugel mit 2-facher Kachelung

* Torus

<b>UV in 2D-Ansicht anzeigen:</b> Aktiviert die Anzeige der UVs für den aktuell ausgewählten Mesh als Überlagerung in der [2D-Ansicht](../2d-view/2d-view.md).

<b>3D-Ressource aus aktueller Szene erstellen...:</b> Erstellt eine neue [3D-Szene-Ressource](../../resources/3d-scene-resource/3d-scene-resource.md) in einem Paket aus der aktuellen Szene.

<b>Statusdatei laden..: </b>Lädt eine extern gespeicherte [Szene-Statusdatei](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) (\*.sbsscn). Ersetzt den 3D-Mesh nicht, lädt nur Einstellungen für 3D-Renderer, Kamera und Lichter.

<b>Statusdatei mit Mesh laden...:</b> Lädt eine extern gespeicherte [Szenen-Statusdatei &#x200B;](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) (\*.sbsscn). Lädt die Einstellungen für den 3D-Renderer, die Kamera, die Lichter sowie die Referenzinformationen in der 3D-Szene. .

<b>Statusdatei speichern..: </b>Speichern Sie den aktuellen Status der 3D-Ansicht in einer [Szene-Statusdatei](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) (\*.sbsscn).

<b>Aktuellen Status als Standard speichern: </b>Legen Sie den aktuellen Status der 3D-Ansicht als [Szene-Statusdatei](../../learning-tutorials/workflows/working-with-3d-scenes/working-with-3d-scenes.md) fest, die standardmäßig beim Erstellen neuer 3D- verwendet werden soll. Diese Datei wird bei jedem Zurücksetzen oder Initialisieren der 3D-Ansicht geladen und kann in den [Projekteinstellungen](../../interface/preferences-window/project-settings/project-settings.md) festgelegt werden.

<b>Szene exportieren:</b> *(Nur Renderer für Renderer für Rastereffekt-/GPU-Pfadverfolgung)* Exportiert die aktuelle Szene als [abgeflachte Szene](../../learning-tutorials/workflows/working-with-3d-scenes/exporting-scenes/exporting-scenes.md), wobei nur die Ergebnis-Szene geschrieben wird und alle Verweise auf die Original-Szene verloren gehen. Der Inhalt der exportierten Szene hängt von den Funktionen ab, die vom ausgewählten Exportformat unterstützt werden.\
Verfügbare Formate: STL, FBX, GLB, GLTF, PLY, USDC, USD, USDA, USDZ, OBJ.

<b>Szene mit Ebenen exportieren:</b> *(Nur Renderer für Rastereffekt-/GPU-Pfadverfolgung)*Exportiert die aktuelle Szene als [Szene mit Ebenen](../../learning-tutorials/workflows/working-with-3d-scenes/exporting-scenes/exporting-scenes.md), wobei alle Änderungen an der Originaldatei in separaten Szenen in einem nicht destruktiven Arbeitsablauf gespeichert werden. Dies ist nur für USD Dateiformate verfügbar.\
Verfügbare Formate sind: USDC, USD, USDA.

<b>Tesselierte Geometrie exportieren:</b> *(Nur OpenGL-Renderer)* Exportiert die aktuelle Szene mit der Tessellation als Rohgeometrie (siehe Abschnitt &quot;Szene exportieren&quot;).

<b>Szene zurücksetzen: </b>Setzt die 3D-Ansicht auf die Standardeinstellungen zurück.

Einige Software-Updates können die Art und Weise ändern, wie Szene-Statusdateien gespeichert/geladen werden.

Wenn die Szene *nicht korrekt aus der Szene wiederhergestellt wurde*, wird empfohlen, den gewünschten Status der Szene manuell festzulegen und die Dateistatusdatei *erneut zu exportieren*.

+++

+++Materialien
Das Menü &quot;<b>Materials</b>&quot; ändert sich basierend auf dem geladenen 3D-Mesh und dem verwendeten Renderer.

Das Menü &quot;Materials&quot; enthält eine Liste aller Materials, die einem Mesh in der Szene zugewiesen sind. Jedes Material, das im Menü &quot;Materialien&quot; aufgelistet ist, verfügt über ein Untermenü mit Material-Aktionen:

<b>Bearbeiten</b> - Einstellungen des aktuellen Materials im Eigenschaftenfenster bearbeiten.

<b>Shaders-Liste</b> - Alle [Shaders](../../learning-tutorials/essentials/glossary/glossary.md#s), die für den aktuellen [3D-Renderer &#x200B;](../../interface/3d-view/3d-renderers/3d-renderers.md) verfügbar sind.

<b>Definition laden..: </b>(Nur OpenGL-Renderer) Ermöglicht das Laden eigener benutzerdefinierter [GLSLFX-Shader.](../../interface/3d-view/glslfx-shaders/glslfx-shaders.md) Der Shader wird der obigen Liste hinzugefügt.

<b>Allgemeine Parameter zurücksetzen:</b> Setzt alle Parameter zurück, die für alle Shader gelten. Wenn Sie beispielsweise zwischen Rasterprogramm/GPU-Pfadverfolgung und OpenGL-Renderern wechseln, werden mehrere Parameterwerte im [Adobe Standard Material](https://experienceleague.adobe.com/de/docs/substance-3d/general-knowledge/asm/adobe-standard-material) übertragen.

<b>Umbenennen:</b> Ändern Sie die Beschriftung für dieses Material.

<b>Material zurücksetzen:</b> Setzt alle Shader-Parameter auf ihre Standardwerte zurück. Wenn Texturen an einen der Sampler des Shader angeschlossen sind, werden sie getrennt.

<b>Material auf Szene zurücksetzen: </b>*(Nur Renderer für Renderer/GPU-Pfadverfolgung)* Setzt alle Eigenschaften für [überschriebene Material](../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md) auf ihre Originalwerte aus der Szene zurück, einschließlich der Originalwerte (falls vorhanden) der Texturen.

<b>Hinzufügen: </b>Fügt der Liste ein neues Material hinzu. Er ist standardmäßig nicht verwendet und kann [&#x200B; mit einem Szene-Material &#x200B;](../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md) über den [Szene-Browser &#x200B;](../../interface/3d-view/scene-browser/scene-browser.md) verbunden sein.

+++

+++Lichter
Das Menü <b>Licht</b> behandelt nur ältere Umgebungs- und Punktlichter. Diese Lichter sind nicht PBR-konform und liefern nicht die gleichen qualitativ hochwertigen Ergebnisse wie HDR. bildbasiertes Rendering.

<b>Bearbeiten:</b> Bearbeiten Sie einzelne Einstellungen für das Umgebungslicht und die beiden Punktlichter.

<b>Lichter zurücksetzen:</b> setzt die Lichteigenschaften auf den Standardzustand zurück.

+++

+++Kamera
Mit dem Menü <b>Kamera</b> können Sie die Einstellungen für die Kamera ändern, vordefinierte Winkel auswählen und die in einer benutzerdefinierten 3D-Mesh-Kamera gespeicherten Winkel laden.

<b>Eigenschaften bearbeiten:</b> öffnet die Standardeinstellungen der Kamera im Eigenschaftendock.

<b>Fokus: </b>(F) Legt den Fokus der standardmäßigen Kamera auf den aktuell ausgewählten Mesh. d. h., der Mesh wird Rahmen und die Kamera wird am Drehpunkt ausgerichtet. Wenn keine aktive Auswahl vorhanden ist, wird der globale Begrenzungsrahmen der Szene verwendet.

<b>Szene-Kameras:</b> Wenn die Szenen eine oder mehrere Kameras enthalten, werden diese hier aufgelistet und ihre Einstellungen werden als Vorgaben verwendet, die auf die Standardeinstellungen der Szene angewendet werden sollen.

<b>Ansichtspunkte:</b> Vorkonfigurierter Ansichtspunkt für die standardmäßige Kamera. Diese wirken sich nur auf die Transformation der Kamera aus (Position und Drehung).

* Standard: Ein Weitwinkelfoto von der linken Vorderseite der Objekte.

* Rückseite

* Unten

* Vorderseite

* Linksbündig

* Rechtsbündig

* Oben

<b>Rendern speichern...:</b> (Alt+S) Speichert das aktuell gerenderte Image auf der Festplatte mit der in den Renderereigenschaften angegebenen Auflösung oder mit den Eigenschaften der Standardauflösung, wenn eine überschreibende Kamera eingerichtet wurde.

<b>Rendern in Zwischenablage kopieren:</b> (Alt+C) Kopiert das aktuell gerenderte Bild in die Zwischenablage, um es in einen externen Bildeditor einzufügen.

<b>Position zurücksetzen:</b> (R) Setzt die Position der Kamera zurück.

<b>Ausgewählte Zurücksetzen:</b> (Umschalt+R) Setzt die Position und die Eigenschaften der Kamera zurück.

+++

+++Umgebung
Im Menü <b>Umgebung</b> können Sie die Einstellungen für die HDRI-Umgebung ändern, die zum Ausleuchten von PBR-richtigen Materialien verwendet wird.

<b>Eigenschaften bearbeiten:</b> Ermöglicht den Zugriff auf die HDR. Umgebungseinstellungen, die für die Beleuchtung in PBR verwendet werden. Insbesondere kannst du die Sichtbarkeit ein- und ausschalten, die Belichtung in einer Vorschau ändern und die Drehung mit einem präzisen Schieberegler festlegen.

<b>Umgebung zurücksetzen:</b> Setzt alle Umgebungseigenschaften auf die Standardeinstellungen zurück.

+++

+++Anzeige
Mit dem Anzeigemenü können Sie Ansichtsmodi, Helfer und Informationen für die gerenderte Szene ein- und ausschalten:

<b>Achse:</b> Schaltet die Anzeige der 3D-Achse im Viewport um.

<b>Raster:</b> Schaltet die Anzeige der Weltfreundin um.

<b>Auflösung:</b> Schaltet die Anzeige eines kleinen Auflösungszählers um.

<b>Szene-Statistiken:</b> Schaltet die Anzeige von Szene-Statistiken um, z. B. Polycount, Anzahl der Material, Anzahl der statischen Mesh usw.

<b>Renderzeit:</b> Die Zeit zum Berechnen eines Beispiels für das gesamte Bild.

<b>Samples:</b> Die Anzahl von Pixelproben, die für das Akkumulations-Antialiasing (Rasterizer) oder die Pfadverfolgung (GPU-Pfadverfolgung) berechnet wurden.

<b>Rückseiten-Ausblendung:</b> Wenn Sie diese Option deaktivieren, wird eine Fläche des Meshs von *beiden Seiten* angezeigt. Die Option funktioniert in Kombination mit Drahtgitter

<b>Begrenzungsrahmen:</b> schaltet die Anzeige des Begrenzungsrahmens des Meshs um.

<b>Drahtgitter:</b> schaltet die Anzeige des Mesh-Drahtgitter um.

<b>Licht:</b> schaltet die Anzeige von Helfer-Linien für die Punktlichter um.

<b>Scheitelpunkt-Vektorraum:</b> zeigt die Tangenten-, binormal- und Normalenvektoren für alle Scheitelpunkt als farbige Gizmos an.

Einige dieser Optionen sind als Schaltflächen-Umschalter in der Symbolleiste &quot;Szene&quot; verfügbar.

+++

+++Renderer
Mit dem Menü <b>Renderer</b> können Sie 3D-Renderer wechseln und über die Aktion <b>Eigenschaften bearbeiten</b> auf die Eigenschaften des aktuellen 3D-Renderers zugreifen.

Die verfügbaren Renderer und ihre Einstellungen sind in [dieser dedizierten Seite](../../interface/3d-view/3d-renderers/3d-renderers.md) dokumentiert.

+++

## Symbolleiste &quot;Szene&quot;

Die Symbolleiste **Szene**, die sich standardmäßig am linken Rand der 3D-Ansicht befindet, bietet Steuerelemente zum Anzeigen und Interagieren mit der Szene.

Außerdem können Sie auf das Popup-Fenster &quot;[&#128279;](displacement/displacement.md)&quot; für den -Versatz und auf das Dock &quot;[&quot; für den &#x200B;](scene-browser/scene-browser.md)-Szene-Browser zugreifen.

>[!NOTE]
>
> Die Symbolleiste kann *neu positioniert* werden, und zwar um das **3D-Ansicht**-Dock, wobei das linke *Handle* verwendet wird, das durch drei parallele Zeilen dargestellt wird.




### Anzeigeoptionen

#### Oben

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-scene-browser.png" width="24" /> <b>Szene-Browser</b>

Zeigt eine Hierarchie aller Elemente in einer 3D-Szene an.

>[!INFO]
>
>Der Szene-Browser und seine Features werden ausführlich in [der dedizierten Seite &#x200B;](../../interface/3d-view/scene-browser/scene-browser.md) behandelt.


<img src="3d-view.resources/3d-view-scene-toolbar-select.png" width="24" /> <b>Auswählen</b>

Ermöglicht die direkte Auswahl von Meshs in der Szene.

<code>LMB</code> Wählen Sie einen Mesh in der Szene aus.

Wählt einzelne Mesh in der Szene aus. Ausgewählte Mesh haben eine blaue Umrandung im Viewport und sind im [Szene-Browser](../../interface/3d-view/scene-browser/scene-browser.md) markiert.

Für die ausgewählten Mesh ist ein Kontextmenü verfügbar, das durch Klicken auf <code>RMB angezeigt werden kann.</code>.

Mesh können auch im Kamera- oder Lichtmodus ausgewählt werden, indem Sie <code>Umschalt+LMB drücken.</code>.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-camera.png" width="22" /> <b>Kamera</b>

Ermöglicht die direkte Steuerung der Kamera in der Szene.

<code>LMB</code> Die Kamera um ihr Ziel kreisen.<br><code>RMB</code> Verschiebe die Kamera näher zum Ziel bzw. weiter vom Ziel entfernt.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-environment.png" width="24" /> <b>Umgebung anzeigen</b>

Diese Schaltfläche schaltet die Anzeige der Umgebung der Szene um. Die gleiche Einstellung finden Sie im Eigenschaften-Dock, nachdem Sie in der Menüleiste der 3D-Ansicht zu <b>Umgebung > Bearbeiten</b> gewechselt sind.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-light.png" width="24" /> <b>Licht</b>

Ermöglicht die direkte Steuerung der Punktlicht 1 in der Szene.

<code>LMB</code> Drehen Sie die Kamera um den Ursprung der Szene.<br><code>RMB</code> Bewege das Licht näher zum Ursprung der Szene oder weiter davon entfernt.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-render-settings.png" width="24" /> <b>Rendereinstellungen</b>

Zeigt die Einstellungen des aktuellen Renderers im Dock [Eigenschaften](../properties/properties.md) an.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-pathtracer.png" width="24" /> <b>Pathtracer aktivieren</b>

Schaltet die Auswahl des Renderers [GPU-Pfadverfolgung](3d-renderers/3d-renderers.md#gpu-path-tracer) um.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-shadows.png" width="24" /> <b>Schatten aktivieren</b>

Schaltet das Rendern von Echtzeitschatten im [Rasterizer](3d-renderers/3d-renderers.md#rasterizer)-Renderer um.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-ground-plane.png" width="24" /> <b>Boden-Ebene aktivieren</b>

Schaltet das Rendern der Boden-Ebene in den Renderern [Rasterizer](3d-renderers/3d-renderers.md#rasterizer) und [GPU-Pfadverfolgung](3d-renderers/3d-renderers.md#gpu-path-tracer) um.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-displacement.png" width="24" /> <b>Versatz</b>

Zeigt das Popup-Fenster [Versatz](displacement/displacement.md) an.

<br>

#### Unten

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-grid.png" width="24" /> <b>Raster</b>

Schaltet die Anzeige des Welt-Rasters um.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-stats.png" width="24" /> <b>Szenen-Statistiken</b>

Schaltet die Anzeige von Szene-Statistiken, wie z. B. Polycount, Anzahl der Materialien, Anzahl der statischen Mesh usw. um.

<br>

<img src="3d-view.resources/3d-view-scene-toolbar-pivot.png" width="24" /> <b>Achse</b>

Schaltet die Anzeige der 3D-Achse im Viewport um.

<br>

#### Nur OpenGL-Renderer

<br>

![](3d-view.resources/3d-view-display-backface-culling.jpg) <b>Rückseiten-Ausblendung</b>

Wenn Sie diese Option deaktivieren, wird eine Mesh-Fläche von *beiden Seiten* angezeigt. Die Option funktioniert in Kombination mit Drahtgitter.

<br>

![](3d-view.resources/3d-view-display-bounding-box.jpg) <b>Begrenzungsrahmen</b>

Schaltet die Anzeige des Begrenzungsrahmens des Meshs um.

<br>

![](3d-view.resources/3d-view-display-vertex-tangent-space.jpg) <b>Scheitelpunkt Tangente </b>

Zeigt die Tangenten-, binormal- und Normalenvektoren für alle Scheitelpunkt als farbige Gizmos an.

<br>

![](3d-view.resources/3d-view-display-wireframe.jpg) <b>Drahtgitter</b>

Schaltet die Anzeige des Meshs als Drahtgitter um.

## Symbolleiste anzeigen

Mit der Symbolleiste <b>Anzeigen</b>, die sich standardmäßig am *unteren* des Bereichs <b>3D-Ansicht</b> befindet, können Sie steuern, wie das gerenderte Bild im Viewport angezeigt wird.

>[!NOTE]
>
> Die Symbolleiste kann *neu positioniert* werden, und zwar um das **3D-Ansicht**-Dock, wobei das linke *Handle* verwendet wird, das durch drei parallele Zeilen dargestellt wird.

### 3D-Render-AOVs

<table style="margin-top: 32px; margin-bottom: 32px">
    <tr style="border: 0; vertical-align: top">
        <td style="border: 0">
            <p>Sie können verschiedene <a href="../../learning-tutorials/essentials/glossary/glossary.md#a">AOVs</a> mit der Schaltfläche <img src="./3d-view.resources/aov/aov-icon.png" alt="3D-Render-AOVs-Symbol" style="padding-left: 5px; padding-right: 5px" /> <b>3D-Rendering-AOVs</b> anzeigen.</p>
            <p>Mithilfe von AOVs können Sie Mesh- und Material-Informationen isoliert für fokussierte Arbeit und Debugging auswerten.</p>
            <p>Einige AOVs enthalten <i>HDR. Werte</i>, die im Viewport auf 1 (reinweiß) oder 0 (rein schwarz) festgelegt sind.<br>Um den gesamten Wertebereich zu überprüfen, können Sie ein 3D-Rendering des AOV in ein Bilddateiformat exportieren, das HDR unterstützt, z. B. <code>.exr</code>.<br>Verwenden Sie die Menüoption <code>Camera > Save render...</code>, um den aktuellen AOV zu exportieren.</p>
            <p><i>Hinweis:</i> AOVs sind nur verfügbar, wenn die Rastern- und GPU-Pfadverfolgung <a href="./3d-renderers/3d-renderers.md">3D-Renderer</a> verwendet werden.</p>
        </td>
        <td style="width: 33%; border: 0">
            <img src="3d-view.resources/aov/aov-composited.jpg" alt="3D-Rendering AOVs kombiniert" />
        </td>
    </tr>
</table>

### Farbkanäle

Sie können eine Ein Kanal des Bilds mit der Schaltfläche ![](3d-view.resources/2d-view-icon-channels.png) <b>Farbkanäle</b> anzeigen. Dadurch wird ein Kombinationsfeld geöffnet, in dem Sie auswählen können, welcher der Kanäle <b>Red</b>, <b>Green</b> und <b>Blue</b> angezeigt werden soll. Das normale Erscheinungsbild des Bildes mit allen Kanälen wird wiederhergestellt, indem die Option <b>RGB</b> ausgewählt wird.

Das *Symbol* der <b>Farbkanäle</b>-Schaltfläche *ändert sich* in Abhängigkeit von den derzeit angezeigten Kanälen.

### Farbraum

Für die genaueste Farbdarstellung werden Bilder standardmäßig in einem *Farbraum* angezeigt, der dem vom *Monitor* verwendeten Farbraum entspricht.

Die verfügbaren Steuerelemente hängen vom Farbmanagementmodus ab, der in den [Projekteinstellungen](../../interface/preferences-window/project-settings/project-settings.md) festgelegt wurde. Weitere Informationen zu diesen Steuerelementen finden Sie im Abschnitt [Farbmanagement](../../color-management/color-management.md) auf dieser Seite.
