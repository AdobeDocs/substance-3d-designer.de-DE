---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/sampler-nodes.html"
breadcrumb-title: ""
description: Greifen Sie auf Samplerknoten in Substance 3D Designer-Funktions-Grafen zu, um Texturen zu testen und Farbwerte zu extrahieren.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Samplers
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Sampler
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '386'
ht-degree: 1%
---

# Sampler Nodes

Diese Knoten nehmen einen Wert in einem Eingabebild an den angegebenen 2D-Koordinaten auf:

**Sample Gray** ermittelt einen Wert für die Luminanz an der Eingabe **Position** in einem Graustufenbild und gibt diesen als **Fließkommazahl**-Wert aus.

**Sample Color** tastet einen RGBA-Wert an der Eingabe **Position** in einem Farbbild ab und gibt diesen als **Fließkommazahl4**-Wert aus, wobei die R-, G-, B- und A-Komponenten den X-, Y-, Z- bzw. W-Komponenten zugeordnet werden.

![Sampler-Knoten](sampler-nodes.resources/image2016-1-12-14-45-43.png "Sampler-Knoten"){width="80%" zoomable="yes" align="center"}

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

Koordinaten beginnen in der linken oberen Ecke einer Eingabe und liegen zwischen 0 und 1 horizontal und vertikal.

Positionen außerhalb dieses Bereichs werden gemäß dem ausgewählten **Adressierungsmodus** (siehe unten) behandelt.

</td>
<td width="30%" style="border: 0;" valign="top">

![Pixelkoordinaten](sampler-nodes.resources/samplercoords.png "Pixelkoordinaten")

</td>
</tr>
</table>

>[!NOTE]
>
> Die **Position**-Eingabe sollte ein Fließkommazahl2-Wert sein, bei dem die X- und Y-Koordinaten des Bildes den X- bzw. Y-Komponenten des Werts zugeordnet sind.

## Parameter

+++ Eingabebild

Ermöglicht die Auswahl der Knoteneingabe, die für das Sampling verwendet werden soll.

Die Liste passt sich dynamisch an die aktuell angeschlossenen Eingänge an. Das bedeutet, dass Einträge hinzugefügt werden, wenn Sie Knoteneingänge verbinden.

Die Nummerierung der Eingänge beginnt bei 0, sodass ein Bild, das mit dem ersten Eingang des Knotens verbunden ist, als *Eingabebild 0* aufgelistet wird.

+++

+++ Filtermodus

Hier können Sie festlegen, wie mit Interpolation umgegangen werden soll, wenn Pixel aus dem aufgenommenen Bild aufgrund von Auflösungsunterschieden nicht genau dem Ausgabebild zugeordnet werden.

**Nächste**\
Das Pixel wird dem Ziel &quot;*wie vorhanden*&quot; an der entsprechenden Koordinate zugeordnet. Wenn das Ziel eine niedrigere Auflösung hat, kann das Pixel vollständig ignoriert werden. wenn das Ziel eine höhere Auflösung hat; es wird allen Pixeln zugeordnet, die seine Spanne abdecken. Die Ausgabe ist *schärfer* und sieht leicht *verzerrt* aus.

**Bilineare Filterungen**\
Eine Filterung wird auf das Quellbild angewendet, sodass seine Pixel der Zielauflösung auf eine Weise zugeordnet werden, dass *die Übergänge zwischen den Pixeln glättet*. Die Ausgabe ist *glatter* und sieht leicht *unscharf* aus.

+++

+++ Adressierungsart

Steuert, wie Positionswerte außerhalb des `[0;1]`-Bereichs behandelt werden.

**Wiederholen**\
Schleifen über den `[0;1]`-Bereich, wenn der Wert steigt.\
Beispiel: 3.4 ist 0.4, -1.7 ist 0.3.

**An Edge Beschränkt**\
Beschränkt Werte außerhalb des Bereichs &quot;`[0;1]`&quot; bis zum nächsten Grenzwert.\
Beispiel: .3.4 ist 1, -1.7 ist 0.

+++
