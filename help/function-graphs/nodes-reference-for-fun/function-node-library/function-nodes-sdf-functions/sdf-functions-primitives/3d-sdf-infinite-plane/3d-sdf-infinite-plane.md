---
title: Unendliche Ebene
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Unendliche Ebene
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '138'
ht-degree: 2%
---

# Unendliche Ebene

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol für unendliche Ebene](./3d-sdf-infinite-plane.png "Symbol für unendliche Ebene")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für eine unendliche Ebene mit verstellbarer Ausrichtung und Lage.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Normal** *Fließkommazahl3* | Der Welt-Raum-Normale-Vektor der unendlichen Ebene, der seine Ausrichtung steuert.<br>Der Vektor ist normalisiert.<br><br><i>Standard: (0, 0, 1)</i> |
| **Mittenposition** *Fließkommazahl* | Die Position des Welt-Raums des Drehpunkts der Ebene als Abstand vom Weltursprung entlang der Normalen der Ebene.<br><br><i>Standard: 0</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
