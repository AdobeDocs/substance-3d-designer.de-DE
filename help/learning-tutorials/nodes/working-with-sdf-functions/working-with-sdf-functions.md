---
helpx_url: ""
breadcrumb-title: ""
description: Erfahren Sie mehr über die in Designer verfügbaren SDF-Funktion-Knoten, mit denen Sie SDF-Funktionen zum Generieren von 3D-Formen in den Formplattierungs-v2- und 3D-Anzeigeknoten erstellen können.
helpx_creative_field: ""
helpx_description: ""
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Arbeiten mit SDF-Funktionen
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5385b6759ea621645eee935ac8a76d41c38b000d
workflow-type: tm+mt
source-wordcount: '2573'
ht-degree: 0%
---

# Arbeiten mit SDF-Funktionen

In Version 16.0.0 hat Substance 3D Designer einen leistungsstarken Knotensatz für die Erstellung von SDF-Funktionen eingeführt, mit denen prozedurale 3D-Formen erstellt und bearbeitet werden können.

SDF-Funktionen sind Substance-Funktionsknoten, die in der Toolset verfügbare SDF-Graf kombinieren und auf dedizierte Parameter in Knoten angewendet werden, die SDF-Funktionen unterstützen.

Beachten Sie als Ausgangspunkt den grundlegenden Arbeitsablauf, der wie folgt aussieht:

1. Erstellen Sie eine SDF-Funktion in einem [3D-Viewer](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md)-Knoten, um das Ergebnis zu visualisieren.
2. Kopieren Sie den fertigen Funktionsknoten (oder [instanziieren it](../../essentials/glossary/glossary.md#instance-node)) in den SDF-Funktion-Graf eines Knotens, der SDF-Funktionen unterstützt, wie z. B. [Shape splatter v2](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md).

<img style="display: block; margin: auto;" src="working-with-sdf-functions.resources/working-with-sdf-mograph.gif" alt="Grafik der 3D-SDF-Funktionen-Knotenfunktion in Substance 3D Designer" />

## Was ist eine SDF-Funktion?

<table style="border: none">
    <tr style="border: 0">
        <td style="border: 0; vertical-align: top">
            <p>Genau wie mathematische Funktionen in 2D als Kurven aufgetragen werden können, können sie in 3D als Flächen aufgetragen werden.</p><p>Ein vorzeichenbehaftetes Abstandsfeld ist eine mathematische Funktion, die eine Oberfläche im 3D-Raum definiert, indem der Abstand von einem beliebigen Punkt im Raum zum nächsten Punkt auf der Oberfläche berechnet wird.</p><p>Teilen wir den Namen "Feld für signierte Abstände" auf, um ihn besser zu verstehen:<ul><li><b>Signiert</b> bedeutet, dass die Funktion einen positiven Wert zurückgibt, wenn sich der Punkt außerhalb/vor der Oberfläche befindet, einen negativen Wert, wenn sich der Punkt innerhalb/hinter der Oberfläche befindet, und Null, wenn sich der Punkt genau auf der Oberfläche befindet.</li><li><b>Abstand</b> bezieht sich auf die Tatsache, dass die Funktion den Abstand von einem beliebigen Punkt im Raum zum *nächstgelegenen* Punkt auf der Oberfläche berechnet.</li><li><b>Feld</b> bedeutet, dass die Funktion ein Feld mit Werten beschreibt, da jeder Punkt im Raum einen entsprechenden Wert hat, der den Abstand zur nächsten Fläche darstellt.</li></ul></p>
        </td>
        <td style="border: 0; width: 33%; vertical-align: top">
            <img src="working-with-sdf-functions.resources/working-with-sdf-what-is-an-sdf.gif" alt="Visualisierung der durch eine SDF-Funktion erzeugten Form mit weitläufigen Isolinien." />
        </td>
    </tr>
</table>

Diese Funktionen haben viele Anwendungen in der Computergrafik, wie Zeichnungsflächen, Schatten-Wirf, Konturmaskierung, Kollisionserkennung und mehr.

In Substance 3D Designer werden SDF-Funktionen verwendet, um 3D-Formen auf prozedurale Weise zu erstellen und zu bearbeiten.

### Ausgabe und beabsichtigte Verwendung einer SDF-Funktion

SDF-Funktion-Nodes geben einen einzelnen Gleitkommawert aus: der vorzeichenbehaftete Abstand zur nächsten Fläche.

Aber sie haben noch mehr zu bieten: sie intern die Werte von Variablen abrufen und festlegen, die die Hostknoten definieren und/oder wissen müssen, um die resultierenden Formen zu bearbeiten und zu zeichnen.

Dies bedeutet, dass diese Knoten im Kontext von Knoten verwendet werden müssen, die *SDF-Funktionen* unterstützen, da sie diese Variablen kennen und nativ integrieren.

Die Knoten enthalten [Shape-Splatter v2](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) und [3D-Viewer](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md).

### Der Substance-Funktions-Graf

SDF-Funktion-Nodes sind für die Verwendung in dedizierten Substance-Funktions-Grafen vorgesehen und stehen daher nur in diesem Graf-Typ zur Verfügung.
Knotenparameter, die als Funktion ausgedrückt werden sollen, verwenden einen &#39;Edit function&#39;-Button.

Was Sie über Substance-Funktions-Graf wissen müssen:
* Ähnlich wie Substance-Graf sind Knoten-Verbindungen *spezialisiert*, d. h., sie können nur mit anderen Verbindungen von *zusammenpassender Farbe* [verbunden werden, die ihren Typ &#x200B;](../../../function-graphs/nodes-reference-for-fun/function-nodes-overview/function-nodes-overview.md#color-coding) darstellen.
* Knoten haben keine Parameter, sie können nur Eingaben haben. (Mit einigen wenigen Ausnahmen)
* Der Graf verfügt über einen einzigen Ausgabeknoten. Klicken Sie mit der rechten Maustaste auf einen Knoten, und wählen Sie `Set as output` aus, um ihn als Ausgabeknoten festzulegen.
* Ähnlich wie Substance-Graf gibt es *atomic* Nodes - die Basisbausteine - und *instance* Nodes, die andere Substance-Funktionsknoten darstellen.
* Es gibt separate Operatoren (algebraisch, logisch und vergleichend), mit denen Sie Vorgänge für die Werte im Graf ausführen können. SDF-Knoten verfügen jedoch über [eigene Operatoren](#operators).

+++ Beispiel für einen Graf, der eine SDF-Funktion definiert

![working-with-sdf-function-Graf.png](working-with-sdf-functions.resources/working-with-sdf-function-graph.png)

+++

## Erste Schritte

Um SDF-Funktionen zu erstellen, müssen wir sie zunächst visualisieren, damit wir die Auswirkungen der Knoten und Parameter verstehen können, die wir anpassen.

Der Knoten [3D viewer](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md) verfügt über einen speziellen Modus zum Visualisieren von Formen, die mithilfe von SDF-Funktionen erstellt wurden: Setzen Sie den <b>Funktionstyp</b> des Knotens auf `SDF function`, und klicken Sie auf die Schaltfläche **Szene bearbeiten**, um den Graf zu öffnen, der die SDF-Funktion selbst hostet.

Der Node bietet spezielle Funktionen zur Visualisierung von Aspekten der SDF-Funktion, mit denen wir sie intuitiver und effizienter erstellen können, z. B. einen Begrenzungsknoten und Rahmen sowie Isolinien.

Der Knoten [Physische Sonne/Himmel](../../../compositing-graphs/nodes-reference-for-com/node-library/3d-view-library/hdri-tools/physical-sun-sky/physical-sun-sky.md) kann verwendet werden, um die Umgebungsbeleuchtung im 3D-Viewer schnell einzurichten.

<img style="margin-top: 32px; margin-bottom: 32px;" src="working-with-sdf-functions.resources/working-with-sdf-setup.gif" alt="3D-Viewer-Knoten für die Visualisierung von SDF-Funktionen einrichten." />

>[!TIP]
> 
> <table style="border: none"><tr style="border: none"><td style="border: none; vertical-align: top"><p>Alle SDF-Funktion-Nodes sowie ihre Eingabe-Verbindungen enthalten QuickInfos, die Ihnen mehr über ihren Zweck und ihre Verwendung verraten.</p><p>Schauen Sie sie sich an!</p></td><td style="border: none; width: 33%; vertical-align: top"><img src="working-with-sdf-functions.resources/working-with-sdf-tooltips.png" alt="QuickInfo für die Eingabe von Verbindung auf dem Knoten &quot;SDF-Funktion&quot;." /></td></tr></table>

### Knotenwerte festlegen

Wie bei allen Nodes in Substance-Funktions-Grafen haben SDF-Funktion-Nodes keine Parameter, sondern nur Eingabeparameter, die als Verbindungen verwendet werden.

Um den Wert dieser Eingaben festzulegen, können Sie [Konstantenknoten](../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/constant-nodes/constant-nodes.md) verwenden, z. B. **Fließkommazahl**, **Fließkommazahl3** und **Ganzzahl3**.\
Sie können diese auf die übliche Weise über das Knotenmenü erstellen oder eine neue Verbindung aus den Verbindungen ziehen, um von einer gefilterten Liste entsprechender Knotentypen zu profitieren.

Die meisten Eingabeknoten von SDF-Funktion-Verbindungen haben einen Standardwert, der in der QuickInfo angegeben ist.

<img style="margin-top: 32px; margin-bottom: 32px" src="working-with-sdf-functions.resources/working-with-sdf-constants.gif" alt="Konstante Knoten, die zum Bearbeiten von SDF-Grundeinstellungen verwendet werden." />

>[!TIP]
> 
> <table style="border: none"><tr style="border: none"><td style="border: none; vertical-align: top"><p>Wenn Sie einige Werte nicht immer sichtbar halten müssen, docken Sie Knoten mit der Taste "<code>D</code>" an, um Platz zu sparen und den Graf zu optimieren.</p><p>Sie können die Werte auch mithilfe von Kommentaren verfolgen.</p></td><td style="border: none; width: 67%; vertical-align: top"><img src="working-with-sdf-functions.resources/working-with-sdf-docked-nodes.png" alt="QuickInfo für die Eingabe von Verbindung auf dem Knoten &quot;SDF-Funktion&quot;." /></td></tr></table>


### Der Begrenzungs-Rahmen

<table style="border: none">
    <tr style="border: none">
        <td style="border: none; vertical-align: top">
            <p>Der Begrenzungsknoten ist ein Rahmen im 3D-Raum, der die <i>Grenzen</i> definiert, in denen die SDF-Funktion ausgewertet und im <a href="../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md">Shape-Splatter v2</a> gezeichnet wird.</p><p>Ist der Rahmen zu klein, können Teile der Form abgeschnitten werden. Wenn er zu groß ist, kann er zu unnötigen Berechnungen und längeren Verarbeitungszeiten führen.</p><p>Mit dem <b>Bounding Rahmen</b>-Parameter können Sie die Visualisierung des Bounding Rahmens aktivieren. Sie können dann die Größe des Begrenzungsparameters anpassen, indem Sie die Werte des Rahmens "<b>Begrenzungsparameter: Größe</b>" ändern."</p><p>Verwenden Sie den Parameter <b>Aus Rahmen einfärben</b>, um die Bereiche außerhalb des Begrenzungsrahmens in Hellrot anzuzeigen, damit Sie den Rahmen entsprechend anpassen können.</p>
        </td>
        <td style="border: none; width: 33%; vertical-align: top">
            <img src="working-with-sdf-functions.resources/working-with-sdf-bounding-frame.jpg" alt="Bounding Rahmen-Funktion des 3D-Viewer-Knotens für SDF-Funktionen." />
        </td>
    </tr>
</table>

### Isolinien

<table style="border: none">
    <tr style="border: none">
        <td style="border: none; vertical-align: top">
            <p>Da es beim transformieren von Formen darum geht, den Zeichenraum * transformieren, ist das Ergebnis der Knotenpunkte, die nach einigen Transformationen verwendet werden, überraschend.<br>In diesen Fällen ist es hilfreich, den Raum selbst zu visualisieren. Dies kann durch <i>Visualisieren des Abstandsfelds</i> der Form erfolgen.</p><p>Dazu verwendet der 3D-Anzeigeknoten <i>Isolinien</i>, die sich wiederholende Konturlinien darstellen, die einen bestimmten Abstand von der Formoberfläche darstellen. Der <b>SDF-Isolinien</b>-Parameter aktiviert diese Visualisierung.<br>Die Isolinien werden auf einer horizontalen Ebene gezeichnet, die sich an dem Height befindet, das durch den <b>SDF-Isolinienposition</b>-Parameter angegeben wird.</p><p>Wenn Sie sehen, wie Isolinien durch die auf die Form angewendeten Transformationen deformiert werden, können Sie besser verstehen, wie die Form selbst transformieren wird, und die Knotenparameter entsprechend anpassen.</p>
        </td>
        <td style="border: none; width: 33%; vertical-align: top">
            <img src="working-with-sdf-functions.resources/working-with-sdf-isolines.jpg" alt="Bounding Rahmen-Funktion des 3D-Viewer-Knotens für SDF-Funktionen." />
        </td>
    </tr>
</table>

## SDF-Funktion Knotenkategorien

SDF-Funktionen-Nodes werden in der Bibliothek nach Funktion und Zweck kategorisiert.

Sie können beliebig viele Bibliotheksansichten erstellen, um Ihren Arbeitsbereich so zu organisieren, dass die Werkzeuggruppe &quot;SDF-Funktionen&quot; nach Kategorien geordnet ist, wobei alles griffbereit bleibt. Wechseln Sie zur Ansicht **Windows > Neue Bibliothek**, um separate, unabhängige Ansichten der Bibliothek hinzuzufügen.

+++ Beispielarbeitsbereich

![working-with-sdf-workspace.png](working-with-sdf-functions.resources/working-with-sdf-workspace.png)

+++

### Volumengrundkörper

Die grundlegenden Bausteine von SDF-Funktionen, mit denen Sie Grundformen wie Kugeln, Rahmen und Zylinder erstellen können.

+++ Knoten

[Capped cone](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-capped-cone/3d-sdf-capped-cone.md)\
[Gekappter Kegel (2 Punkte)](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-capped-cone-2-points/3d-sdf-capped-cone-2-points.md)\
[Torus begrenzt](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-capped-torus/3d-sdf-capped-torus.md)\
[Kapsel](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-capsule/3d-sdf-capsule.md)\
[Kegel](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-cone/3d-sdf-cone.md)\
[Cube](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-cube/3d-sdf-cube.md)\
[Zylinder](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-cylinder/3d-sdf-cylinder.md)\
[Zylinder (2 Punkte)](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-cylinder-2-points/3d-sdf-cylinder-2-points.md)\
[Ellipsoid](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-ellipsoid/3d-sdf-ellipsoid.md)\
[Langgestreckter Zylinder](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-elongated-cylinder/3d-sdf-elongated-cylinder.md)\
[Boden-Ebene](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-ground-plane/3d-sdf-ground-plane.md)\
[Helix](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-helix/3d-sdf-helix.md)\
[Sechseckiges Prisma](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-hexagonal-prism/3d-sdf-hexagonal-prism.md)\
[Unendliche Ebene](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-infinite-plane/3d-sdf-infinite-plane.md)\
[Ebene](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-plane/3d-sdf-plane.md)\
[Pyramide](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-pyramid/3d-sdf-pyramid.md)\
[Quadrat der Pyramide](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-pyramid-square/3d-sdf-pyramid-square.md)\
[Rock](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-rock/3d-sdf-rock.md)\
[Sphäre](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-sphere/3d-sdf-sphere.md)\
[Torus](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-primitives/3d-sdf-torus/3d-sdf-torus.md)

+++

### Operatoren

Mit diesen Knoten können Sie Formen, die mit Grundformen erstellt wurden, kombinieren und ändern. Dazu gehören:
* **Boolesche Operatoren wie [Union](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-union/3d-sdf-op-union.md), [Intersection](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-intersection/3d-sdf-op-intersection.md) und [Subtraktion](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-subtraction/3d-sdf-op-subtraction.md), mit denen Sie Formen auf verschiedene Weise kombinieren können.**
* **Verformen boolescher** Operatoren wie [Abrunden](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-rounding/3d-sdf-op-rounding.md) und [Morph](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-morph/3d-sdf-op-morph.md), mit denen Sie Formen mit einem Fülleffekt kombinieren können.
* **Andere spezialisierte**-Operatoren wie [Shell](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-shell/3d-sdf-op-shell.md) und [Symmetrie](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-symmetry/3d-sdf-op-symmetry.md), mit denen Sie eine Form ändern und/oder duplizieren können.

+++ Knoten

[Schnittmenge](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-intersection/3d-sdf-op-intersection.md)\
[Schnittmenge glatt](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-intersection-smooth/3d-sdf-op-intersection-smooth.md)\
[Schnittfläche](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-intersection-surface/3d-sdf-op-intersection-surface.md)\
[Morph](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-morph/3d-sdf-op-morph.md)\
[Spiegel wiederholen](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-repeat-mirror/3d-sdf-op-repeat-mirror.md)\
[Rundung](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-rounding/3d-sdf-op-rounding.md)\
[Shell](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-shell/3d-sdf-op-shell.md)\
[Subtraktion](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-subtraction/3d-sdf-op-subtraction.md)\
[Subtraktion glatt](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-subtraction-smooth/3d-sdf-op-subtraction-smooth.md)\
[Symmetrie](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-symmetry/3d-sdf-op-symmetry.md)\
[Union](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-union/3d-sdf-op-union.md)\
[Fase der Union](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-union-chamfer/3d-sdf-op-union-chamfer.md)\
[Union glatt](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-operators/3d-sdf-op-union-smooth/3d-sdf-op-union-smooth.md)

+++

### Transformiert

Formen können auf verschiedene Weise transformieren werden, z. B. [Kamera bewogen](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-offset/3d-sdf-transform-offset.md), [gedreht](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-rotate/3d-sdf-transform-rotate.md), [skaliert](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-scale/3d-sdf-transform-scale.md), [verdreht](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-twist/3d-sdf-transform-twist.md) und mehr.
Mit diesen Knoten können Sie diese Transformationen durchführen, indem *den Bereich selbst* transformieren, in dem die Flächen definiert sind.

Dieser Bereich wird als `P` bezeichnet. Fahren Sie mit dem nächsten Abschnitt fort, um mehr darüber zu erfahren, was dies bedeutet und wie die Raumtransformation funktioniert.

+++ Knoten

[Biegung](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-bend/3d-sdf-transform-bend.md)\
[Länglich](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-elongate/3d-sdf-transform-elongate.md)\
[Spiegeln](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-flip/3d-sdf-transform-flip.md)\
[Offset](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-offset/3d-sdf-transform-offset.md)\
[Offset P](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-offset-p/3d-sdf-transform-offset-p.md)\
[Drehen](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-rotate/3d-sdf-transform-rotate.md)\
[P](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-rotate-p/3d-sdf-transform-rotate-p.md) drehen\
[Skalierung](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-scale/3d-sdf-transform-scale.md)\
[Drehung](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-twist/3d-sdf-transform-twist.md)

+++

### Material

Grundlegende Material-Verwaltung ist für Formen verfügbar, die mit SDF-Funktionen erstellt wurden.

Sie können grundlegende Material-Attribute definieren: Farbe, Rauheit und Metallität, zur direkten Visualisierung im 3D-Betrachterknoten oder als Grundlage für die Material-Arbeit im Shape-Splater v2-Knoten.\
Sie können auch Material-IDs verschiedenen Teilen einer Form zuweisen, um sie zu trennen.

Erfahren Sie mehr über Anwendungen dieser Knoten [unten](#material-id).

+++ Knoten

* [Material-ID festlegen](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-id/set-id.md)
* [Material festlegen](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-material/set-material.md)
* [Festlegen der Farbe](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-color/set-color.md)
* [Metallität einstellen](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-metalness/set-metalness.md)
* [Rauheit festlegen](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-roughness/set-roughness.md)

+++

## Die P-Eingabe

Wenn wir eine Transformation auf eine Form anwenden, wie z. B. einen Versatz oder eine Drehung, wird der Raum transformieren, in dem die Form definiert ist.

Wenn eine Transformation auf andere Formen übertragen werden soll - wenn wir beispielsweise mehrere Formen auf dieselbe Weise drehen wollen - müssen wir sicherstellen, dass alle denselben transformieren Raum verwenden.

Ein transformieren Speicherplatz wird unter Verwendung der dedizierten `P`-Eingabe knotenübergreifend freigegeben, die Sie in den meisten SDF-Knoten finden.\
Das &#39;P&#39; steht für Welt-Raum **P** position: Ein 3D-Vektor, der die Koordinaten eines Punktes im Welt-Raum darstellt.

Die Knoten [Offset P](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-offset-p/3d-sdf-transform-offset-p.md) und [Rotate P](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-transforms/3d-sdf-transform-rotate-p/3d-sdf-transform-rotate-p.md) haben den Bereich transformieren und ermöglichen es Ihnen, diese Transformation an alle Knoten weiterzugeben, die sie erben sollen.\
Beispielsweise können mehrere Formen gemeinsam gedreht werden, indem ihre `P`-Eingabe mit demselben Knoten &quot;P drehen&quot; verbunden werden.

Dies ist nicht nur eine Frage der Bequemlichkeit, sondern stellt sicher, dass SDF-Knoten mit den gleichen Positionen im Raum arbeiten.

Hier ist ein Beispiel:

![Arbeiten mit sdf-p-input.gif](working-with-sdf-functions.resources/working-with-sdf-p-input.gif)

Eine Kugel wird wiederholt, um den Raum als 3D-Raster darzustellen. Sie wird durch *Wiederholen des Leerzeichens* wiederholt.\
Ohne gemeinsam genutzte `P`-Elemente verwendet der gebogene Zylinder den von der Kugel verwendeten wiederholenden Raum.\
Mit einem freigegebenen `P` können Formen in einem freigegebenen gedrehten Raum korrekt definiert werden.</p>

## Verwenden von SDF-Funktionen in den Knoten &quot;Shape splatter v2&quot;

Nachdem Sie eine SDF-Funktion im Kontext des 3D-Anzeigeknotens abgeschlossen haben, können Sie die gesamte Funktion kopieren und in den Knoten [Shape splatter v2](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) einfügen, um sie als Formengenerator für diesen Knoten zu verwenden.

Setzen Sie den **Shape type**-Parameter auf `SDF function`, wechseln Sie dann zum **Pattern SDF-Funktion**-Parameter und klicken Sie auf die Schaltfläche **Edit function**, um den Funktions-Graf des Parameters zu öffnen.
Anschließend können Sie die Funktion, die Sie vom 3D-Anzeigeknoten kopiert haben, in diesen Graf einfügen. (Vergessen Sie nicht, den Ausgabeknoten des Grafen erneut einzustellen!)

Stellen Sie sicher, dass Sie den **SDF-Begrenzungsparameter size** auf den [Begrenzungsparameter &#x200B;](#the-bounding-frame) anpassen, den Sie im 3D-Anzeigeknoten verwendet haben, und stellen Sie sicher, dass die Form korrekt Rahmen wird.

![Arbeiten mit sdf-shape-splatter-v2.png](working-with-sdf-functions.resources/working-with-sdf-shape-splatter-v2.png)\
*Form platzieren v2 mit einem **Formentyp**, der auf `SDF function` festgelegt ist. Beachten Sie, dass die Größe des **SDF-Rahmens für den Begrenzungsrahmen**&#x200B;an die Form angepasst wurde.*

>[!TIP]
> 
> Um eine SDF-Funktion einfach wiederzuverwenden, kopieren Sie sie in einen neuen Substance-Funktionsknoten und verwenden Sie diesen Graf als **Instanzknoten** sowohl im 3D-Viewer als auch im Graf Shape splatter v2.
> 
> Dies bietet mehrere Vorteile:
> * Alle Änderungen, die Sie an der Funktion vornehmen, werden in beiden Knoten widergespiegelt, ohne dass Sie sie erneut kopieren und einfügen müssen. Dies ist eine große Verbesserung der Lebensqualität für komplexe Formen.
> * Der Graf kann einen beschreibenden Namen haben, der in den Instanzknoten angezeigt wird. Dadurch wird die Verwendung Ihrer eigenen SDF-Formenbibliothek wesentlich einfacher und Ihre Graf besser lesbar.
> * Sie können Eingaben für den Funktionsknoten erstellen, den Sie mit [Get](../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md)-Graf verwenden können. Diese Eingaben werden als Eingabe-Verbindungen im Instanzknoten gelegt und ermöglichen es Ihnen, ganz einfach Variationen Ihrer Formen zu erstellen.

### Material-ID

Einer SDF-Form kann eine Material-ID zugewiesen werden. Dies ist ein Wert für die Ganzzahl, mit dem Teile der Form unterschieden und ihnen in den Knoten [3D viewer](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md) und [Shape splatter v2](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) unterschiedliche Material zugewiesen werden können.

Beachten Sie, dass Flächen mit unterschiedlichen Material-IDs über angeglichene Formen hinweg mit einer harten Kante geteilt werden, wie im folgenden Beispiel zu sehen ist.

Verwenden Sie den Knoten &quot;[Set Material ID](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-id/set-id.md)&quot; nach dem Teil einer Form, der mit einer bestimmten Material-ID markiert werden soll, und verwenden Sie einen konstanten Knoten &quot;[Ganzzahl](../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/constant-nodes/constant-nodes.md)&quot;, um den gewünschten Material-ID-Wert festzulegen.\
Setzen Sie im 3D-Anzeigeknoten den Parameter **Ausgabe** auf `Material ID`, um die Material-IDs der Formen anzuzeigen.

![working-with-sdf-Material-id.png](working-with-sdf-functions.resources/working-with-sdf-material-id-01.png)\
*Auf der rechten Seite wird die Ausgabe von zwei 3D-Anzeigeknoten so zusammengestellt, dass die Form (links) und die zugehörigen Material-IDs (rechts) angezeigt werden, um zu veranschaulichen, wie in gemischten Formen Material interpoliert werden, während Material-IDs geteilt werden.*

Material-IDs können von Shape splatter v2 Companion Nodes genutzt werden:
* [Shape-Splatter v2-Zuordnungsknoten](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2-mapper-color/shape-splatter-v2-mapper-color.md) können diese Material-IDs verwenden, um unterschiedliche Muster zuzuweisen.
* [Der Formspritzer v2 zum Maskieren von &#x200B;](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2-to-mask/shape-splatter-v2-to-mask.md) kann Teile von Formen gemäß ihrer Material-ID maskieren.

<table style="border: none; margin-top: 32px">
    <tr style="border: 0">
        <td style="border: 0; width: 33%">
            <img src="working-with-sdf-functions.resources/working-with-sdf-material-id-06.jpg" alt="SDF-Material-IDs für die Farbzuordnung im Farbknoten Shape Splater v2 Mapper."/><i>Für die Farbzuordnung verwendete Material-IDs<br> in der Zuordnungsfarbe für Shape-Splint v2</i>
        </td>
        <td style="border: 0; width: 33%">
            <img src="working-with-sdf-functions.resources/working-with-sdf-material-id-04.jpg" alt="SDF-Material-IDs für triplanares Mapping im Farbknoten Shape Splater v2 Mapper."/><i>Für triplanare Zuordnung verwendete Material-IDs<br>in der Zuordnungsfarbe Shape Splatter v2</i>
        </td>
        <td style="border: 0; width: 33%">
            <img src="working-with-sdf-functions.resources/working-with-sdf-material-id-05.jpg" alt="SDF-Material-IDs zum Maskieren in Shape-Splatter v2 zum Maskierungsknoten."/><br><i>Material-IDs zum Maskieren von <br>in Form-Splatter v2 zum Maskieren von </i>
        </td>
    </tr>
</table>

### Farbe, Rauheit und Metallisierung

Mit den Knoten [Farbe festlegen](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-color/set-color.md), [Rauheit festlegen](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-roughness/set-roughness.md) und [Metalität festlegen](../../../function-graphs/nodes-reference-for-fun/function-node-library/function-nodes-sdf-functions/sdf-functions-material/set-metalness/set-metalness.md) können Sie diese Material-Attribute für Formen in der SDF-Funktion definieren.

Wenn Sie diese SDF-Funktion dann als Formtyp im Knoten [Shape splatter v2](../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md) verwenden, sind diese Material-Attribute als Maps in den **SDF color**-, **SDF Rauheit**- und **SDF metalness**-Ausgaben des Knotens verfügbar. Diese Maps können als Grundlage für komplexere Material-Arbeiten unter Verwendung anderer Knoten dienen.

Beachten Sie, dass Werte, die sich deutlich von Material-IDs unterscheiden, *in angeglichenen Formen als Farbverlauf* interpoliert werden, wie in den folgenden Beispielen zu sehen ist.

<table style="border: none; margin-top: 32px">
    <tr style="border: 0">
        <td style="border: 0; width: 33%">
            <img src="working-with-sdf-functions.resources/working-with-sdf-color.jpg" alt="SDF-Farbausgabe des Shape-Splatter v2-Knotens."/><i>SDF-Farbausgabe</i>
        </td>
        <td style="border: 0; width: 33%">
            <img src="working-with-sdf-functions.resources/working-with-sdf-roughness.jpg" alt="SDF-Rauheit des Shape-Splatter v2-Knotens."/><br><i>Ausgabe der SDF-Rauheit</i>
        </td>
        <td style="border: 0; width: 33%">
            <img src="working-with-sdf-functions.resources/working-with-sdf-metalness.jpg" alt="SDF-Metalität des Shape-Splatter v2-Knotens."/><i>SDF-Metalitätsausgabe</i>
        </td>
    </tr>
</table>

### Material

<table style="border: none">
    <tr style="border: none">
        <td style="border: none; vertical-align: top">
            <p>Das Beispiel <b>Rusty bolts</b> <a href="../../../compositing-graphs/creating-compositing-gra/material-samples/material-samples.md">Material</a> ist verfügbar, um in SDF-Funktionen zu springen, die im Kontext des Shape-Splatter-v2-Knotens angewendet wurden.</p><p>Der Graf ist so organisiert und mit Anmerkungen versehen, dass er Sie durch seine Struktur, Knoteneinstellungen und SDF-Funktion-Setups führt.</p><p>Es ist auch <i>vollständig bearbeitbar</i>, sodass es als Sandbox verwendet werden kann, um ein praktischeres Verständnis der Toolsets Shape Splater v2 und SDF-Funktionen zu erhalten. Du kannst beliebig viele Graf erstellen, also kannst du ruhig herumspielen!</p>
        </td>
        <td style="border: none; width: 20%; vertical-align: top; text-align: right">
            <img src="working-with-sdf-functions.resources/working-with-sdf-functions-material-sample.png" alt="Bounding Rahmen-Funktion des 3D-Viewer-Knotens für SDF-Funktionen." />
        </td>
    </tr>
</table>
