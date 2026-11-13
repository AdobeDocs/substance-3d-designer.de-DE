---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/transformation-2d.html"
breadcrumb-title: ""
description: Verwenden Sie den Knoten "2D-Transformation", um 2D-Transformationen auf Texturen anzuwenden, einschließlich Transformation, Drehung und Skalierung.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Transformation 2D
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 2D-Transformation
user-guide-description: ""
user-guide-title: ""
source-git-commit: 690c13636931baf27895640648dd4a90b10c5d08
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 5%
---

# 2D-Transformation

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Elementare Knoten: Transformation 2D](transformation-2d.resources/comp_transformation_1.png "Elementare Knoten: Transformation 2D"){width="100%"}

<b>In:</b> Elementare Knoten

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Wendet eine 2D-Transformationsmatrix auf ein Bild an: Übersetzung, Drehung, Skalierung, Symmetrie und Verformung.

Sie ähnelt dem Transformieren (Strg-T) in Photoshop oder dem Verwenden des Manipulators &quot;2D-Zuordnung&quot; in Substance 3D Painter.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="transformation-2d.resources/transformation2d-tooltip.gif" alt="transformation-2D tooltip" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Dies ist ein äußerst nützlicher und weit verbreiteter Knoten, der es ermöglicht, die Kachelung zu erhöhen, Kachelung zu entfernen, ein Bild an einer bestimmten Stelle zu platzieren, eine Eingabe dehnen oder zu zerdrücken, usw.

Es kann jedoch für bestimmte Anwendungen nicht perfekt geeignet sein, sodass die folgenden Knoten von Interesse sein können: [Safe Transformieren](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/safe-transform/safe-transform.md), [Non-Square Transformieren](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/non-square-transform/non-square-transform.md), [Quad Transformieren](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/quad-transform/quad-transform.md) und [Trapezoid Transformieren](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/trapezoid-transform/trapezoid-transform.md).


>[!TIP]
>
> Deaktivieren der Kachelung
> 
> Legen Sie die [Vererbung-Methode](../../../../learning-tutorials/essentials/glossary/glossary.md#inheritance) des [Basisparameters &#x200B;](../../../../learning-tutorials/essentials/glossary/glossary.md#base-parameter) für den &#39;Kachelung-Modus&#39; auf &#39;Absolut&#39; fest. Dann können Sie den Parameterwert auf &#39;Keine Kachelung&#39; festlegen:
> 
> ![](transformation-2d.resources/tilingmode.png)

>[!NOTE]
>
> Die Werte für Skalierung und Drehung in den Eigenschaften des Knotens sind *relativ zur aktuellen Transformation* und werden erst auf die 2D-Ansicht angewendet, wenn Sie auf die Schaltfläche &quot;Anwenden&quot; klicken.


## Parameter

|  |  |
| --- | --- |
| <b>Transformationsmatrix</b> *Fließkommazahl4* | Öffne die zugrunde liegende Transformationsmatrix zur direkten Bearbeitung. Ermöglicht es Ihnen, die Drehung und Skalierung zu ändern. Kann auch durch das Gizmo in der 2D-Ansicht angepasst werden.   Warnung: Sie korrelieren nicht direkt mit der Ansicht und sind relative Anpassungen, die in Schritten angewendet werden können. |
| <b>Offset</b> *Fließkommazahl2* | Definiert den 2D-Versatz des Bilds. Ermöglicht das Ändern der Position oder des Versatzes. Kann auch über das Gizmo in der 2D-Ansicht angepasst werden.   Bezieht sich direkt auf die 2D-Ansicht-Ausgabe. |
| <b>Mipmap-Modus</b> *Ganzzahl* | Ermöglicht den Wechsel zu einer manuellen [Mipmap](../../../../learning-tutorials/essentials/glossary/glossary.md#mipmap)-Ebene, die Artefakte in einem Bild mithilfe von Filterungen zur Textur reduziert. |
| <b>Mipmap-Stufe</b> *Ganzzahl* | Legt die zu verwendende [Mipmap](../../../../learning-tutorials/essentials/glossary/glossary.md#mipmap)-Ebene fest.     *Verfügbar, wenn &#39;Mipmap mode&#39; auf &#39;Manual&#39; festgelegt ist* |
| <b>Matte Farbe</b> *Fließkommazahl4* | Die Farbe, die als Hintergrund verwendet wird, wenn die Kachelung der Transformation deaktiviert ist. Legt also die Farbe fest, die verwendet wird, wenn die transformieren Eingabe einen Bereich der Ausgabe nicht abdeckt.   Kann transparent gemacht werden, wenn mit RGBA-Farbe gearbeitet wird. |
| <b>Filterung</b> *Ganzzahl* | Legt die verwendete Neuberechnungsmethode fest. Funktioniert nicht besonders gut, wenn die Mipmap-Stufe reduziert wird. |

## Eingabe-Verbindungen

|  |  |
| --- | --- |
| <b>Eingabe</b> *Graustufen/Farbe* PRIMÄR | Das zu transformieren Bild. |


## Beispiele

*Demnächst verfügbar.*
