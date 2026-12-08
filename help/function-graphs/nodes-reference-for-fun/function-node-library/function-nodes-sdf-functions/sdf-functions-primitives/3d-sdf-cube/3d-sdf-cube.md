---
title: Würfel
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Cube
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '173'
ht-degree: 3%
---

# Würfel

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Cube-Symbol](./3d-sdf-cube.png "Cube")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für einen Würfel, mit anpassbarer XYZ-Größe und Abrundung der Kanten.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Größe** *Fließkommazahl3* | Die Größe des Würfels auf X, Y und Z.<br><br><i>Standard: (1, 1, 1)</i> |
| **Rundung** *Fließkommazahl* | Der Radius der abgerundeten Bögen, die auf die Kanten des Würfels angewendet werden.<br><br><i>Hinweis:</i> harte Kanten können an den Schnittpunkten der abgerundeten Radien auftreten.<br><br><i>Standard: 0</i> |
| **Pivot-Position (lokal)** *Fließkommazahl3* | Die Position des lokalen Drehpunkts des Welt-Raums, in der (0, 0, 0) den Drehpunkt in der Mitte des Würfels platziert.<br><br><i>Standard: (0, 0, -0,5)</i> |
| **Mittenposition** *Fließkommazahl3* | Die Position des Welt-Raums des Drehpunkts des Würfels.<br><br><i>Standard: (0, 0, 0)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
