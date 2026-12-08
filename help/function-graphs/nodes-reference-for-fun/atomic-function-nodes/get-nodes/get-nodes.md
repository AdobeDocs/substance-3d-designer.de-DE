---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/get-nodes.html"
breadcrumb-title: ""
description: Greifen Sie auf Get-Graf in Substance 3D Designer-Funktionen zu, um Variablenwerte und Daten abzurufen.
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Variables
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Variablen
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '477'
ht-degree: 1%
---

# Variablen

Variablen sind eine Möglichkeit, **Werte** zu speichern, um sie später abzurufen (**Get**) und/oder zu ändern (**Set**).

![Substance-Funktions-Graf - Get float](get-nodes.resources/assign-getfloat.gif "Substance-Funktions-Graf - Get float"){width="80%" zoomable="yes" align="center"}

Ein Get-Knoten übernimmt im Grunde eine dynamische Variable, die er aus der Ausgabe des Get-Nodes zur Verwendung in einer Funktion zurückgibt. Diese Get-Eingabeparameter bilden die Verknüpfung zwischen den in den [Parameterparametern](../../../../compositing-graphs/graph-parameters/graph-parameters.md) und [Parameterfunktionen](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md) definierten Graf.

Jedes Mal, wenn Sie einen Get-Knoten verwenden, müssen Sie einen verfügbaren Wert aus dem Dropdown-Menü auswählen. Die Get-Knoten nehmen **einen Wert des entsprechenden Typs**. Das bedeutet, dass Sie nur gültige Optionen im Menü eines Get-Knotens sehen. Sie können niemals eine ungültige Option auswählen. Wenn eine Variable nicht verfügbar ist, bedeutet dies, dass ein Typkonflikt vorliegt

Es gibt eine Reihe von **integrierten Variablen**: vordefinierten speziellen Variablen, die Sie nicht selbst deklarieren können. Diese sind sehr wichtig, und für die unten stehenden Knoten wird aufgelistet, welche Systemvariablen verfügbar sind.

Wenn ein Parameter [gelegt](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md) ist, besteht er darin, eine Parameterfunktion darauf anzuwenden, die nur einen Get-Knoten des richtigen Typs enthält.


## Herunterladen

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Gleitkomma2 abrufen - Symbol](get-nodes.resources/fn_variables_getfloat2.png "Gleitkomma2 abrufen - Symbol"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Mit diesen Knoten können Sie den Wert einer Variablen abrufen, die im aktuellen Bereich *vorhanden ist*.

Der Name der abgerufenen Variable wird im Eigenschaften-Dock festgelegt.

</td>
</tr>
</table>

&quot;Get&quot;-Knoten einige Einschränkungen, die Sie beachten müssen:

* **Sie sind typisiert**. Daher müssen Sie sicherstellen, dass die Variable einen Wert vom gleichen Typ wie der Knoten enthält. In der Konsole werden nicht übereinstimmende Typen gemeldet.
* **Sie prüfen nicht, ob die Variable** im aktuellen Bereich vorhanden ist. In der Konsole werden nicht gefundene Variablen gemeldet.
* Achten Sie bei komplexen Funktionen, die Kontrollflussknoten wie Sequenz verwenden, auf die **Reihenfolge, in der Sie Variablen festlegen und abrufen**. Wenn Designer einen Fall von &quot;Get before Set&quot; erkennt, wird dieser in der Konsole gemeldet.

>[!NOTE]
>
> Mehrere Get-Knoten bieten integrierte Variablen für den Zugriff auf vorhandene Werte entsprechend dem aktuellen Kontext an, z. B.: die aktuelle Pixelposition in einem Pixelprozessor, die aktuelle Kachelung eines Knotens, ...
> 
> Alle integrierten Variablen sind in [dieser dedizierten Seite &#x200B;](../../../../function-graphs/variables/system-variables/system-variables.md) aufgeführt.

### Knoten abrufen

+++ Fließkommazahlen

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Gleitkommawert abrufen - Symbol](get-nodes.resources/fn_variables_getfloat.png "Gleitkommawert abrufen - Symbol"){width="200px"}\
**Fließkommazahl abrufen**

</td>
<td width="25%" style="border: 0;" valign="top">

![Gleitkomma2 abrufen - Symbol](get-nodes.resources/fn_variables_getfloat2.png "Gleitkomma2 abrufen - Symbol"){width="200px"}\
**Fließkommazahl abrufen2**

</td>
<td width="25%" style="border: 0;" valign="top">


![Gleitkommawert abrufen3 - Symbol](get-nodes.resources/fn_variables_getfloat3.png "Gleitkommawert abrufen3 - Symbol"){width="200px"}\
**Fließkommazahl abrufen3**

</td>
<td width="25%" style="border: 0;" valign="top">

![Gleitkomma4 abrufen - Symbol](get-nodes.resources/fn_variables_getfloat4.png "Gleitkomma4 abrufen - Symbol"){width="200px"}\
**Fließkommazahl abrufen4**

</td>
</tr>
</table>

+++

+++ Ganzzahlen

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Ganzzahl abrufen - Symbol](get-nodes.resources/fn_variables_getint.png "Ganzzahl abrufen - Symbol"){width="200px"}
**Ganzzahl abrufen**

</td>
<td width="25%" style="border: 0;" valign="top">

![Ganzzahl2 abrufen - Symbol](get-nodes.resources/fn_variables_getint2.png "Ganzzahl2 abrufen - Symbol"){width="200px"}\
**Ganzzahl abrufen2**

</td>
<td width="25%" style="border: 0;" valign="top">

![Ganzzahl3 abrufen - Symbol](get-nodes.resources/fn_variables_getint3.png "Ganzzahl3 abrufen - Symbol"){width="200px"}\
**Ganzzahl abrufen3**

</td>
<td width="25%" style="border: 0;" valign="top">

![Ganzzahl4 abrufen - Symbol](get-nodes.resources/fn_variables_getint4.png "Ganzzahl4 abrufen - Symbol"){width="200px"}\
**Ganzzahl abrufen4**

</td>
</tr>
</table>

+++

+++ Sonstige

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![Boolesch abrufen - Symbol](get-nodes.resources/fn_variables_getboolean.png "Boolesch abrufen - Symbol"){width="200px"}\
**Boolesche Wert abrufen**

</td>
<td width="25%" style="border: 0;" valign="top">

![Zeichenfolge abrufen - Symbol](get-nodes.resources/fn_variables_getstring.png "Zeichenfolge abrufen - Symbol"){width="200px"}\
**Zeichenfolge abrufen**

</td>

<td width="25%" style="border: 0;" valign="top">
</td>
<td width="25%" style="border: 0;" valign="top">
</td>
</tr>
</table>

+++

## Festgelegt

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Festlegen: Knotensymbol &#x200B;](get-nodes.resources/fn_variables_set.png "Festlegen: Knotensymbol "){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Beschreibung noch nicht verfügbar.

</td>
</tr>
</table>

## Ist definiert

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![&quot; ist definiert: Knotensymbol &#x200B;](get-nodes.resources/fn_variables_isdefined.png "Ist definiert: Knotensymbol "){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

Beschreibung noch nicht verfügbar.

</td>
</tr>
</table>
