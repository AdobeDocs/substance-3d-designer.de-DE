---
title: Fläche
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Ebene
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '156'
ht-degree: 3%
---

# Fläche

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Ebenensymbol](./3d-sdf-plane.png "Ebene")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für eine Ebene mit verstellbarer Ausrichtung, Lage und Größe.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Normal** *Fließkommazahl3* | Der Welt-Raum-Normale-Vektor der Ebene, der die Ausrichtung steuert.<br>Der Vektor ist normalisiert.<br><br><i>Standard: (0, 0, 1)</i> |
| **Größe** *Fließkommazahl2* | Die Größe der Ebene in X und Y.<br><br><i>Standard: (1, 1)</i> |
| **Thickness** *Fließkommazahl* | Die Thickness der Ebene, die in alle Richtungen angewendet wird.<br>Die Ebene wird gerundet, wenn die Thickness erhöht wird.<br><br><i>Standard: 0</i> |
| **Mittenposition** *Fließkommazahl3* | Die Position des Welt-Raums des Drehpunkts der Ebene.<br><br><i>Standard: (0, 0, 0)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
