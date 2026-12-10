---
title: Kugel
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Kugel
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '105'
ht-degree: 5%
---

# Kugel

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Sphere-Symbol](./3d-sdf-sphere.png "Sphere")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für eine einfache Kugel.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Radius** *Fließkommazahl* | Der Radius der Kugel.<br><br><i>Standard: 0,5</i> |
| **Mittenposition** *Fließkommazahl3* | Die Position des Welt-Raums des Drehpunkts der Kugel.<br><br><i>Standard: (0, 0, 0)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
