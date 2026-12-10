---
title: Schnittfläche
description: Designer > Substance-Compositing-Grafen > Knotenreferenz für Substance-Compositing-Grafen > Knotenbibliothek > SDF-Funktion > Operator > Schnittfläche
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '106'
ht-degree: 3%
---

# Schnittfläche

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol für Schnittfläche](./3d-sdf-op-intersection-surface.png "Schnittfläche")

**In:** SDF-Funktion > Operator

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Gibt die Fläche des Bereichs einer SDF-Grundform zurück, der von einer anderen SDF-Form mit anpassbarer Thickness geschnitten wird.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Basis-SDF** *Fließkommazahl* | Die SDF-Form, auf der die resultierende Oberfläche basiert. |
| **Schnittmenge von SDF** *Fließkommazahl* | Die SDF-Form, die die Basis-SDF-Form schneidet. |
| **Thickness** *Fließkommazahl* | Die Thickness der resultierenden Fläche.<br><br><i>Standard: 0,02</i> |
