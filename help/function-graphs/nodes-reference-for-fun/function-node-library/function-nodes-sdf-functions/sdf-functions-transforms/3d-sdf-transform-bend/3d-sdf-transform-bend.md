---
title: Biegung (ungenau)
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Transformieren > Biegung (ungenau)
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '174'
ht-degree: 2%
---

# Biegung (ungenau)

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol &quot;Biegen (ungenau)&quot;](./3d-sdf-transform-bend.png "Biegen (ungenau)")

**In:** SDF-Funktion > Transformieren

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Biegt eine SDF-Form um ihre lokale Y-Achse zwischen einem Start- und Endpunkt in einem Winkel.<br><br><i>Hinweis:</i>Da diese Transformationsfunktion nicht exakt ist, können beim Rendern Artefakte auftreten.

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
| **Winkel** *Fließkommazahl* | Der Winkel der Drehung am Ende der Biegung in Windungen. |
| **Start** *Fließkommazahl* | Die Weltposition auf der Z-Achse, wo die Beugung beginnt. Das gesamte darunter liegende Volumen ist nicht gebogen. |
| **Ende** *Fließkommazahl* | Die Weltposition auf der Z-Achse, an der die Biegung endet. Das gesamte oben genannte Volumen wird gleichmäßig um den angegebenen Winkel gedreht. |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
