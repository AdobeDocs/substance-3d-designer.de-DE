---
title: Schnittfläche
description: Designer > Substance-Compositing-Grafen > Knotenreferenz für Substance-Compositing-Grafen > Knotenbibliothek > SDF-Funktion > Operator > Schnittfläche
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '104'
ht-degree: 1%
---

# Schnittfläche

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Symbol für Schnittfläche](./3d-sdf-op-intersection-surface.png "Schnittfläche")

<b>In:</b> SDF-Funktion > Operator

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Beschreibung

Gibt die Fläche des Bereichs einer SDF-Grundform zurück, der von einer anderen SDF-Form mit anpassbarer Thickness geschnitten wird.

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
| <b>Basis-SDF</b> *Fließkommazahl* | Die SDF-Form, auf der die resultierende Oberfläche basiert. |
| <b>Schnittmenge mit SDF</b> bilden *Fließkommazahl* | Die SDF-Form, die die Basis-SDF-Form schneidet. |
| <b>Thickness</b> *Fließkommazahl* | Die Thickness der resultierenden Fläche.<br><br><i>Standard: 0,02</i> |
