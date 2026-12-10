---
title: Kegel
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Kegel
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '125'
ht-degree: 4%
---

# Kegel

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Kegel-Symbol](./3d-sdf-cone.png "Kegel")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für einen Konus mit einstellbarem Height, Radius und Lage.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Radius** *Fließkommazahl* | Der Radius der Kegelbasis.<br><br><i>Standard: 0,5</i> |
| **Height** *Fließkommazahl* | Das Z-Up-Height des Scheitelpunkts des Kegels von seiner Basis.<br><br><i>Standard: 1</i> |
| **Mittenposition** *Fließkommazahl3* | Die Position des Welt-Raums des Drehpunkts des Kegels.<br><br><i>Standard: (0, 0, 0)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
