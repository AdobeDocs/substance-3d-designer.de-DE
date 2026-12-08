---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/function-graphs/the-function-graph.html"
breadcrumb-title: ""
description: Erfahren Sie mehr über das Substance von Grafen in Designer zum Erstellen benutzerdefinierter Funktionen und wiederverwendbarer Knotennetzwerke.
helpx_creative_field: ""
helpx_description: Designer > Substance function graphs > The Substance function graph
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Der Substance-Funktions-Graf
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '395'
ht-degree: 0%
---

# Ähnlichkeiten mit einem Substance-Graf

Auf den ersten Blick ähnelt der Substance-Funktions-Graf einem Substance-Graf und der Arbeitsablauf ist fast der gleiche.

![Substance, Funktion Graf](the-function-graph.resources/image2015-12-18-11-29-28.png "Substance, Funktion Graf")

## Navigation ist ähnlich

Im Substance-Funktionsknoten können Sie Ihre Graf genauso wie in einem Substance-Graf erstellen und organisieren.

können Sie auf dieselbe Weise auf die Knoten zugreifen:

* Aus der Bibliothek
* durch Drücken der Leertaste oder der Tabulatortaste
* indem Sie mit der rechten Maustaste klicken und das Menü Knoten hinzufügen verwenden

### Workflow ist ähnlich

Wie im Substance-Graf werden Sie Ihre Funktion aufbauen, indem Sie eine Reihe von Knoten verketten, die jeweils das Ergebnis verwenden, das von der/den vorherigen(n) generiert wurde.

Die Ausgabe definiert entweder den Wert eines Pixelprozessors oder die Ausgabe des Parameterknotens.

## Unterschiede bei einem Substance-Graf

### Die Knoten

Die im Substance-Funktionsknoten verfügbaren Graf unterscheiden sich vollständig von denen, die in einem Substance-Graf auftreten würden. Sie können sich den Katalog [hier](../nodes-reference-for-fun/nodes-reference-for-function-graphs.md) ansehen.

### Die Ausgabe

Im Gegensatz zu Substance-Grafen kann eine Funktion nur einen Ausgang haben.

Beachten Sie außerdem, dass es keinen bestimmten Ausgabeknoten gibt, an den Sie das Endergebnis anschließen können. Stattdessen können Sie die Ausgabe direkt als Ausgabe markieren. Dabei handelt es sich um den Knoten, der das erwartete Ergebnis generiert:

Ausgabeknoten der ![Substance-Funktion Graf](the-function-graph.resources/image2015-12-18-13-49-43.png "Ausgabeknoten der Substance-Funktion Graf"){width="80%" align="center" zoomable="yes"}


#### Wie wird der Ausgabeknoten definiert?

Klicken Sie zum Definieren der Ausgabe einfach mit der rechten Maustaste auf den Knoten, der die erwartete Ausgabe generiert, und klicken Sie auf *Als Ausgabeknoten festlegen:*

![Ausgabeknoten definieren](the-function-graph.resources/setoutputnode.gif "Ausgabeknoten definieren"){width="80%" align="center" zoomable="yes"}

>[!WARNING]
>
> **Erneutes Überprüfen des generierten Ergebnistyps**
> 
> Wenn Sie bemerken, dass *Als Ausgabeknoten* festgelegt ausgegraut ist, bedeutet dies, dass der vom Knoten generierte Wert sich von dem vom Parameter oder vom Pixelprozessor erwarteten Wert unterscheidet.

<table border="0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Wie bei Substance-Grafen können Sie Funktionen importieren, die in einem anderen Graf erstellt wurden. Sie können den Referenz-Graf öffnen, indem Sie mit der rechten Maustaste darauf klicken und &quot;Referenz öffnen&quot; auswählen:

</td>
<td width="40%" style="border: 0;" valign="top">

![Graf der referenzierten Substance-Funktion öffnen](the-function-graph.resources/image2017-6-27-10-44-55.png "Graf der referenzierten Substance-Funktion öffnen"){zoomable="yes"}

</td>
</tr>
</table>

Wenn Sie ein SBS mit mehreren Funktionen haben, können Sie es direkt in einen Substance-Funktionsmodus ziehen und ablegen und in der angezeigten Liste die Graf auswählen, die Sie importieren möchten:

![Substance-Funktion-Graf aus Paket löschen](the-function-graph.resources/sbsdrag.gif "Substance-Funktion-Graf aus Paket löschen"){width="80%" align="center" zoomable="yes"}
