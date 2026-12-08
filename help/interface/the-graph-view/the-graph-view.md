---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/interface/the-graph-view.html"
breadcrumb-title: ""
description: Erfahren Sie, wie Sie die Graphansicht in Substance 3D Designer zum Erstellen und Bearbeiten knotenbasierter Material-Graf verwenden.
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Graphansicht
user-guide-description: ""
user-guide-title: ""
source-git-commit: a4c2e2345b8c0a83ad95ebf3a88dedb2867e878c
workflow-type: tm+mt
source-wordcount: '3778'
ht-degree: 0%
---

# Graphansicht

Auf dieser Seite wird das Graphansicht-Dock von Substance 3D Designer angezeigt.

Die Graphansicht ist das Hauptfenster von [Substance 3D Designer](https://www.adobe.com/de/products/substance3d-designer.html), in dem Sie Ihre Grafen erstellen und bearbeiten. Die Graphansicht umfasst zwei Hauptbereiche: eine Symbolleiste am oberen Rand, die einen schnellen Zugriff auf bestimmte Funktionen sowie auf den Knotenbereich ermöglicht, in dem Graf platziert sind.

Die Graphansicht wird für alle Graf-Typen verwendet, unterscheidet sich jedoch leicht zwischen [Substance-Grafen](../../compositing-graphs/substance-compositing-graphs.md), [Funktions-Grafen](../../function-graphs/function-graphs.md) und [FX-Map-Grafen](../../function-graphs/fxmaps/fxmaps.md), hauptsächlich im Symbolleistenbereich.

## Navigation im Viewport

Die Navigation zum Graf kann mithilfe der folgenden Aktionen erfolgen:

+++ Schwenken

Verwenden Sie <b>MMB / Strg+RMB</b>, um die Graphansicht zu verschieben. Verwenden Sie auf einem Trackpad (nur macOS) <b>Wischen mit zwei Fingern</b>.

![Schwenken in der Graphansicht](the-graph-view.resources/navigating-pan.gif "Schwenken in der Graphansicht"){width="512px"}

+++

+++ Zoom

Verwenden Sie <b>MouseWheel/Alt + RMB</b>, um an der Cursorposition in der Graphansicht zu zoomen. Verwenden Sie auf einem Trackpad (nur macOS) <b>Zwei Finger zusammenziehen/Zwei Finger wischen, während Sie Befehl</b> gedrückt halten.

![Einzoomen der Graphansicht](the-graph-view.resources/navigating-zoom.gif "Einzoomen der Graphansicht"){width="512px"}

>[!NOTE]
>
> Zoomrichtung
> 
> Jede der Zoommethoden ist invers:
> 
> * Das Mausrad nach oben *zieht* die Graphansicht näher
> * Alt+RMB und nach oben ziehen *schiebt* die Graphansicht weg
> 
> Die Zoomrichtung kann in den [Voreinstellungen](../../interface/preferences-window/preferences-window.md) umgekehrt werden.

+++

+++ Fokus

Konzentrieren Sie sich mit der Taste <b>F</b> auf den/die ausgewählten Knoten bzw. den gesamten Graf, falls nichts ausgewählt ist.
Verknüpfungen werden ignoriert: Nur Knoten werden im Rahmen berücksichtigt.

![Fokussieren in der Graphansicht](the-graph-view.resources/navigating-focus.gif "Fokussieren in der Graphansicht"){width="512px"}

+++

+++ Nadeln der Navigation

Sie können mithilfe der <b>Navigations-Nadeln </b> mit der <b>F2-Taste</b> zu wichtigen Teilen des Grafen springen. Siehe [Graf-Elemente](#graph-items) unten[.](../../interface/the-graph-view/graph-items/graph-items.md)

![Navigations-Nadeln in der Graphansicht verwenden](the-graph-view.resources/navigating-pins.gif "Navigations-Nadeln in der Graphansicht verwenden"){width="512px" zoomable="yes"}

+++

## Verschieben von Objekten

Klicken Sie auf LMB für ein Objekt (d. h. einen Graf oder ein Knotenelement), halten Sie den Mauszeiger gedrückt und ziehen Sie ihn, um <b>einen Knoten</b> um den Graf zu verschieben. Wenn mehrere Objekte ausgewählt sind, werden alle ausgewählten Objekte zusammen mit dem Objekt unter dem Cursor verschoben.

Wenn der Cursor <b> beim Verschieben von Objekten einen Rand </b> der Graphansicht erreicht, wird die Ansicht in Cursorrichtung verschoben. Beachten Sie, dass das Schwenken schneller ist, wenn sich der Cursor weiter vom Rahmen entfernt.\
Dies gilt auch für das Zeichnen von Auswahlfeldern über Graphansichten hinweg.

Standardmäßig werden Objekte <b> beim Verschieben an den Raster </b> einrasten. Halten Sie beim Verschieben von Objekten die Strg-Taste (Windows) bzw. die ⌘-Taste (macOS) gedrückt, um diese einrasten zu deaktivieren.

## Graphenelemente

Es stehen mehrere Knotenobjekte zur Verfügung, die das Organisieren und Navigieren des Grafen erleichtern, insbesondere wenn er sich zu einem komplexen Helfer-Netzwerk auswächst, das das Lesen erschweren kann:

* Mit <b>Punktknoten</b> können Sie Verbindungen umleiten und zusammenführen. Sie können als <b>Portale</b> verwendet werden, um lange oder unhandliche Verbindungen auszublenden.
* Mit <b>Rahmen</b> können Sie Knoten mit einem sichtbaren Titel und einer Farbcodierung gruppieren.
* Mit <b>Kommentaren</b> können Sie den Zweck eines Knotens oder einer Knotengruppe verfolgen und andere hilfreiche Anmerkungen machen.
* <b>Die Nadeln für die Navigation</b> ermöglichen den schnellen Sprung zu den Zielpunkten im Graf.

>[!NOTE]
>
> Weitere Informationen finden Sie im Abschnitt [Graf items](../../interface/the-graph-view/graph-items/graph-items.md) dieser Dokumentation.

## Kontextmenü für Graf

Wenn Sie auf RMB im leeren Bereich im Graf klicken, wird ein Kontextmenü angezeigt, das die folgenden Optionen enthalten kann:

| Option | Beschreibung |
|---|---|
| **Knoten hinzufügen** | Öffnen Sie das Knotenmenü, um einen Knoten zum Graf hinzuzufügen. |
| **Kommentar hinzufügen** | Fügen Sie ein nicht übergeordnetes [Comment](../../interface/the-graph-view/graph-items/graph-items.md)-Graf-Objekt hinzu. |
| **Rahmen hinzufügen** | Fügen Sie ein [Rahmen](../../interface/the-graph-view/graph-items/graph-items.md)-Graf-Objekt hinzu. |
| **Nadel hinzufügen** | Fügen Sie ein [Nadel](../../interface/the-graph-view/graph-items/graph-items.md)-Graf-Objekt hinzu. |
| **Punktknoten hinzufügen** | Fügen Sie einen [Punkt](../../interface/the-graph-view/graph-items/graph-items.md)-Knoten hinzu. |
| **Anzeigen von Ausgaben in der 3D-Ansicht** | Weisen Sie alle Ausgaben des Grafen einem Material in der [3D-Ansicht](../../interface/3d-view/3d-view.md) zu, indem Sie die entsprechenden Verwendungen zuweisen. Siehe [Interaktion mit der 3D-Ansicht](#interacting-with-the-3d-view) weiter unten. |
| **Ausgaben in der 3D-Ansicht zurücksetzen und anzeigen** | Setzen Sie ein Material in der [3D-Ansicht &#x200B;](../../interface/3d-view/3d-view.md) zurück und weisen Sie diesem Material alle Ausgaben des Grafen zu, indem Sie die Verwendungsarten abgleichen. Siehe [Interaktion mit der 3D-Ansicht](#interacting-with-the-3d-view) weiter unten. |
| **Ausgabe in 2D-Ansicht anzeigen** | Zeigen Sie eine der Ausgaben des Grafen in der [2D-Ansicht](../../interface/2d-view/2d-view.md) an. Siehe [Interaktion mit den 2D-Ansichten](#interacting-with-the-2d-view) weiter unten. |
| **Miniaturansichten von Knoten berechnen** | Lösen Sie die Berechnung des Ergebnisses aller Knoten im Graf aus, die im [Bildcache](../../interface/preferences-window/preferences-window.md) gespeichert werden, und verwenden Sie deren erste Ausgabe als Miniaturansicht. |
| **Miniaturansichten der Knoten löschen** | Löschen Sie den [Bildcache](../../interface/preferences-window/preferences-window.md), der das Ergebnis aller Graf im Knoten enthält, wodurch wiederum die Miniaturansichten des Knotens gelöscht werden. |
| **Paket speichern** | Speichern Sie das Paket, das diesen Graf enthält. |
| **Einfügen** | Fügen Sie die aktuell in die Zwischenablage kopierten Knoten an der Cursorposition ein, einschließlich der Upstream-Verbindungen. Befindet sich der Cursor nicht im Viewport &quot;Graphansicht&quot;, werden die Knoten in der Mitte des Viewports platziert. |
| **Einfügen ohne Verknüpfung** | Fügen Sie die aktuell in die Zwischenablage kopierten Knoten an der Cursorposition ein (mit Ausnahme der Verbindungen, die der Cursor stromaufwärts hat). Befindet sich der Cursor nicht im Viewport &quot;Graphansicht&quot;, werden die Knoten in der Mitte des Viewports platziert. |
| **Alle auswählen** | Wählen Sie alle Knoten im Graf aus. |
| **Vorherige Nadel** | Navigieren Sie zum vorherigen [Nadel](../../interface/the-graph-view/graph-items/graph-items.md)-Objekt im Graf. |
| **Nächste Nadel** | Navigieren Sie zum nächsten [Nadel](../../interface/the-graph-view/graph-items/graph-items.md)-Objekt im Graf. |
| **Auswahl kopieren** | Kopieren Sie die ausgewählten Knoten, Verbindungen und Parameterwerte in die Zwischenablage. |
| **Auswahl löschen** | Löschen Sie die ausgewählten Knoten. |
| **Löschen und erneutes Verknüpfen von** | Löschen Sie die ausgewählten Knoten und ersetzen Sie sie durch direkte Verbindungen von den Upstream-Knoten zu den Downstream-Knoten, wenn möglich. |
| **Auswahl duplizieren** | Duplizieren Sie die markierten Knoten im selben Graf, einschließlich ihrer Upstream-Verbindungen, an der Cursorposition. Befindet sich der Cursor nicht im Viewport &quot;Graphansicht&quot;, werden die Knoten in der Mitte des Viewports platziert. |
| **Auswahl ohne Verknüpfung duplizieren** | Duplizieren Sie die markierten Knoten im selben Graf an der Cursorposition, mit Ausnahme der Upstream-Verbindungen. Befindet sich der Cursor nicht im Viewport &quot;Graphansicht&quot;, werden die Knoten in der Mitte des Viewports platziert. |
| **Upstream-Knoten auswählen** | Wählen Sie alle Knoten vor den ausgewählten Knoten aus. |
| **Downstream-Knoten auswählen** | Wählen Sie alle Knoten unterhalb der ausgewählten Knoten aus. |
| **Links austauschen** | Vertauschen Sie die Verbindungen zwischen den ausgewählten Eingangs- und Ausgangspaaren.<br><br>Nur verfügbar, wenn die Auswahl zwei Verknüpfungen oder drei Knoten enthält, von denen zwei Knoten mit Eingängen desselben dritten Knotens verbunden sind. |
| **Knoten/Auswahl deaktivieren** | Deaktivieren Sie die ausgewählten Knoten, damit sie keine Auswirkungen auf das Streamergebnis haben. Siehe **Deaktivieren von Knoten** weiter unten. |

## Arbeiten mit Knoten

Graf sind in erster Linie Gefäße für Knotenpunkte, die Daten aufnehmen, generieren und ändern und dann als Ergebnis des Grafen ausgeben können. Die Verwendung von Knoten umfasst die folgenden Konzepte und Aktionen.

### Erstellen und Verwalten von Knoten

Graf können auf 5 verschiedene Arten in Graf platziert werden, unabhängig vom Knotentyp:

+++ Aus der Knotensymbolleiste

Klicken Sie auf ein Symbol in der <b>Knotensymbolleiste</b> oder ziehen Sie es von einem Symbol. Nur [Elementare Knoten](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md) können auf diese Weise platziert werden.

![Erstellen von Elementaren Knoten aus der Symbolleiste](the-graph-view.resources/node-creation-toolbar.gif "Erstellen von Elementaren Knoten aus der Symbolleiste"){width="512px" zoomable="yes"}

+++

+++ Knotenaktion hinzufügen

Klicken Sie mit der rechten Maustaste auf einen leeren Bereich des Grafen und wählen Sie <b>Knoten hinzufügen</b>. Nur [Elementare Knoten](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md) können auf diese Weise platziert werden.

![Erstellen von Elementaren Knoten durch Rechtsklick auf den Graf](the-graph-view.resources/node-creation-rightclick.gif "Erstellen von Elementaren Knoten durch Rechtsklick auf den Graf"){width="512px" zoomable="yes"}

+++

+++ Aus der Bibliothek

Ziehen Sie eine Miniaturansicht aus der <b>Bibliotheksansicht</b> in die Graphansicht. Diese Methode funktioniert für [alle Knotentypen, einschließlich Knoteninstanzen](../../compositing-graphs/nodes-reference-for-com/node-library/node-library.md).

![Erstellen von Knoten aus der Bibliothek](the-graph-view.resources/node-creation-library.gif "Erstellen von Knoten aus der Bibliothek"){width="512px" zoomable="yes"}

+++

+++ Knotenmenü

Drücken Sie <b>Leertaste</b>, um auf das <b>Knotenmenü</b> zuzugreifen.

![Erstellen von Knoten mit dem Leertaste-Menü](the-graph-view.resources/node-creation-spacebar.gif "Erstellen von Knoten mit dem Leertaste-Menü"){width="512px" zoomable="yes"}

+++

+++ Tastaturbefehle

Verwenden Sie den <b>Tastaturknoten</b>, der einem Tastaturbefehl zugeordnet ist. Die Zuordnung wird im Fenster &quot;[Voreinstellungen&quot; &quot;](../../interface/preferences-window/preferences-window.md)&quot; durchgeführt.

Der Knoten wird an der Cursorposition in der Graphansicht erstellt.\
Wenn sich der Cursor außerhalb des Viewports befindet, wird der Knoten in der Mitte des Viewports erstellt.

![Knoten mit Tastaturbefehlen erstellen](the-graph-view.resources/node-creation-shortcuts.gif "Knoten mit Tastaturbefehlen erstellen"){width="512px"}

+++

Wenn bei der Auswahl eines anderen Knotens ein Knoten platziert wird, versucht Designer, den neuen Knoten automatisch mit dem alten Knoten zu verbinden.\
Durch diese automatische Verbindung wird der neue Knoten &quot;*&quot; nach &quot;*&quot; immer in den Textfluss eingefügt.

Das Entfernen von Knoten kann auf zwei Arten erfolgen, je nachdem, wie ein verlorener Link behandelt werden soll:

+++ Löschen

Wählen Sie einen Knoten aus, und drücken Sie <b>Löschen</b>, oder klicken Sie mit der rechten Maustaste und wählen Sie <b>Auswahl löschen</b>. Dadurch werden alle bestehenden Verbindungen unterbrochen, was zu Funktionsstörungen führen kann.

![Knoten löschen](the-graph-view.resources/node-deletion-delete.gif "Knoten löschen"){width="512px"}

+++

+++ Löschen und erneut verknüpfen

Wählen Sie einen Knoten aus, und drücken Sie die <b>Rücktaste</b>, oder klicken Sie mit der rechten Maustaste und wählen Sie <b>Löschen und erneut verknüpfen</b>. Dies versucht, Verknüpfungen zu halten, wenn möglich, und verhindert fehlerhafte Funktionen.

![Knoten löschen und erneut verknüpfen](the-graph-view.resources/node-deletion-backspace.gif "Knoten löschen und erneut verknüpfen"){width="512px" zoomable="yes"}

+++

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

### Knotenmenü

Durch Drücken von <b>Leertaste</b> in der Graphansicht wird das Knotenmenü angezeigt.

Dieses Menü bietet über eine Suchoberfläche Zugriff auf alle Knoten in der [Bibliothek](../../interface/the-library/the-library.md) und lässt Ihre bevorzugten Knoten an oberster Stelle in der Liste erscheinen.

Sie können die Pfeiltasten verwenden, um die Suchergebnisse zu durchsuchen. Die Liste *Schleifen*, sodass die Verwendung der Pfeiltaste &quot;Nach oben&quot; für das erste Element zum letzten Element führt.

Die Suche ist *fuzzy*, was bedeutet, dass kleine Unterschiede im Suchbegriff verzeiht werden. Beispiel: &quot;Farbe&quot; vs. &quot;Farbe&quot;, &quot;Normalisieren&quot; vs. &quot;Normalisieren&quot; usw.

Wenn ein *einzelner*-Graf im Knoten ausgewählt ist oder das Knotenmenü durch Ziehen einer Knotenknoten-Verbindung gestartet wird, werden die Suchergebnisse automatisch *gefiltert*, basierend auf dem Ausgabetyp.\
Für eine Ausgabe vom Typ &quot;Graustufen&quot; werden beispielsweise nur Knoten mit einer [primären Eingabe](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) vom Typ &quot;Graustufen&quot; aufgelistet.

</td>
<td width="33.33%" style="border: 0;" valign="top">

![Graphansicht: Knotenmenü](the-graph-view.resources/graph-node-menu_fuzzy-search.png "Graphansicht: Knotenmenü ")

</td>
</tr>
</table>

### AUSWÄHLEN VON KNOTEN

Sie können einen oder mehrere Knoten auswählen, um sie zu kopieren, zu löschen, sie im Graf zu verschieben usw.

Um einen *einzelnen*-Knoten auszuwählen, platzieren Sie den Cursor auf dem Knoten und klicken Sie auf &quot;LMB&quot;.

Zum Auswählen von *mehreren* Knoten stehen die folgenden Methoden zur Verfügung:

+++ Eins nach dem anderen

![Knoten einzeln auswählen](the-graph-view.resources/node-selection-onebyone.gif "Knoten einzeln auswählen"){width="512px"}

Halten Sie <b>Strg</b> gedrückt und klicken Sie dann auf <b>LMB</b> auf Knoten. Nicht ausgewählte Knoten werden *der Auswahl hinzugefügt*, während ausgewählte Knoten *aus der Auswahl entfernt* werden.

+++

+++ Auswahlfeld

Klicken Sie auf <b>LMB</b> auf einen leeren Bereich im Graf, *halten Sie den Mauszeiger gedrückt und ziehen Sie*, um ein Auswahlfeld zu zeichnen. Knoten *, die mindestens teilweise* im Feld enthalten sind, werden beim Freigeben von LMB ausgewählt.

![Auswählen von Knoten mit einem Auswahlfeld](the-graph-view.resources/node-selection-box.gif "Auswählen von Knoten mit einem Auswahlfeld"){width="512px" zoomable="yes"}

+++

+++ Upstream 

Klicken Sie auf <b>RMB</b> auf einem Knoten, und wählen Sie die Option <b>Upstream-Knoten auswählen</b> aus: Der Knoten und alle Knoten, die Teil von Datenströmen sind, die mit den *Eingängen* des Knotens verbunden sind, werden ausgewählt.

![Upstream-Knoten auswählen](the-graph-view.resources/node-selection-upstream.gif "Upstream-Knoten auswählen"){width="512px" zoomable="yes"}

+++

+++ Downstream

Klicken Sie auf <b>RMB</b> auf einem Knoten, und wählen Sie die Option <b>Downstream-Knoten auswählen</b> aus: Der Knoten und alle Knoten, die Teil von Streams sind, die mit den *Ausgaben* des Knotens verbunden sind, werden ausgewählt.

![Downstream-Knoten auswählen](the-graph-view.resources/node-selection-downstream.gif "Downstream-Knoten auswählen"){width="512px" zoomable="yes"}

+++

### Kontextmenü des Knotens

Wenn Sie auf RMB auf einem Knoten klicken, wird ein Kontextmenü angezeigt, das die folgenden Optionen enthalten kann:

| Option | Beschreibung |
|---|---|
| **Ausgabe in 2D-Ansicht anzeigen** | Zeigen Sie eine der Ausgaben des Knotens in der [2D-Ansicht](../../interface/2d-view/2d-view.md) an. Siehe [Interaktion mit den 2D-Ansichten](#interacting-with-the-2d-view) weiter unten. |
| **In 3D-Ansicht anzeigen** | Weisen Sie alle Ausgaben des Knotens einem Material in [3D-Ansicht](../../interface/3d-view/3d-view.md) zu, indem Sie die entsprechenden Verwendungen zuweisen. Siehe [Interaktion mit der 3D-Ansicht](#interacting-with-the-3d-view) weiter unten. |
| **Zurücksetzen und in 3D-Ansicht anzeigen** | Setzen Sie ein Material in der [3D-Ansicht &#x200B;](../../interface/3d-view/3d-view.md) zurück, und weisen Sie diesem Material alle Ausgaben des Knotens zu, indem Sie die entsprechenden Verwendungen zuweisen. Siehe [Interaktion mit der 3D-Ansicht](#interacting-with-the-3d-view) weiter unten. |
| **Ausgabe in 3D-Ansicht anzeigen** | Weisen Sie einem Material in der [3D-Ansicht](../../interface/3d-view/3d-view.md) eine bestimmte Knotenausgabe zu, indem Sie die Verwendung abgleichen.<br><br>Verfügbar für [Knoten der Grapheninstanz &#x200B;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md). |
| **Kommentar hinzufügen** | Erstellen Sie ein [Comment](../../interface/the-graph-view/graph-items/graph-items.md)-Knotenobjekt, und überordnen Sie es diesem Graf. |
| **Rahmen hinzufügen** | Erstellen Sie ein [Rahmen](../../interface/the-graph-view/graph-items/graph-items.md)-Knotenobjekt, und passen Sie es an die ausgewählten Graf an. |
| **Informationen in die Zwischenablage kopieren** | Kopieren Sie die eindeutige Identifizierung (UID) des Knotens in die Zwischenablage. |
| **Parameter Gelegt** | Das Dialogfeld &quot;[Knotenparameter Gelegt](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)&quot; für diesen Knoten anzeigen. |
| **Erstellen** | Erstellen Sie Eingabe- und/oder Ausgabeknoten für jeden der Ein- und/oder Ausgänge dieses Knotens.<br><br>Verfügbar für [Knoten der Grapheninstanz &#x200B;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md). |
| **Verweis öffnen** | Laden Sie den Graf [, auf den dieser Knoten &#x200B;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) verweist, als separate Registerkarte für die Graphansicht.<br><br>Verfügbar für [Knoten der Grapheninstanz &#x200B;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md). |
| **Verweis im Kontext öffnen** | Laden Sie den Graf &quot;[&quot;, auf den dieser Knoten &quot;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)&quot; verweist, im Kontext des aktuellen Grafen als Breadcrumb auf der Registerkarte &quot;Vorhandene Graphansicht&quot;.<br><br>Verfügbar für [Knoten der Grapheninstanz](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md), wenn **In-Kontext-Bearbeitung aktivieren** in [Voreinstellungen](../../interface/preferences-window/preferences-window.md) aktiviert ist. |
| **Graf aus Auswahl erstellen** | Kopieren Sie die ausgewählten Knoten in einen neuen Graf. |
| **Auswahl kopieren** | Kopieren Sie die ausgewählten Knoten, Verbindungen und Parameterwerte in die Zwischenablage. |
| **Auswahl löschen** | Löschen Sie die ausgewählten Knoten. |
| **Löschen und erneutes Verknüpfen von** | Löschen Sie die ausgewählten Knoten und ersetzen Sie sie durch direkte Verbindungen von den Upstream-Knoten zu den Downstream-Knoten, wenn möglich. |
| **Auswahl duplizieren** | Duplizieren Sie die ausgewählten Knoten im selben Graf, einschließlich ihrer Upstream-Verbindungen. |
| **Auswahl ohne Verknüpfung duplizieren** | Duplizieren Sie die ausgewählten Knoten im selben Graf, mit Ausnahme der Upstream-Verbindungen. |
| **Upstream-Knoten auswählen** | Wählen Sie alle Knoten vor den ausgewählten Knoten aus. |
| **Downstream-Knoten auswählen** | Wählen Sie alle Knoten unterhalb der ausgewählten Knoten aus. |
| **Link austauschen** | Vertauschen Sie die Verbindungen zwischen den ausgewählten Eingangs- und Ausgangspaaren.<br><br>Verfügbar, wenn die Auswahl zwei Verknüpfungen enthält. |
| **Knoten/Auswahl deaktivieren** | Deaktivieren Sie den oder die ausgewählten Knoten, damit sie keine Auswirkungen auf das Streamergebnis haben. Siehe **Deaktivieren von Knoten** weiter unten. |

>[!IMPORTANT]
>
> Wenn auf *RMB* geklickt wurde, wenn der Cursor *über einem Knoten* platziert wird, zielen mehrere dieser Kontextmenüoptionen auf den Knoten *that* ab, unabhängig davon, ob andere Knoten derzeit *ausgewählt* im Graf sind.
> 
> Für ein einheitlich vorhersagbares Ergebnis empfiehlt es sich daher, den Cursor immer über dem Knoten zu platzieren, der Teil der Auswahl ist, die Sie tatsächlich mit einer kontextbezogenen Menüaktion anvisieren möchten.

### Knoten verbinden

Die *-Ausgabeknoten* eines Knotens A können mit der *-Eingabeknoten-Verbindung* eines anderen Knotens B verbunden werden, was dazu führt, dass Verbindung B die von A ausgegebenen Daten zur Durchführung ihrer Berechnungen verwendet.

>[!NOTE]
>
> Alle Verbindungen eines Knotens müssen unbedingt mit *nicht* verbunden sein. Lässt man die Verbindungen offen, führt dies zu Folgendem:
> 
> * für eine *Eingabe*-Verbindung: der Knoten auf einen Standardwert zurückgreift, der für diese Eingabe festgelegt wurde;
> * für eine *Ausgabe*-Verbindung: Die Daten werden ignoriert und verworfen, wenn der Graf berechnet wird.

Sie können <b>einen neuen Link erstellen</b>, indem Sie auf LMB in jeder dieser Verbindungen in *beliebiger Reihenfolge* klicken.

![Knoten verbinden](the-graph-view.resources/links-create.gif "Knoten verbinden"){width="512px" zoomable="yes"}

Wenn ein Knoten B erstellt wird, während ein Knoten A ausgewählt ist, wird außerdem der *erste Ausgang* von Knoten A automatisch mit dem *primären Eingang* von Knoten B verbunden.

![Automatische Verbindung zur primären Eingabe](the-graph-view.resources/links-primaryinput.gif "Automatische Verbindung zur primären Eingabe"){width="512px" zoomable="yes"}

Die folgenden Vorgänge können für *vorhandene* Links ausgeführt werden:

+++ Löschen

Löschen Sie Verknüpfungen, indem Sie entweder auf <b>LMB</b> auf den Link klicken und *Löschen*<b>, </b> drücken, oder indem Sie bei gedrückter Alt-Taste auf eine beliebige Verbindung mit Verknüpfungen klicken. Wenn Sie bei gedrückter Alt-Taste klicken, werden alle Verknüpfungen auf dieser Verbindung gelöscht.

![Links löschen](the-graph-view.resources/links-delete.gif "Links löschen"){width="512px"}

+++

+++ Duplizieren

Duplizieren Sie Links, indem Sie <b>Strg</b> gedrückt halten, auf <b>LMB</b> auf einer Verbindung klicken und den Cursor ziehen. Klicken Sie auf LMB auf einer anderen Verbindung, um den Link zu verbinden.

![Links duplizieren](the-graph-view.resources/links-duplicate.gif "Links duplizieren"){width="512px"}

+++

+++ Verschieben

Links können abgerufen und von einer Verbindung zu einer anderen verschoben werden, indem Sie <b>Umschalt</b> gedrückt halten, auf <b>LMB</b> auf einer Verbindung klicken und den Cursor ziehen. Klicken Sie auf <b>LMB</b> auf einer anderen Verbindung, um den Link zu verbinden.

![Verschieben von Links](the-graph-view.resources/links-move.gif "Verschieben von Links"){width="512px"}

+++

### Deaktivieren von Knoten

>[!NOTE]
>
> Dies gilt nur für [Substance-Graf](../../compositing-graphs/substance-compositing-graphs.md).

Knoten können deaktiviert werden, sodass sie *keine Auswirkungen* im Graf haben, aber nicht getrennt oder gelöscht werden müssen.

Deaktivierte Knoten verhalten sich wie folgt:

* Sie werden mit dem Kennzeichen ![](the-graph-view.resources/graph-badge-disabled.png) <b>Deaktiviert</b>, einem *gestrichelten Umriss* und einem inneren Link *Umleitung* anstelle einer Miniaturansicht angezeigt.
* Die Knoten geben die empfangenen Daten in ihrer *Haupteingabe* aus.
* Deaktivierte Knoten können *verkettet* werden.
* Ihre Eigenschaften und Verbindungen sind *nicht geändert*;
* Der deaktivierte Status lautet *Gespeichert* und bleibt sitzungsübergreifend erhalten.
* Beim Veröffentlichen in SBSAR berücksichtigt die resultierende Datei ** den deaktivierten Status der Knoten - d. h., was Sie sehen, ist das, was Sie erhalten.

Sie können einen Knoten oder eine Gruppe ausgewählter Knoten deaktivieren, indem Sie den Tastaturbefehl <b>Umschalt+D</b> verwenden oder indem Sie mit der rechten Maustaste in den Graf klicken und im Kontextmenü die Option <b>Knoten deaktivieren/Auswahl deaktivieren</b> auswählen.

![Knoten deaktivieren](the-graph-view.resources/node-disabling.gif "Knoten deaktivieren"){width="512px"}

>[!IMPORTANT]
>
> Nur Knoten, die den folgenden Kriterien entsprechen, können deaktiviert werden:
> 
> * Der Knoten hat mindestens *eine Eingabe*.
> * Der Knoten hat nur *eine Ausgabe*.
> * Die *Typen* der Haupteingabe und der Ausgabe müssen *übereinstimmen* - d. h. Graustufen zu Graustufen, Farbe zu Farbe.
> * Alle ausgewählten Knoten müssen den Status &quot;*Gleich&quot; aufweisen* - d. h. alle müssen aktiviert sein, für ihre Aktivierung gilt die gleiche Regel.

## Interaktion mit der 2D-Ansicht

>[!NOTE]
>
> Dies gilt nur für [Substance-Graf](../../compositing-graphs/substance-compositing-graphs.md).

Um eine Knotenausgabe in [2D-Ansicht](../../interface/2d-view/2d-view.md) anzuzeigen, doppelklicken Sie auf LMB auf einem Knoten, oder klicken Sie auf RMB auf dem Knoten, und wählen Sie im Kontextmenü die Option [Ausgabe in 2D-Ansicht](#interacting-with-the-2d-view) anzeigen aus. Wenn der Knoten mehr als eine Ausgabe hat, wählen Sie die gewünschte Ausgabe im Untermenü.

Sie können alle Graphausgaben in den 2D-Ansichten anzeigen, indem Sie auf RMB in einem leeren Bereich in der [Graphansicht](https://substance3d.adobe.com/) klicken und die Option [Ausgabe in 2D-Ansicht](#interacting-with-the-2d-view) anzeigen im Kontextmenü auswählen. Wenn der Graf mehrere Ausgaben hat, wählen Sie die gewünschte Ausgabe im Untermenü.

## Interaktiv mit der 3D-Ansicht arbeiten

>[!NOTE]
>
> Dies gilt nur für [Substance-Graf](../../compositing-graphs/substance-compositing-graphs.md).

Um eine Knotenausgabe in der [3D-Ansicht](../../interface/3d-view/3d-view.md) anzuwenden, klicken Sie auf RMB für einen Knoten und wählen Sie im Kontextmenü die Option <b>In 3D-Ansicht</b> anzeigen. Wenn der Knoten mehr als eine Ausgabe hat, wählen Sie die gewünschte Ausgabe im Untermenü. Wählen Sie dann einen Zielkanal des Shader aus, der derzeit in der 3D-Ansicht verwendet wird.

(*[Nur Substance-Graf](../../compositing-graphs/substance-compositing-graphs.md)*) Sie können alle Graphausgaben in der 3D-Graphansicht anwenden, indem Sie auf RMB in einem leeren Bereich in der 3D-Ansicht klicken und im Kontextmenü die Option <b>Ausgaben in 3D-Ansicht anzeigen</b> auswählen. Stellen Sie sicher, dass mindestens ein [Ausgabeknoten](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) im Graf vorhanden ist und dass er [ordnungsgemäß eingerichtet ist](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md).

## Symbolleisten

>[!NOTE]
>
> Die vollständige Liste gilt nur für [Substance-Graf](../../compositing-graphs/substance-compositing-graphs.md). Andere Graf-Typen verfügen über einen *eingeschränkten Satz* dieser Optionen.

### Graf-Tools

Die Hauptsymbolleiste befindet sich in jedem Graf-Typ und bietet allgemeine Funktionen sowie Umschalter für die Sichtbarkeit der anderen Symbolleisten. Sie finden diese Funktionen:

![](the-graph-view.resources/graphtools-focusselection.png) **Fokusauswahl** (F)\
Fokusansicht auf Auswahl oder auf die gesamte Szene, wenn die Auswahl leer ist.

![](the-graph-view.resources/graphtools-resetzoom.png) **Zoom zurücksetzen** (Z)\
Bringen Sie den aktuellen Zoomfaktor auf seinen Standardstatus zurück und zentrieren Sie die Ansicht in der Mitte des Grafen. Das kann ein- oder auszoomen bedeuten.

![](the-graph-view.resources/graphtools-exportview.png) **Graphansicht exportieren**\
</b>Exportiert den gesamten Graf mit einer Auflösung von 1:1 als Bild. Nützlich, um einen Screenshot Ihres gesamten Grafen zu teilen.

![](the-graph-view.resources/graphtools-nodeinfo.png) **Knoteninformationen**\
*- Verbindung anzeigen:* Schaltet die Anzeige des Namens für jede einzelne Verbindung auf einem Knoten um.\
*- Knotenabzeichen anzeigen:* Schaltet die Knotenabzeichen auf allen Knoten um.\
*- Knotengröße anzeigen:* Schaltet die Knotenauflösung um ([nur Substance-Graf](../../compositing-graphs/substance-compositing-graphs.md)).\
*- Anzeigedauer:* Schaltet die Anzeige von Millisekunden-Zeitangaben für jeden Knoten um ([nur Substance-Graf](../../compositing-graphs/substance-compositing-graphs.md)).\
*- Textskalierung beim Auszoomen begrenzen:* Der Graf von [Textelementen](../../interface/the-graph-view/graph-items/graph-items.md) bleibt auf einer konstanten Bildschirmgröße über einen Zoomschwellenwert hinaus, wodurch der Text beim Auszoomen klar erkennbar bleibt.

![](the-graph-view.resources/image2020-6-26-16-26-52.png) **Knotensuche** (Strg+F)\
Aktiviert ein Tool, um freigelegte Parameter, Knoten und andere Variablen im Graf zu finden. Weitere Informationen finden Sie auf der [dedizierten Seite](../../interface/the-graph-view/node-finder/node-finder.md).

![](the-graph-view.resources/graphtools-highlightflow.png) **Textfluss hervorheben**\
Markieren Sie alle Knoten, die vor oder nach dem aktuell ausgewählten Knoten verbunden sind. Gut zum Nachzeichnen eines komplexen Knotenpfads.

![](the-graph-view.resources/graphtools-nodepalette.png) **Node-Palette**\
Blendet die Knotensymbolleiste ein bzw. aus (siehe unten).

![](the-graph-view.resources/graphtools-rectanglelinks.png) **Rechteckverknüpfungen**\
Wechseln Sie zwischen abgerundeten oder rechteckigen Verknüpfungen zwischen Knoten. Nicht verfügbar für [FX-Maps.](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)

![](the-graph-view.resources/graphtools-nodealignment.png) **Knotenausrichtungstools**\
Aktiviert die Werkzeuge zum Anordnen der markierten Knoten im Graf. Weitere Informationen finden Sie auf der [dedizierten Seite](../../interface/the-graph-view/node-alignment-tools/node-alignment-tools.md).

#### Nur Substance-Graf

![](the-graph-view.resources/graphtools-parentsize.png) **Übergeordnete Größe**\
Schaltet die Anzeige der übergeordneten Auflösungssteuerungseinstellungen um (siehe unten).

![](the-graph-view.resources/graphtools-linkmodes.png) **Link-Erstellungsmodi** (1, 2, 3)\
Wählen Sie zwischen den Verbindungserstellungsmodi &quot;Standard&quot; (1), &quot;Material&quot; (2) und &quot;Kompaktes Material&quot; (3), um Knoten-Verbindungen einzeln oder im Stapel zu verknüpfen. Weitere Informationen finden Sie auf der [dedizierten Seite](../../interface/the-graph-view/link-creation-modes/link-creation-modes.md).

![](the-graph-view.resources/graphtools-timing.png) **Zeitsteuerelement**\
Ermöglicht das Zurücksetzen aller Knoten und das Zurücksetzen aller Zeitpunkte.

![](the-graph-view.resources/graph-cleaner.jpg) **Tools**\
*- Bereinigen:* Entfernt alle Knoten, die Teil eines Streams sind, der nicht mit einem [Output](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)-Knoten verbunden ist.\
*- Exportausgaben:* Öffnet die [Bitmapexport-Schnittstelle](../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md).\
*- Ausgaben erneut exportieren:* Führt den vorherigen Exportvorgang erneut aus.\
*- PSD-Exporteur:* Öffnet die [PSD-Exporteur](../../compositing-graphs/exporting-psd-files/exporting-psd-files.md)-Schnittstelle.

![](the-graph-view.resources/graphtools-cache.png) **Node-Image-Cache**\
</b>Schaltet die Anzeige des Bildcache des Knotens um (siehe unten).

![](the-graph-view.resources/graph-cleaner.jpg) **Nicht verwendete Knoten entfernen**\
</b>Zeigt Optionen zum Entfernen nicht verwendeter Graf in Knoten an (siehe unten).

### Node-Palette

Die Knotensymbolleiste hängt vom Graf ab:

[![Node-Palette](the-graph-view.resources/graphtools-nodepalette-substance.png)](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)<br>
<b>[Substance Graf](../../compositing-graphs/substance-compositing-graphs.md):</b> sehen [elementare Knoten](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md) und [Graf-Elemente](../../interface/the-graph-view/graph-items/graph-items.md).


![Graf-Elementpalette](the-graph-view.resources/graphtools-nodepalette-function.png "Graf-Elementpalette")<br>
<b>[Graf der Substance-Funktion](../../function-graphs/function-graphs.md):</b> finden [Graf-Elemente](../../interface/the-graph-view/graph-items/graph-items.md).


![FX-Map-Palette](the-graph-view.resources/graphtools-nodepalette-fxmap.png "FX-Map-Palette")<br>
<b>[FX-Map-Graf](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md):</b> sehen [Graf-Elemente.](../../interface/the-graph-view/graph-items/graph-items.md)

### Übergeordnete Größe

![Symbolleiste für übergeordnete Größe](the-graph-view.resources/graphtools-parentsize.png "Symbolleiste für übergeordnete Größe")

Diese Symbolleiste ist nur in [Substance-Grafen](../../compositing-graphs/substance-compositing-graphs.md) verfügbar und legt die [Ausgabegröße](../../compositing-graphs/output-size/output-size.md) der *übergeordneten* des Grafen fest. Dies wirkt sich auf die Ausgabegröße des Grafen aus, wenn die *Relativ zum übergeordneten Element* [Vererbung &#x200B;](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) verwendet wird.

Horizontale und vertikale Größen sind standardmäßig verknüpft, können jedoch für nicht quadratische Texturen *nicht verknüpft* sein. Die Werte können auch auf den Standardwert 256 x 256 zurückgesetzt werden.

### Zwischenspeicher für Knotenbilder

![Einstellung für den Knoten-Bildcache](the-graph-view.resources/graph-toolbar-node-cache.png "Einstellung für den Knoten-Bildcache")

Dadurch wird die Verwendung des Zwischenspeichers beim Berechnen von Knoten in [Substance-Grafen](../../compositing-graphs/substance-compositing-graphs.md) umgeschaltet.

Wenn ein Knoten berechnet wird, werden seine Ausgabebilder im Speicher gespeichert, d. h. im Cache, sodass sie *wiederverwendet* werden können, wenn der Graf erneut berechnet wird, wenn keine Änderung auf diesen Knoten einwirkt. Dies bedeutet, dass nur der Teil des Grafen neu berechnet wird, der sich tatsächlich ändert.

Das Speicherlimit dieses Cache kann im Abschnitt <b>Allgemein</b> der [Voreinstellungen](../../interface/preferences-window/preferences-window.md) im Abschnitt <b>Speicher</b> geändert werden.

Die Aktivierung dieser Option führt zu einer deutlichen Steigerung der Gesamtreaktivität von Graf-Berechnungen, was mit einer deutlichen Erhöhung der Speichernutzung von Designer einhergeht.

### Nicht verwendete Knoten entfernen

![Dropdown-Menü für nicht verwendete Knoten entfernen](the-graph-view.resources/graph-cleaner-menu.jpg "Dropdown-Menü für nicht verwendete Knoten entfernen")

Wenn Sie Graf einarbeiten und ausprobieren, können einige Knoten, die keine Auswirkungen auf das Endergebnis haben, zurückbleiben. Dies sorgt für zusätzlichen Durcheinander und verschwenderische Berechnung, da alle Graf in den ersten Phasen des Knoten-Renderings ausgewertet werden.

Das Tool ![](the-graph-view.resources/graph-cleaner.jpg) Unbenutzte Knoten entfernen</b> löscht alle Knoten, die *nicht* Teil eines Streams sind, der *in einem*-Ausgabeknoten endet. Die einzige Ausnahme sind *Eingabeknoten*, da das Löschen dieser Knoten die Benutzeroberfläche von [Instanzknoten](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md), die auf diesen Graf verweisen, ändern würde.

![Nicht verwendete Knoten entfernen](the-graph-view.resources/graph-cleaner.gif "Nicht verwendete Knoten entfernen")

Die erste Option wendet die Bereinigung ausschließlich auf den *aktuellen*-Graf an.

Wenn der aktuelle Graf ein [Substance-Graf](../../compositing-graphs/substance-compositing-graphs.md) ist, ist eine zweite Option aktiviert, mit der Sie *alle Knotenparameterfunktionen* in den Bereinigungsprozess einbeziehen können. Wenn also ein [Funktions-Graf](../../function-graphs/function-graphs.md), der einen Knotenparameterwert steuert, nicht verwendete Knoten enthält, wird dieser Graf ebenfalls nach denselben Regeln bereinigt.

Nach Abschluss der Bereinigung wird ein Berichtsdialogfeld angezeigt. Weitere Details finden Sie in <b>Console</b>, als Protokolle mit dem Tag `GraphCleaner`. Diese Protokolle enthalten die Anzahl der entfernten Knoten pro Graf und Parameterfunktionen.

Die Bereinigung kann für alle betroffenen Graf als *Einzelaktion* rückgängig gemacht werden.
