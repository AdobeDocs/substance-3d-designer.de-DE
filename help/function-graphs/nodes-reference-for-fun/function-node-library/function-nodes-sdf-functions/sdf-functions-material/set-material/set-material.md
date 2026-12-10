---
title: Material festlegen
description: Legen Sie die Grundfarbe, Rauheit und Metallität des Materials einer SDF-Szene fest.
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '113'
ht-degree: 7%
---

# Material festlegen

<table style="border: 0">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Material-Symbol festlegen](set-material.png "Material festlegen")

<b>In:</b> 3D-Funktion > Material

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Legen Sie die Grundfarbe, Rauheit und Metallität des Materials einer SDF-Szene fest.

Diese Werte können dann für alle verstreuten SDF-Formen in den Ausgaben des [Shape-Splatters v2](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) abgerufen werden.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
|----------------------------|----------------------------------|
| **SDF-Szene** *Fließkommazahl* | Die Eingabe-SDF-Szene. |
| **Grundfarbe** *Fließkommazahl3* | Der festzulegende Wert für die RGB-Grundfarbe. |
| **Metalität** *Fließkommazahl* | Der festzulegende Metalitätswert. |
| **Rauheit** *Fließkommazahl* | Der festzulegende Wert für die Rauheit. |
