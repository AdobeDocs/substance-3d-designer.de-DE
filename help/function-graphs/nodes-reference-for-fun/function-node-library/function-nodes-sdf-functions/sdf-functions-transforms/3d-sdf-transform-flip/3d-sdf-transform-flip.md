---
title: Spiegeln
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Transformieren > Spiegeln
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '121'
ht-degree: 4%
---

# Spiegeln

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol spiegeln](./3d-sdf-transform-flip.png "Spiegeln")

**In:** SDF-Funktion > Transformieren

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Wendet eine Spiegelung an, die der Eingabe-SDF-Form transformieren ist.<br>Führt im Wesentlichen eine Negativskalierung für die ausgewählten Achsen aus.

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
| **Spiegelachse** *Ganzzahl3* | Verwenden Sie eine Ganzzahl3, um den gewünschten Spiegelachse festzulegen.<br>Z. (1, 0, 0) spiegelt die X-Achse.<br><br><i>Standard: (1, 0, 0)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
