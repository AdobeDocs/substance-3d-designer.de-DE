---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/interface/the-library.html"
breadcrumb-title: ""
description: Über die Substance 3D Designer-Bibliothek können Sie auf Knotenvorgaben, Material und benutzerdefinierte Inhalte zugreifen und diese verwalten.
helpx_creative_field: ""
helpx_description: Designer > Interface > Library
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Bibliothek
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '1043'
ht-degree: 0%
---

# Die Bibliothek

Auf dieser Seite werden das Bedienfeld &quot;**Library**&quot; von Substance 3D Designer, sein Layout sowie die Tools, die es für die Suche und Filterung von Inhalten bietet, angezeigt.

![Bibliothek](the-library.resources/library-main.png "Bibliothek"){width="80%" zoomable="yes" align="center"}

## Überblick

Das Bedienfeld &quot;**Library**&quot; ist ein *Ressourcenmanager* mit geteilter Ansicht, in dem Sie alle Ihre *Elemente*, mit denen Sie in Ihrem Graf arbeiten müssen, suchen und zusammenstellen können.

Es überwacht *Ordner* auf Ihrer Festplatte oder über ein Netzwerk, die der Liste der [von der Bibliothek überwachten Pfade](https://docs.substance3d.com/display/SDDOC/Project+Settings#ProjectSettings-proj-libraryLibrary) in den [Projekteinstellungen](../../interface/preferences-window/project-settings/project-settings.md) hinzugefügt wurden. Alle Änderungen in diesen Ordnern - Hinzufügen, Entfernen und Aktualisieren von Inhalten - werden *auf* in die **Bibliothek** übertragen.

>[!WARNING]
>
> **Über benutzerdefinierte Inhalte**
> 
> Die benutzerdefinierten Ressourcen werden zwar der **Bibliothek** hinzugefügt, sind jedoch aufgrund der für die bestehenden Filterungen festgelegten Kategorienregeln möglicherweise nicht sichtbar. Wir empfehlen, eigene Filter in Ordnern zu erstellen, um sicherzustellen, dass Ihre Inhalte während der Arbeit an Ihren Projekten zuverlässig gefunden werden können.\
> Weitere Informationen finden Sie im Abschnitt [Verwalten von benutzerdefiniertem Inhalt und Filtern](./managing-custom-content/managing-custom-content-and-filters.md) der Dokumentation.

Die **Bibliothek** kann alle Elemente überwachen, die [Ressourcen](../../resources/resources.md) unterstützen:

* Graf von [Substance-Paketen](../../before-you-start/overview/overview.md) (SBS) und [Substance-Archiven](../../before-you-start/overview/overview.md) (SBSAR)
* [Bitmapbilder](../../resources/bitmap-resource/bitmap-resource.md)
* [Vektorgrafiken](../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)
* [Funktions-Grafen](../../function-graphs/function-graphs.md)
* [AxF-Dateien](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)
* [Schriften](../../resources/font-resource/font-resource.md)
* [3D-Szenen](../../resources/3d-scene-resource/3d-scene-resource.md)

Die Jury besteht aus zwei Hauptteilen:

* Der Abschnitt **Kategorien** auf der linken Seite
* Der Abschnitt **Inhalt** auf der rechten Seite

## Kategorien

Der Abschnitt &quot;**Kategorien**&quot; befindet sich auf der linken Seite des Bedienfelds &quot;**Bibliothek**&quot; und enthält alle Assets &quot;*Kategorien*&quot; (d. h. Ordner) und &quot;*Filter*&quot; als Strukturansicht.\
Sie können auf ein beliebiges Element in dieser Strukturansicht klicken, um seinen Inhalt zusammen mit dem Inhalt von *allen untergeordneten Elementen* anzuzeigen.

### Die Kategorien

Standardkategorien und Filter enthalten alle Elemente, die im Lieferumfang von Designer enthalten sind. Sie können nicht bearbeitet oder entfernt werden.\
Zu den Standardkategorien gehören:

* Favoriten: sammelt alle Assets, die Sie als &quot;Favoriten&quot; markiert haben
* [Graf &#x200B;](../../interface/the-graph-view/graph-items/graph-items.md): listet spezielle Objekte zum Organisieren von Grafen auf
* [Elementare Knoten](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md): listet elementare Knoten für [Substance Graf](../../compositing-graphs/substance-compositing-graphs.md) auf
* [FX-Map-Knoten](../../function-graphs/fxmaps/fxmaps.md): umfasst Knoten, die für Graf spezifisch sind, die von [FX-Map](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)-Knoten berechnet werden.
* [Funktionsknoten](../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/atomic-function-nodes.md): listet elementare Knoten für [Funktions-Graf](../../function-graphs/function-graphs.md) auf.
* [Texturen-Generatoren](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/texture-generators.md): enthält Knoten, die [Substance-Graf](../../compositing-graphs/substance-compositing-graphs.md) darstellen, die Inhalte eigenständig generieren
* [Filter](../../compositing-graphs/nodes-reference-for-com/node-library/filters/filters.md): enthält Knoten, die [Substance-Graf](../../compositing-graphs/substance-compositing-graphs.md) darstellen, die eine Eingabe ändern
* [Spline- und Pfadwerkzeuge](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-paths-tools.md): Der Katalog von [Spline](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-tools.md)- und [Pfaden](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/path-tools.md)-Knoten
* [SDF-Funktionen](../../function-graphs/nodes-reference-for-fun/function-node-library/function-node-library.md#sdf-functions): umfasst Knoten zum Erstellen von 3D-SDF-Funktionen, die mit den Knoten [Shape splatter v2](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) und [3D viewer](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md) verwendet werden sollen
* [Funktionen](../../function-graphs/nodes-reference-for-fun/function-node-library/function-node-library.md): umfasst Knoten, die [Funktions-Graf](../../function-graphs/the-function-graph/the-function-graph.md) darstellen
* [3D-Ansicht](../3d-view/3d-view.md): bietet Inhalte für Maps, die für bildbasierte Beleuchtung in einer 3D-Szene verwendet werden - z. B. in der [3D-Ansicht](../../interface/3d-view/3d-view.md), wie Umgebungs-Map und Nodes für Authoring-Umgebungs-Map
* PBR-Materialien: Vorgefertigte Material, die als Platzhalter zum Testen anderer Knoten, &quot;Rezepte&quot; oder einer benutzerdefinierten Arbeitsbereichskonfiguration verwendet werden können. Um mehr über Authoring-Material zu erfahren, empfehlen wir, sich unsere dedizierten [Material-Beispiele](../../compositing-graphs/creating-compositing-gra/material-samples/material-samples.md) anzusehen.
* [Werte](../../compositing-graphs/nodes-reference-for-com/node-library/values/constant.md): Nodes zum Generieren einfacher Werte in Substance-Grafen.

## Inhalte

Der Inhalt der **Bibliothek** wird als *Miniaturansichten mit der Bezeichnung* angezeigt. Diese Miniaturansichten haben je nach folgenden Faktoren ein anderes Seitenverhältnis:

* [Substance-Graf](../../compositing-graphs/substance-compositing-graphs.md) in [SBS](../../before-you-start/overview/overview.md) und [SBSAR](../../before-you-start/overview/overview.md)-Dateien werden durch ihre *erste Ausgabe* oder durch ihr *benutzerdefiniertes Symbol* dargestellt, sofern vom Autor des Grafen eines festgelegt wurde.
* [Bitmaps](../../resources/bitmap-resource/bitmap-resource.md) und [Vektorgrafiken (SVG)](../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md) werden durch ein *Miniatur-Rendering* der Bitmap selbst dargestellt
* [3D-Szenen](../../resources/3d-scene-resource/3d-scene-resource.md), [Funktionsdateien](../../function-graphs/the-function-graph/the-function-graph.md), [Schriftarten](../../resources/font-resource/font-resource.md) und [AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md) Grafen werden durch *generische Symbole* für jeden Typ dargestellt.

>[!WARNING]
>
> **Bei Problemen mit Miniaturansichten**
> 
> Unser empfohlener Schritt zur Fehlerbehebung für alle Probleme im Zusammenhang mit Bibliotheksminiaturen (falsches Bild, Rendern bleibt auf dem Aktualisierungssymbol hängen usw.) ist zum manuellen Auslösen einer *Miniaturansichtserneuerung* vorgesehen.\
> Verwenden Sie dazu die Schaltfläche **Miniaturansichten neu erstellen** im Abschnitt [Bibliothek](../../interface/preferences-window/preferences-window.md) des Fensters [Voreinstellungen](../../interface/preferences-window/preferences-window.md).

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### Verwenden eines Elements aus der Bibliothek

Um ein Element aus der Bibliothek zu verwenden, ziehen Sie es *per Drag &amp; Drop* an den gewünschten Speicherort.\
Sie können *mehrere* Elemente im Abschnitt **Inhalt** auswählen, indem Sie die Taste **Strg** gedrückt halten, während Sie auf Elemente klicken. In diesem Fall platziert der Drag-and-Drop-Vorgang Knoten im Graf für die *gesamte Auswahl*.

</td>
<td width="50%" style="border: 0;" valign="top">

![Knoten aus der Bibliothek löschen](the-library.resources/library-create-node.gif "Knoten aus der Bibliothek löschen"){zoomable="yes"}

</td>
</tr>
</table>

### Element anhand des Namens suchen

Mit der Leiste **Suche**, die sich oben links im Abschnitt **Inhalt** befindet, können Sie *beliebige Elemente nach Namen* durchsuchen. Wenn Sie auf diese Weise nach Inhalten suchen, wird die aktuelle Auswahl im Abschnitt **Kategorien** ignoriert, und der *gesamte Inhalt* in der **Bibliothek** wird durchsucht.\
Sie können die Suchergebnisse nach *Graf-Typ* filtern, indem Sie ![](the-library.resources/library-icon-search-filter.png) **Filtern nach...Symbol** neben der Leiste **Suche**.

>[!NOTE]
>
> Die Suchleiste berücksichtigt den Namen des gesuchten Assets, aber auch *Tags*, die das Asset enthalten kann, oder die *Kategorie*, zu der es gehört.\
> Wenn Sie beispielsweise &quot;*Normal*&quot; eingeben, werden alle Assets aufgelistet, die zum Generieren oder Ändern einer Normalen-Map verwendet werden können. Dies ist ein guter Weg, um neue Knoten zu entdecken, und damit neue Möglichkeiten!

![Asset-Suche in Bibliothek](the-library.resources/library-search-2.png "Asset-Suche in Bibliothek"){width="80%" zoomable="yes" align="center"}

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

### Visualisieren von Bibliothekselementen

Mithilfe der Dropdown-Schaltfläche ![](the-library.resources/library-icon-view-mode.png) **Anzeigemodus** können Sie die Anzeigegröße für Inhaltselemente auswählen.

</td>
<td width="25%" style="border: 0;" valign="top">

![Bibliothekselementansichtsmodus](the-library.resources/library-display-modes.png "Bibliothekselementansichtsmodus")

</td>
</tr>
</table>

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Mit der Schaltfläche ![](the-library.resources/library-icon-toggle-label.png) **Beschriftungen umschalten** können Sie die Beschriftungen der Knoten ein- oder ausblenden.

</td>
<td width="50%" style="border: 0;" valign="top">

![Label toggle](the-library.resources/library-toggle-label.png "Label toggle"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Wenn Sie den Cursor auf einem Inhaltselement platzieren, wird nach kurzer Zeit eine QuickInfo mit einer *Beschreibung* des Elements angezeigt, sofern der Autor eine Beschreibung angegeben hat.\
*Klicken Sie mit der rechten Maustaste* auf das Element, um zusätzliche Informationen anzuzeigen, einschließlich eines Pfads zur Quelldatei für dieses Element.

</td>
<td width="40%" style="border: 0;" valign="top">

![QuickInfo für Asset-Informationen](the-library.resources/library-item-tooltip.png "QuickInfo für Asset-Informationen"){zoomable="yes"}

</td>
</tr>
</table>

>[!NOTE]
>
> Für [Instanzknoten](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) - d. h. Nicht-elementare Knoten, ist dieser Pfad ein *Hyperlink*, der die Datei im Dateibrowser des Systems anzeigt.\
> Elementare Knoten verwenden einen speziellen Alias-Pfad (z. B. `graphatomic://`, `structure://`, ...) die nicht angeklickt werden kann, da sie auf eine interne Bibliothek zeigt.

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Favoriten

Mit der Schaltfläche ![](the-library.resources/library-icon-favoritepng.png) **Zu Favoriten hinzufügen** können Sie ein beliebiges Element im Abschnitt <b>Inhalt</b> zu Ihrer Liste **Favoriten** hinzufügen. Mit der Schaltfläche können Sie außerdem *Inhalte* aus dieser Liste entfernen, wenn sie bereits hinzugefügt wurden.

Wenn Inhalt zu dieser Liste hinzugefügt wird, steht er in der **Favoriten**-Kategorie der **Library** zur Verfügung und wird bei der Suche nach einem Graf im Knoten unter der Voraussetzung, dass die Suchbegriffe mit ihm übereinstimmen, am *Anfang* der **Node**-Menüliste angezeigt.

</td>
<td width="30%" style="border: 0;" valign="top">

![Favoriten in Bibliothek](the-library.resources/library-favourites.png "Favoriten in Bibliothek"){zoomable="yes"}

</td>
</tr>
</table>
