---
title: Schnittmenge glätten
description: Designer > Substance-Compositing-Grafen > Knotenreferenz für Substance-Compositing-Grafen > Knotenbibliothek > SDF-Funktion > Operator > Schnittmenge glätten
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '116'
ht-degree: 3%
---

# Schnittmenge glätten

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol für Schnittmenge glätten](./3d-sdf-op-intersection-smooth.png "Symbol für Schnittmenge glätten")

**In:** SDF-Funktion > Operator

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Gibt das Volumen zurück, das zwei SDF-Formen gemeinsam ist. Dabei handelt es sich im Grunde um das Volumen, das an den Stellen erstellt wurde, an denen sich zwei Formen überlappen. Die Glättung der Kanten der Schnittpunkte kann angepasst werden.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **SDF 1** *Fließkommazahl* | Die erste SDF-Form. |
| **SDF 2** *Fließkommazahl* | Die zweite SDF-Form. |
| **Smoothness** *Fließkommazahl* | Die Smoothness der Kanten am Schnittpunkt der beiden SDF-Formen.<br><br><i>Hinweis:</i> harte Kanten können dort auftreten, wo sich die Glättungsradien überschneiden.<br><br><i>Standard: 0</i> |
