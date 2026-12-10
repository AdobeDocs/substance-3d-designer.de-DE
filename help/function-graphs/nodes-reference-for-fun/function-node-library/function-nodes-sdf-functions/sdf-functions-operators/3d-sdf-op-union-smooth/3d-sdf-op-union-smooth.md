---
title: Union reibungslos
description: Designer > Substance-Compositing-Grafen > Knotenreferenz für Substance-Compositing-Grafen > Knotenbibliothek > SDF-Funktion > Operator > Union Smooth
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '103'
ht-degree: 3%
---

# Union reibungslos

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Unions-glattes Symbol](./3d-sdf-op-union-smooth.png "Union glatt")

**In:** SDF-Funktion > Operator

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Gibt die hinzugefügten Volumina von zwei SDF-Formen zurück, mit einer anpassbaren Glättung der Kanten ihrer Schnittmenge.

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
| **Smoothness** *Fließkommazahl* | Der Ausgleichungsradius, beginnend mit den Schnittkanten.<br><br><i>Standard: 0</i><br><br><i>Hinweis:</i> harte Kanten können dort auftreten, wo sich die Glättungsradien überschneiden. |
