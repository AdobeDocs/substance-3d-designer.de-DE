---
title: Sechskantprisma
description: Designer > Substance-Compositing-Grafen > Knotenreferenz für Substance-Compositing-Grafen > Knotenbibliothek > SDF-Funktion > Primitiv > Sechseckiges Prisma
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 2%
---

# Sechskantprisma

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol eines sechseckigen Prismas](./3d-sdf-hexagonal-prism.png "Prisma eines sechseckigen Prismas")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für ein 6-seitiges Prisma mit einstellbarem Height, Radiuseinstellung und Kantenabrundung.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Height** *Fließkommazahl* | Das Z-Up-Height des sechseckigen Prismas von seiner Basis.<br><br><i>Standard: 1</i> |
| **Radius** *Fließkommazahl* | Der Radius des sechseckigen Prismas.<br><br><i>Standard: 0,5</i> |
| **Rundung** *Fließkommazahl* | Der Radius der abgerundeten Bögen, die auf die Kanten des sechseckigen Prismas angewendet werden.<br><br><i>Hinweis:</i> harte Kanten können an den Schnittpunkten der abgerundeten Radien auftreten.<br><br><i>Standard: 0</i> |
| **Mittenposition** *Fließkommazahl3* | Die Position des Welt-Raums des Drehpunkts des sechseckigen Prismas.<br><br><i>Standard: (0, 0, 0)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
