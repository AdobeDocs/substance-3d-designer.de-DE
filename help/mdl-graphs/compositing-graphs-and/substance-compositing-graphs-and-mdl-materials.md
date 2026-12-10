---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/mdl-graphs/substance-compositing-graphs-and-mdl-materials.html"
breadcrumb-title: ""
description: Erfahren Sie, wie Graf und MDL-Materialien beim Substance-Compositing in Substance 3D Designer für die Erstellung von Materials zusammenarbeiten.
helpx_creative_field: ""
helpx_description: Designer > MDL graphs > Substance graphs and MDL materials
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Substance Graf und MDL-Materialien
user-guide-description: ""
user-guide-title: ""
source-git-commit: 6fd5e0c050832186f4395b8b2e99b252b47d6c4b
workflow-type: tm+mt
source-wordcount: '713'
ht-degree: 1%
---

# Substance Graf und MDL-Materialien

Auf dieser Seite werden die Synergien zwischen [Substance-Grafen](../../compositing-graphs/substance-compositing-graphs.md) und MDL-Diagrammen beschrieben und es wird beschrieben, wie Texturen vom Substance-Graf [Ausgaben](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) mit MDL-Diagramm-Eingängen verbunden werden.

## Überblick

Die Ausgaben von Substance-Grafen können auf zwei Arten *an freigelegte Parameter* von MDL-Materialien übergeben werden, die auf dieser Seite beschrieben werden.

Wenn das derzeit in der 3D-Ansicht angewendete MDL-Material freigelegte Parameter mit dem Typ *[variierend](../../mdl-graphs/main-mdl-graph-concepts/main-mdl-graph-concepts.md)* enthält - dieser Typ kann mithilfe der Option <b>Typ-Modifizierer</b> in den Eigenschaften von [freigelegte Parameter](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md) festgelegt werden -, können diese mit *Texturen* verbunden werden:

* Ein <b>Color</b>-Parameter kann mit RGBA-Texturen verbunden werden.
* einen <b>Fließkommazahl</b>-Parameter für Graustufen-Texturen

In diesen Fällen wird der einheitliche Rohwert durch einen Textur-Probennehmer ersetzt, der einen unterschiedlichen Wert liefert. Für diese Sampler ist im freigelegte Parameter das Attribut <b>Verwendung</b> definiert. Durch diese Verwendung kann Designer Texturen, die von Substance-Grafen ausgegeben werden, mit dem entsprechenden Parameter im MDL-Material verbinden, indem *Verwendungsarten entsprechen*.

## Substance von Grafen in der 3D-Ansicht

Wenn Sie die Option <b>View-Ausgaben in 3D-Ansicht</b> für einen Substance-Graf verwenden oder einen Substance-Graf aus dem Bedienfeld <b>Explorer</b> in die <b>3D-Ansicht</b> ziehen, sind die Ausgaben mit den freigelegten Parametern von *entsprechenden Verwendungen* in dem MDL-Material verbunden, das derzeit in der 3D-Ansicht angezeigt wird.

Einzelne Texturen eines Substance-Grafen können mit jedem der MDL-Material-Parameter verbunden werden, die das Textur-Sampling unterstützen, unabhängig von der Identifizierung, indem Sie RMB auf dem Substance-Graf-Knoten drücken und in die 3D-Ansicht ziehen. Es wird eine Liste der verfügbaren Samplerverwendungen angezeigt, und Sie können die Zielverwendung für die ausgewählte Textur auswählen.

![Eingänge des Gelegt MDL-Diagramms](substance-compositing-graphs-and-mdl-materials.resources/mdl-graph-inputs-samplers.png "Eingänge des Gelegt MDL-Diagramms")

*Die von einem Substance-Graf ausgegebenen Texturen sind mit den freigelegten Parametern eines MDL-Diagramms in der 3D-Ansicht verbunden*

## Substance von Grafen in MDL-Diagramms

Substance-Grapheninstanzen können direkt in MDL-Diagramms platziert werden, indem sie aus dem Bedienfeld <b>Explorer</b> in das MDL-Diagramm gezogen werden. Substance-Graf aus <b>Substance 3D-Dateien</b> (SBS) und <b>Substance 3D-Asset-Dateien</b> (SBSAR) können in MDL-Diagrammen verwendet werden.

+++Substance von Graf aus Substance 3D-Datei (SBS)
![Substance Graf aus SBS Datei im MDL-Diagramm](substance-compositing-graphs-and-mdl-materials.resources/mdl-sbs-instance-hl.png "Substance Graf aus SBS Datei im MDL-Diagramm")



*[Substance Graf &#x200B;](../../compositing-graphs/substance-compositing-graphs.md)-Instanz aus [Substance 3D-Datei &#x200B;](../../before-you-start/overview/overview.md) (SBS) in MDL-Diagramm*

+++

+++Substance Graf aus Substance 3D-Element (SBSAR)
![Substance Graf aus Sbsar-Datei im MDL-Diagramm](substance-compositing-graphs-and-mdl-materials.resources/mdl-sbsar-instance-hl.png "Substance Graf aus Sbsar-Datei im MDL-Diagramm")



*[Substance Graf](../../compositing-graphs/substance-compositing-graphs.md) Instanz aus [Substance 3D Asset](../../before-you-start/overview/overview.md) (SBSAR) in MDL-Diagramm*

+++

Wenn eine Substance-Grapheninstanz erstellt wird, wird sie als *Knoten* mit den folgenden Funktionen angezeigt:

* Eine *-typisierte Ausgabe*-Verbindung für jede Ausgabe des Grafen. Die Ausgabedaten werden wie folgt eingegeben:
  * RGBA-Bitmaps: Farbe (variierend)
  * Graustufen-Bitmaps: Fließkommazahl (variierend)
  * Werte: Mit Werttyp abgleichen (variierend)
* Eine *Eingabe* vom Typ &quot;UV-Koordinaten&quot;, um die UV-Koordinaten anzugeben, die zum Zuordnen der vom Substance-Graf ausgegebenen Texturen verwendet werden sollen. Wenn keine Verbindung besteht, ist der Standardwert ein klassischer linearer Verlauf von 0-1 in X und Y im UV-Raum.
* Der Graf ist *mit* gekennzeichnet, und zwar nach der Substance-Knotenbeschriftung - oder der Identifizierung, wenn keine Beschriftung definiert ist - und der ersten Bitmapausgabe als Miniaturansicht.

Mit den Knoteneigenschaften können Sie *alle dynamischen Eigenschaften* des Substance-Grafen ändern:

* Ausgabegröße
* Zufalls-Startwert
* Eingabeparameter
* …

Mit den Knoteneigenschaften können Sie auch Parameter festlegen, die festlegen, wie Texturen im MDL-Material *zugeordnet* werden:

* Kacheln
* Physische Größe verwenden
* Normalformat
* Tangentialraum

Der Ausgang des Substance-Grapheninstanz-Knotens kann mit jedem Knoteneingang des passenden Typs im MDL-Diagramm verbunden sein.

Beachten Sie, dass das Ändern eines Parameters im Abschnitt <b>SBSBasisparameter</b> das Neuberechnen einer oder mehrerer Substance-Graphausgaben beinhaltet, die das <b>Substance-Engine</b> verwenden und einen *Performance-Overhead* zusätzlich zu den MDL-Diagramm-Berechnungen umfassen. Erwarten Sie einen Leistungseinfluss, wenn *Sie einen Substance-Graf* ändern, der in einem MDL-Diagramm instanziiert wird, das in der 3D-Ansicht angewendet wird.

>[!WARNING]
>
> Wenn Sie einen Substance-Graf in einem MDL-Diagramm verwenden, müssen beim Exportieren des MDL-Diagramms die Substance-Graphausgaben in Bitmaps Baking geführt werden, die als Texturen exportiert werden, die mit der exportierten MDL-Datei gebündelt sind. Dies bedeutet, dass der Substance-Graf in der exportierten MDL-Datei *verloren* ist.
