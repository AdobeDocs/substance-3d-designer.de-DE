---
title: Material festlegen
description: Legen Sie die Grundfarbe, Rauheit und Metallität des Materials einer SDF-Szene fest.
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '111'
ht-degree: 5%
---

# Material festlegen

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Material-Symbol festlegen](set-material.png "Material festlegen")

<b>In:</b> 3D-Funktion > Material

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Beschreibung

Legen Sie die Grundfarbe, Rauheit und Metallität des Materials einer SDF-Szene fest.

Diese Werte können dann für alle verstreuten SDF-Formen in den Ausgaben des [Shape-Splatters v2](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) abgerufen werden.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/nodes/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

|                            |                                  |
|----------------------------|----------------------------------|
| <b>SDF-Szene</b> *Fließkommazahl* | Die Eingabe-SDF-Szene. |
| <b>Grundfarbe</b> *Fließkommazahl3* | Der festzulegende Wert für die RGB-Grundfarbe. |
| <b>Metalität</b> *Fließkommazahl* | Der festzulegende Metalitätswert. |
| <b>Rauheit</b> *Fließkommazahl* | Der festzulegende Wert für die Rauheit. |
