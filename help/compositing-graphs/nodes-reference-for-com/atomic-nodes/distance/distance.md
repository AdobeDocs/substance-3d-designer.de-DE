---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/distance.html"
breadcrumb-title: ""
description: Verwenden Sie den Knoten "Abstand", um Abstands-Map aus Formen zu berechnen, um Masken und prozedurale Effekte zu erstellen.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Distance
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Abstand
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '395'
ht-degree: 8%
---

# Abstand

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Elementare Knoten: Distanz](../atomic-nodes.resources/comp_distance.png "Elementare Knoten: Entfernung"){width="200px"}

<b>In:</b> Elementare Knoten

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Sucht die Position des nächstgelegenen weißen Pixels in einer Maske und gibt einen Verlauf von dieser Position aus bzw. die Farbe an dieser Position in einem Quellbild aus.

Dieser Knoten erstellt eine lineare Verblassen (Farbverlauf) nach außen von allen Pixeln im Eingangsmaximum über 0,5 Graustufenwert.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="distance.resources/distance-tooltip.gif" alt="Entfernungs-QuickInfo" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Die nach außen expandierende Verblassen endet, sobald sie eine andere Zelle erreicht: sie werden sich nie überschneiden. Intern ist dies eigentlich die Berechnung und Anzeige der Entfernung zum nächsten Pixel > 0,5, mit dem Abstand Knoten als Klemme / Maximum gesetzt.

Eine optionale Quellzuordnung ermöglicht das Kombinieren der Zellen mit der Textur von einer sekundären Eingabe-Map.

Der Distanzknoten ist kein leicht zu beherrschender Knoten, aber seine Hauptanwendungsfälle sind die zuverlässige Erweiterung bestehender Masken (im Vergleich zur Unschärfe und Kontrastanpassung), die Erzeugung von Rauschen vom Voronoi-Typ und die Abschrägung vorhandener Formen mit einem scharfen, linearen Profil (das später neu zugeordnet werden kann).

Weitere Informationen finden Sie in den folgenden [Beispielen](#examples).



## Parameter

|  |  |
| --- | --- |
| <b>Farbmodus</b> *Boolesche Wert* | Schaltet zwischen einem Graustufen- und einem Farbausgabebild um. Ändert auch den Eingabetyp &quot;Quelleingabe&quot;. |
| <b>Maximale Entfernung</b> *Fließkommazahl* | Passt den maximalen Abstand für die Erkennung des nächsten Rahmens in der Maske in Pixel an. |
| <b>Quelle/Entfernung kombinieren</b> *Boolesche Wert* | Legen Sie fest, wie die optionale &quot;Quelleingabe&quot; mit den endgültigen Zellen kombiniert wird.<ul data-preserve-html="true"> <li data-preserve-html="true"><i>Kombinieren:</i> Kombiniert den Wert &quot;Quelleingabe&quot; mit der verblassenden linearen Maske. Wenn der Eingang &quot;Quelleingang&quot; angeschlossen ist, wird sein Wert mit dem berechneten Abstand kombiniert.</li> <li data-preserve-html="true"><i>Nur Quelle:</i> Ergibt nur Volltonfarbe aus der Quelleingabe.</li> </ul> |
| <b>Abstandsmodus</b> *Ganzzahl* | Wählt die Methode aus, mit der der Abstand zum nächsten Rand in der extrahierten Maske berechnet wird:<ul data-preserve-html="true"> <li data-preserve-html="true"><i>Euklidisch:</i> Summe der quadratischen X/Y-Unterschiede.</li> <li data-preserve-html="true"><i>Manhattan:</i> Summe der X/Y-absolute Werte.</li> <li data-preserve-html="true"><i>Chebyshev:</i> Maximale Anzahl von absoluten Werten von X/Y-Unterschieden.</li> </ul>  <div><img alt="Beispiele für Abstandsmodi" class="" data-preserve-html="true" id="root_content_flex_items_position_position-par_table_copy_copy_copy_row-yj03rtt-column-0i13nfd_image" src="distance.resources/distance-comparison.jpg" title="Beispiele für Abstandsmodi"/></div> |

## Eingabe-Verbindungen

|  |  |
| --- | --- |
| <b>Maskeneingabe</b> *Graustufen* PRIMÄR | Eine Graustufenmaske, deren Rahmen mit einem Abstandswert berechnet werden soll.   Aus dem Bild wird eine binäre Maske mit einem Schwellenwert von 0,5 extrahiert. Dabei sind alle Werte oberhalb dieses Schwellenwerts weiß und alle darunter liegenden Werte schwarz. |
| <b>Quelleingabe</b> *Farbe/Graustufen* | Optionales Graustufenbild, aus dem der Pixelwert am nächsten Rand der &quot;Maskeneingabe&quot; kopiert werden soll. |


## Beispiele

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](distance.resources/distance-ex01.gif)

</td>
<td style="border: 0;" valign="top">

![](distance.resources/distance-ex02.gif)

</td>
<td style="border: 0;" valign="top">

![](distance.resources/distance-ex03.gif)

</td>
</tr>
</table>
