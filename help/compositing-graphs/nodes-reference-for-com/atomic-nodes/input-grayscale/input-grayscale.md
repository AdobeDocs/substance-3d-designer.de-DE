---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/input-grayscale.html"
breadcrumb-title: ""
description: Verwenden Sie den Knoten Graustufen eingeben , um Graustufen-Eingabeparameter für Substance-Graf zu erstellen, die von Benutzern gelegt und angepasst werden können.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Input grayscale
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Eingabegraustufen
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '804'
ht-degree: 1%
---

# Eingabegraustufen

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Elementare Knoten: Graustufen](../atomic-nodes.resources/comp_inputgrayscale.png "Elementare Knoten eingeben: Eingabe-Graustufen"){width="200px"}

<b>In:</b> Elementare Knoten

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

## Beschreibung

Eingabeknoten sind ein spezieller Knotentyp, der einen dynamischen Steckplatz in Ihrem Graf erstellt, sodass jeder Eingang angeschlossen werden kann, sobald Ihr Graf in einem anderen Kontext verwendet wird.

Im Gegensatz zu [Ausgabeknoten](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) müssen Sie explizit entweder eine Farb-, Graustufen- oder Werteingabe platzieren. Es ist nicht möglich, eigene &quot;agnostische&quot; Eingaben zu erstellen, die den Typ je nach Verbindung ändern.

Eingabeknoten sind nicht so wichtig wie [Ausgabeknoten](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md): können Sie über perfekt funktionierende, erweiterte Grafen verfügen, die keine Eingabe benötigen. Eingaben werden nur verwendet, wenn Sie das Ergebnis Ihrer Graf- oder Knoteninstanz auf einer externen Eingabe basieren möchten, z. B. beim Erstellen einer [Instanz](../../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) oder eines [Filters](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/effects/filter) für Substance 3D Painter.

Siehe auch: [Eingabefarbe](../input-color/input-color.md), [Eingabewert](../input-value/input-value.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="input-grayscale.resources/input-grayscale-tooltip.gif" alt="QuickInfo für Graustufen-Eingabe" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

## Parameter

Standardmäßig gibt eine Eingabefarbe oder ein Graustufen schwarz zurück, wenn nichts angeschlossen ist. Sie können entweder einen anderen Standardwert festlegen oder eine vorhandene [Bitmapressource](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md) aus dem [Explorer](../../../../interface/the-explorer-window/the-explorer-window.md) auf den Eingabeknoten in Ihrem Graf ziehen, um eine Vorschau dieser Daten im Steckplatz anzuzeigen. Dies funktioniert nur bei Farb- und Graustufeneingaben. Der Standardwert bleibt erhalten, wenn er in anderen Kontexten verwendet wird. Die Vorschaubitmap wird anderswo verworfen.

Wenn Sie den Graf mit den Ausgaben eines anderen Grafen anzeigen möchten, müssen Sie ihn entweder für die oben genannte Methode in die Bitmap exportieren oder die &quot;In-Context&quot;-Bearbeitung verwenden.

|  |  |
| --- | --- |
| <b>PKG-Ressourcenpfad</b> *Zeichenfolge* | Zeigt auf eine benutzerdefinierte Bitmapressource für die Vorschau. |
| <b>Standardwert</b> *Farbe/Graustufen/Wert* | Ermöglicht es Ihnen, einen anderen Wert als Schwarz als Standardeingabe zu verwenden, wenn an diesen Steckplatz nichts angeschlossen ist. |

## Attribute

|  |  |
| --- | --- |
| <b>Identifizierung</b> *Zeichenfolge* | Das einzige obligatorische, eindeutige Attribut. Kann keine Leerzeichen enthalten. Dieser wird zum Kennzeichnen von Eingaben verwendet, wenn kein Label eingerichtet ist, und zum Kennzeichnen verschiedener Ausgänge. Lassen Sie diese nicht einfach bei &quot;input\_1&quot; stehen! |
| <b>Beschreibung</b> *Zeichenfolge* | Optionale Beschreibung, die in der Designer-Bibliothek und im Painter-Regal verwendet wird. |
| <b>Bezeichnung</b> *Zeichenfolge* | UI-Label für ansprechende Beschriftungen in Designer und der Benutzeroberfläche von Painter. Kann Leerzeichen enthalten. Es wird empfohlen, einen Namen festzulegen, der der Identifizierung ähnelt, nur mit Leerzeichen anstelle von Unterstrichen. |
| <b>Benutzerdaten</b> *Zeichenfolge* | Zusätzliche, optionale Benutzerdaten, die für bestimmte Datenvorgänge verwendet werden können, im Wesentlichen ein Platzhalter, benutzerdefiniertes Datenfeld. |
| <b>Gruppe</b> *Zeichenfolge* | Gruppenattribut, das zum Gruppieren von Eingaben für die [Verknüpfungserstellungsmodi](../../../../interface/the-graph-view/link-creation-modes/link-creation-modes.md) von Designer verwendet wird. Eingaben mit einem identischen (Beachtung der Groß-/Kleinschreibung) Gruppenattribut werden im kompakten Materialmodus als Einzelverbindung dargestellt. |

## Vererbung

<table>
<tr style="border: 0;">
<td style="border: 0; vertical-align: top">

Wenn mehrere Eingaben vorhanden sind, müssen Sie darauf achten, wie der Graf seine Basisparameter [von diesen Eingaben erbt.](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)\
Zu den Basisparametern gehören u. a. die <b>Ausgabegröße</b>, <b>Ausgabeformat</b> und <b>Kachelungsmodus</b>.

Eine Eingabe kann als [Primäre Eingabe](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) definiert werden. Diese Eingabe steuert dann die Attribute aller Eingaben, deren Vererbung auf *Relativ zum übergeordneten Element* festgelegt ist. Dies ist die Vererbung *, die standardmäßig* auf Eingabeknoten festgelegt wurde.

</td>
<td width="25%" style="border: 0;" valign="top">

![Primäre Eingabe in Substance-Graf &#x200B;](input-grayscale.resources/node-primary-input.png)

</td>
</tr>
</table>

Sie können einen Eingabeknoten als primäre Eingabe eines Grafen festlegen, indem Sie auf *RMB* auf dem Knoten klicken und im Kontextmenü die Option <b>Als primäre Eingabe festlegen</b> auswählen.\
Die primäre Eingabe eines Knotens ist in der Verbindung *mit einem* kleinen dunklen Punkt markiert (im Beispiel neben diesem Abschnitt rot eingekreist).

Alternativ erbt jede Eingabe, die für die *Relative Vererbung zur Eingabe* festgelegt ist, die Attribute von dem Knoten, mit dem sie verbunden ist, *unabhängig* von der primären Eingabe.

Schließlich können Sie jeden Wert für ein bestimmtes Attribut überschreiben, indem Sie die zugehörige Vererbung auf *Absolut* festlegen.

>[!TIP]
>
> Weitere Informationen zur Vererbung finden Sie auf der Seite [Vererbung in Substance Graf](../../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) dieser Dokumentation.

>[!IMPORTANT]
>
> Die *Relative Vererbung zur Eingabe* für Eingabeknoten wird *nicht unterstützt* in [Substance 3D Assets (SBSAR)](../../../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md). Legen Sie vor dem Veröffentlichen des Pakets die Vererbung aller Eingabeknoten auf *Relativ zum übergeordneten Element* fest.

## Integrationsattribute

Die Eingaben werden nicht direkt an die 3D-Ansicht gesendet, aber ihre Verwendungsattribute werden von [Substance 3D Painter](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/home) verwendet, um Steckplätze automatisch mit bestimmten Zuordnungen zu füllen (meist mit [Filtern](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/effects/filter) verwendet).

Darüber hinaus werden die Verwendungsattribute auch mit [Verknüpfungserstellungsmodi](../../../../interface/the-graph-view/link-creation-modes/link-creation-modes.md) verwendet, um die richtigen Eingabe- und Ausgabeschlitze abzugleichen.

<b>Nutzung</b>

|  |  |
| --- | --- |
| <b>Komponente</b> *Zeichenfolge* | Dadurch wird festgelegt, welche Kanäle sich tatsächlich in der resultierenden Eingabe befinden. Dies ist eine ältere Einstellung, die von Integrationen und Grafen nicht mehr verwendet wird. |
| <b>Nutzung</b> *Zeichenfolge* | Definieren Sie einen Typ oder eine Verwendung für diese Eingabe. Es gibt an, wie andere Knoten sich mit diesem Eingang verbinden sollen. |
| <b>Farbraum</b> *Zeichenfolge* | Legt den Farbraum fest, in dem diese Eingabe interpretiert werden soll. |
