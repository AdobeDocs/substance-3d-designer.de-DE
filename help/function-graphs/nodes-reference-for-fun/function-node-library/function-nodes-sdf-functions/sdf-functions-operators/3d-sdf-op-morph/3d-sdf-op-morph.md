---
title: Morph
description: Designer > Substance-Compositing-Grafen > Knotenreferenz für Substance-Compositing-Grafen > Knotenbibliothek > SDF-Funktion > Operator > Morph
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '104'
ht-degree: 3%
---

# Morph

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Morph-Symbol](./3d-sdf-op-morph.png "Morph")

**In:** SDF-Funktion > Operator

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Gibt die lineare Interpolation zwischen einer Basis-SDF-Form und einer Ziel-SDF-Form entsprechend einem anpassbaren Mischfaktor zurück.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Basis-SDF** *Fließkommazahl* | Die Basis-SDF-Form. |
| **Ziel-SDF** *Fließkommazahl* | Die SDF-Zielform. |
| **Mischfaktor** *Fließkommazahl* | Der Mischfaktor, der zum Morph der Eingangsformen verwendet wird, wobei 0 die Grundform und 1 die Zielform ist. |
