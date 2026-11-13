---
title: Drehen
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Transformieren > Drehen
source-git-commit: 3f5ca55e459e04f5b81755565c6f674dbc3c845c
workflow-type: tm+mt
source-wordcount: '287'
ht-degree: 1%
---

# Drehen

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Symbol drehen](./3d-sdf-transform-rotate.png "Drehen")

<b>In:</b> SDF-Funktion > Transformieren

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Beschreibung

Drehen Sie eine SDF-Form nacheinander um eine oder mehrere Achsen von einem anpassbaren Drehpunkt aus.<br>Verwenden Sie den <b>Transformieren-Pivot</b>-Helfer des <b>3D-Viewers</b>, um die ausgeführte Drehung anzuzeigen.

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
| <b>Winkel</b> *Fließkommazahl* | Der Winkel, in dem die SDF-Form gedreht wird.<br><br>Der Winkel wird durch einen Kreis im <b>Transformieren-Pivot</b>-Helfer des <b>3D-Viewers</b> angezeigt. Richten Sie die Kamera so aus, dass der Pfeil <b>Achse</b> als Mittelpunkt dieses Kreises angezeigt wird, um den Drehwinkel deutlich als Bruchteil einer Drehung zu sehen.<br><br><i>Standard: 0</i> |
| <b>Achse</b> *Fließkommazahl3* | Der normalisierte Vektor, der die Achse definiert, um die die SDF-Form gedreht wird.<br>Z. (0, 1, 0) dreht die SDF-Form um die Y-Achse des lokalen Drehpunkts.<br><br>Die Achse wird durch einen Pfeil im Helfer <b>Transformieren Pivot</b> des <b>3D-Viewers</b> dargestellt. Die Farbe des Pfeils wird den XYZ-Komponenten dieses Vektors zugeordnet.<br><br><i>Standard: (0, 1, 0)</i> |
| <b>Pivot-Position</b> *Fließkommazahl3* | Die Position des Welt-Raums des lokalen Drehpunkts der SDF-Form, in der (0, 0, 0) den Drehpunkt in der Mitte der SDF-Form platziert. Definiert den Ursprung der Drehung.<br><br>Der Pivot wird durch den Pfeilanfang im Helfer <b>Pivot</b> des <b>3D-Viewers </b> Transformieren. |
| <b>P</b> *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
