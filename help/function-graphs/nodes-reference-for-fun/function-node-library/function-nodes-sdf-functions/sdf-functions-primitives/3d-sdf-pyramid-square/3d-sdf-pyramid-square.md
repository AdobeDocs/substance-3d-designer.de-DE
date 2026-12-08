---
title: Pyramide Square
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Pyramide Quadrat
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '140'
ht-degree: 2%
---

# Pyramide Square

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol für Pyramiden-Quadrat](./3d-sdf-pyramid-square.png "Symbol für Pyramiden-Quadrat")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für eine Pyramide mit quadratischer Grundfläche, mit verstellbarem Height und Grundposition.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Height** *Fließkommazahl* | Das Z-Up-Height des Scheitelpunkts der Pyramide von ihrer Basis.<br><br><i>Standard: 1</i> |
| **Basisgröße** *Fließkommazahl* | Die Länge der Basiskanten der Pyramide.<br>Alle Kanten sind gleich lang.<br><br><i>Standard: 1</i> |
| **Grundposition** *Fließkommazahl3* | Die Position des Welt-Raums der Pyramidenbasis.<br><br><i>Standard: (0, 0, 0)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
