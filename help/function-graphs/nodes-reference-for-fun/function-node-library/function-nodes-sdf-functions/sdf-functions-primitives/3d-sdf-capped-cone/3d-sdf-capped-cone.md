---
title: Kegelkegel
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Capped cone
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '143'
ht-degree: 1%
---

# Kegelkegel

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Symbol für begrenzten Kegel](./3d-sdf-capped-cone.png "Symbol für begrenzten Kegel")

<b>In:</b> SDF-Funktion > Primitiv

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für einen kappenförmigen Konus mit einstellbaren Grund- und Oberradien.

</td>
</tr>
</table>

<a name='inputs'></a>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/nodes/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

|  |  |
| :--- | :--- |
| <b>Radius Basis</b> *Fließkommazahl* | Der Radius der Basis des Kegelstumpfs.<br><br><i>Standard: 0,5</i> |
| <b>Radius top</b> *Fließkommazahl* | Der Radius des oberen Endes des Kegels.<br><br><i>Standard: 0.2</i> |
| <b>Height</b> *Fließkommazahl* | Das Z-Up-Height des Kegelstumpfs von seiner Basis.<br><br><i>Standard: 1</i> |
| <b>Mittenposition</b> *Fließkommazahl3* | Die Position des Welt-Raums des Drehpunkts des Kappenkonus.<br><br><i>Standard: (0, 0, 0)</i> |
| <b>P</b> *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
