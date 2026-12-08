---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/interface/the-graph-view/graph-items/comment.html"
breadcrumb-title: ""
description: Fügen Sie Kommentare zu Substance 3D Designer Graf hinzu, um Ihren Workflow zu dokumentieren und Knotenverbindungen zu erläutern.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Comment
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Kommentar
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '351'
ht-degree: 1%
---

# Kommentar

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Graf-Element: Graf](../graph-items.resources/graphatomic_comment.png "Kommentarelement: Kommentar"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Ein Kommentar ist einfach ein frei schwebender Text, der an einer beliebigen Stelle in einem Graf platziert werden kann.

Sie dient dazu, Teile eines Grafen zu kommentieren und zu erklären. Die <b>Description</b>-Eigenschaft enthält den angezeigten Text.

</td>
</tr>
</table>

>[!NOTE]
>
> Kommentare werden automatisch umbrochen, um die Standfläche im Graf zu minimieren.

## Kommentare erstellen

Der Standardkommentartyp wird unabhängig von den Knoten im Graf platziert.

Es kann auf folgende Weise erstellt werden:

+++ Knotenmenü

Drücken Sie die **Leertaste** in der Graphansicht, um das **Knotenmenü** zu öffnen, und wählen Sie das Element &quot;Kommentar&quot; in der Liste aus.

Geben Sie `comment` in das Suchfeld ein, um das Element anzuzeigen und schneller zu finden.

+++

+++ Tastaturbefehl

Wenn ein Tastaturkommentar dem Element &quot;Tastaturbefehl&quot; in den [Voreinstellungen](../../../../interface/preferences-window/preferences-window.md) zugeordnet ist, drücken Sie diesen Tastaturbefehl, wenn die Graphansicht den Fokus hat.

+++

+++ Kontextmenü

Drücken Sie in der Graphansicht **RMB** für ein beliebiges Objekt oder in einem leeren Bereich und wählen Sie die Option **Kommentar hinzufügen** aus.

+++

+++ Graf-Symbolleiste

Klicken Sie in der Symbolleiste &quot;Graphansicht&quot; auf die Schaltfläche &quot;Kommentar&quot; in der **Node-Palette**.

+++

+++ Bibliothek

Wählen Sie in der Bibliothek die Kategorie **Kommentarelemente** aus, ziehen Sie dann das Element &#39;Graf&#39; und legen Sie es in der Graphansicht ab.

+++

>[!TIP]
>
> Wenn ein Kommentar erstellt wird, erhält die Eigenschaft &quot;Beschreibung&quot; automatisch den Fokus, sodass Sie den Text des Kommentars sofort bearbeiten können.

## Übergeordnete Kommentare

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

Ein übergeordneter Kommentar ist ein Kommentar, der *an einen bestimmten Graf* im Knoten angehängt ist. Wenn der Knoten verschoben wird, folgt der Kommentar, und wenn der Knoten gelöscht wird, wird der Kommentar ebenfalls gelöscht.

Kommentare, die erstellt werden, wenn derzeit ein *einzelner*-Knoten ausgewählt ist, oder über das Kontextmenü eines einzelnen Knotens, werden diesem Knoten übergeordnet.

Wenn Sie mit der Maus auf einen übergeordneten Kommentar zeigen, wird der Knoten hervorgehoben, an den er angehängt ist.

</td>
<td width="30%" style="border: 0;" valign="top">

![Kommentare: Übergeordnete Kommentare](comment.resources/graph-comment_parented.gif "Kommentare: Übergeordnete Kommentare"){zoomable="yes"}

</td>
</tr>
</table>

## HTML-Formatierung

Der Text kann mit HTML-Tags formatiert werden. Diese Formatierung wird mithilfe der Schaltfläche ![](comment.resources/graph-frames_html-markup-button.png) <b>HTML-Markup</b> in der Eigenschaft <b>Beschreibung</b> des Kommentars umgeschaltet.

>[!TIP]
>
> Weitere Informationen zu dieser Funktion finden Sie im Abschnitt <b>Beschreibung</b> der Dokumentation [Rahmen](../../../../interface/the-graph-view/graph-items/frame/frame.md).

![Kommentare: HTML-Markup](comment.resources/graph-comment_html-markup.gif "Kommentare: HTML-Markup "){zoomable="yes" align="center"}
