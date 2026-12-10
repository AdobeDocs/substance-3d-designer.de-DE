---
title: Kapsel
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Kapsel
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 3%
---

# Kapsel

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Kapsel-Symbol](./3d-sdf-capsule.png "Kapsel")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für eine Kapsel mit einstellbarer Länge und einstellbarem Radius.<br>Die Kapsel ist das Ergebnis der Überbrückung zweier Sphären.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Start** *Fließkommazahl3* | Die Position der Startkugel.<br><br><i>Standard: (0, 0, 0)</i> |
| **Ende** *Fließkommazahl3* | Die Position der Endkugel.<br><br><i>Standard: (0, 0, 1)</i> |
| **Radius** *Fließkommazahl* | Der Radius der Anfangs- und Endkugeln.<br><br><i>Standard: 0,25</i> |
| <b>Start/Ende an Tipp</b> *Boolesche Wert* | Steuert, ob die Positionen <b>Anfang</b> und <b>Ende</b> an den Enden der Kugeln liegen sollen.<br>Das heißt, steuert, ob das Height der Kapsel den Radius der Kugeln enthalten soll.<br><br><i>Standard: False</i> |
| **Mittenposition** *Fließkommazahl3* | Die Position des Welt-Raums des Drehpunkts der Kapsel.<br><br><i>Standard: (0, 0, 0)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
