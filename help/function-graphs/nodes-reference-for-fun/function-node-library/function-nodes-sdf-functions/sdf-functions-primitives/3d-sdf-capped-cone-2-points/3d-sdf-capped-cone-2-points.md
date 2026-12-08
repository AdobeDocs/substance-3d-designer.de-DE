---
title: Kegel mit Kappe 2 Punkte
description: Designer > Substance-Compositing-Graf > Knotenreferenz für Substance-Compositing-Graf > Knotenbibliothek > SDF-Funktion > Primitiv > Capped-Kegel 2 Punkte
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '160'
ht-degree: 2%
---

# Kegel mit Kappe 2 Punkte

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Symbol für begrenzten Kegel 2 Punkte](./3d-sdf-capped-cone-2-points.png "Symbol für begrenzten Kegel 2 Punkte")

**In:** SDF-Funktion > Primitiv

</td>
<td width="70%" style="border: 0;" valign="top">

## Beschreibung

Eine SDF-Funktion für einen kappenförmigen Kegel, der durch die Lage von Boden und Oberseite definiert ist.<br>Die Basis und die Oberseite haben einstellbare Radien.

</td>
</tr>
</table>

>[!INFO]
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## Eingaben

| Name | Beschreibung |
| :--- | :--- |
| **Positionsbasis** *Fließkommazahl3* | Die Position der Basis des Kappenkonus.<br><br><i>Standard: (0, 0, 0)</i> |
| **Oberkante positionieren** *Fließkommazahl3* | Die Position der Oberseite des Kappenkonus.<br><br><i>Standard: (0, 0, 1)</i> |
| **Radiusbasis** *Fließkommazahl* | Der Radius der Basis des Kegelstumpfs.<br><br><i>Standard: 0,5</i> |
| **Radius top** *Fließkommazahl* | Der Radius des oberen Endes des Kegels.<br><br><i>Standard: 0.2</i> |
| **P** *Fließkommazahl3* | Die transformieren Position des Welt-Raums. Verwenden Sie diese Eingabe, um zusätzliche Transformationen mit den Knoten <b>Offset P</b> und <b>Rotate P</b> anzuwenden.<br><br><i>Standard: Die Position des nicht transformierten Welt-Raums.</i> |
