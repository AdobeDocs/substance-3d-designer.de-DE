---
title: länglich
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Transformieren > Elongate
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '134'
ht-degree: 2%
---

# länglich

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Langgestrecktes Symbol](./3d-sdf-transform-elongate.png "Langgestreckt")

**In:** SDF-Funktion > Transformieren

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Längen Sie eine SDF-Form von einer einstellbaren Position aus.<br>Hiermit wird das Volumen einer SDF-Form ausgehend von einem anpassbaren Slice linear erweitert.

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
| **Verlängerung** *Fließkommazahl3* | Die Dehnungslänge auf der X-, Y-, Z-Achse. |
| **Mittenposition** *Fließkommazahl3* | Die Position des Welt-Raums, von der aus die Form verlängert wird.<br>D.h. die Position der Scheibe wird verlängert. |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
