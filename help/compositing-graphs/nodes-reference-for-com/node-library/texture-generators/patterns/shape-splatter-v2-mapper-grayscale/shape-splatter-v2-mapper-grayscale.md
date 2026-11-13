---
title: Shape Splater v2 Mapper Graustufen
description: Designer > Substance-Compositing-Grafen > Knotenreferenz für Substance-Compositing-Grafen > Knotenbibliothek > Generator > Muster > Shape-Splater v2 mapper grayscale
source-git-commit: c3acf6cdb931126827d2a35dec1135800788ed81
workflow-type: tm+mt
source-wordcount: '1766'
ht-degree: 0%
---

# Shape Splater v2 Mapper Graustufen

<table>
<tr style="border: 0;">
<td width="33.33%" style="border: 0;" valign="top">

![Graustufen-Symbol für Shape-Splatter v2-Zuordnungs-Graustufen](./shape-splatter-v2-mapper-grayscale.resources/shape-splatter-v2-mapper-grayscale.png "Graustufen-Symbol für Shape-Splatter v2-Zuordnungs-Graustufen")

<b>In:</b> Generator > Pattern

</td>
<td width="100.00%" style="border: 0;" valign="top">

## Beschreibung

Ordnet Graustufenbild mit Formen zu, die mithilfe des Knotens [Shape splatter v2](../shape-splatter-v2/shape-splatter-v2.md) generiert und gestreut wurden, und verwendet dabei die vom Knoten bereitgestellten zusätzlichen Daten.<br><br>Bilder werden als separate Mustereingaben bereitgestellt oder in einen Rasteratlas verpackt und können mithilfe von UV-Mapping, triplanare Projektion oder benutzerdefinierter Mapping auf die Formen angewendet werden.<br><br>Formen können getönt werden und ihre Luminanz kann gleichmäßig oder zufällig pro Form angepasst werden.

Siehe auch [Zuordnungsfarbe für Shape-Splatter v2](../shape-splatter-v2-mapper-color/shape-splatter-v2-mapper-color.md).

</td>
</tr>
</table>

>[!INFO]
>
> Dieser Knoten erfordert Eingabedaten, die vom Knoten [Shape splatter v2](../shape-splatter-v2/shape-splatter-v2.md) generiert werden.
> 
> Weitere Knoten in der Shape-Splatter-V2-Familie:
> * [Form platzieren v2 auf Maske &#x200B;](../shape-splatter-v2-to-mask/shape-splatter-v2-to-mask.md)
>
> Mithilfe der [Rasteratlas-Graustufen](../grid-atlas-grayscale/grid-atlas-grayscale.md) können Sie Bilder in einen Atlas mit benutzerdefinierter Größe packen, bis zu 16 Muster in 4*4 Zellen.

>[!TIP]
> 
> Das [**-Material &quot;Rusty bolts&quot;**, Beispiel &#x200B;](../../../../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/working-with-sdf-functions.md#material-sample), ist verfügbar, um mit Shape-Splatter v2-Knoten zu beginnen.
> 
> Weitere Informationen zu Konzepten und Workflows mit SDF-Funktionen finden Sie auf der entsprechenden Seite: [Arbeiten mit SDF-Funktionen](../../../../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/working-with-sdf-functions.md)

<a name="inputs"></a>

## Eingaben

|                                     |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|:------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <b>Rasteratlas-Eingabe</b> *Graustufen* | Ein Graustufenbild von Mustern, die in einem Raster-Layout verpackt sind.<br><br>Die Größe des Rasters sollte der Größe des Knotens [Shape splatter v2](../shape-splatter-v2/shape-splatter-v2.md) entsprechen.<br><br>Verwenden Sie den Knoten [Rasteratlas grayscale](../grid-atlas-grayscale/grid-atlas-grayscale.md), um separate Muster in einen Rasteratlas zu packen. |
| <b>Mustereingabe 1</b> *Graustufen* | Das Graustufenbild für das #1, das den Formen zugeordnet ist.<br><br><i>Tipp:</i> Verwenden Sie eine Auflösung, die der Maximalgröße des Musters beim Streuen nahe kommt. |
| <b>Mustereingabe 2</b> *Graustufen* | Das Graustufenbild für das #2, das den Formen zugeordnet ist.<br><br><i>Tipp:</i> Verwenden Sie eine Auflösung, die der Maximalgröße des Musters beim Streuen nahe kommt. |
| <b>Mustereingabe 3</b> *Graustufen* | Das Graustufenbild für das #3, das den Formen zugeordnet ist.<br><br><i>Tipp:</i> Verwenden Sie eine Auflösung, die der Maximalgröße des Musters beim Streuen nahe kommt. |
| <b>Mustereingabe 4</b> *Graustufen* | Das Graustufenbild für das #4, das den Formen zugeordnet ist.<br><br><i>Tipp:</i> Verwenden Sie eine Auflösung, die der Maximalgröße des Musters beim Streuen nahe kommt. |
| <b>Mustereingabe 5</b> *Graustufen* | Das Graustufenbild für das #5, das den Formen zugeordnet ist.<br><br><i>Tipp:</i> Verwenden Sie eine Auflösung, die der Maximalgröße des Musters beim Streuen nahe kommt. |
| <b>Mustereingabe 6</b> *Graustufen* | Das Graustufenbild für das #6, das den Formen zugeordnet ist.<br><br><i>Tipp:</i> Verwenden Sie eine Auflösung, die der Maximalgröße des Musters beim Streuen nahe kommt. |
| <b>Mustereingabe 7</b> *Graustufen* | Das Graustufenbild für das #7, das den Formen zugeordnet ist.<br><br><i>Tipp:</i> Verwenden Sie eine Auflösung, die der Maximalgröße des Musters beim Streuen nahe kommt. |
| <b>Mustereingabe 8</b> *Graustufen* | Das Graustufenbild für das #8, das den Formen zugeordnet ist.<br><br><i>Tipp:</i> Verwenden Sie eine Auflösung, die der Maximalgröße des Musters beim Streuen nahe kommt. |
| <b>Hintergrundeingabe</b> *Graustufen* | Das als Hintergrund für die zugeordneten Formen verwendete Graustufenbild. |
| <b>Farbeingabe</b> *Graustufen* | Das Graustufenbild, mit dem die zugeordneten Formen gemäß ihrer Pivot-Position getönt werden.<br><br>Verwenden Sie den Parameter <b>Deckkraft für Farbeingabe</b>, um die Intensität des Beitrags dieser Farben zur Formenfarbe anzupassen. |
| <b>Normal</b> *Farbe* | Die für die verstreuten Formen berechneten Normalen, maskiert gemäß der Überblendung mit dem Hintergrund-Height.<br><br> Wenn der <b>Shape-Typ</b> &#39;Rasteratlas&#39; ist, werden die für die <b>Rasteratlas-Normal</b>-Eingabe bereitgestellten Normalen direkt verwendet. |
| <b>Splatter UVW</b> *Farbe* | <b>R</b> - U-Komponente der UVs der Formen.<br><b>G</b> - V-Komponente der UVs der Formen.<br><b>B</b> - Height der Formen. (W)<br><b>A</b> - Packed data:<br> - <i>Ganzzahl part:</i> Die eindeutige Identifizierung der Formen. (ID)<br> - <i>Bruchteil:</i> hängt vom <b>Formtyp ab</b>: Material-ID, wenn SDF/primitive, Muster-ID*, wenn Mustereingabe/Rasteratlas.<br><br><b>*:</b> Die Muster-ID ist der Index der Form in der Liste/im Atlas. |
| <b>Splatter-Daten 1</b> *Farbe* | <b>R</b> - X-Komponente der Position auf der Formoberfläche, im Objektraum.<br><b>G</b> - Y-Komponente der Position auf der Formoberfläche, im Objektraum.<br><b>B</b> - Z-Komponente der Position auf der Formoberfläche, im Objektraum.<br><b>A</b> - Packed data:<br> - <i>Ganzzahl part:</i> U-Komponente der UV-Koordinaten für die Formdaten in den Datenausgaben 2/3.<br> - <i>Bruchteil:</i> V-UV-Komponente der Koordinaten für die Formdaten in den Datenausgaben 2/3.<br> - <i>Signieren:</i> Binärmaske zum Mischen der Formen mit dem Hintergrund-Height. |
| <b>Splatter-Daten 2</b> *Farbe* | <b>R</b> - X-Komponente der 3D-Drehung der Formen.<br><b>G</b> - Y-Komponente der 3D-Drehung der Formen.<br><b>B</b> - Z-Komponente der 3D-Drehung der Formen.<br><b>A</b> - Drehung der Formen um ihre Normale.<br><br>Alle Drehungen sind in der Anzahl der Umdrehungen definiert. |
| <b>Splatter-Daten 3</b> *Farbe* | <b>R</b> - X-Komponente der Formenposition.<br><b>G</b> - Y-Komponente der Formenposition.<br><b>B</b> - Der Versatz der Formen entlang ihrer Normalen.<br><b>A</b> - Packed data:<br> - <i>Ganzzahl part:</i> Die Formenkennung.<br> - <i>Bruchteil:</i>Der Index des Formenmusters im Quellatlas. (Bei Verwendung eines Rasteratlas-Mustertyps) |
| <b>Splatter-Daten 4</b> *Farbe* | <i>Pixel 1</i><br><b>R</b> - X-Größe der Datenausgabebilder 2/3.<br><b>G</b> - Y-Größe der Datenausgabebilder 2/3.<br><b>B</b> - X-Größe des Datenausgabebildes 4.<br><b>A</b> - Y-Größe des Datenausgabebildes 4.<br><br><i>Pixel 2</i><br><b>R</b> - Der Formtyp. (E.g. Würfel, Zylinder, ...)<br><b>G</b> - Packedaten:<br> - <i>Absolute Wert:</i> Die Mustereingabenummer.<br> - <i>Signieren:</i> Normales Format der Ausgabe-Normalen-Map. (positiv: DirectX / Negativ: OpenGL)<br><b>B</b> - X-Größe des Rasteratlas. (d. h. die Anzahl der Spalten)<br><b>A</b> - Y-Größe des Rasteratlas. (d. h. die Anzahl der Zeilen) |

<a name="outputs"></a>

## Ausgaben

|               |                     |
|:--------------|:--------------------|
| <b>Ausgabe</b> | Die farbigen Formen. |

<a name="parameters"></a>

## Parameter

|                                            |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|:-------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <b>Projektion-Modus</b> *Ganzzahl* | Verfahren zum Projizieren der Eingabebilder auf die Formen:<br><br>- <b>Von Splitter-UVs:</b> Verwenden Sie die UVs, die vom [Shape Splatter v2](../shape-splatter-v2/shape-splatter-v2.md)-Knoten bereitgestellt werden.<br>- <b>Triplanar:</b> Verwenden Sie triplanare Projektion, um die Bilder auf den lokalen XYZ-Achsen der Formen zuzuordnen.<br>- <b>Benutzerdefinierte Funktion:</b> Erstellen Sie einen Funktions-Graf, um die Zuordnung der Bilder zu den Formen zu definieren. |
| <b>Benutzerdefinierte Funktion</b> *Fließkommazahl* | Gibt die Pro-Pixel-Luminanz der Formen als Fließkommazahl an.<br><br>Die folgenden Variablen sind verfügbar:<br>- <code>shape.position.os</code> (Fließkommazahl3) Die Position der Formoberfläche im Objektraum.<br>- <code>shape.position.ws</code> (Fließkommazahl3) Die Position der Formoberfläche in Welt-Raum*.<br>- <code>shape.normal.os</code> (Fließkommazahl3) Die Normalen der Formoberfläche im Objektraum.<br> - <code>shape.normal.ws</code> (Fließkommazahl3) Die Normalen der Formoberfläche in Welt-Raum*.<br>- <code>shape.id</code> (Fließkommazahl) Die eindeutige Identifizierung der Form.<br>- <code>Material.id</code> (Fließkommazahl) Die Material-ID der Formoberfläche, definiert durch den Knoten [Shape splatter v2](../shape-splatter-v2/shape-splatter-v2.md).<br><br>*: Der Welt-Raum der Form ist auf dem Drehpunkt zentriert und berücksichtigt nicht das Height der Form. Das bedeutet, dass der einzige Unterschied zum Objektraum die Ausrichtung ist.<br><br>Wenn die Eingaben des Knotens [Shape splatter v2 mapper grayscale](shape-splatter-v2-mapper-grayscale.md) gesampelt werden müssen, können die folgenden [Sample grayscale](../../../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md)-Knoteneingabeslots verwendet werden:<br>- 0: Rasteratlas <br>- 1-8: Mustereingabe 1-8 |
| <b>Füllkontrast</b> *Fließkommazahl* | Die Schärfe der Übergänge zwischen planaren Projektionen, wobei 1 bedeutet, dass kein Verblassen-Verlauf. |
| <b>Image-Projektion</b> *Ganzzahl* | Die Anzahl von <b>Mustereingabebildern #</b>, die über die planaren Projektionen verteilt sind, die zur triplanaren Zuordnung beitragen.<br><br>Um alle Seiten einer Form abzudecken, wird eine planare Projektion auf der Vorder- (+) und Rückseite (-) auf jeder Achse mit insgesamt 6 Projektionen ausgeführt.<br><br>- <b>1 image:</b> Die Mustereingabe 1 wird für alle planaren Projektionen verwendet.<br>- <b>3 images:</b> Für die Projektion jeder Achse wird eine separate Mustereingabe verwendet.<br>- <b>6 images:</b> Jede Projektion verwendet eine separate Mustereingabe.<br>- <b> 1&rbrace;1 Image pro Material-ID:</b> Verwenden Sie eine separate Pattern-Eingabe pro Material-ID, wobei jedes Image für alle planaren Projektionen verwendet wird. |
| <b>Projektion Center</b> *Fließkommazahl3* | Verschiebt die triplanare Projektion pro Achse im Objektraum.<br><br>Der Versatz wird auf den gesamten <i>Projektionen-Raum </i> angewendet, sodass ein Versatz auf einer Achse die Positionierung der Texturen beeinflusst, die auf die <i>anderen zwei</i> Achsen projiziert werden. |
| <b>Projektion skalieren</b> *Fließkommazahl* | Passt die Skalierung der projizierten Texturen für <i>alle Achsen</i> um den angegebenen Faktor an. |
| <b>Eingabeauswahlmodus</b> *Ganzzahl* | Die Methode zum Auswählen, welches der Eingabebild den Formen zugeordnet werden soll.<br><br>Der <b>Shape-Typ</b>, der im Quell-Knoten [Shape splatter v2](../shape-splatter-v2/shape-splatter-v2.md) ausgewählt ist, ändert die Art und Weise, wie Raster Formen zugewiesen werden:<br><br>- <b>Rasteratlas</b> bedeutet, dass die Rasteratlas in der &#39;Mustereingabe&#39; durch Übereinstimmen von Musterindizes abgerufen werden (beide Raster sollten die gleiche Schriftgröße verwenden)<br>- <b>Mustereingabe</b> bedeutet, dass die  in den Eingaben der &#39;Mustereingabe #&#39; durch Übereinstimmen von Indizes abgerufen werden.<br>- <b>Andere Typen:</b> Materialien werden zugewiesen, indem die Indizes mit den Index-IDs der Form abgeglichen werden.<br><br>Die verfügbaren Auswahlmethoden für die Indizes sind:<br>- <b>Aus den Splatterdaten:</b> Abgleichen der Indizes der Rasteratlas-Eingabebilder # oder der Mustereingabebilder mit den Indizes der Formen, die vom Knoten [Shape Splatter v2](../shape-splatter-v2/shape-splatter-v2.md) zugewiesen werden.<br>- <b>Manuell:</b> angegeben durch den Parameter &quot;Image index&quot;.<br>- <b>Random:</b> Verwenden Sie einen zufälligen Index in dem Bereich, der durch den Parameter &quot;Random range&quot; angegeben wird. |
| <b>Mustereingabenummer</b> *Ganzzahl* | Die Anzahl von <b>Mustereingabe #</b> Eingabebildern, die den Formen zugeordnet werden sollen. |
| <b>Image index</b> *Ganzzahl* | Der Index des Eingabemusters aus der <b>Mustereingabe #</b> oder <b>Rasteratlas-Eingabe </b>, der den Formen zugeordnet werden soll. |
| <b>Zufallsbereich</b> *Ganzzahl2* | Der Indexbereich von der <b>Mustereingabe #</b> oder <b>Mustereingabe </b>, in die das Rasteratlas zufällig ausgewählt werden soll, um den Formen zugeordnet zu werden. |
| <b>Luminanz </b> *Fließkommazahl* | Ein Versatz, der gleichmäßig auf die Luminanz aller Formen angewendet wird. |
| <b>Luminanz zufällig</b> *Fließkommazahl* | Ein zufälliger positiver oder negativer Versatz, der auf die Luminanz der Formen bis zu den angegebenen Werten angewendet wird. |
| <b>Deckkraft für Farbeingabe</b> *Fließkommazahl* | Die Intensität des Beitrags der <b>Farbeingabe</b> zu den Farben der Formen gemäß dem ausgewählten <b>Farbeingabe-Mischmodus</b>. |
| <b>Farbeingabe-Mischmodus</b> *Ganzzahl* | Die Farbüberblendung, die zum Kombinieren von Vorder- und Hintergrundbildern verwendet wird.<br><br>Diese Vorgänge sind mit ihren Entsprechungen im Knoten [Überblendung](../../../../atomic-nodes/blend/blend.md) identisch.<br><br>Verfügbare Modi:<br>- <b>Kopieren</b><br>- <b>Hinzufügen (linear abwedeln)</b><br>- <b>Subtrahieren</b><br>- <b>Multiplizieren</b><br>- <b>Überlagerung</b> |
| <b>Kachelung-Modus</b> *Ganzzahl* | Die Achsen, entlang derer die Textur wiederholt werden soll: <br> - <b>Keine Kachelung</b><br> - <b>Horizontale Kachelung</b><br> - <b>Vertikale Kachelung</b><br> - <b>H und V Kachelung</b>: Horizontale und vertikale Kachelung kombiniert. |
| <b>UV Kachelung</b> *Fließkommazahl* | Passt die globale Kachelung der Bilder an, die den Formen zugeordnet werden.<br><br>Höhere Werte führen zu mehr Wiederholungen. |
| <b>UV-Skalierung</b> *Fließkommazahl2* | Passt die Kachelung der Bilder an, die den Formen mit dem angegebenen Faktor zugeordnet sind, mit separaten Steuerelementen für die U- und V-Skalierung. Höhere Werte führen zu mehr Wiederholungen. |
| <b>UV-Versatz</b> *Fließkommazahl2* | Wendet einen Versatz auf die Zuordnung der Bilder zwischen den Formen an, wodurch eine Feinanpassung der Positionierung der Bilder auf den Formen möglich ist.<br><br>Dieser Offset wird dem <b>zufälligen Offset</b> hinzugefügt, falls vorhanden. |
| <b>Zufälliger Versatz</b> *Fließkommazahl* | Wendet einen zufälligen positiven oder negativen Versatz <i> pro Form </i> auf die Zuordnung der Bilder zwischen den Formen an, bis zum angegebenen Wert.<br><br>Dieser Offset wird dem <b>UV-Versatz</b> hinzugefügt, falls vorhanden. |

