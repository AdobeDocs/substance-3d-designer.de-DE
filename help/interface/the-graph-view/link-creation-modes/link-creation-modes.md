---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/interface/the-graph-view/link-creation-modes.html"
breadcrumb-title: ""
description: Erfahren Sie mehr über die Verbindungserstellungsmodi in der Substance 3D Designer-Graphansicht zum effizienten Verbinden von Knoten.
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Link creation modes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Verknüpfungserstellungsmodi
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4bc8119f74d46907451904f1824a73608cec762c
workflow-type: tm+mt
source-wordcount: '424'
ht-degree: 0%
---

# Verknüpfungserstellungsmodi

In Substance-Grafen können Sie Knoten mit einem von drei Modi verbinden:

<table style="table-layout:fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![Link-Erstellungsmodus: Standard](link-creation-modes.resources/link-creation-mode-standard.gif "Link-Erstellungsmodus: standard"){zoomable="yes"}\
*Zum Vergrößern klicken*

</td>
<td style="border: 0;" valign="top">

![Link-Erstellungsmodus: Material](link-creation-modes.resources/link-creation-mode-material.gif "Link-Erstellungsmodus: Material"){zoomable="yes"}\
*Zum Vergrößern klicken*

</td>
<td style="border: 0;" valign="top">

![Link-Erstellungsmodus: Kompaktes Material](link-creation-modes.resources/link-creation-mode-compact-material.gif "Link-Erstellungsmodus: Kompaktes Material"){zoomable="yes"}\
*Zum Vergrößern klicken*

</td>
</tr>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-standard.png) **Standard** (1)

Es werden keine Bedingungen erzwungen.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-material.png) **Material** (2)

Ein- und Ausgänge werden je nach Nutzung abgeglichen.

Wenn nur eine der beiden eine Verwendung hat, wird die Verbindung wie im Standardmodus durchgeführt.

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-compact.png) **Kompaktes Material** (3)

Wie Material.

Eingänge und Ausgänge, die zu derselben *Gruppe* gehören, werden ausgeblendet.

</td>
</tr>
</table>

Sie können jederzeit in der Symbolleiste des Grafen zwischen den Modi wechseln, indem Sie auf die Schaltfläche ![](link-creation-modes.resources/link-creation-mode.png) **Link-Erstellungsmodus** oder mit den oben aufgeführten Tastaturbefehlen klicken.

In den Modi **Material** und **Kompaktes Material** sind Verbindungen zwischen Eingängen und Ausgängen mit *nicht übereinstimmenden Verwendungen* nicht zulässig.

## Die Modi

|                 | ![link-creation-mode-icon-standard.png](link-creation-modes.resources/link-creation-mode-icon-standard.png)<br>Standard | ![link-creation-mode-icon-Material.png](link-creation-modes.resources/link-creation-mode-icon-material.png)<br>Material | ![link-creation-mode-icon-compact.png](link-creation-modes.resources/link-creation-mode-icon-compact.png)<br>Kompaktes Material |
|-----------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Eingaben** | Alle Eingaben sind sichtbar. | Alle Eingaben sind sichtbar | Nur 1 Eingabe pro Gruppe |
| **Ausgaben** | Alle Ausgaben sind sichtbar. | Alle Ausgaben sind sichtbar | Nur 1 Ausgabe pro Gruppe |
| **Verknüpfungen** | Alle Verknüpfungen sind sichtbar. | Alle Verknüpfungen sind sichtbar | Nur 1 Link pro Gruppe (grün) |
| **Verbindungen** | Du verbindest Links einzeln. | Sie verbinden Verknüpfungen als Gruppe von Materialien mit mehreren Verknüpfungen auf der Grundlage entsprechender Verwendungen.<br>Wenn eine Verwendung an einem Ende vorhanden ist, ist die Verbindung eine Standardverbindung. | Sie verbinden Verknüpfungen als eine Gruppe von Materialien mit einem Link. |

{style="table-layout:fixed"}

## Zuweisen von Gruppen

<table>
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Sie sollten den Knoten **Eingabe** und **Ausgabe** des Grafen Gruppen zuweisen, um die Modi **Material** und **Kompaktes Material** zu verwenden.

Sie weisen eine Gruppe in den **Attributen**-Parametern des Knotens zu, indem Sie den Gruppennamen in die **Gruppe**-Eigenschaft eingeben. Eine Gruppe kann ein beliebiger Zeichenfolgenwert sein, und Verknüpfungen werden gruppiert, wenn sie *exakt denselben* aufweisen, wobei die Groß- und Kleinschreibung beachtet werden muss.

Gruppierte Ein- und Ausgänge eines Grafen werden visuell als *gekennzeichnet, die in einer dunklen Kapsel* in Knoteninstanzen eingeschlossen sind, die auf diesen Graf verweisen.

</td>
<td width="25%" style="border: 0;" valign="top">

![Kapsel der Gruppe auf Knoten &#x200B;](link-creation-modes.resources/link-creation-mode-group-node.png "Kapsel der Gruppe auf Knoten "){zoomable="yes"}

</td>
</tr>
</table>

![Gruppenattribut](link-creation-modes.resources/link-creation-mode-group.png "Gruppenattribut"){zoomable="yes" align="center"}\
*Zum Vergrößern klicken*

## Verknüpfungsabgleich mit Verwendung

Sobald die Links gruppiert sind, müssen die einzelnen Eingaben mit den Ausgaben abgeglichen werden. Dies erfolgt über das **Usage**-Attribut von **Input**- und **Output**-Knoten. Wenn die Verwendung zwischen Eingabe- und Ausgabe *mit* übereinstimmt, wird ein Link erstellt. Wenn keine entsprechende Verwendung gefunden wird, wird keine Verknüpfung hergestellt.

![Verwendungsattribut](link-creation-modes.resources/link-creation-mode-usage.png "Verwendungsattribut"){zoomable="yes" align="center"}\
*Zum Vergrößern klicken*
