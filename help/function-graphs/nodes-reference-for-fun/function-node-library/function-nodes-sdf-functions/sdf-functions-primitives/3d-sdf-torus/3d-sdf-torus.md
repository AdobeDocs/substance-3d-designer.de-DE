---
title: Torus
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Torus
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '160'
ht-degree: 3%
---

# Torus

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Torussymbol](./3d-sdf-torus.png "Torus")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für einen Torus, eine Form, die durch Ziehen eines kleineren Kreises entlang eines größeren Kreises gebildet wird.<i>Beide Kreise haben einen einstellbaren Radius.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Radius major** *Fließkommazahl* | Der Radius des Kreises, entlang dem die kleinere Festplatte zur Bildung der Oberfläche des Torus geschwungen wird.<br><br><i>Standard: 0,5</i> |
| **Minus-Radius** *Fließkommazahl* | Der Radius des Kreises, der entlang des Hauptkreises gefegt wird, um die Oberfläche des Torus zu bilden.<br><br><i>Standard: 0.2</i> |
| **Mittenposition** *Fließkommazahl3* | Die Position des Welt-Raums des Drehpunkts des Torus.<br><br><i>Standard: (0, 0, 0)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
