---
title: Stein
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Rock
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 2%
---

# Stein

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Rock-Symbol](./3d-sdf-rock.png "Rock")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für eine parametrische und randomisierbare Gesteinsform, die mit SDF-Funktionen gebaut wurde.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| <b>Max. facets</b> *Ganzzahl* | Die maximale Anzahl der Facetten des Felsens (bis zu 32).<br><br><i>Standard: 8</i> |
| **Smoothness** *Fließkommazahl* | Der Radius der abgerundeten Bögen, die auf die Felskanten angewendet werden.<br><br><i>Standard: 0</i> |
| **Zufälligkeit** *Fließkommazahl* | Jitter die Ausrichtung der Fläche und den Abstand zum Mittelpunkt.<br>Daher führen größere Werte zu einem kleineren Felsen.<br><br><i>Standard: 0</i> |
| **Seed** *Fließkommazahl* | Seed für den Parameter <b>Zufälligkeit</b>.<br><br><i>Standard: 0</i> |
| **Skalierung** *Fließkommazahl* | Globale Skalierung der Gesteinsform.<br>Angewendet nach <b>Zufälligkeit</b> und vor <b>Smoothness</b>.<br><br><i>Standard: 0,5</i> |
| **Mittenposition** *Fließkommazahl3* | Die Position des Welt-Raums des Drehpunkts des Felsens.<br><br><i>Standard: (0, 0, 0.5)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
