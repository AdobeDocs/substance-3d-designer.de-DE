---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/curve.html"
breadcrumb-title: ""
description: Verwenden Sie den Kurvenknoten, um die Kurvenwerte mithilfe von anpassbaren Texturen anzupassen und so eine präzise Farb- und Helligkeitssteuerung zu ermöglichen.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Curve
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Kurve
user-guide-description: ""
user-guide-title: ""
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '608'
ht-degree: 2%
---

# Kurve

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Elementare Knoten: Kurve](../atomic-nodes.resources/comp_curve.png "Elementare Knoten: Kurve"){width="200px"}

<b>In:</b> Elementare Knoten

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Ordnet die Werte in einem Bild mithilfe einer benutzerdefinierten Kurve neu zu.

Der Knoten bietet eine Schnittstelle zur Neuzuordnung der Bildtonalität, ähnlich wie andere 2D-Bildbearbeitungsanwendungen. Der Benutzer kann Punkte platzieren und Bézier-Kurven anpassen, um die Eingabe neu zuzuordnen, wobei es sich entweder um Graustufen oder Farbe handeln kann.Sie ist besonders nützlich, wenn sie mit Gradientenübergängen verwendet wird, um sie einem bestimmten Profilprofil zuzuordnen, sie ermöglicht eine sehr präzise Modellierung von Kegelprofilen und dergleichen. Height-Profile werden in der Regel in der Regel in der Regel in der Regel in der Regel in der Regel in der Regel in der Regel in der Regel in der Regel in der Regel in der Regel in der Regel nicht verwendet.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="curve.resources/curve-tooltip.gif" alt="Kurven-QuickInfo" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Im Gegensatz zu den meisten anderen Knoten verfügt der Knoten Kurve nicht über eine typische Standardschnittstelle mit Schiebereglern und Parametern, sondern bietet stattdessen einen vollwertigen Kurveneditor. Im folgenden Abschnitt finden Sie weitere Informationen zur Verwendung der Applikation.

[Dies bedeutet jedoch, dass keiner der Parameter eines Kurvenknotens einem Untergraph gelegt werden kann](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md). Die einzige Option ist hier, einen [Multiswitch](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md) zu verwenden, um zwischen verschiedenen Kurvenprofilen zu wechseln.



## Parameter

|  |  |
| --- | --- |
| <b>Kurve anwenden/Gelegt</b> *Boolesche Wert* | Ermöglicht das Kopieren der Benutzerkurve in die Ausgabe, anstatt sie auf das Eingabebild anzuwenden. |
| <b>Kurvenadressierung</b> *Boolesche Wert* | Dieser Parameter bestimmt, wie HDR. Pixel außerhalb des Bereichs [0, 1] in der Eingabe behandelt werden: eingeklemmt oder gefaltet bis [0, 1]. |
| <b>Kurve</b> *Array von Kurvenschlüsseln* | Die benutzerdefinierte Kurve, die zum Zuordnen der eingegebenen Graustufenwerte verwendet wird.   Kann mit dem [Kurveneditor](#curve-editor) bearbeitet werden. |

## Kurveneditor

### Erstellen und Verschieben eines Punkts

Um einen Punkt zu erstellen, doppelklicken Sie einfach auf eine beliebige Stelle in der Kurvenansicht:

![](curve.resources/createmovepoint.gif)

### Steuern des Punkteinflusses

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Um präzise Ergebnisse zu erzielen, bieten die Kurvenknoten für jeden Punkt unterschiedliche Modi an:

</td>
<td style="border: 0;" valign="top">

![](curve.resources/curvepointsmodes.gif){zoomable="yes"}

</td>
</tr>
</table>

![](curve.resources/reset.png){width="20px"} Setzen Sie den Punktmodus auf den Standardwert zurück.

![](curve.resources/lock.png){width="20px"} Sperren/Entsperren der 2 Bézier-Handler, damit der Benutzer sie gemeinsam oder unabhängig verschieben kann.

![](curve.resources/bezier_both.png){width="20px"} Beide Seiten des Punkts werden von einem Bézier-Handler gesteuert.

![](curve.resources/bezier_r.png){width="20px"} Die rechte Seite des Punkts wird von einem Bézier-Handler gesteuert, während die linke Seite flach bleibt.

![](curve.resources/bezier_l.png){width="20px"} Die linke Seite des Punkts wird von einem Bézier-Handler gesteuert, während die rechte Seite flach bleibt.

![](curve.resources/flat.png){width="20px"} Die Punktseiten bleiben flach

### Eingabehistogramm anzeigen

Sie können das Histogramm Ihrer Eingabe ein- bzw. ausblenden, indem Sie auf ![](curve.resources/histogram.png){width="20px"} klicken.

![](curve.resources/input_histogram.png)

### Jeden Kanal einzeln steuern (Farbeingabe)

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Wenn Sie einen Farbknoten eingeben, können Sie die Kurve für jeden Kanal anpassen:

Wählen Sie einfach in der Dropdown-Liste oben rechts die Kurve aus, die Sie anpassen möchten:

</td>
<td style="border: 0;" valign="top">

![](curve.resources/channels_curves.png){zoomable="yes"}

</td>
</tr>
</table>

Im RGB-Kurvenmodus können Sie die einzelnen Kanalkurven umschalten, indem Sie auf &quot;![](curve.resources/channels.png){width="20px"}&quot; klicken.



### Ausrichten, Spiegeln und Spiegeln

Wenn Sie mit der rechten Maustaste auf die Kurvenansicht klicken, werden einige weitere Optionen angezeigt.

* **Oben ausrichten:** Richten Sie die ausgewählten Punkte horizontal am höchsten aus.
* **Zentrieren:** Richten Sie die markierten Punkte horizontal am durchschnittlichen Height der Auswahl aus.
* **Unten ausrichten:** Richten Sie die ausgewählten Punkte horizontal an dem niedrigsten aus.
* **Horizontal/vertikal verteilen:** Verteilen der Punkte auf der ausgewählten Achse
* **Horizontal/vertikal spiegeln:** Spiegeln Sie die markierten Punkte entsprechend der markierten Achse.
* **Horizontal/vertikal spiegeln:** Spiegeln Sie die gesamte Kurve gemäß der ausgewählten Achse

### Tastenkombinationen

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>LMB + Ziehen</b>

Zeichnen Sie ein Auswahlfeld.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Umschalt + Ziehen</b>

Beschränken Sie die Verschiebung auf der X- oder Y-Achse.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/shift_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Alt + LMB + Ziehen</b>

Unterbrechen Sie vorübergehend die Griffe, um sie unabhängig voneinander zu verschieben.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/alt_lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### Anpassen des Rahmens der Kurve

Beim Anpassen der Handler kann es vorkommen, dass ein Handler die Kurvenansicht durchläuft.

In diesem Fall können Sie die Größe mithilfe der Schaltfläche &quot;![](curve.resources/fit.png){width="20px"}&quot; an den Inhalt anpassen.

Die Schaltfläche &quot;![](curve.resources/frame.png){width="20px"}&quot; setzt den Zoomfaktor auf 1 zurück.

</td>
<td style="border: 0;" valign="top">

![](curve.resources/adjust_frame.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>


## Eingabe-Verbindungen

|  |  |
| --- | --- |
| <b>Eingabe</b> *Graustufen/Farbe* PRIMÄR | Das zu verarbeitende Bild. |


## Beispiele

*Demnächst verfügbar.*
