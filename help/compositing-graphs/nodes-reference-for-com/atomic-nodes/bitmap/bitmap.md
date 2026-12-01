---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/bitmap.html"
breadcrumb-title: ""
description: Verwenden Sie den Bitmap-Knoten, um Bitmapbilder als Texturen in Substance-Compositing-Grafen zu importieren und zu verwenden.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Bitmap
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Bitmap
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---

# Bitmap

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Elementare Knoten: Bitmap](../atomic-nodes.resources/comp_bitmap.png "Elementare Knoten: Bitmap"){width="200px"}

<b>In:</b> Elementare Knoten

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Lädt eine [Bitmapressource](../../../../resources/bitmap-resource/bitmap-resource.md) in den Graf.

Dieser Knoten wird verwendet, um entweder eine [Bitmap](../../../../learning-tutorials/essentials/glossary/glossary.md#b) in Ihren Graf zu importieren oder eine neue Bitmap zur Verwendung mit den [Bitmap-Malwerkzeugen](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) zu erstellen.

Es gibt verschiedene Möglichkeiten, diesen Knoten zu erstellen. Für alle diese Möglichkeiten müssen Sie [den Unterschied zwischen dem Verknüpfen und dem Importieren von Ressourcen verstehen.](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="bitmap.resources/bitmap-tooltip.gif" alt="Bitmap-QuickInfo" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Sie können den Knoten entweder von Grund auf neu erstellen oder eine [Bitmap](../../../../learning-tutorials/essentials/glossary/glossary.md#b) in einem unterstützten Format in der Graphansicht ablegen.

>[!TIP]
>
> Generierte oder importierte 8-Bit-Bitmaps können mit den [Bitmap-Malwerkzeugen](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) im [2D-Ansicht](../../../../interface/2d-view/2d-view.md)-Dock gemalt werden.

>[!IMPORTANT]
>
> Dieser Knoten ist von einer externen Ressource abhängig, daher gibt es einige Punkte, die Sie bei der Arbeit mit ihnen beachten sollten:
> 
> * Bitmap-Knoten können entweder Farbe oder Graustufen zurückgeben, die Standardfarbe ist jedoch Farb, selbst wenn die Ressource eine Graustufen-Bitmap ist. Dies kann sich auf die Leistung und Komplexität des Grafen auswirken. Stellen Sie daher immer sicher, dass Sie bei Bedarf zum [Graustufen-Farbmodus](#parameters) wechseln.
> * Durch das Löschen eines Bitmapknotens wird die [Bitmapressource](../../../../resources/bitmap-resource/bitmap-resource.md) in Ihrem [Paket](../../../../learning-tutorials/essentials/glossary/glossary.md#p) nicht gelöscht. Sie müssen dies manuell im [Explorer](../../../../interface/the-explorer-window/the-explorer-window.md) tun.
> * Seien Sie andererseits vorsichtig, wenn Sie eine [Bitmapressource](../../../../resources/bitmap-resource/bitmap-resource.md) im Explorer löschen: Sie funktioniert weiterhin im Graf für diese Sitzung, da sie im Cache gespeichert wird. Die Ressource wird jedoch als fehlend markiert, wenn Sie das [Paket](../../../../learning-tutorials/essentials/glossary/glossary.md#p) das nächste Mal laden.
> * Wenn ein Substance-Graf [gekocht](../../../../learning-tutorials/essentials/glossary/glossary.md#c) ist, wird die Bitmapauflösung an ihrer Auflösung innerhalb des Grafen und nicht an ihrer Originalgröße festgelegt. Es wird empfohlen, sicherzustellen, dass der [Basisparameter](../../../../learning-tutorials/essentials/glossary/glossary.md#b) für die Ausgabegröße eines Bitmapknotens die [Absolutauflösungsmethode &#x200B;](../../../../learning-tutorials/essentials/glossary/glossary.md#i) verwendet und dass auf den Graf ein [Transformieren 2D](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md)-Knoten folgt, der auf &quot;Relativ zum übergeordneten Element&quot; (d. h. die Vererbung des Hostknotens) festgelegt ist.


## Parameter

|  |  |
| --- | --- |
| <b>Farbmodus</b><br>Boolesche Wert | Bestimmt den Ausgabetyp des Knotens, der entweder in Farbe oder in Graustufen zurückgegeben wird. |
| <b>PKG-Ressourcenpfad</b><br>Zeichenfolge | Pfad zur [Bitmapressource](../../../../resources/bitmap-resource/bitmap-resource.md), auf die vom Knoten verwiesen wird.   Es wird empfohlen, eine Ressource nicht manuell einzugeben, sondern entweder vom Explorer zu kopieren und in das Parametertextfeld einzufügen, oder eine Bitmapressource direkt vom [Explorer](../../../../interface/the-explorer-window/the-explorer-window.md) auf den Bitmapknoten im Graf zu ziehen und abzulegen. |
| <b>Größenänderungsmodus</b><br>Ganzzahl | Steuert die Größe der Bitmap auf der Ausgabearbeitsfläche:<ul><li><b>Dehn:</b> Gedehnt, dass die Bitmap die Arbeitsfläche vollständig ausfüllt.</li><li><b>Seitenverhältnis beibehalten:</b> Skalieren Sie das Bild, um es an die Arbeitsfläche anzupassen, während das ursprüngliche Seitenverhältnis beibehalten wird.</li><li><b>Keine Größenänderung:</b> Skalieren Sie die Bitmap nicht. Dadurch wird die Bitmap zugeschnitten, wenn sie größer als die Arbeitsfläche ist.</li></ul> |
| <b>Methode zur Größenänderung</b><br>Ganzzahl | Die Methode zur Filterung der Bitmap bei Größenänderung:<ul><li><b>Glätten:</b> Wendet bilineare Filterungen an, um Pixel mit ihren Nachbarn zu interpolieren, um einen glatteren, aber unschärferen Look zu erzielen.</li><li><b>Nächster Wert:</b> Wendet den Wert des nächstgelegenen Pixels unverändert an, was zu einem schärferen, aber geglätteten Aussehen führt.</li></ul> |
| <b>Ausrichtung</b><br>Ganzzahl | Die Methode zum Positionieren der Bitmap auf der Ausgabearbeitsfläche, wenn sie nicht gefüllt wird:<ul><li><b>Zentriert:</b> Richten Sie die Bitmap an der Mitte der Ausgabearbeitsfläche aus</li><li><b>Oben links:</b> Richten Sie die Bitmap an der oberen linken Ecke der Ausgabearbeitsfläche aus.</li></ul><i>Hinweis:</i> Dieser Parameter wird ignoriert, wenn der <b>Größenänderungsmodus</b> auf <code> Gedehnt ist</code>. |
| <b>Füllfarbe</b><br>Fließkommazahl4 | Die Farbe, die zum Füllen leerer Bereiche verwendet wird, wenn die Bitmap nicht die gesamte Ausgabe abdeckt.<br><br><i>Hinweis:</i> Dieser Parameter wird ignoriert, wenn der <b>Größenänderungsmodus</b> auf <code>Gedehnt ist.</code>. |


## Weitere Funktionen

### Bitmap-Malwerkzeuge

Bitmaps können in Designer bearbeitet werden. Weitere Informationen zu den Bearbeitungswerkzeugen in [diesem Abschnitt](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md).

### UDIM-Kontext

Wenn Sie in einem Substance-Graf in einem UDIM-Kontext arbeiten, wählen Bitmapknoten, die Bitmapressourcen referenzieren, die als UDIM-Vorlagen eingerichtet wurden, automatisch das richtige Bild für die aktuelle UDIM-Kachel aus.


## Beispiele

<table style="table-layout:fixed">
    <tr style="border: 0;">
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-stretch.png" class="modal-image" alt="Größenänderungsmodus: Dehn" />
            <i>Größenänderungsmodus: Dehn</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-keep-aspect-ratio.png" class="modal-image" alt="Größenänderungsmodus: Seitenverhältnis beibehalten" />
            <i>Größenänderungsmodus: Seitenverhältnis </i> beibehalten
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-no-resize.png" class="modal-image" alt="Größenänderungsmodus: Keine Größenänderung" />
            <i>Größenänderungsmodus: Keine Größenänderung</i>
        </td>
    </tr>
</table>
