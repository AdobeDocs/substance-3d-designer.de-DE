---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence-nodes.html"
breadcrumb-title: ""
description: Erfahren Sie, wie Sie SetSequence-Knoten in FXMaps verwenden, um sequenzielle Muster und prozedurale Varianten zu erstellen.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > FXMaps > Using Functions in FXMaps > Using the SetSequence nodes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Verwenden der SetSequence-Knoten
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '775'
ht-degree: 0%
---

# Verwenden der Set-/Sequenzknoten

Auf dieser Seite werden die Knoten &quot;**Set**&quot; und &quot;**Sequence**&quot; beschrieben und ein Anwendungsbeispiel im Kontext von &quot;**FX-Maps**&quot; bereitgestellt.

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## Überblick

Bei der Arbeit mit Funktionen in **FX-Maps** befinden Sie sich gelegentlich in Situationen, in denen Sie einen Wert aus dem [Substance-Funktionsparameter](../../../../function-graphs/the-function-graph/the-function-graph.md) eines Grafen ausgeben möchten, sodass Sie ihn *in einem anderen Parameter verwenden können.* Standardmäßig gibt ein Substance-Funktions-Graf jedoch nur den Wert *one* aus: der, der den zugehörigen Parameter steuert.

</td>
<td width="40%" style="border: 0;" valign="top">

![Set- und Sequenzknoten](using-the-set-sequence-nodes.resources/image2017-3-17-15-5-5.png "Set- und Sequenzknoten")

</td>
</tr>
</table>

In diesem Fall können Sie die Kombination aus **Set** und **Sequence**-Knoten verwenden, mit der Sie Variablen über eine einzelne oder mehrere Funktionen hinweg steuern können.

Dieser Vorgang umfasst zwei Schritte:

1. Mit dem Knoten **Set** können Sie eine neue Variable erstellen, sodass Sie sie an einer anderen Stelle aufrufen und ihr einen Wert zuweisen können.
1. Der Knoten **Sequenz** wird verwendet, um die Logik in Schritt 1 vollständig auszuführen, *bevor ein weiterer Zweig* des Grafen ausgeführt wird - z. B. die Logik, die tatsächlich an der Ausgabe des erwarteten Werts für den aktuellen Graf beteiligt ist.

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

## Der Knoten &quot;Festlegen&quot;

Mit dem Knoten **Set** können Sie eine neue Variable festlegen und ihr den Typ und den Wert zuweisen, der mit dem Eingang ** des Knotens verbunden ist.

Der *Name* der Variable wird vom Benutzer in die Eigenschaften des Knotens eingegeben.

Standardmäßig ist die von diesem Graf festgelegte Variable *only*, auf die im Rahmen des *übergeordneten* dieses Funktionsknotens zugegriffen werden kann, z. B. der Substance, der den von der definierten Parameter hostet.

</td>
<td width="25%" style="border: 0;" valign="top">

![Knoten festlegen](using-the-set-sequence-nodes.resources/image2017-3-17-15-12-52.png "Knoten festlegen")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

In diesem Beispiel wurde der Variablenname auf &quot;`myVariable`&quot; festgelegt und sein Wert ist &quot;**1**&quot;.

</td>
<td width="40%" style="border: 0;" valign="top">

![Knotenbeispiel festlegen](using-the-set-sequence-nodes.resources/image2018-8-30-17-45-35.png "Knotenbeispiel festlegen"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

## Der Sequenzknoten

Der Knoten **Sequenz** gibt Ihnen die Kontrolle über den *Ausführungsfluss* der Substance-Funktionsknoten, indem Sie sicherstellen, dass die *erste Verzweigung vollständig vor der zweiten Verzweigung ausgeführt wird*.

Die Ausgabe der *zweiten Verzweigung* wird dann an die Ausgabe des Knotens übergeben.

</td>
<td width="25%" style="border: 0;" valign="top">

![Sequenzknoten](using-the-set-sequence-nodes.resources/image2017-3-17-15-17-38.png "Sequenzknoten")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

In diesem Beispiel wird der Knoten **Sequenz** als Ausgabe des Grafen festgelegt. Die Ausgabe der Funktion ist somit der vom Knoten **Fließkommazahl** ausgegebene Wert **0.5**.

Zuvor wird jedoch die Variable **myVariable** mit einem Gleitkommawert von **1.0** festgelegt. Diese Variable kann dann *an einer anderen Stelle* im Kontext des Knotens verwendet werden.

</td>
<td width="40%" style="border: 0;" valign="top">

![Beispiel für Sequenzknoten](using-the-set-sequence-nodes.resources/image2018-8-30-17-49-41.png "Beispiel für Sequenzknoten"){zoomable="yes"}

</td>
</tr>
</table>

**Sequenzknoten** können *verkettet* sein, um den Ausführungsfluss des Grafen zu steuern.

Sie können beispielsweise *zuerst eine Variable festlegen*, *ihren Wert zu einem späteren Zeitpunkt aktualisieren* und dann *ihren endgültigen Wert lesen*, während Sie sicherstellen, dass diese Aktionen *in einer bestimmten Reihenfolge ausgeführt werden*.

![Sequenzknoten verkettet](using-the-set-sequence-nodes.resources/image2018-8-30-17-52-27.png "Sequenzknoten verkettet"){width="80%" zoomable="yes" align="center"}

## Variable Sichtbarkeit

Beachten Sie, dass auf eine deklarierte Variable von überall aus *nicht* zugegriffen werden kann!\
Während auf eine auf übergeordneter Ebene deklarierte Variable auf untergeordneten Ebenen zugegriffen werden kann, ist das Gegenteil *nicht true*.

Auf die im Graf festgelegten Variablen kann daher auf der Knotenebene *nicht* zugegriffen werden, während auf die auf der Knotenebene *festgelegten Variablen in den Parameterfunktionen des Grafen* zugegriffen werden kann.

Diese Regel ist zum Beispiel das Herzstück von *, wenn ein Parameter* gelegt wird. Zum leg sind folgende Schritte erforderlich:

1. Erstellen eines Graf-Eingabeparameters
1. Zugriff auf den Parameter im Substance-Funktions-Graf des Parameters
1. Festlegen des Werts als Ausgabe der Funktion

### Beispiel

Lassen Sie uns ein kleines Beispiel anführen: Stellen Sie sich vor, dass der Wert <b>Drehung</b> eines <b>Quadranten</b>-Knotens durch den Wert **Farbe/Luminanz** beeinflusst werden soll: Je heller die Luminanz, desto stärker die Drehung.

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Wir werden die gesamte Berechnung in der Parameterfunktion **Color/Luminosity** vornehmen. Dieser Parameter wird *zuerst* berechnet. Daher stehen alle darin festgelegten Variablen den anderen Knotenparametern zur Verfügung.

</td>
<td width="50%" style="border: 0;" valign="top">

![Quadranteneigenschaften](using-the-set-sequence-nodes.resources/image2018-8-30-18-1-6.png "Quadranteneigenschaften"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Unsere Aufgabe wird einfach sein: Wenn die Luminanz ein zufälliger Wert zwischen **0** und **1** ist, wird dieser Wert in der `myRotation`-Variablen gespeichert, dann legen wir den Wert als Ausgabe der Funktion fest.

Dies bedeutet, dass der Wert des Parameters **Farbe/Luminanz** zufällig *ist und* in der Variablen `myRotation` gespeichert wird.

Beachten Sie, dass die **Position**-Eigenschaft bereits durch einen Zufallswert definiert ist und ein **Iterate**-Knoten verwendet wird, um mehrere zufällig platzierte Muster abzurufen.

</td>
<td width="50%" style="border: 0;" valign="top">

![Funktion für Farbe/Luminanz des Quadranten](using-the-set-sequence-nodes.resources/image2018-8-30-18-4-46.png "Funktion für Farbe/Luminanz des Quadranten"){zoomable="yes"}

</td>
</tr>
</table>

![Verstreute Muster](using-the-set-sequence-nodes.resources/image2018-8-30-18-5-30.png "Verstreute Muster"){align="center"}

<table style="border: 0; table-layout: fixed;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Nachdem die Variable &quot;`myRotation`&quot; vorhanden ist und einen Wert aufweist, können wir jetzt auf den Graf der Substance-Funktion der Eigenschaft &quot;**Pattern Rotation**&quot; zugreifen.

</td>
<td width="50%" style="border: 0;" valign="top">

![Menü für die Parameterfunktion der Musterrotation](using-the-set-sequence-nodes.resources/image2018-8-30-18-7-57.png "Menü für die Parameterfunktion der Musterrotation")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

In der Funktion wird der Wert des `myRotation`-Parameters mithilfe eines **Get-Fließkommazahl**-Knotens gelesen - wir wissen, dass die Variable einen Gleitkommawert enthält - und als Funktionsausgabe festgelegt.

Die Luminanz steuert jetzt auch die Drehung.

</td>
<td width="25%" style="border: 0;" valign="top">

![Gleitende Ausgabe der Musterrotation abrufen](using-the-set-sequence-nodes.resources/image2018-8-30-18-10-58.png "Gleitende Ausgabe der Musterrotation abrufen")

</td>
</tr>
</table>


![Gedrehte Muster](using-the-set-sequence-nodes.resources/image2018-8-30-18-12-25.png "Gedrehte Muster"){align="center"}
