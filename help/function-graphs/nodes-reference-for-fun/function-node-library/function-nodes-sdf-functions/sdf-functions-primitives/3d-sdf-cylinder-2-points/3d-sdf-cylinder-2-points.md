---
title: Zylinder 2 Punkte
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Zylinder 2 Punkte
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 2%
---

# Zylinder 2 Punkte

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol für Zylinder 2 Punkte](./3d-sdf-cylinder-2-points.png "Zylinder 2 Punkte")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für einen Zylinder mit einstellbarem Radius, der durch die Lage seiner Start- und Endscheiben definiert ist.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Start** *Fließkommazahl3* | Die Position der Startdiskette des Zylinders.<br><br><i>Standard: (0, 0, 0)</i> |
| **Ende** *Fließkommazahl3* | Die Position der Endscheibe des Zylinders.<br><br><i>Standard: (0, 0, 1)</i> |
| **Radius** *Fließkommazahl* | Der Radius des Zylinders.<br><br><i>Standard: 0,25</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
