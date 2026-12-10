---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/constant-nodes.html"
breadcrumb-title: ""
description: Greifen Sie in Substance 3D Designer-Funktionsknoten auf Konstantenknoten zu, um Konstantenwerte und Graf zu definieren.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Constant
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Konstanten
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '582'
ht-degree: 0%
---

# Konstanten

Konstantenknoten sind eine Möglichkeit, einen statischen Wert für die Verwendung innerhalb von Substance-Funktions-Grafen zu erstellen. Im Gegensatz zu [Variablen](../../../../function-graphs/variables/variables.md) können sie nicht extern geändert werden.

Darüber hinaus enthält diese Seite einige zusätzliche Informationen zu jedem Datentyp und zu häufigen Anwendungsfällen.

## Ganzzahlen

Konstante Ganzzahlen generieren ganze Zahlen und haben eine Stufe von 1.

[Sie können in eine Fließkommazahl konvertiert werden, &#x200B;](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md). Dies wird empfohlen, wenn ein Vorgang ausgeführt wird, der komplexer ist als Additionen, Subtraktionen und einfache Vergleiche.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Symbol für Ganzzahl](constant-nodes.resources/fn-constant-integer.png "Symbol für Ganzzahl")

</td>
<td width="80%" style="border: 0;" valign="top">

**Ganzzahl**

Eine Ganzzahl besteht aus einer einzigen Komponente. Er ist nützlich als Index für Auswahlen, z. B.:

* Auswählen einer Option, die dem Benutzer als Dropdown-Menü angezeigt wird. (Siehe &#39;Dropdownliste&#39; in [dieser Seite](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md))
* Auswählen des Eingangs eines [Multiswitch](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md)-Knotens.

>[!IMPORTANT]
>
> **Negative Ganzzahlen** in Parameterfunktionen werden *nicht unterstützt*. Eine Problemumgehung finden Sie unter [dieser Seite](../../../../technical-issues/parameters-not-working/parameters-not-working-as-expected.md) im Abschnitt &quot;Technische Probleme&quot;.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Typsymbol für Ganzzahl2](constant-nodes.resources/fn-constant-integer2.png "Typsymbol für Ganzzahl2")

</td>
<td width="80%" style="border: 0;" valign="top">

**Ganzzahl2**

Ein Ganzzahl2-Knoten generiert einen statischen Zweikomponenten-Komponentenvektor mit `(X, Y)` Ganzzahlen.\
Sie wird beispielsweise verwendet, um die X- und Y 2D-Kachelung in einem [Tile Generator](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/tile-generator/tile-generator.md) festzulegen.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Typsymbol für Ganzzahl3](constant-nodes.resources/fn-constant-integer3.png "Typsymbol für Ganzzahl3")

</td>
<td width="80%" style="border: 0;" valign="top">

**Ganzzahl3**

Ein Ganzzahl3-Knoten generiert einen statischen 3-Komponenten-Komponentenvektor mit `(X, Y, Z)` Ganzzahlen.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Typsymbol für Ganzzahl4](constant-nodes.resources/fn-constant-integer4.png "Typsymbol für Ganzzahl4")

</td>
<td width="80%" style="border: 0;" valign="top">

**Ganzzahl4**

Ein Ganzzahl4-Knoten generiert einen statischen 4-Komponenten-Komponentenvektor mit `(X, Y, Z, W)` Ganzzahlen.

</td>
</tr>
</table>

## Fließkommazahlen

Konstante Fließkommazahlen erzeugen nicht ganze, sondern Bruchzahlen. Das heißt, sie haben immer Werte nach dem Dezimalzeichen und können in- oder abgenommen werden, wenn die Schrittweite kleiner als 1 ist. (Standard: 0,01)

[Fließkommazahlen können in Ganzzahlen konvertiert werden](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md), sie werden jedoch auf die nächstgelegene Ganzzahl aufgerundet oder abgerundet, was bedeutet, dass Daten verloren gehen und die Genauigkeit verloren geht.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Symbol für Fließkommazahl](constant-nodes.resources/fn-constant-float.png "Symbol für Fließkommazahl")

</td>
<td width="80%" style="border: 0;" valign="top">

**Fließkommazahl**

Eine Fließkommazahl, die eine Einzelkomponente hat, wird aus Kurzgründen in der Bezeichnung (1) weggelassen. Fließkommazahl ist sehr gebräuchlich und wird für jeden Wert verwendet, der eine präzise Steuerung in Form eines Schiebereglers oder Winkels erfordert.\
Sie finden sie in fast allen Knotenparametern. Es ist auch der bevorzugte Datentyp für einen Graustufenwert!

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Typsymbol für Fließkommazahl2](constant-nodes.resources/fn-constant-float2.png "Typsymbol für Fließkommazahl2")

</td>
<td width="80%" style="border: 0;" valign="top">

**Fließkommazahl2**

Ein Fließkommazahl2-Knoten generiert einen statischen 2-Komponenten-Fließkommazahl-Vektor. Die Komponenten haben den Namen &quot;`X, Y`&quot;.\
Es wird für [das Aufnehmen von Koordinaten](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md) und für [Transformationsoffsets](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/transforms.md) verwendet.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Typsymbol für Fließkommazahl3](constant-nodes.resources/fn-constant-float3.png "Typsymbol für Fließkommazahl3")

</td>
<td width="80%" style="border: 0;" valign="top">

**Fließkommazahl3**

Ein Fließkommazahl3-Knoten generiert einen statischen 3-Komponenten-Fließkommazahl-Vektor. Die Komponenten haben den Namen &quot;`X,Y,Z`&quot;.\
Es wird hauptsächlich zur Darstellung von [3D-Skalierungskoordinaten](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/cube-3d/cube-3d.md) und als einfachere Möglichkeit zum Speichern von Alphas ohne Farbdaten verwendet.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Typsymbol für Fließkommazahl4](constant-nodes.resources/fn-constant-float4.png "Typsymbol für Fließkommazahl4")

</td>
<td width="80%" style="border: 0;" valign="top">

**Fließkommazahl4**

Eine Fließkommazahl4 generiert einen statischen Vektor für 4-Komponenten-Fließkommazahlen. Die Komponenten werden mit dem Namen `X,Y,Z,W` bezeichnet.\
Dies ist die bevorzugte Methode zum Speichern und Festlegen von [Farbinformationen, wobei XYZW-Daten RGBA-Werte darstellen.](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/uniform-color/uniform-color.md)

</td>
</tr>
</table>

## Sonstige

Zwei zusätzliche Datentypen sind in Substance-Funktions-Grafen vorhanden: booleans und strings. Zeichenfolgen wurden neben dem Knoten [Text](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md) in Designer Version 6 hinzugefügt.

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Symbol für Boolesche Wert-Typ](constant-nodes.resources/fn-constant-boolean.png "Symbol für Boolesche Wert-Typ")

</td>
<td width="80%" style="border: 0;" valign="top">

**Boolesche Wert**

Ein Boolesche Wert ist der einfachste Datentyp, den es gibt, da er nur zwei Status kennt: `True` oder `False`, `1` oder `0`.\
Sie wird durch die Farbe Weiß dargestellt. Es ist nicht möglich, zwischen Boolesche Wert und Ganzzahl zu wechseln, ohne [&#x200B; &#x200B;](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md) Werfen oder [logische Knoten](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md) zu verwenden.

Dies ist eine hervorragende Möglichkeit, den Fluss einer Funktion oder eines Grafen mithilfe eines [If/Else-Knotens](../control-nodes/control-nodes.md#ifelse) zu steuern.

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Symbol für Zeichenfolgentyp](constant-nodes.resources/fn-constant-string.png "Symbol für Zeichenfolgentyp")

</td>
<td width="80%" style="border: 0;" valign="top">

**Zeichenfolge**

Ein String-Knoten generiert einen statischen String, d. h. einen Textausschnitt.\
Es kann im Allgemeinen nicht viel in Verbindung mit anderen Funktionsknoten verwendet werden. Das Hauptziel besteht darin, als endgültige Ausgabe für den [Textknoten](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md) zu fungieren.

</td>
</tr>
</table>
