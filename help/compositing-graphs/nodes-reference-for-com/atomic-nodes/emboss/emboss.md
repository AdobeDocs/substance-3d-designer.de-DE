---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/emboss.html"
breadcrumb-title: ""
description: Verwenden Sie den Knoten Relief , um Reliefeffekte auf Texturen zu erzeugen, mit denen Sie Oberflächendetails Tiefe und Relief hinzufügen können.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Emboss
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Relief
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '258'
ht-degree: 9%
---

# Relief

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Elementare Knoten: Relief](../atomic-nodes.resources/comp_emboss.png "Elementare Knoten: Relief"){width="200px"}

<b>In:</b> Elementare Knoten

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Wendet einen Prägeeffekt an, indem die Seiten der Formen in einem Bild aus einer angegebenen Lichtquellenrichtung beleuchtet werden.

Das heißt, der Node führt eine einfache 2D-Schattierung auf der Basis von 2 Eingängen durch und simuliert so Lichtreflexionen, die auf eine Fläche fallen, mit Height und Tiefe.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="emboss.resources/emboss-tooltip.gif" alt="Relief-QuickInfo" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Dieser Knoten wird nicht oft für PBR-ähnliche Projekte verwendet, kann aber in bestimmten Fällen verwendet werden, wenn Sie eine einfache, Baking geführt Beleuchtung in Ihrer Textur wünschen. Alternativ bieten [Relief With Gloss](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/emboss-with-gloss/emboss-with-gloss.md) und [Uber Relief](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/uber-emboss/uber-emboss.md) eine ähnliche, aber umfassendere Funktionalität.



## Parameter

|  |  |
| --- | --- |
| <b>Intensität</b> *Fließkommazahl* | Passt die globale Intensität des Beleuchtungseffekts an.   Legt die Intensität des Bildes des Heights und damit die Stärke des Beleuchtungseffekts fest. |
| <b>Lichtwinkel</b> *Fließkommazahl* | Legt den Winkel fest, in dem das Licht simuliert wird.   Definiert den Beleuchtungswinkel der Markierung des geprägten Bildes. |
| <b>Markierungsfarbe</b> *Fließkommazahl/Fließkommazahl4* | Legt die Farbe der Bereiche fest, die zum Lichtwinkel zeigen.   Legt die Hervorhebungsfarbe fest, wenn das Eingabebild eine Farbe ist. |
| <b>Schattenfarbe</b> *Fließkommazahl/Fließkommazahl4* | Legt die Farbe der Bereiche fest, die vom Lichtwinkel weg zeigen.   Legt die Farbe der schattierten Bereiche des geprägten Bildes fest. |

## Eingabe-Verbindungen

|  |  |
| --- | --- |
| <b>Eingabe</b> *Graustufen/Farbe* PRIMÄR | Stellt die unschattierten Grundfarben bereit. Betrachte es als eine Art diffuse oder einfarbige Textur. |
| <b>Intensitätseingabe</b> *Graustufen* | Stellt die Höhenkarte dar, mit der die Beleuchtung der Oberfläche berechnet wird. Schwarz ist niedrig und Weiß ist hoch. |


## Beispiele

*Demnächst verfügbar.*
