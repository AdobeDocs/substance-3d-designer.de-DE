---
title: Pyramide
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Pyramide
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '131'
ht-degree: 4%
---

# Pyramide

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Pyramide-Symbol](./3d-sdf-pyramid.png "Pyramide")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für eine Pyramide mit verstellbarem Height, Basisgröße und Basislage.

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
| **Basisgröße** *Fließkommazahl2* | Die Größe der Pyramidenbasis in X und Y.<br><br><i>Standard: (1, 1)</i> |
| **Grundposition** *Fließkommazahl3* | Die Position des Welt-Raums der Pyramidenbasis.<br><br><i>Standard: (0, 0, 0)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
