---
title: Muschel
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Operator > Shell
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '84'
ht-degree: 4%
---

# Muschel

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Shell-Symbol](./3d-sdf-op-shell.png "Shell")

<b>In:</b> SDF-Funktion > Operator

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Beschreibung

Lässt eine SDF-Form leer, mit anpassbarer Thickness für die resultierende Hüllkurve.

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
| <b>Thickness</b> *Fließkommazahl* | Die Thickness der Schale, sowohl nach innen als auch nach außen aufgetragen.<br>Die Shell wird abgerundet, wenn die Thickness erhöht wird.<br><br><i>Standard: 0,02</i> |
