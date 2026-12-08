---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/interface/the-graph-view/node-finder.html"
breadcrumb-title: ""
description: Verwenden Sie den Knotenfinder, um schnell nach Knoten in Ihren Substance-Grafen zu suchen und diese zu finden, damit Sie effizient navigieren können.
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Node finder
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Knotensucher
user-guide-description: ""
user-guide-title: ""
source-git-commit: e211d53716b280fb2d5681d7802047294efff6a8
workflow-type: tm+mt
source-wordcount: '1286'
ht-degree: 0%
---

# Knotensucher

![Knotensuchersymbolleiste](node-finder.resources/node-finder-toolbar.png "Knotensuchersymbolleiste")

Mit dem Node Finder-Tool können Sie eine **Suche nach Knoten und Variablen** mithilfe einer Textabfrage durchführen.\
Alle Knoten, die nicht mit der Abfrage übereinstimmen, sind abgeblendet, damit die Ergebnisse hervorstechen.

Die Abfrage kann mit einem dieser Kriterien übereinstimmen:

* Eine **Identifizierung eines Grafen**, auf den ein Instanzknoten verweist
* Eine **-Identifizierung eines freigelegten Parameters oder einer Variablen**, die in einer Knotenparameterfunktion verwendet wird
* **UID** eines Knotens (eindeutige Identifizierung)
* Die **Bezeichnung** eines Knotens

Die Suche kann [Grapheninstanzen](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) rekursiv durchlaufen, sodass Knoten und Variablen auf [Untergraph](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) gefunden werden können.\
Wenn Sie sich nicht sicher sind, welchen Begriff Sie genau suchen müssen, ist eine Fuzzy-Suchoption verfügbar, mit der Sie eine Toleranz auf die Abfrage anwenden können.

## Benutzeroberfläche

In der Graphansicht befindet sich der Knotenfinder ganz rechts auf der Hauptsymbolleiste.\
Drücken Sie **Strg+F** (Windows) bzw. **Cmd+F** (macOS), um den Fokus auf das Abfragefeld in der Symbolleiste &quot;Knotensuche&quot; zu legen und die Suche zu starten.

**Durchsuchen von Grafen**. Das heißt, beim Öffnen von Grafen über die folgenden Aktionen bleibt eine Suche aktiv:

* Instanzknoten: Verweis im Kontext öffnen (Strg+E / Cmd+E) (*Hinweis:* Die Kontextbearbeitung von Graf muss unter &quot;Bearbeiten&quot; > &quot;Voreinstellungen&quot; > &quot;Graf&quot; aktiviert sein)
* Pixelprozessor: Bearbeitungsfunktion (Strg+E / Befehl+E)
* Wertprozessor: Bearbeitungsfunktion (Strg+E / Befehl+E)
* FX-Map: FX-Map-Graf bearbeiten (Strg+E/Befehl+E)
* Knotenparameter: Funktion bearbeiten

![Knotenfinder: Durchsuchen von Graf während der Suche](node-finder.resources/node-finder-traversal.gif "Knotenfinder: Durchsuchen von Grafen während der Suche"){zoomable="yes" align="center"}

### Abfrage

![Knotensuche-Abfragefeld](node-finder.resources/node-finder-query-field.png "Knotensuche-Abfragefeld")

Die Suchbegriffe können in dieses Feld eingegeben werden und die Pfeilschaltfläche öffnet eine Liste von Abfragevorschlägen, die einige der im aktuellen Kontext verfügbaren Variablen enthalten.

Weitere Informationen zu den Abfragen, die Sie ausführen können, finden Sie unten im Abschnitt [Suchanfrage](#search-query).

### Knotenart

![Knotentyp](node-finder.resources/node-finder-node-types.png "Knotentyp") Mit dieser Schaltfläche können Sie die Suchergebnisse so filtern, dass nur ein bestimmter Knotentyp erhalten bleibt.

Beachten Sie, dass alle Instanzknoten den Typ *des Knotens* aufweisen - tatsächlich den Typ &#39;instance&#39; -, während elementare Knoten jeweils einen eigenen Typ aufweisen.

+++ Graf

Die Liste ist kontextabhängig vom aktuellen Graf-Typ.

<table>
<tr style="border: 0;">
<td width="40%" style="border: 0;" align="center">

![Knotentypen (Compositing)](node-finder.resources/node-finder-types-compositing.png "Knotentypen (Compositing)"){align="center"}

*Knotentypen für Compositing-Graf*

</td>
<td width="40%" style="border: 0;" align="center">

![Knotentypen (Funktion)](node-finder.resources/node-finder-types-function.png "Knotentypen (Funktion)"){align="center"}

*Knotentypen für Funktions-Graf*

</td>
<td width="20%" style="border: 0;" align="center">
</td>
</tr>
</table>

+++

+++ Suchen nach Knotentyp

![Knotenfinder: Suche nach Typ &quot;Ebenen&quot; (Compositing)](node-finder.resources/node-finder-compositing-levels.png "Knotenfinder: Suche nach dem Typ &quot;Ebenen&quot; (Erstellen von Kompositionen)"){zoomable="yes"}\
*Suchen nach dem Knotentyp &quot;Levels&quot; in einem Substance-Graf*

![Knotenfinder: Suche nach Typ &quot;Swizzle-Gleitkommazahl3&quot; (Funktion)](node-finder.resources/node-finder-functions-swizzle.png "Knotenfinder: Suche nach Typ &quot;Swizzle-Gleitkommazahl3&quot; (Funktion)"){zoomable="yes"}\
*Es wird nach dem Knotentyp &quot;Swizzle-Gleitkommazahl3&quot; in einem Graf mit Substance-Funktion gesucht*

+++

### Suchoptionen

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

Die Schaltfläche &quot;<b>Suchoptionen&quot; &quot;![](node-finder.resources/node-finder-search-options.png)</b>&quot; öffnet eine Liste von Einstellungen für die Suche, die aktiviert und deaktiviert werden können.

Weitere Informationen zu diesen Optionen finden Sie unten im Abschnitt &quot;Suchoptionen&quot;.

</td>
<td width="30%" style="border: 0;" valign="top">

![Knotensuche-Suchoptionen](node-finder.resources/node-finder-search-options-open.png "Knotensuche-Suchoptionen"){zoomable="yes"}

</td>
</tr>
</table>

## Suchanfrage

Um Knoten zu finden, wird eine Textabfrage mit den unten aufgeführten Knoteneigenschaften abgeglichen.

>[!NOTE]
>
> Die Eingabe der Abfrage sollte unter Berücksichtigung der folgenden Einschränkungen erfolgen:
> 
> * Bei der Suche wird nicht zwischen Groß- und Kleinschreibung unterschieden. Beispiel: &quot;my node label&quot; und &quot;My Node Label&quot; geben die gleichen Ergebnisse zurück.
> * Leerräume vor und nach der Abfrage werden ignoriert.
> * Es können nicht mehrere Abfragen gleichzeitig im selben Graf ausgeführt werden. Beispielsweise entspricht &quot;Ebenen weichzeichnen&quot; nicht den Knoten &quot;Ebenen&quot; und &quot;Weichzeichnen&quot;. Ebenso werden logische Operatoren nicht unterstützt.

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Identifizierungen für Instanz-Graf

[Instanzknoten](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) können mithilfe der <b>Identifizierung</b> der Graf gefunden werden, auf die sie verweisen.

</td>
<td width="30%" style="border: 0;" valign="top">

![Knotenfinder: Suchen nach Graf Identifizierung](node-finder.resources/node-finder-functions-identifier.png "Knotenfinder: Suchen nach Graf Identifizierung"){zoomable="yes"}\
*Zum Vergrößern auf Bild klicken*

</td>
</tr>
</table>

+++ Identifizierung im Explorer

Graf werden nach ihren Identifizierungen im Explorer aufgelistet.

![Explorer: Paketinhalt](node-finder.resources/explorer-package-simple.png "Explorer: Paketinhalt"){zoomable="yes"}

+++

+++ Identifizierung in der QuickInfo des Instanzknotens

Die QuickInfo für Instanzknoten enthält die Identifizierung des referenzierten Grafen.

![Graf-Identifizierung in der QuickInfo des Instanzknotens](node-finder.resources/node-finder-compositing-identifier.png "Graf-Identifizierung in der QuickInfo des Instanzknotens"){zoomable="yes"}

+++

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Freigelegte Parameter und Variablen

Die Identifizierung von [freigelegte Parameter](../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md) oder eine andere Variable kann direkt durchsucht werden.

</td>
<td width="30%" style="border: 0;" valign="top">

![Knotenfinder: Knotenvariablen](node-finder.resources/node-finder-compositing-variable.png "Knotensuche: Knotenvariablen "){zoomable="yes"}\
*Zum Vergrößern auf Bild klicken*

</td>
</tr>
</table>

+++ Abfragevorschläge

Das Abfragefeld kann erweitert werden, um eine Liste mit Vorschlägen anzuzeigen.

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

Dazu gehören [integrierte Variablen](../../../function-graphs/variables/system-variables/system-variables.md), die für den aktuellen Graf-Typ verfügbar sind, sowie die Identifizierungen der freigelegte Parameter des Grafen.

</td>
<td width="30%" style="border: 0;" valign="top">

![Vorschläge für Knotenfinder-Abfrage](node-finder.resources/node-finder-available-query-suggestions.png "Vorschläge für Knotenfinder-Abfrage"){zoomable="yes" align="center"}\
*Zum Vergrößern auf Bild klicken*

</td>
</tr>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

Die Identifizierung der freigelegte Parameter kann auch direkt in die [Substance-Graf-Eigenschaften](../../../compositing-graphs/graph-parameters/graph-parameters.md) kopiert oder bearbeitet werden.

</td>
<td width="30%" style="border: 0;" valign="top">

![Knotenfinder: freigelegte Parameter](node-finder.resources/node-finder-compositing-exposed-parameter.png "Knotensuche: freigelegte Parameter"){zoomable="yes"}\
*Zum Vergrößern auf Bild klicken*

</td>
</tr>
</table>

+++

+++ Suchen einer Variablen aus einer Konsolenwarnung/einem Konsolenfehler

Wenn in einem Graf Fehler oder Warnungen ausgegeben werden, die von einer <b>Variablen</b>, die von einem Knoten verwendet wird, ausgelöst wurden, rufen Sie <b>Windows > Console</b> auf, um die vollständige Fehler-/Warnmeldung anzuzeigen, die die Variable enthält. Anschließend können Sie diese Variable kopieren und in das Abfragefeld &quot;Knotensuche&quot; einfügen, um den Knoten zu finden, der das Problem verursacht.

Variablen können auch mit einem beliebigen Texteditor direkt aus den XML-Daten in der SBS kopiert werden.

![Knotenfinder: Suchvariable aus Konsolenwarnung/Fehler](node-finder.resources/node-finder-console-identifier.png "Knotenfinder: Suchvariable aus Konsolenwarnung/Konsolenfehler"){zoomable="yes" align="center"}

+++

+++ Knoten abrufen/festlegen

Beim Durchsuchen einer Variable in einem Graf - einschließlich freigelegte Parameter - werden alle Knoten hervorgehoben, in denen ein [Get](../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md)- oder [Set](../../../function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence/using-the-set-sequence-nodes.md)-Knoten diese Variable in einer der Parameterfunktionen des Knotens verwendet.

![Knotenfinder: Die Suche nach einer Variablen entspricht Get-Knoten, die sie verwenden](node-finder.resources/node-finder-exposed-parameter-01.gif "Node Finder: Das Durchsuchen einer Variable entspricht Get-Knoten, die sie verwenden"){zoomable="yes" align="center"}

+++

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Knoten-UID

Jeder Graf in einem Knoten verfügt über eine eindeutige Identifizierung-Nummer (UID), mit der nach diesem Knoten gesucht werden kann.

</td>
<td width="30%" style="border: 0;" valign="top">

![Knotenfinder: Suche nach UID](node-finder.resources/node-finder-compositing-uid-search.png "Knotenfinder: Suche nach UID"){zoomable="yes"}\
*Zum Vergrößern auf Bild klicken*

</td>
</tr>
</table>

+++ UID eines Knotens kopieren

Die UID eines Knotens kann über das Kontextmenü in die Zwischenablage kopiert werden.

Die Aktion kopiert die UID in diesem Format: `uid=1234567890`

![Knotenfinder: Knoten-UID-Aktion kopieren](node-finder.resources/node-finder-compositing-uid-copy.png "Knotenfinder: Knoten-UID-Aktion kopieren"){zoomable="yes"}

+++

+++ Durchsuchen einer Knoten-UID aus einer Konsolenwarnung/einem Konsolenfehler

Wenn ein Graf Fehler oder Warnungen enthält, die von einem Knoten ausgelöst wurden, rufen Sie Windows > Console auf, um die vollständige Fehler-/Warnmeldung anzuzeigen, die die <b>UID</b> des Knotens enthält. Anschließend können Sie diese UID kopieren und in das Abfragefeld &quot;Knotensuche&quot; einfügen, um den Knoten zu finden, der das Problem verursacht.

Knoten-UIDs können auch mit einem beliebigen Texteditor direkt aus den XML-Daten in der SBS kopiert werden.

![Knotenfinder: Knoten-UID wird über die Console gesucht](node-finder.resources/node-finder-console-uid.png "Knoten-Finder: Die Knoten-UID aus der Konsole wird gesucht"){zoomable="yes" align="center"}

+++

### Knotenbezeichnung

Knoten können auch mit ihren Beschriftungen gefunden werden.

Die Suche nach bestimmten Knoten ist besonders effektiv, wenn die exakte Bezeichnung mit deaktivierter Fuzzy-Suche verwendet wird.

## Suchoptionen

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

Mit der <b>Schaltfläche für Suchoptionen ![](node-finder.resources/node-finder-search-options.png)</b> können Sie die <b>rekursiven</b>- und <b>Fuzzy</b>-Modi für die Suche nach Knoten umschalten.

Beide können gleichzeitig aktiviert werden.

</td>
<td width="33.33%" style="border: 0;" valign="top">

![Knotensuche-Suchoptionen](node-finder.resources/node-finder-search-options-open.png "Knotensuche-Suchoptionen"){zoomable="yes"}

</td>
</tr>
</table>

### Rekursiver Modus

Aktivieren Sie diese Option, damit Suchvorgänge [Grapheninstanzen](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) durchlaufen, um Ergebnisse von [Untergraphen](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) einzuschließen.

Diese Option kann bei der Fehlerbehebung wesentlich sein, wenn Sie einen Graf anhand seiner UID suchen müssen, die aus einer Warnmeldung oder einer Fehlermeldung in der Konsole erworben wurde.

![Knotenfinder: rekursive Suche](node-finder.resources/node-finder-recursion-01.png "Knotensuche: rekursive Suche"){zoomable="yes" align="center"}

*Die Abfrage auf der rechten Seite hebt den Instanzknoten unten hervor, da der referenzierte Graf auf der linken Seite Übereinstimmungen mit dieser Abfrage aufweist*

+++ Beispiel 1

![Knotenfinder: rekursives Suchbeispiel 1](node-finder.resources/node-finder-recursion-01.gif "Knotenfinder: rekursives Suchbeispiel 1"){zoomable="yes"}

Ein Instanzknoten verweist auf einen Graf, in dem mehrere Knoten mit der Abfrage übereinstimmen.

+++

+++ Beispiel 2

![Knotenfinder: rekursives Suchbeispiel 2](node-finder.resources/node-finder-recursion-02.gif "Knotenfinder: rekursives Suchbeispiel 2"){zoomable="yes" align="center"}

Wenn Sie die Option &quot;Rekursive Suche&quot; aktivieren, wird der Instanzknoten hervorgehoben, der auf einen Graf verweist, in dem ein Pixelprozessor eine Variable verwendet, die mit der Abfrage übereinstimmt.

+++

### Unscharfer Modus

Wenn Sie sich bei der genauen Schreibweise einer Abfrage nicht sicher sind, aktiviert diese Option eine <b>Toleranz</b> in den Ergebnissen.

Beachten Sie, dass die Verwendung dieser Option wahrscheinlich zu unerwünschten Übereinstimmungen führt.

![Knotenfinder: Unscharfer Modus](node-finder.resources/node-finder-functions-fuzzy.png "Knotenfinder: Unscharfer Modus"){zoomable="yes" align="center"}
