---
title: Skalieren
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Transformieren > Skalieren
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '130'
ht-degree: 4%
---

# Skalierung

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Skalierungssymbol](./3d-sdf-transform-scale.png "Skalierung")

**In:** SDF-Funktion > Transformieren

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Einheitliche Skalierung einer SDF-Form.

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
| **Skalierung** *Fließkommazahl* | Der einheitliche Skalierungsfaktor.<br><br><i>Standard: 1</i> |
| **Pivot-Position** *Fließkommazahl3* | Die Position des Welt-Raums des lokalen Drehpunkts der SDF-Form, in der (0, 0, 0) den Drehpunkt in der Mitte der SDF-Form platziert. <br>Definiert den Ursprung der Skalierung.<br><br><i>Standard: (0, 0, 0)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
