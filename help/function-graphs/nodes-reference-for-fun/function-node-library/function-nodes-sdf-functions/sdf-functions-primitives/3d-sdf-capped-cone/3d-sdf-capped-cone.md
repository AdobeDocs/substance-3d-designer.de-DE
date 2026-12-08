---
title: Kegelkegel
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Capped cone
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '145'
ht-degree: 2%
---

# Kegelkegel

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol für begrenzten Kegel](./3d-sdf-capped-cone.png "Symbol für begrenzten Kegel")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für einen kappenförmigen Konus mit einstellbaren Grund- und Oberradien.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Radiusbasis** *Fließkommazahl* | Der Radius der Basis des Kegelstumpfs.<br><br><i>Standard: 0,5</i> |
| **Radius top** *Fließkommazahl* | Der Radius des oberen Endes des Kegels.<br><br><i>Standard: 0.2</i> |
| **Height** *Fließkommazahl* | Das Z-Up-Height des Kegelstumpfs von seiner Basis.<br><br><i>Standard: 1</i> |
| **Mittenposition** *Fließkommazahl3* | Die Position des Welt-Raums des Drehpunkts des Kappenkonus.<br><br><i>Standard: (0, 0, 0)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
