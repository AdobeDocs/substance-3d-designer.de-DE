---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/release-notes/version-12-3.html"
breadcrumb-title: ""
description: Lesen Sie die Versionshinweise für Substance 3D Designer 12.3, um mehr über neue Funktionen, Verbesserungen und Fehlerbehebungen zu erfahren.
helpx_creative_field: ""
helpx_description: Designer > Release Notes > Version 12.3
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Version 12.3
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1098'
ht-degree: 0%
---

# Version 12.3

<b>Substance 3D Designer 12.3</b> hebt Substance-Modellgrafiken mit der <b>Unterstützung von Untergraphen</b> (oder Grapheninstanzen) sowie der <b> auf ein neues Level. &#39;Sichtbar, wenn&#39; </b>Steuerung für freigelegte Parameter und einige <b> neue Knoten</b>, die der Kurven-Edition zugeordnet sind. In dieser Version werden auch zwei neue Bedienfelder (<b>Willkommen </b> und <b>Neue Funktionen</b>) eingeführt, um das Onboarding von Benutzern zu verbessern, sowie einige andere kleinere Funktionen oder Fehlerbehebungen, die unten beschrieben werden.

Freigabedatum: *6. Oktober 2022*

![](version-12-3.resources/largef.png){width="1111px"}

## Wichtigste Funktionen

### Unterstützung von Grapheninstanzen in Substance-Modelldiagrammen

Wenn Sie es gewohnt sind, Graf zu erstellen, möchten Sie in der Lage sein, Untergraph (oder Grapheninstanzen) zu erstellen, um Ihre Arbeit wiederzuverwenden, Graf übersichtlicher zu gestalten und effizienter zu arbeiten.\
Dies ist jetzt auch für Substance-Modelldiagramme möglich: Ziehe deinen Untergraph einfach per Drag &amp; Drop vom Explorer auf deinen Haupt-Graf, um ihn als Instanzknoten zu verwenden.

![](version-12-3.resources/subgraph.gif){width="600px"}

Wir haben auch das Konzept von Ausgabeknoten für Substance-Modellgrafiken eingeführt, z. B. &quot;Ausgabe-Szene&quot;. Sie haben jetzt die Möglichkeit, einen oder mehrere Ausgänge in Ihrem Graf zu haben.\
Jede Ausgabe entspricht einer Ausgabe-Nadel, wenn Ihr Graf in einem anderen Graf instanziieren wird.

![](version-12-3.resources/image2022-10-4-15-31-27.png){width="600px"}

Wenn Sie mit der rechten Maustaste auf einen Instanzknoten klicken, können Sie natürlich auf den referenzierten Untergraph zugreifen, um ihn anzuzeigen oder zu bearbeiten.

![](version-12-3.resources/image2022-10-4-16-28-36.png){width="600px"}

Dank Untergraphen und freigelegten Parametern können Sie komplexe Elemente erstellen und unendliche Variationen anwenden, wie in der Abbildung unten gezeigt.

![](version-12-3.resources/seasons.gif){width="600px"}

### Weitere Verbesserungen an Diagrammen für Substance-Modelle

* <b>Sichtbar, wenn für freigelegte Parameter</b>\
  Beim leg von Parametern können Sie diese abhängig vom Status anderer Parameter ein- oder ausblenden. Ein Schieberegler wird beispielsweise nur angezeigt, wenn eine Schaltfläche aktiviert ist.\
  Mit <b>Visible If</b> können Sie Bedingungen zur Parametersichtbarkeit hinzufügen, wobei eine klare und funktionale Benutzeroberfläche erhalten bleibt. Dieser Mechanismus, der bereits für Substance-Graf verfügbar ist, wurde nun auf Substance-Modellgrafiken erweitert, wobei natürlich dieselbe Syntax verwendet wird. <b>\
  </b>

  ![](version-12-3.resources/visibleif.gif){width="600px"}

* <b>Neue Knoten für die Kurven-Edition</b>
Diese Version enthält einige neue Knoten für die Kurvenausgabe: <b>Kurve umkehren</b> tauscht die beiden Enden einer Kurve aus, <b>Gradationskurve unterteilen</b> fügt weitere Scheitelpunkt zu Segmenten hinzu, und zwar nach zwei Methoden: <b>Gradationskurve </b> glättet alle Winkel auf einer 2D-Kurve und <b>Kurve verschieben</b> bläst eine 2D-Kurve auf oder entleert sie, wie unten dargestellt.<b>



  ![](version-12-3.resources/curve-offset-4.gif){width="600px"}
* <b>Neues Graf-Fenster</b>\
  Das Fenster &quot;<b>Neues Substance-Modelldiagramm</b>&quot; ist jetzt auch für Substance-Modelldiagramme verfügbar. Sie können eigene Vorlagen hinzufügen oder eine Standardvorlage auswählen, dann direkt den Namen Ihres Grafen eingeben und das Paket auswählen, dem der Graf hinzugefügt wird.

  ![](version-12-3.resources/image2022-10-5-15-25-42.png){width="600px"}

### Bedienfelder &quot;Willkommen&quot; und &quot;Neue Funktionen&quot;

Wir haben zwei neue Bedienfelder eingeführt, die Ihnen den Einstieg in Designer erleichtern:

Zunächst bietet das Bedienfeld <b>Willkommen </b> - das beim ersten Start von *Designer* angezeigt wird - einen globalen Überblick über die Software und ihre Rolle im Substance 3D-Ökosystem. Das Bedienfeld <b>Neuerungen </b> - wird angezeigt, wenn Sie zum ersten Mal eine *neue Version* von Designer ausführen - zeigt schnell die Hauptfunktionen, die in dieser Version eingeführt wurden.

Diese beiden Bereiche sind auch über das Menü &quot;Hilfe&quot; zugänglich.

![](version-12-3.resources/image2022-10-3-15-47-28.png)

![](version-12-3.resources/image2022-10-3-15-47-55.png)

### Sonstiges

* <b>Zwei Schaltflächen-Widget für gelegt boolesche Parameter</b>\
  Sie haben jetzt eine neue Möglichkeit, boolesche Parameter in einem Substance-Graf legen. Zusätzlich zur Schaltfläche &quot;Wechseln&quot; können Sie <b>Schaltflächen nebeneinander</b> mit benutzerdefinierten Texten verwenden, um die beiden verschiedenen Modi, die durch den booleschen Parameter gesteuert werden, besser sichtbar zu machen.
* <b>Skalierungsprobleme für HD-Bildschirme lösen </b>\
  In früheren Versionen konnte Designer den im Betriebssystem festgelegten Skalierungsfaktor nicht korrekt verarbeiten. Wie Sie in der Abbildung unten sehen können, ist alles perfekt verwaltet auf einem 4K-Display mit 125 % Skalierung mit allen Schriften und Tasten in einer kohärenten Größe angezeigt.\
  Beachten Sie, dass die Option &quot;High DPI deaktivieren&quot; in den Voreinstellungen in dieser neuen Version auf *False* zurückgesetzt wurde, da diese Option nicht mehr erforderlich ist, um über eine verwendbare Schnittstelle zu verfügen.

  ![](version-12-3.resources/highdpi-fix.gif){width="600px"}

* **Native Unterstützung für Apple Silicon (M1/M2) für Steam-Version**\
  Die 12.2-Version von Designer war die erste, die die volle Unterstützung für neue Apple-Rechner auf der Basis von M1- oder M2-Chips mitbrachte, aber diese Unterstützung fehlte in der Steam-Edition. Ab jetzt können alle Designer-Benutzer von einer schnelleren und effizienteren Benutzererfahrung auf diesen Computern profitieren.

## Versionshinweise

### 12.3.0

*(veröffentlicht am 06. Oktober 2022)*

**Hinzugefügt:**

* [Allgemein] Onboarding-Bereich zur Aufnahme neuer Benutzer
* [Allgemein] Neues Fenster zur Verbesserung der Auffindbarkeit neuer Funktionen
* [Substance-Modell] Unterstützung von untergeordneten Grafen und Instanzen
* [Substance-Modell] Unterstützung für freigelegte Parameter sichtbar, wenn
* [Substance-Modell] Hinzufügen von Unterstützung für Ausgabeknoten
* [Substance-Modell] Kurvenversatzknoten
* [Substance-Modell] Kurvenwiederherstellungsknoten
* [Substance-Modell] Kurvenglättungsknoten
* [Substance-Modell] Unterteilungsknoten für Kurven
* [Substance-Modell] Graft-Knoten
* [Substance-Modell] Knoten &quot;Szene filtern&quot; aktualisieren
* [Substance-Modell] Nicht-elementare Knoten im Knotenmenü sichtbar machen
* [Substance-Modell] Fügen Sie die Aktion &quot;Verweis öffnen&quot; im Kontextmenü eines Instanzknotens hinzu
* [Substance-Modell] Hinzufügen einer &quot;View in 3DView&quot;-Aktion im Kontextmenü von Knoten, die an 3DView gesendet werden können
* [Substance-Modell] Zeigt automatisch die Eigenschaften eines Knotens an, nachdem er gelegt wurde
* [Substance-Modell] Fenster &quot;Neues Substance-Modelldiagramm&quot; mit Vorlagenliste erstellen
* [UI] Verbessern der Konsistenz von Bildspeicheroptionen in 2D-Ansicht und 3D-Ansicht
* [UI] Benennen Sie &quot;Link > 3D-Mesh&quot; im Kontextmenü des Explorers in &quot;Link > 3D-Szene&quot; um.
* [UI] Layout zurücksetzen wird jetzt auf alle schwebenden Fenster angewendet
* [UI] Verwenden Sie die Beschriftung &quot;Ausgaben in 3D-Ansicht anzeigen&quot; in Kontextmenüs für Graf
* [Library] Unterstützung von nicht atomaren Substance-Modelldiagrammen
* [SBSAR] Beschreibung der Support-Graphausgaben im SBSAR
* [Shader] Stellen Sie den Standardwert für den Tessellation-Faktor für alle Shader auf 1 ein.
* [UI] Leg des Widgets &quot;2 Schaltflächen&quot; für boolesche Parameter
* [Engine] Update auf Version 8.6.4
* [Steam] Optimierter Build für Apple Silicon Chipsatz (Apple M1 / M2)

**Fest:**

* [UI] Beheben von Skalierungsproblemen für Bildschirme mit hoher DPI
* [UI] &#39;$(udim)&#39;-Vorlage fehlt in der Liste im Baking-Fenster
* [UI] Absturz bei der Anzeige des Knotenmenüs am rechten Rand des Bildschirms (nur macOS)
* [UI] Erweiterungsschaltfläche im Menü &quot;3D-Ansicht&quot; ist nicht sichtbar
* [UI] Erweiterungsmenü der Graf-Symbolleiste ist unvollständig
* [UI] Falscher Parameter-Widget-Wert nach Rückgängigmachen der Aktivierung des harten Bereichs
* [3D-Ansicht] Die nicht standardmäßige Shader-Einstellung geht bei Irays von einer Sitzung zu einer anderen verloren
* [Baker] Absturz beim Laden eines Baking führend Fensters mit einer Szene ohne Mesh
* Absturz [Function] beim Kopieren einer Instanz in den referenzierten Graf
* [Funktion] Mögliche Absturz bei der Knotenbearbeitung beheben
* [Globalization] Italic ist nicht immer korrekt auf Japanisch/Koreanisch/Chinesisch deaktiviert
* [Graf] Falsche Fallback-Identifizierung für neue MDL- und Substance-Modelldiagramme
* [Graf] Geerbte Parameter, die von Werten gesteuert werden, werden manchmal falsch berechnet
* [GraphRender] Absturz beim Wechseln von Enginen beim Berechnen von hochauflösendem Graf (nur macOS)
