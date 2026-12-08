---
title: 'Subtraktionsglättung '
description: 'Designer > Substance-Compositing-Grafen > Knotenreferenz für Substance-Compositing-Grafen > Knotenbibliothek > SDF-Funktion > Operator > Subtraktionsablauf '
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '118'
ht-degree: 3%
---

# Subtraktionsglättung

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol für glatte Subtraktion](./3d-sdf-op-subtraction-smooth.png "Symbol für glatte Subtraktion ")

**In:** SDF-Funktion > Operator

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Subtrahiert das Volumen der SDF 1 -Form von der SDF 2 -Form, wobei eine anpassbare Glättung an der Schnittstelle der beiden angewendet wird.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| <b>SDF 1</b> *Fließkommazahl* | Die SDF-Form, von der subtrahiert wird. |
| <b>SDF 2</b> *Fließkommazahl* | Die SDF-Form wird von der SDF 1-Form subtrahiert. |
| **Smoothness** *Fließkommazahl* | Die Glättung, die am Schnittpunkt der beiden Formen angewendet wird.<br><br><i>Hinweis:</i> harte Kanten können an den Schnittpunkten der Glättungsradien auftreten. |
