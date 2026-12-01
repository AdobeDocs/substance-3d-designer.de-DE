---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/value-processor.html"
breadcrumb-title: ""
description: Verwenden Sie den Wertprozessor, um die Werte der Texturen mithilfe mathematischer Operationen zu verarbeiten und zu bearbeiten, um benutzerdefinierte Anpassungen vorzunehmen.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Value processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Wertprozessor
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '170'
ht-degree: 3%
---

# Wertprozessor

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Elementare Knoten: Wertprozessor](../atomic-nodes.resources/comp_valueprocessor.png "Elementare Knoten: Wertprozessor"){width="200px"}

<b>In:</b> Elementare Knoten

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Berechnet einen [Substance-Funktionswert Graf](../../../../function-graphs/the-function-graph/the-function-graph.md) und gibt sein Ergebnis aus.

Sie ist mit einem [Pixelprozessor](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md) vergleichbar, mit dem Unterschied, dass sie nicht für jeden Pixel eine Funktion berechnet, sondern einen einzigen Wert und ihn [&#x200B; in einem Substance-Graf &#x200B;](../../../../compositing-graphs/values-compositing-graphs/values-in-substance-compositing-graphs.md) verfügbar macht.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="value-processor.resources/value-processor-tooltip.gif" alt="QuickInfo für Werteprozessor" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>


>[!TIP]
>
> Dieser Knoten ist ein guter Ausgangspunkt, um mehr über die [Substance-Grafen](../../../../function-graphs/the-function-graph/the-function-graph.md) zu erfahren.
> Beachten Sie außerdem, dass die Arbeit mit diesem Knotentyp und die Durchführung mathematischer Operationen zwingend erforderlich sind, um diesen Graf vollständig zu entfernen.
> 
> Die Knotenseite [Pixelprozessor](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md) bietet nützliche Beispielprojekte für die Arbeit mit Grafen.


## Parameter

|  |  |
| --- | --- |
| <b>Wertprozessor-Funktion</b> *Beliebiger verfügbarer Werttyp* | [Graf der Substance-Funktion &#x200B;](../../../../function-graphs/the-function-graph/the-function-graph.md) zur Berechnung des Ausgabewerts ausgewertet. |

## Eingabe-Verbindungen

|  |  |
| --- | --- |
| <b>Eingabebild #</b> *Graustufen/Farbe* | Verwenden Sie einen [Beispielfarbe](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md)- oder [Beispielgrau](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md)-Knoten, um auf die Werte in der Eingabe des angegebenen Index zuzugreifen. |


## Beispiele

*Demnächst verfügbar.*
