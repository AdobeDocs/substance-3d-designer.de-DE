---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/node-library/spline-paths-tools/path-tools/preview-paths.html"
breadcrumb-title: ""
description: Verwenden Sie den Pfadevorschauknoten, um Pfaddaten in den 2D-Ansichten zum Debuggen und zur Überprüfung anzuzeigen.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Node library > Spline  Path Tools > Path Tools > Paths preview
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Pfadvorschau
user-guide-description: ""
user-guide-title: ""
source-git-commit: 7226507e2d8cca84ec61fb479e77ad998e3d27d9
workflow-type: tm+mt
source-wordcount: '169'
ht-degree: 2%
---

# Pfadvorschau

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Knotensymbol](preview-paths.resources/preview-paths-icon.png "Knotensymbol")

<b>In:</b> Spline &amp; Path Tools > Path Tools

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Beschreibung

Tracken Sie Segmente und Scheitelpunkt des Pfades auf dem angegebenen Hintergrund. Eine zufällige Farbe pro Pfad.

Sie erhalten ein ähnliches Ergebnis wie die <b>Vorschau</b>-Ausgabe der [Maske zu Pfaden](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/mask-to-paths/mask-to-paths.md), jedoch mit weiteren Optionen.

</td>
</tr>
</table>

<a name="inputs"></a>

## Eingaben

|  |  |
|:---|:---|
| <b>Hintergrund</b> <i>Farbe</i> | Ein Hintergrundbild über dem Bild mit dem Pfad wird angezeigt. Dadurch wird auch die Rendergröße gesteuert. |
| <b>Pfade</b> <i>Farbe</i> | Eine Liste der codierten Segmentpfade. Verbinden Sie diese Eingabe mit dem Ergebnis einer [Maske mit Pfaden](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/mask-to-paths/mask-to-paths.md) oder mit einem anderen Pfadverarbeitungsknoten. |

<a name="parameters"></a>

## Parameter

|  |  |
|:---|:---|
| <b>Ecken anzeigen</b> <i>Boolesche Wert</i> | Zeigt auf jedem Scheitelpunkt ein Quadrat an, das als Ecke markiert ist (additive Überblendung). |
| <b>Scheitelpunkt anzeigen</b> <i>Boolesche Wert</i> | Zeigt auf jedem Scheitelpunkt eine Kreisform an (additive Füllmethode). Ecken werden weiterhin als Quadrate angezeigt. |
| <b>Segments-Thickness (px)</b> <i>Fließkommazahl</i> | Passt die Thickness gerenderter Segmente in Pixel an. |

## Beispiele

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Knotenbeispiel 1](preview-paths.resources/PathsToSpline-Variant2-Before_1.jpg "Knotenbeispiel 1")

</td>
<td style="border: 0;" valign="top">

![Knotenbeispiel 2](preview-paths.resources/PathsToSpline-Variant1-Before_1.jpg "Knotenbeispiel 2")

</td>
</tr>
</table>
