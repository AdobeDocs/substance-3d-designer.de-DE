---
title: Schnittmenge glätten
description: Designer > Substance-Compositing-Grafen > Knotenreferenz für Substance-Compositing-Grafen > Knotenbibliothek > SDF-Funktion > Operator > Schnittmenge glätten
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '114'
ht-degree: 1%
---

# Schnittmenge glätten

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Symbol für Schnittmenge glätten](./3d-sdf-op-intersection-smooth.png "Symbol für Schnittmenge glätten")

<b>In:</b> SDF-Funktion > Operator

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Beschreibung

Gibt das Volumen zurück, das zwei SDF-Formen gemeinsam ist. Dabei handelt es sich im Grunde um das Volumen, das an den Stellen erstellt wurde, an denen sich zwei Formen überlappen. Die Glättung der Kanten der Schnittpunkte kann angepasst werden.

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
| <b>SDF 1</b> *Fließkommazahl* | Die erste SDF-Form. |
| <b>SDF 2</b> *Fließkommazahl* | Die zweite SDF-Form. |
| <b>Smoothness</b> *Fließkommazahl* | Die Smoothness der Kanten am Schnittpunkt der beiden SDF-Formen.<br><br><i>Hinweis:</i> harte Kanten können dort auftreten, wo sich die Glättungsradien überschneiden.<br><br><i>Standard: 0</i> |
