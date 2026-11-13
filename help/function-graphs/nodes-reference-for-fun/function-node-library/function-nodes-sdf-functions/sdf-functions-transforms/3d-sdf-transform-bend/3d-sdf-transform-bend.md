---
title: Biegung (ungenau)
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Transformieren > Biegung (ungenau)
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '172'
ht-degree: 1%
---

# Biegung (ungenau)

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Symbol &quot;Biegen (ungenau)&quot;](./3d-sdf-transform-bend.png "Biegen (ungenau)")

<b>In:</b> SDF-Funktion > Transformieren

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Beschreibung

Biegt eine SDF-Form um ihre lokale Y-Achse zwischen einem Start- und Endpunkt in einem Winkel.<br><br><i>Hinweis:</i>Da diese Transformationsfunktion nicht exakt ist, können beim Rendern Artefakte auftreten.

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
| <b>SDF</b> *Fließkommazahl* | Die Eingabe-SDF-Form. |
| <b>Winkel</b> *Fließkommazahl* | Der Winkel der Drehung am Ende der Biegung in Windungen. |
| <b>Start</b> *Fließkommazahl* | Die Weltposition auf der Z-Achse, wo die Beugung beginnt. Das gesamte darunter liegende Volumen ist nicht gebogen. |
| <b>Ende</b> *Fließkommazahl* | Die Weltposition auf der Z-Achse, an der die Biegung endet. Das gesamte oben genannte Volumen wird gleichmäßig um den angegebenen Winkel gedreht. |
| <b>P</b> *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
