---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/resources/vector-graphics-svg-resource/vector-editing-tools.html"
breadcrumb-title: ""
description: Verwenden Sie Vektorbearbeitungswerkzeuge, um SVG-Grafiken in Substance 3D Designer für prozedurale Texturen zu erstellen und zu ändern.
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource > Vector editing tools
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Werkzeuge zur Vektorbearbeitung.
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1866'
ht-degree: 1%
---

# Werkzeuge zur Vektorbearbeitung.

Auf dieser Seite werden die Bearbeitungstools beschrieben, die im Bereich &quot;[2D-Ansicht](https://docs.substance3d.com/display/SDDOC/2D+view)&quot; für kompatible Vektorgrafiken verfügbar sind.


## Überblick

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Das Bedienfeld [2D-Ansicht](https://docs.substance3d.com/display/SDDOC/2D+view) bietet einfache Vektorbearbeitungswerkzeuge, mit denen Sie Vektorgrafiken *manuell* direkt in [Substance 3D Designer](https://www.adobe.com/de/products/substance3d-designer.html) erstellen oder bearbeiten können. Diese Tools sind besonders nützlich, um beispielsweise schnell *Masken* oder *Muster* zu erstellen.

Die Tools unterstützen die Eingabe von Stiften. Um die Vorteile von Stift-Displays zu nutzen, können Sie das Bedienfeld [2D-Ansicht](https://docs.substance3d.com/display/SDDOC/2D+view) [abdocken](https://docs.substance3d.com/display/SDDOC/Customizing+your+workspace) und es dann in eine beliebige Konfiguration platzieren und skalieren, die für das Malen angenehmer ist.

Bearbeitungen können *einzeln rückgängig gemacht werden*, und alle anderen Funktionen des Bedienfelds &quot;2D-Ansicht&quot; sind weiterhin *verfügbar*, während Sie das Vektorbild bearbeiten, z. B. das Bedienfeld [Histogramm](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Histogram), die [Musteranzeige](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Viewport) und das [Hintergrundbild](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Backgroundimage).

</td>
<td style="border: 0;" valign="top">

![](vector-editing-tools.resources/2dview-vectorediting-main.png){zoomable="yes"}

</td>
</tr>
</table>

>[!IMPORTANT]
>
> Sie können nur [Vektorgrafiken-Ressourcen](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md) bearbeiten, die [neu oder importiert](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources) sind.

>[!TIP]
>
> Benutzer mit Zugriff auf **Adobe Illustrator** können Vektorgrafiken in Illustrator erstellen und dann die Illustrator-Dateien (`.ai`) in Designer importieren, um die Zeichenflächen der Datei direkt in Grafen als Rasterbitmaps zu verwenden.
>
> Weitere Informationen finden Sie auf der entsprechenden Seite: [Importieren von Illustrator-Dateien](../../ai-artboard-resource/ai-artboard-resource.md)


## Aktivieren der Vektorbearbeitungswerkzeuge

Die Vektorbearbeitungswerkzeuge werden automatisch im Bereich [2D-Ansicht](https://docs.substance3d.com/display/SDDOC/2D+view) aktiviert, wenn die folgenden Kriterien für ein Vektorgrafiken-Image erfüllt sind:

* Das Vektorgrafiken-Image ist eine [neue oder importierte &#x200B;](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources)-Ressource.
* Die Bitmap wird im Bereich [2D-Ansicht](https://docs.substance3d.com/display/SDDOC/2D+view) angezeigt.

*Neue* Vektorgrafiken-Images können auf folgende Weise erstellt werden:

* Klicken Sie im Bereich [Explorer](https://docs.substance3d.com/display/SDDOC/The+Explorer+Window) auf RMB in einem *SBS-Paket* oder einem *Ordner* in einem Paket, um das Kontextmenü zu öffnen. Öffnen Sie dann das Untermenü **Neu** und wählen Sie die Option **SVG** aus.
* Erstellen Sie in einem [Graf](https://docs.substance3d.com/display/SDDOC/The+Graph+view) einen [SVG-Knoten](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md), und wählen Sie die **Von neuer Ressource...Option** im Kontextmenü

Das Fenster **Neue Vektordaten** wird geöffnet, in dem Sie die *Name* und *Auflösung* der neuen Vektorgrafiken-Ressource festlegen können.

>[!TIP]
>
> Für die beste Performance bei den Vektorbearbeitungswerkzeugen empfehlen wir die Verwendung von Vektorgrafiken mit Auflösungen, die *Potenzen von zwei* sind - z. B. 128, 256, 512, 1024, ...

### Exportieren von Vektorgrafiken aus anderer Software

Designer *only* unterstützt Vektorgrafiken im Dateiformat **SVG**.

Stellen Sie für optimale Kompatibilität und Zuverlässigkeit in Designer und den zugehörigen Bearbeitungstools sicher, dass alle Objekte in *Konturen* konvertiert und in *separate* Objekte mit *Flächenfarben* aufgeteilt wurden, sodass *keine der folgenden Elemente erhalten bleibt*:

* **Text**
* **Farbverläufe**
* **Muster** (sowohl für Flächen als auch für Konturlinien)
* **Formatvorlagen**

**Adobe Illustrator**-Benutzer können auf das angehängte Image für die empfohlenen SVG *Exporteinstellungen verweisen.*

+++ Exportoptionen für Adobe Illustrator

![Illustrator-Exportoptionen für SVG](vector-editing-tools.resources/demo-svg.png "Illustrator-Exportoptionen für SVG"){width="80%" align="center" zoomable="true"}

+++

>[!NOTE]
>
> Weitere Informationen zu SVG-Einschränkungen, Exportieren von anderer Software und SVG-Eigenschaften in Designer finden Sie im Abschnitt [Vektorgrafiken (SVG)-Ressource](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md).


## Werkzeuge

Die Malwerkzeuge und -optionen sind in *Symbolleisten* im Bereich [2D-Ansicht](https://docs.substance3d.com/display/SDDOC/2D+view) angeordnet. Diese Symbolleisten können *an einer beliebigen Seite* des Bedienfelds oder als *schwebende Symbolleiste* verlagert werden, indem Sie auf ihrem *Handle* auf **LMB** klicken und diese gedrückt halten. Die Anzeige erfolgt in drei Zeilen und gibt dann **LMB** an der gewünschten Position frei.

Wenn die Vektorbearbeitungswerkzeuge aktiviert sind, werden zwei Symbolleisten angezeigt:

* **Werkzeugauswahl** **Symbolleiste**: &quot;*&quot; ermöglicht die Auswahl eines Tools* sowie der *Füll-/Konturfarben* und wird standardmäßig auf der *linken* Seite des Bedienfelds &quot;2D-Ansichten&quot; platziert.
* **Symbolleiste für Werkzeugoptionen**: können Sie die *Optionen* für das *aktuell ausgewählte Tool* festlegen. Es wird standardmäßig auf der *Oberseite* des Bedienfelds &quot;2D-Ansichten&quot; platziert.

Tastaturbefehle ermöglichen einen schnellen Zugriff auf Werkzeuge und sind unterhalb zwischen Klammern nach dem Werkzeug-/Funktionsnamen gekennzeichnet:

+++ Farbauswahl

![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-primary.png)![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-secondary.png) Mithilfe der **Farbauswahl** *Miniaturansichten* können Sie eine *Füllfarbe* und eine *Konturfarbe* für Vektorformen definieren. Sie können den **Farbeditor** für jede dieser Farben wie folgt öffnen:

* **Füllfarbe:** Klicken Sie auf die Miniaturansicht der *Füllfarbe* (oben), oder doppelklicken Sie auf LMB auf der Arbeitsfläche.

* **Gliederungsfarbe:** Klicken Sie auf die *Gliederung*-Farbminiatur (unten) oder *halten Sie Strg* gedrückt und doppelklicken Sie auf &quot;LMB&quot; auf der Arbeitsfläche

Die festgelegten Farben werden dann auf die *aktuell ausgewählten Formen* angewendet.

Wenn die aktuelle *Konturfarbe* *Schwarz* ist - d. h. Luminanz 0 oder RGB (0, 0, 0) -, wird sie *nicht* auf die ausgewählten Formen angewendet, bis Sie *auf die Miniaturansicht der Konturfarbe klicken*.

+++

+++ Transformation

![Transformationstool](vector-editing-tools.resources/2dview-vectorediting-transformation.png "Transformationstool"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-transformation.png) Das Werkzeug **Transformation** (V) kann Formen auswählen, die dann in einem Transformations-Gizmo enthalten sind.\
Mit diesem Gizmo können Sie die folgenden Aktionen ausführen:

| Aktion | Beschreibung |
| :-- | :-- |
| **Verschieben** | Klicken Sie auf das LMB *innerhalb des Gizmos* und halten Sie es gedrückt. |
| **Skalierung** | Klicken Sie auf einen der *quadratischen Handles* entlang des Gizmos und halten Sie die LMB-Taste gedrückt, um das Objekt horizontal, vertikal oder in beiden Richtungen zu *skalieren*. Standardmäßig erfolgt die Skalierung relativ zum Handle auf der *gegenüberliegenden* Seite des Gizmos. Sie können die Alt-Taste gedrückt halten, um die Skalierung relativ zur *Mitte* des Gizmos durchzuführen, und die Umschalttaste gedrückt halten, um *die Gizmoobreite/-Height* das Verhältnis *zu sperren*. |
| **Drehen** | Klicken Sie auf LMB neben einem der *quadratischen Handles* entlang des Gizmos, *außerhalb* des Gizmos, und halten Sie die Maustaste gedrückt. |

+++

+++ Knoten

![Knotenwerkzeug](vector-editing-tools.resources/2dview-vectorediting-node.png "Knotenwerkzeug"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-node.png) Mit dem **Node**-Tool (A) können Sie einzelne Scheitelpunkt (d. h. Knoten) der ausgewählten Form auswählen und ihre Position und Handles bearbeiten sowie Scheitelpunkt hinzufügen und entfernen. Nachdem eine Form ausgewählt wurde, können die folgenden Aktionen ausgeführt werden:

| Aktion | Beschreibung |
| :-- | :-- |
| **Scheitelpunkt hinzufügen** | Strg+LMB auf der Formenkontur |
| **Scheitelpunkt entfernen** | Strg+LMB auf dem Scheitelpunkt |
| **Scheitelpunkt verschieben** | LMB auf dem Scheitelpunkt halten |
| **Verschieben von Scheitelpunkt-Handles** | LMB am Handle halten |
| **Scheitelpunkt-Handle unabhängig bewegen** | Halten Sie Alt+LMB am Griff. Beachten Sie, dass Handles nach diesem Punkt *nicht verknüpft* sind, bis sie *zurückgesetzt* sind. |
| **Handles zurücksetzen** | Klicken Sie auf Alt+LMB auf dem Scheitelpunkt. Die Handles werden auf die *Scheitelpunkt-Position* zurückgesetzt. |
| **Handles zum Zurücksetzen des Scheitelpunkts verschieben** | Halten Sie Alt+LMB auf dem Scheitelpunkt gedrückt. *Verknüpfte* Handles werden angezeigt. |

+++

+++ Form

![Formwerkzeug](vector-editing-tools.resources/2dview-vectorediting-main.png "Formwerkzeug"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icons-shape.png) Das **Formen**-Werkzeug (M) bietet einen Satz von primitiven Formen unter Verwendung der aktuellen *Füllfarbe*, die aus erstellt und bearbeitet werden kann:

* Rechteck
* Ellipse
* Abgerundetes Rechteck: Die abgerundeten Winkel haben einen gesperrten Radius.
* Polygon: Erstellt ein Oktogon.

Um eine Grundform zu zeichnen, halten Sie LMB an einer beliebigen Stelle auf der Arbeitsfläche von einer der *Ecken*. Halten Sie Alt+LMB gedrückt, um die Form aus der *Mitte* zu zeichnen.

+++

+++ Füllhalter

![Stift-Tool](vector-editing-tools.resources/2dview-vectorediting-pen.png "Stift-Tool"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-pen.png) Mit dem **Stift**-Werkzeug (P) können Sie eine neue benutzerdefinierte Form zeichnen, indem Sie die aktuelle *Füllfarbe* verwenden. Es stehen zwei Modi zur Verfügung: **Pfad** und **Freihand**.

**PFAD**

Die Form wird jeweils um einen Scheitelpunkt gezeichnet. Die folgenden Steuerelemente sind verfügbar:

| Aktion | Beschreibung |
| :-- | :-- |
| **Scheitelpunkt direkt hinzufügen/ausrichten** | Klicken Sie auf LMB |
| **Scheitelpunkt &quot;Kurve ein/aus&quot; hinzufügen** (ausgerichtete Tangenten) | LMB gedrückt halten und ziehen |
| **Scheitelpunkt &quot;Kurve ein/aus&quot; hinzufügen** (nicht ausgerichtete Tangenten) | LMB halten und ziehen, dann Alt+LMB halten |
| **Scheitelpunkt in/aus Kurve hinzufügen** | Wie der Scheitelpunkt &quot;Ein-/Auskurven&quot; (nicht ausgerichtete Tangenten), aber die Out-Zeile muss *auf dem neuen Scheitelpunkt platziert werden* |
| **Scheitelpunkt für geraden Ein-/Ausschnitt hinzufügen** | Alt+LMB gedrückt halten und ziehen |
| **Form auf nächstem Scheitelpunkt schließen** | Strg gedrückt halten |
| **Form auf aktuellem Scheitelpunkt schließen** | Drücken Sie die Eingabetaste oder klicken Sie auf LMB am *ersten Scheitelpunkt* der aktuellen Form. |

**FREIHAND**

Ermöglicht das direkte Zeichnen von Formen durch Ziehen des Stifts über die Arbeitsfläche bei gedrückter LMB-Taste.

Scheitelpunkt werden automatisch ** entlang der Kontur platziert, sodass der resultierende Pfad der Kontur so genau wie möglich entspricht. Die Form wird *automatisch geschlossen*, wenn die Kontur endet, und verbindet den ersten Scheitelpunkt mit dem letzten in der Kontur.

+++

+++ Extrudieren

![Extrudieren-Werkzeug](vector-editing-tools.resources/2dview-vectorediting-extrude.png "Extrudieren-Werkzeug"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude.png) Das **Extrudieren**-Werkzeug (E) *fügt eine Form mit einem* festgelegten Durchmesser *zusammen, die entlang eines Pfades mit dem ausgewählten* Zeichnungsmodus *gezeichnet wird, und wendet das Ergebnis auf der Arbeitsfläche nach dem* Zusammenführungsmodus *an, der in der Optionssymbolleiste festgelegt ist.*

Die folgenden Zeichenmodi sind verfügbar:

| Zeichnungsmodus | Beschreibung |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-freeformpng.png) **Freiform** | Zeichnet die Form *direkt, indem der Stift* mit gedrückter LMB-Taste über die Arbeitsfläche gezogen wird.<br>Die Form wird am Ende der Kontur hinzugefügt. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-polygonal.png) **Polygon** | Zeichnet die Form *eine Fläche nach der anderen*, indem Sie auf LMB klicken, um einen Winkel hinzuzufügen.<br>Die Form wird zusammen hinzugefügt, wenn die Eingabetaste gedrückt wird.<br><br>Die gezeichnete Form kann mithilfe der folgenden Parameter gesteuert werden:<ul><li><b>Größe</b>: Steuert den Durchmesser der radialen Form, die an der Cursorposition gezeichnet wird.</li><li><b>Smoothness</b>: Steuert den Umfang, in dem die gezeichnete Form *geglättet und vereinfacht* werden soll, wenn sie am Ende des Strichs addiert wird.</li></ul> |

Wenn die Zeichnung abgeschlossen ist, wird die Form hinzugefügt und mit der aktuell ausgewählten Form zusammengeführt. Verwenden Sie hierfür einen der folgenden verfügbaren *Zusammenführungsmodi*:

| Zusammenführungsmodus | Beschreibung |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-nomerge.png) **Keine Zusammenführung** | Die Form wird *auf* der ausgewählten Form als *separates Objekt* gezeichnet. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-union.png) **Union** | Die Form wurde *der ausgewählten Form hinzugefügt*. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-subtract.png) **Subtraktion** | Die Form ist *Ausschnitt* der ausgewählten Form. |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-intersection.png) **Schnittmenge** | Nur die *überlappenden* Teile der neuen und der ausgewählten Form bleiben erhalten. |

+++


## Formvorgänge

![Formvorgänge](vector-editing-tools.resources/2dview-vectorediting-shape-operations.png "Formvorgänge"){zoomable="yes"}

Zusätzlich zu den oben aufgeführten Tools können eine Reihe von Vorgängen für *ausgewählte Formen* mithilfe des Kontextmenüs durchgeführt werden, das beim Klicken auf RMB verfügbar ist. Fast alle diese Vorgänge verfügen über einen Tastatur-Tastaturbefehl (in Klammern unten), der in die folgenden Kategorien unterteilt ist:

+++ Hinzufügen und Entfernen von Formen

| Aktion | Tastaturbefehl | Beschreibung |
| :-- | :-- | :-- |
| **Auswahl kopieren** | Strg + C | Ausgewählte Formen in die Zwischenablage kopieren |
| **Auswahl ausschneiden** | Strg + X | Kopieren der ausgewählten Formen in die Zwischenablage und *Entfernen* der Formen |
| **Einfügen** | Strg + V | Erstellen Sie die kopierte Form, die sich derzeit in der Zwischenablage an der *Cursorposition befindet*. |
| **An Originalposition einfügen** | Strg + Umschalt + V | Erstellen Sie die kopierte Form, die sich derzeit in der Zwischenablage befindet, am Speicherort der *kopierten Form*. |
| **Auswahl löschen** | Löschen | Ausgewählte Formen entfernen. |

+++

+++ Anordnen von Formen

Formen werden in einem *Stapel* angeordnet, der die *Reihenfolge* der Formen auf der Arbeitsfläche festlegt - d. h., der darüber liegt. Standardmäßig werden *neue Formen auf* der Arbeitsfläche erstellt. Mit den folgenden Steuerelementen können Sie diese Anordnung ändern:

| Aktion | Tastaturbefehl | Beschreibung |
| :-- | :-- | :-- |
| **In den Vordergrund bringen** | Startseite | *Hebt* die ausgewählten Formen an die *Spitze* des Stapels &quot;Formen&quot; an |
| **Schrittweise nach vorne** | Bild auf | *Hebt die ausgewählten Formen im Stapel &quot;Shapes&quot; um* eine Ebene *nach oben an* |
| **Rückwärts senden** | Bild-Ab | *Verkleinert* die markierten Formen im Formen-Stapel um *eine Ebene* |
| **In den Hintergrund senden** | Ende | *Verkleinert* die markierten Formen auf den *unteren* des Stapels &quot;Shapes&quot; |

+++

+++ An neues SVG-Bild senden

Sie können Formen im aktuellen Image verwenden, um eine *neue [SVG-Ressource](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)* im aktuellen [Paket](../../../before-you-start/overview/overview.md) zu erstellen. Zu diesem Zweck stehen folgende Maßnahmen zur Verfügung:

| Aktion | Beschreibung |
| :-- | :-- |
| **Auswahl auf neue SVG kopieren** | Erstellt eine neue SVG-Ressource und kopiert die ausgewählten Formen &quot;*&quot; an der Position &quot;*&quot; in diesem neuen Bild. |
| **Auswahl auf neue SVG ausschneiden** | Erstellt eine neue SVG-Ressource, kopiert die ausgewählten Formen *an Ort und Stelle* in diesem neuen Bild und *entfernt* aus dem *aktuellen Bild*. |

+++
