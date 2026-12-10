---
title: Langzylinder
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Langsamer Zylinder
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '198'
ht-degree: 2%
---

# Langzylinder

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol für lang gestreckten Zylinder](./3d-sdf-elongated-cylinder.png "Langgestreckter Zylinder")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für einen länglichen Zylinder mit einstellbarer Länge, Radius und Rundung der Kanten.<br>Der längliche Zylinder ist das Ergebnis der Überbrückung zweier Zylinder.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Height** *Fließkommazahl* | Das Z-Up-Height der Anfangs- und Endzylinder von ihrer Basis.<br><br><i>Standard: 0,5</i> |
| **Radius** *Fließkommazahl* | Der Radius des Anfangs- und des Endzylinders.<br><br><i>Standard: 0,5</i> |
| **Rundung** *Fließkommazahl* | Der Radius der abgerundeten Bögen, die auf die Kanten des langgestreckten Zylinders angewendet werden.<br><br><i>Hinweis:</i> harte Kanten können an den Schnittpunkten der abgerundeten Radien auftreten.<br><br><i>Standard: 0</i> |
| **Mittenposition** *Fließkommazahl3* | Die Position des Welt-Raums des Drehpunkts des langgestreckten Zylinders.<br><br><i>Standard: (0, 0, 0)</i> |
| **Verlängerungsdistanz** *Fließkommazahl* | Die Strecke, auf der der Startzylinder verlängert wird.<br>D.h. der Abstand zwischen den Mittelpunkten des Anfangs- und des Endzylinders.<br><br><i>Standard: 0,5</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
