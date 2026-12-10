---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/function-nodes.html"
breadcrumb-title: ""
description: Greifen Sie in Substance 3D Designer-Funktions-Grafen auf Funktionsknoten zu, um benutzerdefinierte Funktions-Grafen aufzurufen und auszuführen.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Function
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Funktion
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '408'
ht-degree: 0%
---

# Funktionsknoten

Funktionsknoten transformieren den Eingabewert entsprechend der mathematischen Funktion, die sie darstellen.

Obwohl ihre Eingabe-Verbindungen im Allgemeinen nicht typisiert sind, unterstützen sie nicht alle Werttypen.

## Knotenliste

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Pow-Knotensymbol](function-nodes.resources/Pow_Node.jpg "Pow-Knotensymbol")

</td>
<td width="75%" style="border: 0;" valign="top">

**POW**

Gibt den ersten Eingang zurück, der mit der Leistung des zweiten Eingangs erhöht wurde: `X^Y`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Knotensymbol &#x200B;](function-nodes.resources/2Pow_Node.jpg "2Knotensymbol ")

</td>
<td width="75%" style="border: 0;" valign="top">

**2POW**

Gibt 2 an die Stärke des Eingangswerts zurück: `2^X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Quadratisches Stammknotensymbol](function-nodes.resources/SquareRoot_Node.jpg "Quadratisches Stammknotensymbol")

</td>
<td width="75%" style="border: 0;" valign="top">

**Quadratstamm**

Gibt die Quadratwurzel des Eingabewerts zurück: `√X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Exponentielles Knotensymbol](function-nodes.resources/Exponential_Node.jpg "Exponentielles Knotensymbol")

</td>
<td width="75%" style="border: 0;" valign="top">

**Exponential**

Gibt den Exponentialwert des Eingabewerts zurück: `e^X`\
`e` ist ungefähr gleich 2,7182818.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Symbol für Logarithmus-Knoten](function-nodes.resources/Logarithm_Node.jpg "Symbol für Logarithmus-Knoten")

</td>
<td width="75%" style="border: 0;" valign="top">

**Logarithmus**

Gibt den natürlichen Logarithmus des Eingabewerts zurück: `ln(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Symbol für Logarithmus Base 2-Knoten](function-nodes.resources/LogarithmBase2_Node.jpg "Symbol für Logarithmus Base 2-Knoten")

</td>
<td width="75%" style="border: 0;" valign="top">

**Logarithmus Basis 2**

Gibt den Logarithmus zur Basis 2 des Eingabewerts zurück: `log2(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Absolutes Knotensymbol](function-nodes.resources/Absolute_Node.jpg "Absolutes Knotensymbol")

</td>
<td width="75%" style="border: 0;" valign="top">

**Absolut**

Gibt den absolute Wert der Eingabe zurück: `abs(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ceil-Knotensymbol](function-nodes.resources/Ceil_Node.jpg "Ceil-Knotensymbol")

</td>
<td width="75%" style="border: 0;" valign="top">

**Ceil**

Rundet den Eingabewert auf. Gibt den kleinsten Wert für die Ganzzahl zurück, der nicht kleiner als X ist: `ceil(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Basis-Knotensymbol](function-nodes.resources/Floor_Node.jpg "Basis-Knotensymbol")

</td>
<td width="75%" style="border: 0;" valign="top">

**Basis**

Rundet den Eingabewert ab. Es gibt den größten Wert für die Ganzzahl zurück, der nicht größer als X ist: `floor(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Lineare Interpolation-Knotensymbol](function-nodes.resources/LinearInterpolation_Node.jpg "Lineare Interpolation-Knotensymbol")

</td>
<td width="75%" style="border: 0;" valign="top">

**Lineare Interpolation**

Gibt die lineare Interpolation zwischen zwei Werten als Funktion eines Fließkommawerts zurück: `(1 - X) * A + X * B`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Mindestknotensymbol](function-nodes.resources/Minimum_Node.jpg "Mindestknotensymbol")

</td>
<td width="75%" style="border: 0;" valign="top">

**Minimum**

Gibt den niedrigsten der beiden Eingabewerte zurück: `min(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Maximales Knotensymbol](function-nodes.resources/Maximum_Node.jpg "Maximales Knotensymbol")

</td>
<td width="75%" style="border: 0;" valign="top">

**Maximal**

Gibt den höchsten der beiden Eingabewerte zurück: `max(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Symbol für Kosinusknoten](function-nodes.resources/Cosine_Node.jpg "Symbol für Kosinusknoten")

</td>
<td width="75%" style="border: 0;" valign="top">

**Kosinus**

Gibt den Kosinus des Eingabewerts in Bogenmaß zurück: `cos(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Sinusknotensymbol](function-nodes.resources/Sine_Node.jpg "Sinusknotensymbol")

</td>
<td width="75%" style="border: 0;" valign="top">

**Sinus**

Gibt den Sinus des Eingabewerts in Bogenmaß zurück: `sin(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Tangente-Knotensymbol](function-nodes.resources/Tangent_Node.jpg "Tangente-Knotensymbol")

</td>
<td width="75%" style="border: 0;" valign="top">

**Tangente**

Gibt die Tangente des Eingabewerts (in Bogenmaß) zurück: `tan(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Arkustangens 2-Knotensymbol](function-nodes.resources/ArcTangent2_Node.jpg "Arkustangens 2-Knotensymbol")

</td>
<td width="75%" style="border: 0;" valign="top">

**Bogenförmige Tangente 2**

Gibt den Winkel zwischen dem eingegebenen 2D-Vektor und der Horizontalen zurück.

Dies ist der reziproke Wert der **Kartesische Produkt**-Funktion.\
Es ist nicht erforderlich, die X- und Y-Komponente des Eingangsvektors wie in der üblichen `atan2`-Funktion zu wechseln.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Absolutes Knotensymbol](function-nodes.resources/Absolute_Node.jpg "Absolutes Knotensymbol")

</td>
<td width="75%" style="border: 0;" valign="top">

**Kartesische Produkt**

Konvertiert Polarkoordinaten in kartesische Koordinaten.

Dies ist der reziproke Wert der **Arc-Tangente 2**-Funktion:  2`Length * Float2(cos(Angle), sin(Angle))`\
Polarkoordinaten sind ein Abstand zum Ursprung und ein Winkel in Radianten zur Horizontalen.

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Symbol für zufälligen Knoten](function-nodes.resources/Random_Node.jpg "Symbol für zufälligen Knoten")

</td>
<td width="75%" style="border: 0;" valign="top">

**Zufällig**

Gibt einen zufälligen Wert zwischen 0 und dem Eingabewert `X` zurück.

</td>
</tr>
</table>
