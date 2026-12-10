---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/interface/the-graph-view/graph-items/dot-node.html"
breadcrumb-title: ""
description: Verwenden Sie Punktknoten und Portalknoten in Substance 3D Designer, um Verbindungspunkte zu erstellen und den Graf-Flow zu organisieren.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Knoten "Punkt" (auch Portal)
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '567'
ht-degree: 0%
---

# Knoten &quot;Punkt&quot; (auch Portal)

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Graf-Element: Punktknoten (auch Portal)](../graph-items.resources/graphatomic_dot.png "Graf-Element: Punktknoten (auch Portal)"){width="200"}

</td>
<td width="75%" style="border: 0;" valign="top">

Der Knoten &quot;**Dot**&quot; ist ein Helfer, mit dem Sie Graf vereinfachen und bereinigen können, indem Sie Verbindungen umleiten und gruppieren. Dies ist besonders für Graf mit vielen langen Verbindungen, die über andere Verbindungen oder Knoten laufen, sinnvoll.

Ein Paar von Punktknoten kann als **Portale** verwendet werden, um eine Verbindung über eine große Entfernung auszublenden, oder an Orten, an denen das Routing der Verbindung eine Herausforderung darstellen würde.

</td>
</tr>
</table>

## Erstellen von Punktknoten

Punktknoten können in einem beliebigen Graf hinzugefügt werden, und zwar auf eine der folgenden Weisen:

+++ In Link einfügen

Halten Sie die **Alt**-Taste gedrückt, während Sie mit dem Mauszeiger auf eine Verbindung zeigen, um die Vorschau des Punktknotens anzuzeigen, und klicken Sie dann auf &quot;LMB&quot;, um einen Punktknoten für die Verbindung an diesem Speicherort hinzuzufügen.

![Einfügen eines Punktknotens](dot-node.resources/dot-node-insert-optim.gif "Einfügen eines Punktknotens"){zoomable="yes" align="center"}

+++

+++ Node-Verbindung

Drücken Sie die Taste **Alt**, während Sie eine neue Verbindung von einer Knotenverbindung ziehen, um einen Punktknoten an dieser Position einzufügen.

Sie können mit dem Ziehen der neuen Verbindung fortfahren und den Vorgang wiederholen, um die Verbindung nach Ihren Wünschen zu routen.

![Punkt: Erstellen aus Verbindung](dot-node.resources/graph-dot_create-from-connector.gif "Punkt: Erstellen aus der Verbindung "){width="80%" zoomable="yes" align="center"}

+++

+++ Knotenmenü

Drücken Sie **Leertaste**, um das **Knotenmenü** anzuzeigen, und wählen Sie dann das Element &quot;Punkt&quot; aus oder geben Sie `dot` in das Suchfeld ein, um das Element anzuzeigen und schneller zu finden.

![Punktknoten im Knotenmenü](dot-node.resources/dot-node-insert-menu.png "Punktknoten im Knotenmenü"){width="80%" zoomable="yes" align="center"}

+++

>[!TIP]
>
> Wenn ein Punktknoten erstellt wird, erhält die Eigenschaft &quot;Name&quot; automatisch den Fokus, sodass Sie den Namen des Knotens sofort bearbeiten können.

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## Zusammenführen von Verknüpfungen

Halten Sie **Alt** gedrückt, während Sie einen Punktknoten über Verknüpfungen verschieben, die von derselben Quelle wie die des Punktknotens stammen, um sie zusammenzuführen.

</td>
<td width="40%" style="border: 0;" valign="top">

![Verknüpfungen zusammenführen](dot-node.resources/dot-node-congrenate-links-optim.gif "Verknüpfungen zusammenführen"){zoomable="yes"}

</td>
</tr>
</table>

## Portale

<table style="border: 0">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

![Punktknoten als Portal - Symbol](dot-node.resources/dot-node-portal.png "Punktknoten als Portal - Symbol")

</td>
<td width="85%" style="border: 0;" valign="top">

Punktknoten können als **Portale** verwendet werden, um Daten über eine große Entfernung im Graf zu senden, ohne über eine umständliche lange Verbindung zu verfügen, die die Lesbarkeit beeinträchtigt. Dadurch wird die Verknüpfung zwischen den Punktknoten ausgeblendet.

</td>
</tr>
</table>

![Punktknoten als Portal](dot-node.resources/dot-node-portal-demo.gif "Punktknoten als Portal"){width="80%" zoomable="yes" align="center"}

### Erstellen von Portalen

Ein Portal wird automatisch zwischen zwei Dot-Knoten - einem Sender und einem Empfänger - erstellt, wenn der Dot-Knoten des Senders benannt wird. Das Benennen eines Punktknotens erfolgt durch Festlegen einer eindeutigen Identifizierung in der **Name**-Eigenschaft.

Wenn in einem Graf mindestens ein benannter Punktknoten vorhanden ist, kann jeder Punktknoten wie folgt als Empfänger mit diesem Knoten verbunden werden:

* Herstellen einer Verbindung zwischen dem Eingang des Empfängers und dem Ausgang des Senders;
* Auswählen des Sendernamens in der **Eingabeportal**-Eigenschaft des Empfängers.

Beim Duplizieren oder Kopieren von Empfängern bleibt die Verbindung zum Sender als Portal erhalten.

### Identifizieren von Portalen

Bei Punktknoten, die als Portale verwendet werden, befindet sich neben der Verbindung, die als Portal verwendet wird, ein drahtloses Signalsymbol.

Wenn Sie einen beliebigen Punktknoten auswählen, der als Portal verwendet wird, werden seine ausgeblendeten Verbindungen zu anderen Portalen als gestrichelte Linie angezeigt.

### Portale löschen

Ein Portal wird gelöscht, wenn der **Name** des Senders gelöscht wird oder wenn die ausgeblendete Verbindung gelöscht wird durch:

* Auswählen eines Portals, dann Auswählen der ausgeblendeten Verbindung und Löschen;
* Auswählen des Empfängers und Drücken der Schaltfläche **X** neben dem Dropdownmenü **Eingabeportal** in den Eigenschaften.

>[!IMPORTANT]
>
> Die Verwendung von Punktknoten als Portale wird in [FX-Map-Grafen](../../../../function-graphs/fxmaps/fxmaps.md) nicht unterstützt.

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### Tutorial

Wir haben ein spezielles Tutorial über Punktknoten als Portale erstellt. Klicken Sie auf die Miniaturansicht, um es auf YouTube anzuzeigen.

</td>
<td width="50%" style="border: 0;" valign="top">

[![dot-node-portal-tutorial.jpg](dot-node.resources/dot-node-portal-tutorial.jpg)](https://www.youtube.com/watch?v=n8ihB3YBRPo)

</td>
</tr>
</table>
