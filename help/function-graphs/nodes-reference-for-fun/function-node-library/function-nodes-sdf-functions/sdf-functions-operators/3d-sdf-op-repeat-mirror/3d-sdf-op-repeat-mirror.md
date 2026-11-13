---
title: Spiegelbereich wiederholen
description: Designer > Substance-Compositing-Grafen > Knotenreferenz für Substance-Compositing-Grafen > Knotenbibliothek > SDF-Funktion > Operator > Spiegelungsbereich wiederholen
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '246'
ht-degree: 0%
---

# Spiegelbereich wiederholen

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Symbol für Spiegelbereich wiederholen](./3d-sdf-op-repeat-mirror.png "Spiegelbereich wiederholen")

<b>In:</b> SDF-Funktion > Operator

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Beschreibung

Spiegelt und dupliziert eine SDF-Form beliebig oft in einem gleichmäßigen Abstand in den positiven oder negativen Achsen X, Y und Z.<br>Jedes Mal, wenn dieser Operator eine Form wiederholt, spiegelt er sie auch. Dies führt visuell zu einem Wechsel zwischen der ursprünglichen Ausrichtung der Form und einer gespiegelten Kopie.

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
| <b>Betrag +</b> *Ganzzahl3* | Die Anzahl der Duplikate entlang der positiven X-, Y-, Z-Achsen.<br><br><i>Standard: (2, 0, 0)</i> |
| <b>Betrag -</b> *Ganzzahl3* | Die Anzahl der Duplikate entlang der negativen X-, Y-, Z-Achsen.<br><br><i>Standard: (2, 0, 0)</i> |
| <b>Abstand</b> *Fließkommazahl3* | Der Welt-Raum zwischen den einzelnen Duplikaten.<br><br>Der Abstand wird durch einen kubischen Helfer dargestellt, der den Abstand zwischen den Duplikaten in X-, Y- und Z-Richtung darstellt. Der Abstand beginnt an der <b>Ursprungsposition</b> und wird symmetrisch von dieser ausgehend erhöht.<br><br><i>Standard: (2, 2, 2)</i> |
| <b>Ursprungsposition</b> *Fließkommazahl3* | Definiert die Mitte der SDF-Form, die dupliziert wird.<br><br>Die Ursprungsposition wird durch die Mittelposition des kubischen Helfers angezeigt.<br><br><i>Standard: (0, 0, 0)</i> |
| <b>P</b> *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
