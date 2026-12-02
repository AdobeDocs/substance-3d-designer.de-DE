---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/directional-warp.html"
breadcrumb-title: ""
description: Verwenden Sie den Knoten "Richtungsverzerrung", um Texturen eine gerichtete Verzerrung zuzuweisen, um Fluss- und Bewegungseffekte zu erstellen.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Directional warp
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Richtungsverzerrung
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '231'
ht-degree: 9%
---

# Richtungsverzerrung

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Elementare Knoten: Richtungsverkrümmung](../atomic-nodes.resources/comp_directionalwarp.png "Elementare Knoten: Richtungsverkrümmung"){width="200px"}

**<b>In:</b> Elementare Knoten**

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Verschiebt Pixel in einer bestimmten Richtung entsprechend einer Intensitäts-Map, was zu Deformationen führen kann.

Verzerrt eine Eingabe in eine Richtung des Benutzersatzes, multipliziert mit einer vom Benutzer festgelegten Intensitätszuordnung. Die Funktion funktioniert ähnlich wie die Option &quot;Verformen&quot;, jedoch nur in eine bestimmte Richtung.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="directional-warp.resources/directional-warp-tooltip.gif" alt="Richtungsverkrümmungs-QuickInfo" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Der Verformen-Knoten ist ein recht einfacher, aber nützlicher Knoten, der als gute Grundlage für andere, komplexere Effekte dient. Es gibt fortgeschrittenere Alternativen, z. B. die [Steigung-Weichzeichnung](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blurs/slope-blur/slope-blur.md) und die [Vektorverkrümmung](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/vector-warp/vector-warp.md).



## Parameter

|  |  |
| --- | --- |
| <b>Intensität</b> *Fließkommazahl* | Legt die Intensität der Verformung fest. |
| <b>Verkrümmungswinkel</b> *Fließkommazahl* | Legt den Winkel des Verkrümmungseffekts in der Anzahl der Windungen fest. |
| <b>Eingabe-Filtermethode</b> *Boolesche Wert* | Steuert, ob zum Sampeln der <b>Eingabe</b> die nächsten oder bilinearen Filterungen verwendet werden. |
| <b>Offset der Intensitätszuordnung</b> *Fließkommazahl* | Dieser Wert wird von den Bildwerten für <b>Intensitätseingabe</b> subtrahiert. |

## Eingabe-Verbindungen

|  |  |
| --- | --- |
| <b>Eingabe</b> *Graustufen/Farbe* PRIMÄR | Das Graustufen- oder Farb-Eingabebild, auf das die Verkrümmung angewendet werden soll. |
| <b>Intensitätseingabe</b> *Graustufen* | Das Graustufenbild, das den Grad der Verformung definiert, der auf das <b>Eingabe</b>-Bild angewendet werden soll. |


## Beispiele

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Richtungsverzerrung - Beispiel 1](directional-warp.resources/dir-warp.gif "Richtungsverzerrung - Beispiel 1"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

![Richtungsverzerrung - Beispiel 2](directional-warp.resources/dir-warp02.gif "Richtungsverzerrung - Beispiel 2"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

![Richtungsverzerrung - Beispiel 3](directional-warp.resources/dir-warp03.gif "Richtungsverzerrung - Beispiel 3"){zoomable="yes"}

</td>
</tr>
</table>
