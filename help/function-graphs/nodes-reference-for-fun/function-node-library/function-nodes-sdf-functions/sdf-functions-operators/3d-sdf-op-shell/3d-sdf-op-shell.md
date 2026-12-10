---
title: Muschel
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Operator > Shell
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 6%
---

# Muschel

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Shell-Symbol](./3d-sdf-op-shell.png "Shell")

**In:** SDF-Funktion > Operator

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Lässt eine SDF-Form leer, mit anpassbarer Thickness für die resultierende Hüllkurve.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :-- | :-- |
| **SDF** *Fließkommazahl* | Die Eingabe-SDF-Form. |
| **Thickness** *Fließkommazahl* | Die Thickness der Schale, sowohl nach innen als auch nach außen aufgetragen.<br>Die Shell wird abgerundet, wenn die Thickness erhöht wird.<br><br><i>Standard: 0,02</i> |
