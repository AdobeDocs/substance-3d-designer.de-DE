---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/substance-compositing-graph-key-concepts.html"
breadcrumb-title: ""
description: Lernen Sie die wichtigsten Konzepte von Substance-Compositing-Grafen kennen, einschließlich Knoten, Verbindungen und Workflow-Grundlagen.
helpx_creative_field: ""
helpx_description: Designer > Substance graphs > Substance graph key concepts
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Grundlagen zu Substance-Graphen
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 275f2886ffb55c83739d20ddb5842b9edb1acab6
workflow-type: tm+mt
source-wordcount: '861'
ht-degree: 1%
---

# Grundlagen zu Substance-Graphen

Auf dieser Seite werden die wichtigen Konzepte zum Arbeiten mit Substance-Grafen in Substance 3D Designer aufgeführt.

## Sub-Graf/Publishing

[Das Veröffentlichen eines Grafen &#x200B;](../../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md) oder das Erstellen eines untergeordneten Grafen sind zwei sehr ähnliche, abstrakte Konzepte. Das bedeutet, dass jeder Graf oder jedes Knotennetzwerk gemeinsam &quot;verpackt&quot; und in eine wiederverwendbare, eigenständige Ressource umgewandelt werden kann. Das Erstellen von [Sub-Graf](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) erfolgt meist innerhalb der Anwendung, um bestimmte Inhalte in einem effizienten, intelligenten Workflow wiederverwendbar zu machen, da dadurch ein wiederholtes Duplizieren einer Knotengruppe vermieden wird. Das Veröffentlichen erfordert einen zusätzlichen Exportschritt im Substance 3D-Asset-Format (SBSAR), damit der Knotennetzwerk-Graf auch außerhalb der Anwendung verwendet werden kann, z. B. wenn Sie ein Material für Unreal Engine erstellen.

Eingänge, Ausgänge und Freigelegte Parameter sind für dieses Konzept extrem wichtig, da sie die einzigen Möglichkeiten darstellen, um mit dem Graf noch zu interagieren, wenn er als Sub-Graf oder als veröffentlichtes Substance 3D-Element verwendet wird. Die Gründe dafür sind folgende:

* Keine Ausgaben würden bedeuten, dass der Graf <b> nichts generiert,</b> überhaupt keine Daten.
* Keine freigelegte Parameter bedeutet, dass Ihr Graf <b> in keiner Weise angepasst werden kann</b>. Sie können keine Einstellungen vornehmen, wie z. B. die Intensität eines Effekts, die Deckkraft eines Bildes, das überblendet wird, die Farbe eines bestimmten Bereichs usw.
* &quot;Keine Eingaben&quot; bedeutet, dass Sie in einigen Fällen das Ergebnis eines Grafen nicht mit <b> Ihren eigenen Bilddaten anpassen könnten</b>, z. B. mit Baking geführt Mesh-Map, um Effekte zu erzeugen, mit einem Eingabebild, um einen Weichzeichner auszuführen, oder mit einer benutzerdefinierten Maske, um bestimmte Bildbereiche zu isolieren.

## Ein- und Ausgänge

Eine [Ausgabe](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) ist ein Knoten, der ein einzelnes 2D-Ergebnis generiert. Es ist ein Endpunkt, ein Endpunkt für Ihren Graf, ein fertiges Ergebnis. Nur Daten, die mit einer Ausgabe verbunden sind, können außerhalb von Designer exportiert oder sogar in anderen Grafen verwendet werden.

Im Folgenden finden Sie einige Dinge, die Sie über Ausgaben wissen sollten:

* Sie können beliebig viele Ausgaben verwenden, aber Sie müssen <b>mindestens eine Ausgabe</b> haben.
* Eine Ausgabe kann <b>eine beliebige Auflösung</b> bis zu 8192px breit oder hoch sein, <b> Farbe oder Graustufen</b> sein und in jeden unterstützten Dateityp exportiert werden.
* Die Ausgaben können und sollten <b>eindeutig benannt</b> sein, um sie zu identifizieren. Dies ist beim Exportieren hilfreich.
* Jede Verbindung auf der rechten Seite eines Knotens ist in Wirklichkeit eine Ausgabe. (Weitere Informationen finden Sie unter &quot;Sub-Grafen&quot; oben)

Eine [Eingabe](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md) ähnelt einer Ausgabe. Es handelt sich um einen leeren, offenen Steckplatz, mit dem Sie oder ein anderer Benutzer Ihre eigenen Daten verbinden können. Es ermöglicht die Erstellung von Graf, der in externen, benutzerdefinierten Bilddaten enthalten ist, z. B. ein Filter, der ein Eingabebild verändert (z. B. eine Weichzeichnungs- oder eine Kontrastkorrektur).

Im Folgenden finden Sie einige Dinge, die Sie über Eingaben wissen sollten:

* Die Eingaben sind vollständig <b>optional</b>. Sie sollten sie nur bei Bedarf hinzufügen. Es gibt keinen Mindest- oder Höchstbetrag.
* Eingaben haben eine festgelegte Auflösung (die im Allgemeinen mit dem Graf verknüpft ist), die Sie definieren, und es kann sich um Graustufen oder Farben handeln. Alles, was damit verbunden ist, wird entsprechend konvertiert.
* Eingaben können Bitmapdateien von Ihrer Festplatte, andere Graf, Ebenen von Painter oder Alchemist usw. sein.
* Jede Verbindung auf der linken Seite eines Knotens ist eine Eingabe. (Weitere Informationen finden Sie unter &quot;Sub-Grafen&quot; oben)

## Vererbung

Wenn Bilder und Werte von Knoten an andere übergeben werden, werden einige *Attribute* dieser Bilder - d. h. ihre <b>Basisparameter</b> - ebenfalls *auf den Graf verteilt*, z. B. Auflösung, Genauigkeit (d. h. Bittiefe), Kachelung und Zufallswert.

Diese Weitergabe wird durch die [Vererbung-Methoden &#x200B;](../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) definiert, die jeder Knoten für diese Attribute anwendet. Die Knoten können *Attribute* von anderen Knoten oder dem Graf, in dem sie vorhanden sind, erben.\
Die Vererbung kann wie folgt erfolgen:

* *Relativ zum übergeordneten Element*
* *Relativ zur Eingabe*
* *Absolut* - d. h. keine Vererbung

Vererbungen können abstrakt und schwierig zu verwalten sein. Daher wird dringend empfohlen, dass Sie einen Blick auf die [Seite &#x200B;](../../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) werfen, auf der sie ausführlich erläutert werden.

## Parameter offenlegen

Der leg von Parametern kann sehr umfangreich sein, kann aber auch so zusammengefasst werden, dass bestimmte Knoteneigenschaften in Ihrem Graf ausgewählt und ein dediziertes UI-Steuerelement für sie erstellt werden, das einfach verfügbar ist, wenn der Graf als Unterknoten verwendet oder als Graf veröffentlicht wurde. Da Sie Knoten nicht mehr schnell oder einfach auswählen und ihre Eigenschaften optimieren können, besteht das Ziel darin, ein weiteres primäres Steuerungsfenster zu erstellen, in dem alle Eigenschaften gruppiert werden, die für diesen bestimmten Graf relevant sind.

Hier sind einige Dinge, die Sie über Freigelegte Parameter wissen sollten:

* Freigelegte Parameter <b>verschieben ein Steuerelement vom Knoten in den Graf </b>, im Wesentlichen um eine Ebene in der Hierarchie nach oben.
* Freigelegte Parameter können somit nicht mehr auf dem Node, sondern nur noch auf dem Graf gewechselt werden.
* Freigelegte Parameter können vollständig mit Namen, Beschriftungen, Werten und dem Typ des UI-Editors angepasst und sogar ausgeblendet und für bestimmte Bedingungen angezeigt werden.

&quot;Parameter legen&quot; ist ein abstraktes und schwieriges Konzept für Anfänger,[es gibt mehr Dokumentation zu diesem Thema](../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md), aber es wird empfohlen, sich mit anderen grundlegenden Aspekten der Software vertraut zu machen, bevor Sie in &quot;Parameter Legend&quot; einsteigen.
