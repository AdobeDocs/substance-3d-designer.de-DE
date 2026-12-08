---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/fx-map.html"
breadcrumb-title: ""
description: Verwenden Sie den Knoten "FX-Map", um Funktions-Grafen auf Texturen anzuwenden, die prozedurale Muster und Effekte erzeugen.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > FX-Map
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: FX-Map
user-guide-description: ""
user-guide-title: ""
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '341'
ht-degree: 1%
---

# FX-Map

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Elementare Knoten: FX-Map](../atomic-nodes.resources/comp_fxmaps.png "Elementare Knoten: FX-Map"){width="200px"}

<b>In:</b> Elementare Knoten

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Der FX-Map kann eine Bild- oder Mustereingabe immer wieder replizieren und unterteilen und die Verteilung jedes Musters über Parameter und Logikfunktionen steuern.

Er ist einer der leistungsstärksten elementare Knoten und der komplexeste in der Anwendung.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="fx-map.resources/fxmap-tooltip.gif" alt="fx-map tooltip" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Ähnlich wie beim [Pixelprozessor](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md) liegt es an Ihnen, die Funktionen zu definieren und zu erstellen, die das Verhalten und die Ausgabe dieses Knotens bestimmen.


>[!TIP]
>
> Sehen Sie sich das [dedizierte Handbuch](../../../../function-graphs/fxmaps/fxmaps.md) an, um mehr über den FX-Map-Prozess zu erfahren.

>[!IMPORTANT]
>
> Es wird empfohlen, sich mit allen Aspekten der Software vertraut zu machen und keine Probleme beim Erstellen von [mathematischen Funktionen](../../../../function-graphs/function-graphs.md) für Parameter zu haben, bevor Sie versuchen, den FX-Map-Knoten zu verwenden.


Beachten Sie, dass im Gegensatz zu anderen Knoten der größte Teil des Verhaltens eines FX-Map nicht durch die Parameter bestimmt wird, sondern [&#x200B; durch Bearbeiten der FX-Map-Funktionen](../../../../function-graphs/fxmaps/fxmaps.md), die sich darin befinden.

|  |  |
| --- | --- |
| <b>Farbmodus</b> *Boolesche Wert* | Schaltet zwischen einem Graustufen- und einem Farbausgabebild um. Die Farbe ist viel langsamer als in Graustufen. |
| <b>Hintergrund</b> *Fließkommazahl/Fließkommazahl4* | Legt die Anfangsfarbe des Hintergrunds fest, mit der die Ergebnisse zusammengefügt werden. |
| <b>Renderregion</b> *Fließkommazahl4* | Ermöglicht es Ihnen, den ersten Pixelbereich für jede Seite des FX-Map festzulegen, was zu einem dehnend Effekt führt. |
| <b>Region der Kachelung</b> *Fließkommazahl4* | Ermöglicht das Versetzen der Kachelung des FX-Map. |
| <b>Außerhalb abrufen</b> *Boolesche Wert* | Führt eine Optimierung durch [Auslesen von &#x200B;](../../../../learning-tutorials/essentials/glossary/glossary.md#c) Mustern durch, die außerhalb des normalen Bereichs liegen. |
| <b>Rauheit</b> *Fließkommazahl* | Funktioniert als Tiefe- und Deckkraftmultiplikator. Es wendet eine Voreinstellung auf den FX-Map-Mischprozess an. |
| <b>Globale Deckkraft</b> *Fließkommazahl* | Legt die globale Deckkraft der Ausgabe der FX-Map fest. |

## Leitfaden zu FX-Map

*Demnächst verfügbar.*

## Eingabe-Verbindungen

|  |  |
| --- | --- |
| <b>Hintergrund</b> *Graustufen/Farbe* PRIMÄR | Die Hintergrundfarbe des Ausgabebilds. |
| <b>Eingabebild #</b> *Graustufen/Farbe* |  |


## Beispiele

![](fx-map.resources/fxmap_example.png)

## Beispielprojekte

<table style="border: 0">
{{sample-fx-maps-Raster}}
{{sample-fx-maps-Rauschen}}
</table>

## Beispielprojekte

<table style="border: 0">
{{sample-fx-maps-Raster}}
{{sample-fx-maps-Rauschen}}
</table>
