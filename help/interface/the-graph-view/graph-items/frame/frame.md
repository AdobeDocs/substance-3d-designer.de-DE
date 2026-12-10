---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/interface/the-graph-view/graph-items/frame.html"
breadcrumb-title: ""
description: Verwenden Sie Rahmen in der Substance 3D Designer-Graphansicht, um Knoten für mehr Übersichtlichkeit zu organisieren und zu gruppieren.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Frame
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Rahmen
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1717'
ht-degree: 1%
---

# Rahmen

<table>
<tr style="border: 0;">
<td width="25.00%" style="border: 0;" valign="top">

![Graf-Element: Rahmen](../graph-items.resources/graphatomic_frame.png "Graf-Element: Rahmen"){width="200px"}

</td>
<td width="75.00%" style="border: 0;" valign="top">

Ein Rahmen erleichtert die Lesbarkeit und das Layout von Grafen, indem er Objekte in diesem Graf visuell gruppiert und alle diese Objekte auf einfache Weise zusammen verschiebt.

So können beispielsweise Rahmen benannt und eingefärbt werden, sodass die Struktur des Grafen bei der Übersicht deutlich hervortritt, was mit zunehmender Komplexität eines Grafen sehr hilfreich ist.

Sie können auch mit Anmerkungen versehen werden und dienen somit als Dokumentationswerkzeug, um zu erklären, warum einige Knoten auf eine bestimmte Weise eingerichtet wurden.

</td>
</tr>
</table>

## Erscheinungsbild

Abhängig von der Position des Mauszeigers oder davon, ob er Teil einer Auswahl ist, präsentiert sich ein Rahmen in verschiedenen visuellen Stilen, sodass Sie wissen, ob und wie Sie damit interagieren können.

+++ Standard

Standardmäßig ist der Rahmen ein Rechteck mit abgerundeten Ecken, das mit der in der Eigenschaft **Rahmen Color** ausgewählten Farbe gefüllt ist. Eine dunklere Schattierung dieser Farbe wird auf die Umrisslinie des Rahmens angewendet.

Der in der **Title**-Eigenschaft festgelegte Titel wird in Grau auf der linken oberen Ecke des Rahmens angezeigt.

![Rahmen (Standardstatus)](frame.resources/graph-frames-default.png "Rahmen (Standardstatus)"){width="512px" align="center"}

+++

+++ Header Hover

Wenn Sie den Mauszeiger über den Rahmen führen, wird eine Kopfzeile angezeigt.

Ziehen Sie die Kopfzeile bzw. den Rahmen.

![Rahmen (Hover-Zustand)](frame.resources/graph-frames-hover.png "Rahmen (Hover-Zustand)"){width="512px" align="center"}

+++

+++ Ausgewählt

Ist diese Option aktiviert, wird der Umriss des Rahmens blau hervorgehoben. Die Kontur wird dicker.

![Rahmen (ausgewählter Status)](frame.resources/graph-frames-selected.png "Rahmen (ausgewählter Status)"){width="512px" align="center"}

+++

## Erstellen von Rahmen

Rahmen können in einem beliebigen Graf-Typ auf eine der folgenden Arten hinzugefügt werden:

+++ Knotenmenü

Drücken Sie die **Leertaste** in der Graphansicht, um das **Knotenmenü** zu öffnen, und wählen Sie das Element &quot;Rahmen&quot; in der Liste aus.

Geben Sie `frame` in das Suchfeld ein, um das Element anzuzeigen und schneller zu finden.

+++

+++ Tastaturbefehl

Wenn ein Tastaturbefehl der Tastatur dem Element &quot;Rahmen&quot; in den [Voreinstellungen](../../../../interface/preferences-window/preferences-window.md) zugeordnet ist, drücken Sie diesen Tastaturbefehl, wenn die Graphansicht den Fokus hat.

+++

+++ Kontextmenü

Drücken Sie in der Graphansicht <b>RMB</b> für ein beliebiges Objekt oder in einem leeren Bereich und wählen Sie die Option <b>Rahmen hinzufügen</b> aus.

+++

+++ Graf-Symbolleiste

Klicken Sie in der Symbolleiste &quot;Graphansicht&quot; auf die Schaltfläche &quot;Rahmen&quot; in der <b>Node-Palette</b>.

+++

+++ Bibliothek

Wählen Sie in der Bibliothek die Kategorie **Graf-Elemente** aus, ziehen Sie dann das Element &#39;Rahmen&#39; in die Graphansicht und legen Sie es ab.

+++

### Auswahlrahmen

Wenn beim Erstellen eines Grafen eine Auswahl in einem Rahmen aktiviert ist, wird dieser Rahmen automatisch angepasst, damit die markierten Objekte vollständig einbezogen werden.

Vor diesem Hintergrund ist es beim Erstellen von Rahmen mit einem Tastatur-Tastaturbefehl sogar noch schneller, Inhalte in einem Graf Rahmen.

![Rahmen: Auswahlrahmen](frame.resources/graph-frames_creation.gif "Rahmen: Rahmenauswahl"){zoomable="yes" align="center"}

>[!TIP]
>
> Wenn ein Rahmen erstellt wird, erhält seine Eigenschaft &quot;Titel&quot; automatisch den Fokus, sodass Sie den Titel des Rahmens sofort bearbeiten können.

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Zufällige Farbgebung

Bei der Erstellung eines Rahmens wird standardmäßig ein zufälliger Farbton angewendet.

Dieses Verhalten kann mithilfe einer dedizierten Option im Abschnitt **Graf** der [Voreinstellungen](../../../../interface/preferences-window/preferences-window.md#graph) umgeschaltet werden: &quot;Beim Erstellen neuer Rahmen zufällige Farben verwenden&quot;.

</td>
<td width="40%" style="border: 0;" valign="top">

![Graf-Rahmens-random-colors.gif](frame.resources/graph-frames-random-colors.gif){zoomable="yes"}

</td>
</tr>
</table>


## Bearbeiten von Rahmen

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Rahmen können <b>verschoben</b> werden, indem der Titel oder die Kopfzeile gezogen wird, und <b>ihre Größe geändert</b>, indem die Ränder oder Ecken gezogen werden.

In der Abbildung werden die Interaktionsbereiche zum Schwenken (blau) und Skalieren (gelb) hervorgehoben.

</td>
<td width="40%" style="border: 0;" valign="top">

![Rahmen: Interaktionszonen](frame.resources/graph-frames_interaction-zones.png "Rahmen: Interaktionszonen")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### einrasten Raster

Standardmäßig wird ein Rahmen beim Verschieben oder Ändern der Größe an den mittleren Raster einrasten.

Halten Sie die Taste <b>Strg</b> (Windows) bzw. <b>Cmd</b> (macOS) gedrückt, um diesen einrasten in den kleinen Raster zu verschieben, um Feinanpassungen vorzunehmen.

</td>
<td width="40%" style="border: 0;" valign="top">

![Rahmen: Raster einrasten &#x200B;](frame.resources/graph-frames_grid-snapping.gif "Rahmen: Raster einrasten"){zoomable="yes"}

</td>
</tr>
</table>

## Eigenschaften

Wenn ein Rahmen ausgewählt ist, sind die folgenden Eigenschaften im Dock [Eigenschaften](../../../../interface/properties/properties.md) verfügbar:

+++ Titel

Der **Titel**, der oben links auf dem Rahmen liegt. Die Sichtbarkeit des Titels kann mithilfe der **Title Visible**-Eigenschaft aktiviert oder deaktiviert werden.

Die Titelgröße kann bei einer Mindestbildschirmgröße gesperrt werden, damit die Anzeige beim Verkleinern des Grafen lesbar bleibt. Sie können dies tun, indem Sie die Option &quot;Rahmen titles&quot; in der **Information**-Dropdownliste der [Graphansicht](../../../../interface/the-graph-view/the-graph-view.md)-Symbolleiste aktivieren.

![Rahmen: Rahmen: Titel"){zoomable="yes"}] (frame.resources/graph_frames_title.gif "

+++

+++ Beschreibung

Die **Beschreibung** ist ein optionaler zusätzlicher Textausschnitt, der zum Kommentieren des Inhalts des Rahmens verwendet werden kann.

Der Text kann mit HTML-Tags formatiert werden. Diese Formatierung wird durch Klicken auf die Schaltfläche ![](frame.resources/graph-frames_html-markup-button.png) **HTML-Markup** umgeschaltet.

Weitere Informationen finden Sie im Abschnitt &quot;Beschreibung&quot; weiter unten.

![Rahmen: Beschreibung](frame.resources/graph-frames_description.gif "Rahmen: Beschreibung"){zoomable="yes"}

+++

+++ Color

Die **Rahmen-Farbe** wird verwendet, um den Rahmen in der Graphansicht zu füllen. Wenn der Rahmen erstellt wird, ist die Farbe standardmäßig [zufällig](#random-coloring) festgelegt.

Verwenden Sie den Farbwähler, um die Farbe zu bearbeiten. Der Alphakanal der Farbe steuert die *Deckkraft* des Rahmens, wobei ein Wert von 0 bedeutet, dass der Rahmen vollständig transparent ist.

![Rahmen: Color](frame.resources/graph-frames_colour.gif "Rahmen: Farbe "){zoomable="yes"}

+++

## Beschreibung

Ein Rahmen kann mit einem Text versehen werden, der innerhalb des Rahmens platziert wird. Der Text wird links ausgerichtet und beginnt in der linken oberen Ecke des Rahmens. Verwenden Sie die [Description](#properties)-Eigenschaft des Rahmens, um diesen Text zu bearbeiten.

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### Standard

Der <b>Titel</b> wird in einer fetten Schrift angezeigt, die sich oben links im Rahmen befindet. Die Sichtbarkeit des Titels kann ein- oder ausgeschaltet werden.

Sein Format kann bei einer minimalen Bildschirmgröße gesperrt werden, sodass es beim Verkleinern des Grafen lesbar bleibt. Sie können dies tun, indem Sie die Option &quot;Rahmen titles&quot; in der <b>Information</b>-Dropdownliste der [Graphansicht](../../../../interface/the-graph-view/the-graph-view.md)-Symbolleiste aktivieren.

</td>
<td width="40%" style="border: 0;" valign="top">

![Rahmen (Standardbeschreibung)](frame.resources/graph-frames-descr.png "Rahmen (Standardbeschreibung)"){zoomable="yes"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### HTML-Formatierung

Der Text kann mithilfe von HTML-Tags in der **Description**-Eigenschaft des Rahmens formatiert werden. Die Formatierung muss aktiviert werden, indem die Schaltfläche ![](frame.resources/graph-frames_html-markup-button.png) **HTML-Markup** in derselben Eigenschaft verwendet wird.

</td>
<td width="40%" style="border: 0;" valign="top">

![Rahmen (HTML-formatierte Beschreibung)](frame.resources/graph-frames-descr-html.png "Rahmen (HTML-formatierte Beschreibung)"){zoomable="yes"}

</td>
</tr>
</table>

Sie können dieses Beispiel kopieren und in die Description-Eigenschaft des Rahmens einfügen, um diese Funktion selbst zu testen:

```
<h2>HTML formatting</h2>

<p>This is a description formatted using <b>HTML markup</b>.</p>

<p>Formattig text makes it more <i>pleasant</i>, <font color="#CC8822">impactful</font> and <code>clearly structured</code> for users.</p>

<p><img src="image_filepath">  Images are also supported! <sup>How nice!</sup></p>
```

Im Folgenden finden Sie eine Liste hilfreicher Tags zum Formatieren von Text:

+++ HTML von Formatierungstags

|                          |                                             |
|--------------------------|---------------------------------------------|
| Fett | `<b>...</b>` |
| Kursiv | `<i>...</i>` |
| Color | `<font color="#4A567C">...</font>` |
| Absatz | `<p>...</p>` |
| Zeilenumbruch | `<br>` |
| Überschriften | `<h1>...</h1>`, `<h2>...</h2>` usw. |
| Bild | `<img src="{path_to_image}">` |
| Hochstellen | `<sub>...</sub>` |
| Ungeordnete Liste (Aufzählungszeichen) | `<ul>   <li>...</li>   <li>...</li>  </ul>` |
| Geordnete Liste (Zahlen) | `<ol>   <li>...</li>   <li>...</li>  </ol>` |
| Code | `<code>...</code>` |


+++

## Integrationsregeln

Ein Objekt gilt als in einem Rahmen enthalten, wenn es seine Einschlussregel erfüllt. Diese Regeln variieren je nach Objekt und Sonderfall. Sie sind unten aufgeführt.

Das gelbe Symbol in jeder Abbildung stellt den Punkt oder Bereich dar, der vollständig innerhalb der Begrenzungen eines Rahmens liegen muss, damit ein Objekt in diesen Rahmen aufgenommen werden kann.

+++ Knoten

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Der **Mittelpunkt** wird verwendet.

Abzeichen, Verbindungen und Informationen, die unter dem Knoten angezeigt werden, werden ignoriert.

</td>
<td width="25%" style="border: 0;" valign="top">

![Rahmen-Einschluss: nodes](frame.resources/frame_inclusion_node.png "Rahmen-Einbindung: nodes")

</td>
</tr>
</table>

+++

+++ Angedockte Knoten

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Der **Mittelpunkt** des *Host*-Knotens wird verwendet.

Der Hostknoten ist der Knoten, an den ein Knoten angedockt ist.

Wenn mehrere Knoten in einer Kette angedockt sind, wird der Hostknoten des letzten angedockten Knotens für die gesamte Kette verwendet.

</td>
<td width="40%" style="border: 0;" valign="top">

![Rahmen-Einschluss: Knotenpunkte angedockt](frame.resources/frame_inclusion_node_docked.png "Rahmen einschließen: angedockte Knoten")

</td>
</tr>
</table>

+++

+++ Große Knoten

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Die Knoten können je nach Anzahl der Eingabe- oder Ausgabe-Verbindungen unterschiedliche Height aufweisen.

Wenn Verbindungen angezeigt oder ausgeblendet, hinzugefügt oder entfernt werden, wird das Height des Knotens von seinem *Mittelpunkt* aus angepasst.

</td>
<td width="25%" style="border: 0;" valign="top">

![Rahmen-Einschluss: Rahmen hoch](frame.resources/frame_inclusion_node_tall.png "Knoten einschließen: hohe Knoten")

</td>
</tr>
</table>

+++

+++ Punktknoten

Der **Mittelpunkt** des Punkts wird verwendet.\
Verbindungen, Portalsymbole und Namen werden ignoriert.

![Rahmen-Einschluss: Punktknoten](frame.resources/frame_inclusion_dot.png "Rahmen einschließen: Punktknoten")

+++

+++ Kommentare


<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Der **Mittelpunkt** des *Begrenzungsrahmens* des Kommentars (gelbe Kontur) wird verwendet.

Übergeordnete Kommentare folgen nicht den Einschlussregeln für Kommentare.\
Stattdessen wird der <b>Mittelpunkt</b> des *übergeordneten*-Knotens verwendet.

Abzeichen, Verbindungen und Informationen, die unter dem Knoten angezeigt werden, werden ignoriert.

</td>
<td width="50%" style="border: 0;" valign="top">

![Rahmen-Einschluss: comments](frame.resources/frame_inclusion_comment.png "Rahmen-Einbindung: Kommentare")

</td>
</tr>
</table>

![Rahmen-Einschluss: Übergeordnete Kommentare](frame.resources/frame_inclusion_comment_parented.png "Einschließen von Rahmen: übergeordnete Kommentare"){width="256px"}

+++

+++ Pins

Der **Tipp** des Nadel-Symbols wird verwendet.

![Rahmen-Einschluss: navigation Nadeln](frame.resources/frame_inclusion_pin.png "Rahmen einbeziehen: navigation Nadeln")

+++

+++ Rahmen

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Der **Begrenzungsrahmen** des verschachtelten Rahmens wird verwendet.

Das bedeutet, dass ein verschachtelter Rahmen vollständig innerhalb der Grenzen eines anderen Rahmens liegen muss, um in diesen aufgenommen zu werden.

Der Titel wird ignoriert.

</td>
<td width="40%" style="border: 0;" valign="top">

![Rahmen-Einschluss: geschachtelte Rahmen](frame.resources/frame_inclusion_frame.png "Einbindung von Rahmen: geschachtelte Rahmen")

</td>
</tr>
</table>

+++

## Größe an Inhalt anpassen

![Rahmen: Größe an Inhalt anpassen](frame.resources/graph-frames_fit-size-to-content.png "Rahmen: Größe an Inhalt anpassen")

Wenn du in deinem Graf Anpassungen vornimmst, wird ein Rahmen möglicherweise nicht mehr elegant an seinen Inhalt angepasst. In diesem Fall ist es möglich, die Position und die Größe des Rahmens automatisch so anzupassen, dass er sich an die Spanne seines Inhalts anpasst, mit einer Auffüllung von einer Zelle mit mittlerem Raster.

Klicken Sie dazu auf **RMB** in der Titel- oder Kopfzeile des Rahmens - siehe [Darstellung](#appearance) - und wählen Sie im Kontextmenü die Option <b>Größe an Inhalt anpassen</b>.

>[!NOTE]
>
> Die Option ist verfügbar, wenn mindestens *ein* Graf-Objekt die [Einschlussregeln](../../../../interface/the-graph-view/graph-items/frame/frame.md) des Rahmens erfüllt.

<table style="border: 0">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### Einpassen des Beschreibungstextes

Wenn der Rahmen eine Beschreibung hat, wird die zugehörige Spalte so angepasst, dass nach Möglichkeit ein leerer Bereich neben der Beschreibung verwendet wird.

Wenn kein eingeschlossenes Objekt in diesen Bereich passt, wird das Height des Rahmens entsprechend angepasst.

</td>
<td style="border: 0;" valign="top">

![Rahmen: Größe an Inhalt anpassen (mit Beschreibung)](frame.resources/graph-frames_fit-description.png "Rahmen: Größe an Inhalt anpassen (mit Beschreibung)")

</td>
</tr>
</table>

+++ Beispiel

![Rahmen: Größe an Inhalt anpassen (GIF)](frame.resources/graph-frames_fit-size-to-content.gif "Rahmen: Größe an Inhalt anpassen (GIF)"){width="80%" align="left" zoomable="yes"}

+++

## Automatisch erweitern

![Rahmen: Automatisch erweitern](frame.resources/graph-frames_auto-expand.png "Rahmen: Automatische Erweiterung")

Wenn der Graf wächst, müssen die Inhalte der Rahmen möglicherweise neu angeordnet werden. Die Knoten können sich verschieben, um Platz für Ergänzungen zu schaffen, oder die Inhalte müssen möglicherweise weiter voneinander entfernt werden, um die Lesbarkeit zu verbessern.

Um diese Anpassungen zu erleichtern, ist es möglich, einen Rahmen automatisch zu erweitern, wenn [eingeschlossene Objekte](#inclusion-rules) verschoben werden: Halten Sie <b>Umschalt</b> an einem beliebigen Punkt gedrückt, während Sie ein Objekt verschieben, damit die Begrenzungen des Rahmens automatisch angepasst werden, damit das Objekt innerhalb seiner Begrenzungen bleibt.

Dies gilt auch für Auswahlen, die mehrere Objekte enthalten können. In diesem Fall wird der Host-Rahmen jedes Objekts gleichzeitig angepasst.

Wenn ein Objekt nicht vollständig von den Begrenzungen des Rahmens umschlossen ist, aber trotzdem seine [Einschlussregel](#inclusion-rules) erfüllt, wird der Rahmen so angepasst, dass er es vollständig mit einer zusätzlichen Auffüllung von einer Mediumzelle umschließt, sobald die <b>Umschalttaste</b> gedrückt wird, sobald der Raster die --Taste gedrückt hat.

>[!NOTE]
>
> Während die Taste <b>Umschalt</b> während des Verschiebens gedrückt oder losgelassen werden kann, um die automatische Korrektur des Rahmens auszulösen oder abzubrechen, muss sie *gedrückt werden*, wenn der Vorgang abgeschlossen ist, um die Korrektur effektiv anzuwenden.

+++ Beispiel

![Rahmen: Automatisch erweitern (GIF)](frame.resources/graph-frames_auto-expand.gif "Rahmen: Automatisch erweitern (GIF)"){width="80%" align="left" zoomable="yes"}

+++

## Unabhängig mit Rahmen und Inhalten interagieren

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Halten Sie `Alt` (Windows, Linux) / `⌥` (macOS) gedrückt, bevor Sie einen Rahmen verschieben, um ihn unabhängig vom Inhalt zu verschieben.
Der Inhalt des Rahmens bleibt erhalten, während der Rahmen verschoben wird.

</td>
<td width="40%" style="border: 0;" valign="top">

![Rahmen: Nur Rahmen verschieben](frame.resources/graph-frames-move-frame-only.gif "Rahmen: Nur Rahmen verschieben"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Halten Sie `Alt` (Windows, Linux) / `⌥` (macOS) gedrückt, bevor Sie ein Auswahlrechteck zeichnen, um den Rahmen in der Auswahl zu ignorieren.\
Nur der Inhalt des Rahmens wird der Auswahl hinzugefügt.

</td>
<td width="40%" style="border: 0;" valign="top">

![Rahmen: Nur Inhalt mit dem Auswahlrechteck auswählen](frame.resources/graph-frames-marquee-select-content-only.gif "Rahmen: Nur Inhalt mit Auswahlrechteck auswählen"){zoomable="yes"}

</td>
</tr>
</table>
