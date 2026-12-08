---
title: Unionsfase
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Operator > Verbund-Fase
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '103'
ht-degree: 3%
---

# Unionsfase

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol für Unions-Fase](./3d-sdf-op-union-chamfer.png "Unions-Fase")

**In:** SDF-Funktion > Operator

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Gibt die hinzugefügten Volumina zweier SDF-Formen zurück, mit einem zusätzlichen Volumen mit anpassbarem Radius entlang der Kanten ihrer Schnittmenge.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| <b>SDF 1</b> *Fließkommazahl* | Die erste SDF-Form. |
| <b>SDF 2</b> *Fließkommazahl* | Die zweite SDF-Form. |
| **Radius** *Fließkommazahl* | Der Radius des Volumens, das an den Rändern des Schnittpunkts der Formen hinzugefügt wurde.<br><br><i>Standard: 0</i> |
