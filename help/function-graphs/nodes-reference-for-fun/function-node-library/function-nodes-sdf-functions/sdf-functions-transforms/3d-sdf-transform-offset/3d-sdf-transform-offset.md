---
title: Verschiebung
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Transformieren > Offset
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 5%
---

# Verschiebung

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Offset-Symbol](./3d-sdf-transform-offset.png "Offset")

**In:** SDF-Funktion > Transformieren

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Versatz einer SDF-Form entlang eines Vektors.

</td>
</tr>
</table>

| Name | Beschreibung |
| :--- | :--- |
| **SDF** *Fließkommazahl* | Die Eingabe-SDF-Form. |
| **Offset** *Fließkommazahl3* | Der Abstand der SDF-Form wird in X-, Y-, Z-Richtungen versetzt.<br><br><i>Standard: (0, 0, 0)</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
