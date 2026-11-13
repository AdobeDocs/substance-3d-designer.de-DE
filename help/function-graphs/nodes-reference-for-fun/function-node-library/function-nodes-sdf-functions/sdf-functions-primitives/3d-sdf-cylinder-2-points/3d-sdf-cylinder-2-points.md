---
title: Zylinder 2 Punkte
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Zylinder 2 Punkte
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '133'
ht-degree: 1%
---

# Zylinder 2 Punkte

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Symbol für Zylinder 2 Punkte](./3d-sdf-cylinder-2-points.png "Zylinder 2 Punkte")

<b>In:</b> SDF-Funktion > Primitiv

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für einen Zylinder mit einstellbarem Radius, der durch die Lage seiner Start- und Endscheiben definiert ist.

</td>
</tr>
</table>

<a name='inputs'></a>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/nodes/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

|  |  |
| :--- | :--- |
| <b>Start</b> *Fließkommazahl3* | Die Position der Startdiskette des Zylinders.<br><br><i>Standard: (0, 0, 0)</i> |
| <b>Ende</b> *Fließkommazahl3* | Die Position der Endscheibe des Zylinders.<br><br><i>Standard: (0, 0, 1)</i> |
| <b>Radius</b> *Fließkommazahl* | Der Radius des Zylinders.<br><br><i>Standard: 0,25</i> |
| <b>P</b> *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
