---
title: Abrunden
description: Designer > Substance-Compositing-Grafen > Knotenreferenz für Substance-Compositing-Grafen > Knotenbibliothek > SDF-Funktion > Operator > Abrunden
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '87'
ht-degree: 4%
---

# Abrunden

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Rundungssymbol](./3d-sdf-op-rounding.png "Rundungssymbol")

**In:** SDF-Funktion > Operator

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Erweitert eine SDF-Form, bläst sie auf und glättet ihre harten Kanten.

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
| **Radius** *Fließkommazahl* | Der Radius der abgerundeten Bögen, die auf die Kanten der Form angewendet werden.<br><br><i>Hinweis:</i> harte Kanten können an den Schnittpunkten der abgerundeten Radien auftreten.<br><br><i>Standard: 0,05</i> |
