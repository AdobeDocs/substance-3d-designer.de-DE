---
title: Skalieren
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Transformieren > Skalieren
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '128'
ht-degree: 3%
---

# Skalierung

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Skalierungssymbol](./3d-sdf-transform-scale.png "Skalierung")

<b>In:</b> SDF-Funktion > Transformieren

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Beschreibung

Einheitliche Skalierung einer SDF-Form.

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
| <b>Skalierung</b> *Fließkommazahl* | Der einheitliche Skalierungsfaktor.<br><br><i>Standard: 1</i> |
| <b>Pivot-Position</b> *Fließkommazahl3* | Die Position des Welt-Raums des lokalen Drehpunkts der SDF-Form, in der (0, 0, 0) den Drehpunkt in der Mitte der SDF-Form platziert. <br>Definiert den Ursprung der Skalierung.<br><br><i>Standard: (0, 0, 0)</i> |
| <b>P</b> *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
