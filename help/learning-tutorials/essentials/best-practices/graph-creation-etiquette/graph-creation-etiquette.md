---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/best-practices/graph-creation-etiquette.html"
breadcrumb-title: ""
description: Informieren Sie sich über Best Practices und Etikette für die Erstellung von Substance-Grafen, um saubere, verwaltbare und effiziente Workflows zu gewährleisten.
helpx_creative_field: ""
helpx_description: Designer > Best Practices > Graph Creation Etiquette
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Etiquette zur Erstellung von Grafen
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 275f2886ffb55c83739d20ddb5842b9edb1acab6
workflow-type: tm+mt
source-wordcount: '1162'
ht-degree: 0%
---

# Etiquette zur Erstellung von Grafen

Die Erstellung großer, komplexer Grafen kann schnell verwirrend werden und die Navigation schwierig werden. Es gibt eine Reihe von Instrumenten, mit denen diese Probleme gelöst werden können, und es gibt einige gute Gewohnheiten, sich einzuarbeiten, um Probleme später zu vermeiden. Auf dieser Seite finden Sie eine abschließende Liste der Techniken, die wir für saubere, effiziente und funktionale Grafen empfehlen, die einfach freigegeben und verstanden werden können.

## Allgemein

### Graf

#### Graphenelemente

Knotenelemente sind Knotenobjekte, die neben und um die Graf in [der Graphansicht](../../../../interface/the-graph-view/the-graph-view.md) platziert werden können. Von diesen drei Vorteilen bietet der Rahmen die schnellsten und größten Vorteile, während die Nadeln &quot;Kommentar&quot; und &quot;Navigation&quot; für bestimmte Szenarien besser geeignet sind.

#### Rahmen

Die wichtigste Sache, die zu saubereren, leichter lesbaren Grafen führt, ist die Platzierung von Rahmen um Kerngruppen Ihres Grafen. Ohne Rahmen ist ein großer Graf fast unlesbar, und selbst kleine Grafen werden viel leichter verständlich, sobald man Rahmen zeichnet. Ein großer Vorteil von Rahmen besteht darin, dass ihre <b> Namen immer in der gleichen Skalierung gerendert werden</b>, auch wenn Sie sehr weit auszoomen.

![Rahmen in Substance-Grafen](graph-creation-etiquette.resources/frames.gif "Rahmen in Substance-Grafen")

Rahmen machen es viel leichter zu verstehen, was in einem Graf vor sich geht. Sie können Ihnen als Autor dabei helfen, Monate später auf Ihre Arbeit zurückzukommen, oder einem anderen Nutzer, z. B. einer Kollegin, bei der Suche nach einem Graf, an den sie nicht gewöhnt sind.

Verwenden Sie beim Platzieren von Rahmen die folgenden Kriterien:

* Identifizieren Sie **Funktionseinschränkungen** (z. B. 8 Dirt, die gemeinsam einen Knoteneffekt erzeugen), und gruppieren Sie diese mithilfe von Rahmen.
* Versuchen Sie immer, **verschiedene Farben** für Ihre Rahmen zu verwenden: Rahmen mit der gleichen blauen Standardfarbe heben sich nicht stark voneinander ab.
* **klare, beschreibende Namen** verwenden, die nicht zu lang sind (weitere Tipps finden Sie im Abschnitt unten)
* Legen Sie **nicht zu viel oder zu wenig** in einen Rahmen, da dies die Lesbarkeit nicht verbessert. Der genaue Betrag unterscheidet sich offensichtlich zwischen Grafen und Funktionen.
* Fügen Sie bei Bedarf **Text in die Beschreibung hinzu**, um zu verstehen, was in einem Rahmen geschieht.

#### Anmerkungen und Nadeln

Kommentare und Nadeln sind für Rahmen nur nebensächlich und für gut verfasste Graf kein absolutes Muss. Sie können in den folgenden Szenarien verwendet werden:

* Kommentare eignen sich gut, um zusätzlichen Text hinzuzufügen, der über die Beschreibung eines Rahmens hinausgeht. Sie können kleine Textteile pro Knoten hinzufügen, meistens für kleine, detaillierte Informationen. Kommentare lassen sich nicht gut skalieren und werden nicht von einem entfernten Zoomfaktor gelesen.
* Mit den Navigations-Nadeln können Sie mit dem F2-Tastaturbefehl durch bestimmte Bereiche des Grafen blättern. Dies kann für sehr große Grafen nützlich sein, bei denen man oft zwischen zwei Bereichen springen muss, die sehr weit voneinander entfernt sind.

### Eingabe- und Ausgabeplatzierung

Die Ein- und Ausgänge sollten an den äußersten Enden der Grafen platziert werden: Alle Ausgänge auf der rechten Seite, alle Eingänge auf der linken Seite, jeder vertikal ausgerichtet. Dadurch lassen sie sich leichter finden und identifizieren.

![Eingabe- und Ausgabeplatzierung](graph-creation-etiquette.resources/inout.gif "Eingabe- und Ausgabeplatzierung")

Das obige Beispiel ist ein Extremfall: Rahmen sind nicht immer nötig oder möglich, aber es sollte klar sein, dass die vertikale Ausrichtung von In- und Output viel klarer ist als die zufällige, gemischte Platzierung.

### Umleiten von Verknüpfungen

In großen, sehr langen Grafen werden manchmal Verknüpfungen über einen sehr großen Bereich erstellt. Dies führt zu Verwirrung Link-Leitungen durch den Graf ohne viel Kontrolle. Mit dem Tastaturbefehl &quot;Alt + Umschalt + Ziehen&quot; können Sie diese Links neu organisieren und auf einem anderen Pfad umleiten, indem Sie einen Link unterteilen und einen zusätzlichen Handle in der Mitte hinzufügen. Es wird empfohlen, dies in Szenarien zu verwenden, in denen es sinnvoll ist.

![Link-Umleitung](graph-creation-etiquette.resources/linkjreroute.gif "Link-Umleitung")

### Bezeichnung, Identifizierung und Verwendung

Für jeden Graf, der für die Freigabe oder Veröffentlichung vorgesehen ist, sollten die zusätzlichen Metadaten mit der richtigen Sorgfalt erstellt werden, um die Benutzerfreundlichkeit zu verbessern. Folgende Punkte sind wichtig:

Die standardmäßig vorgeschlagenen Beschriftungen reichen nie aus. Nehmen Sie sich die Zeit und Mühe, benutzerdefinierte Beschriftungen zu freigelegten Parametern und Ihren In- und Ausgaben hinzuzufügen.

![Identifizierung und Bezeichnung](graph-creation-etiquette.resources/output-label.png "Identifizierung und Bezeichnung")

Versuchen Sie, die Identifizierung und die Beschriftung nicht zu sehr zu unterscheiden: Wenn die Identifizierung an anderer Stelle (in mehreren Funktionen) verwendet wird, kann es sehr schwierig sein, herauszufinden, welche UI-Eigenschaft mit welcher Variablen verknüpft ist.

![Klarheit der Identifizierung](graph-creation-etiquette.resources/labelvsidentifier.png "Klarheit der Identifizierung")

Versuchen Sie, Ihre Beschriftungen den Begriffen zuzuordnen, die Sie in Rahmen (Kommentarbeschriftungen) und Rahmen verwenden. So können Sie leichter herausfinden, welcher Abschnitt des Grafen mit welchem freigelegte Parameter verknüpft ist.

![Übereinstimmende Rahmen- und Parameterbezeichnungen](graph-creation-etiquette.resources/match-labels.png "Übereinstimmende Rahmen- und Parameterbezeichnungen")

### Parametereinstellungen

Beim leg von Parametern sind mehr als nur die Beschriftung und die Identifizierung wichtig. Folgende Punkte sind zu beachten:

* Wählen Sie den richtigen Editortyp aus. Ein Regler ist möglicherweise nicht immer sinnvoll: Ein Winkel- oder Dropdown-Benutzeroberflächenelement sind ebenfalls möglich.
* Legen Sie die richtigen Min- und Max-Werte fest und entscheiden Sie, ob das Klemmen sinnvoll ist.
* Wählen Sie einen sinnvollen Standardwert: Standardwerte, die nutzlos zurückgeben, Ergebnisse von Großbuchstaben sollten vermieden werden.
* Ziehen Sie in Betracht, den Bereich bei Bedarf über eine [Funktion](../../../../function-graphs/function-graphs.md) neu zuzuordnen: Wenn ein Schieberegler von 0,125 bis 0,357 keinen Sinn ergibt, können Sie dies einfach mit einer Lineare Interpolation neu zuordnen und das UI-Element einen Bereich von 0 bis 1 verwenden.

## Substance-Graphen

### Farb- und Graustufenmanagement

Bei der Verwendung von Farb- und Graustufendaten ist große Sorgfalt erforderlich, da das Mischen beider Typen nicht einfach und schnell erfolgen kann. Folgende Punkte sind zu berücksichtigen:

* Graf sollten keine gepunkteten roten (Fehler-)Verknüpfungen enthalten.
* Es sollte keine unnötigen Konvertierungen zwischen Farb- und Graustufendarstellung und umgekehrt geben. In einigen Fällen kann der &quot;Konvertierungsknoten für Farbe/Graustufen automatisch einfügen&quot; in den Voreinstellungen des Grafen zu langen, nutzlosen Ketten angedockter Konvertierungsknoten führen.
* Idealerweise werden Daten so lange wie möglich in Graustufen gespeichert und nur dann konvertiert, wenn sie unbedingt benötigt werden. Dies reduziert die Komplexität und spart Performance.
* Die Ein- und Ausgaben sollten mit dem richtigen Typ erstellt oder eingerichtet werden: Es ist z. B. nicht sinnvoll, den &quot;mask&quot;-Eingang auf color festzulegen, wenn er zur Verwendung als binäre Maske in Graustufen konvertiert wird.

![Farb- und Graustufenkonvertierungen](graph-creation-etiquette.resources/colorgray01.png "Farb- und Graustufenkonvertierungen")

### Auflösungssteuerung

Die Steuerung der Auflösung eines [Substance-Grafen](../../../../compositing-graphs/substance-compositing-graphs.md) kann verwirrend sein. Daher ist für diese korrekte Ausführung angemessene Sorgfalt erforderlich. Fehler können zu schwerwiegenden Leistungseinbußen oder unbrauchbaren Ergebnissen in geringer Qualität führen.

[Um dieses Thema vollständig zu verstehen, stellen Sie sicher, dass Sie über absolute und relative Ausgabegrößen Bescheid wissen.](../../../../compositing-graphs/output-size/output-size.md)

* Ein Graf sollte in fast allen Fällen auf &quot;Relativ zum übergeordneten Element&quot; Auflösung gesetzt werden, es sei denn, es gibt eine ganz spezifische Ausnahme, in der er nicht erforderlich ist (sehr selten).
* Knoten sollten im Allgemeinen keine Überschreibungseinstellungen für die Ausgabegröße haben. Die Auflösung lässt sich in den meisten Fällen am besten über die Eigenschaften &quot;Übergeordnet&quot; oder &quot;Graf&quot; steuern.
* Bei Bitmaps sollte besonders darauf geachtet werden, dass die Standardeinstellung &quot;Absolute Ausgabegröße&quot; nicht über den gesamten Graf verteilt wird. Diese Einstellung sollte auf &quot;Relativ zum übergeordneten Element&quot; überschrieben werden. Dies ist eine der wenigen Ausnahmen von der oben genannten Regel.
