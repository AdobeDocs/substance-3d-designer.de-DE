---
title: Drehung (ungenau)
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Transformieren > Twist (ungenau)
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '175'
ht-degree: 2%
---

# Drehung (ungenau)

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol für Drehung (ungenau)](./3d-sdf-transform-twist.png "Drehung (ungenau)")

**In:** SDF-Funktion > Transformieren

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Drehen Sie eine SDF-Form um ihre lokale Z-Achse zwischen einem Start- und einem Endpunkt in einem einstellbaren Winkel.<br><br><i>Hinweis:</i>Da diese Transformationsfunktion ungenau ist, können beim Rendern Artefakte auftreten.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **SDF** *Fließkommazahl* | Die Eingabe-SDF-Form. |
| **Winkel** *Fließkommazahl* | Der Winkel der Drehung am Ende der Drehung in Windungen. |
| **Start** *Fließkommazahl* | Die Weltposition auf der Z-Achse, an der die Drehung beginnt. Das gesamte darunter liegende Volumen ist nicht verdreht. |
| **Ende** *Fließkommazahl* | Die Weltposition auf der Z-Achse, wo die Verdrillung endet. Das gesamte oben genannte Volumen wird gleichmäßig um den angegebenen Winkel gedreht. |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
