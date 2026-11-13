---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/manage-parameters/exposing-a-parameter.html"
breadcrumb-title: ""
description: Lerne, wie du in Substance 3D Designer Compositing-Grafen Parameter legt, um Materialien anpassbar und wiederverwendbar zu machen.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Exposing a parameter
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Exponieren von Parametern
user-guide-description: ""
user-guide-title: ""
source-git-commit: 690c13636931baf27895640648dd4a90b10c5d08
workflow-type: tm+mt
source-wordcount: '2267'
ht-degree: 4%
---

# Exponieren von Parametern

Der leg von Parametern ist eines der leistungsfähigsten Tools und der Schlüssel zum Öffnen Ihrer Graf für andere Anwendungen wie Substance 3D Painter, Substance 3D Sampler und Substance Integrationen für Maya und 3DS Max.

Auf dieser Seite werden alle für den leg erforderlichen Konzepte erläutert. Es wird empfohlen, [&#x200B; zuerst zu erfahren, was eine Grapheninstanz ist](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md), bevor Sie mit dieser Seite fortfahren. Es ist auch gut, den Unterschied zwischen Publish und &quot;Exportieren&quot; sowie die betroffenen Dateitypen zu erfassen[.](../../../getting-started/overview/overview.md)

![Vereinfachter Leg von Parametern](exposing-a-parameter.resources/parameters-5.png "Vereinfachter Leg von Parametern")

*\*Gestrichelte, transparente Linien oben sind eine abstrakte Darstellung der Verbindung\
Von freigelegten Parametern zu Graf-Parametern.*

## Parameter und leg verstehen

+++Was ist ein Parameter?
*Ein Parameter ist ein einfacher Wert mit einem Benutzeroberflächenelement, der das Verhalten eines Grafen steuert.* Sie verwenden sie ständig in allen Substance-Software: um eine Farbe zu ändern, den Mischmodus festzulegen, einen Deckkraftwert auszuwählen usw. Ohne Parameter würde die Substance-Software überhaupt keine Anpassung zulassen.

Parameter können in vielen verschiedenen Formen vorliegen: Regler, Zifferblätter, Eingabefelder, Dropdown-Menüs usw. Die Werte, die sie darstellen, können verschiedene Typen haben: Dezimalwerte, ganze (Ganzzahlen-)Werte, boolesche (Wahr-/Falsch-)Werte, sogar Textausschnitte.

+++

+++Was ist &quot;leg&quot;?
***Der Leg ist der Vorgang, bei dem ein Parameter zur Verwendung außerhalb der aktuellen Graphansicht verfügbar gemacht wird.***  Wenn Sie einen Graf erstellen, wählen Sie ihn in der Regel zum Ändern der Eigenschaften aus. Wenn gelegt, *aktivieren Sie den Zugriff auf diesen Parameter von einem externen Steuerungsfenster aus*. Diese &quot;externe Systemsteuerung&quot; kann je nach Kontext verschiedene Dinge bedeuten: Wenn es in Designer als Grapheninstanz verwendet wird, fungiert es lediglich als ein anderer Knoten. Wenn diese freigelegte Parameter in Substance 3D Painter, Substance 3D Sampler oder einer Integration verwendet werden, sind sie *das einzige Steuerelement*, das Sie über den Graf haben.

+++

+++Warum ist leg nützlich?
***Der Leg von Parametern ist etwas, das Substance 3D Designer über einen einfachen Textur-Editor hinaus führt und es Ihnen ermöglicht, anpassbare Tools zur Erzeugung dynamischer Texturen zu erstellen*** **.** Ohne leg würden sich Substance-Materials nicht sehr von statischen Texturen unterscheiden: können Sie ihre Ausgaben nicht ändern.

+++

+++Warum werden nicht alle Parameter automatisch und ständig gelegt?
<b> [Substance-Graf](../../../compositing-graphs/substance-compositing-graphs.md) kann kompliziert werden und Hunderte von Parametern gleichzeitig enthalten. Es ist nicht sinnvoll, einem Anwender immer alle Parameter anzuzeigen, insbesondere wenn Sie Graf mit einem simplen Ziel erstellen, für die nicht viele Parameter erforderlich sind.</b> Beim leg von Parametern arbeiten Sie als UI- oder UX-Designer: Du denkst, welche Kontrollen sinnvoll sind, welche Werte erforderlich sind und wie du sie einfach für dich selbst, für andere Nutzer online oder für deine Mitarbeiter nutzen kannst.

+++

+++Muss ich Mathematik verstehen, um legen? Sollte ich die Graf der Substance-Funktion verstehen?
***Mathematisches Wissen ist nicht erforderlich, um die Legend Parameter richtig zu nutzen, und auch die Funktionsverwendung ist nicht erforderlich.***  Als Startbenutzer können Sie mathematische Vorgänge in [Function Grafen](../../../function-graphs/function-graphs.md) fast vollständig vermeiden. Es wird nur dringend empfohlen, [angemessene Basiskenntnisse über die verschiedenen Datentypen wie Ganzzahl, Fließkommazahl und Boolesche Wert bereitzustellen.](../../../function-graphs/nodes-reference-for-fun/function-nodes-overview/function-nodes-overview.md)

+++

## Leg

Derzeit gibt es zwei Hauptmethoden, um Parameter legen. Die eine Methode ist besser geeignet, um schnell einen einzigen Parameter legen, die zweite Methode ist besser geeignet, um mehrere Parameter in einem Sweep legen.

![Exemplarische Vorgehensweise für eine gelegt Methode](exposing-a-parameter.resources/single-expose2.gif "Exemplarische Vorgehensweise für eine gelegt Methode"){width="512px"}

### EINZELNER LEG

1. Suchen Sie den zu legend Parameter im Bereich [Eigenschaften](../../../interface/properties/properties.md) auf der Registerkarte Spezifische Parameter.
1. Klicken Sie auf die Schaltfläche mit den Dropdownoptionen ![](exposing-a-parameter.resources/image2020-9-17-15-35-59.png).
1. Wählen Sie ![](exposing-a-parameter.resources/image2020-9-17-15-37-7.png) <b>Als neue Graf-Eingabe Gelegt</b> aus der Dropdown-Liste, die erste Option.
1. Das Dialogfeld &quot;<b>Parameter Gelegt</b>&quot; wird angezeigt. Legen Sie alle Parametereigenschaften nach Wunsch fest.

   Es wird empfohlen, mindestens die <b>Identifizierung</b> und <b>Bezeichnung</b> zu ändern.
1. Drücken Sie <b>OK</b>, um den Vorgang zu bestätigen.
1. Der Name des Parameters wird *blau*, und der Name ![](exposing-a-parameter.resources/image2020-9-17-15-35-46.png)\
   Die Schaltfläche <b> Parameterfunktion bearbeiten</b> wird neben den Dropdown-Optionen angezeigt, um zu bestätigen, dass der Parameter gelegt wird.

>[!NOTE]
>
> Die meisten Zahlenfelder unterstützen *einfache mathematische Formeln* als Eingabe, z. B. `17+3.5`, `7/3`, `(4+2)*3`. Drücken Sie *Eingabe*, um die Formel zu validieren, und das Ergebnis wird in das Feld eingegeben. Wenn die Formel ungültig ist, wird das Feld auf den vorherigen Wert zurückgesetzt.\
> Einige numerische Felder in anderen Teilen der Anwendung, z. B. im Dock [Eigenschaften](../../../interface/properties/properties.md), unterstützen diese Funktion ebenfalls.

![Schritt-für-Schritt-leg-Methodenexemplar](exposing-a-parameter.resources/batch-expose-2.gif "Schritt-für-Schritt-leg-Methodenexemplar"){width="512px"}

### Gelegt Stapelverarbeitung

Wenn ein Parameter gelegt wird, ist diese Methode etwas langsamer als die vorherige. Wenn mehrere Parameter gelegt werden, ist dies viel schneller.

1. Suchen Sie nicht nach einem einzelnen Parameter, sondern nach der Schaltfläche ![](exposing-a-parameter.resources/image2020-9-17-15-39-7.png) <b>Mehrere gelegt</b> oben rechts auf der Registerkarte <b>Spezifische Parameter</b>
1. <b>Parameter für gelegt Stapel auswählen...</b> aus dem Dropdownmenü
1. Das Dialogfeld &quot;<b>Batch leg</b>&quot; wird angezeigt, in dem Sie den leg aller <b>spezifischen Parameter eines Knotens anpassen können.</b>
1. Verwenden Sie <b>Alle</b>, <b>Keine</b> oder bestimmte Kontrollkästchen, um zu entscheiden, welche Parameter gelegt werden sollen.
1. Klicken Sie in der Liste auf einen Parameternamen unter der Spalte <b>Graf-Eingabespalte</b>, um den Namen der Identifizierung zu ändern.
1. Klicken Sie in der Liste unter der <b>Parametereingabegruppe</b> auf einen <b>Gruppennamen</b>, um eine (Unter-)Gruppe für einen bestimmten Graf hinzuzufügen.
1. Verwenden Sie die Eingabefelder <b>Graf-Identifizierung</b> und <b>Graf-Eingabegruppe</b> am unteren Rand, um allen freigelegten Parametern gleichzeitig Präfix, Suffix und Eingabegruppen hinzuzufügen. Alle diese Werte werden zusätzlich zu den Einstellungen pro Parameter angewendet.
1. Klicken Sie auf <b>OK</b>, um alle ausgewählten Parameter zu bestätigen und legen. Die Parameternamen zeigen jetzt *Blau* an, um zu bestätigen, dass die Parameter gelegt wurden, sowie eine ![](exposing-a-parameter.resources/image2020-9-17-15-35-46.png) <b>Schaltfläche zum Bearbeiten der Funktion</b>.

## Einschränkungen

Es gibt einige Einschränkungen in Bezug auf den leg von Parametern, wie in der folgenden Tabelle aufgeführt.

| Parametertyp | Ursache |
| --- | --- |
| [Verlaufsbalken](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/gradient-map/gradient-map.md), [Kurveneditor](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/curve/curve.md), [Schrift](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md), [Tonwertkorrektur-Histogramm](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/levels/levels.md) | Widgets erforderlich, die für vom Benutzer erstellte Parameter nicht verfügbar sind. |

Eine weitere wichtige Einschränkung betrifft [statische Parameter](../../../learning-tutorials/essentials/glossary/glossary.md#static-parameter). Diese können in einem [veröffentlichten Substance 3D-Asset (SBSAR)](../../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md) nicht geändert werden.

Statische Parameter - im Gegensatz zu dynamischen Parametern - *können nicht sofort bearbeitet werden*, nachdem der Graf *gekocht* wurde, d. h. verarbeitet werden, um den Algorithmus schnell und effizient auszuführen. In Designer wird jedes Mal gekocht, wenn der Graf *bearbeitet* oder *veröffentlicht* ist.

Daher sind statische Parameter in Designer sichtbar und bearbeitbar, in einem veröffentlichten Substance 3D-Asset jedoch *ausgeblendet*. Sie können den Vorschaumodus verwenden, um diese Einschränkungen zu sehen, bevor Sie auf einem Substance 3D-Element veröffentlichen: Siehe &quot;Vorschau der Parameter&quot; weiter unten.

Als Problemumgehung können Sie einen [Switch](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/switch/switch.md)- oder [Multi Switch](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md)-Knoten und mehrere Logiksätze verwenden, um zwischen verschiedenen Werten/Zuständen für diese Parameter zu wechseln.

| Knoten | Parameter |
| --- | --- |
| Alle Knoten | Kachelung-Modus Pixelverhältnis |
| [Einheitliche Farbe](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/uniform-color/uniform-color.md) | Farbmodus |
| [Pixelprozessor](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md) | Farbmodus |
| [Überblendung](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blend.md) | Alpha-Überblendung-Zuschneidebereich im Mischmodus |
| [FX-Map](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md) | Mischmodus |
| [Quadrant](../../../function-graphs/fxmaps/the-quadrant-node/the-quadrant-node.md) | Muster Eingabebild Alpha Eingabebild Filterung |

## Ändern von freigelegten Parametern

Einmal gelegt, ist es nicht mehr möglich, auf einen Parameter wie zuvor zuzugreifen. Sie können den Wert ändern, den Graf umbenennen, in der Benutzeroberfläche anordnen und sogar entfernen. In diesem Abschnitt wird die entsprechende Vorgehensweise beschrieben.

So ändern Sie die Optionen eines freigelegten Parameters:

1. Klicken Sie auf die Schaltfläche &quot;Dropdown-Optionen&quot; ![](exposing-a-parameter.resources/image2020-9-17-15-35-59.png) neben dem bereits vorhandenen freigelegte Parameter.
1. Wählen Sie ![](exposing-a-parameter.resources/image2020-9-17-15-37-7.png)<b> Eingabe des gelegt Grafen bearbeiten</b>. Dadurch gelangen Sie direkt zum entsprechenden Eintrag in den Graf-Eigenschaften
1. Doppelklicken Sie in einen leeren Bereich Ihres Grafen, um zu den Parametereigenschaften zu gelangen. Suchen Sie dann den Graf in der Liste mit <b>Eingabeparametern</b>
1. Klicken Sie auf Ihren Graf im <b>Explorer</b>, und suchen Sie den Parameter in der Liste mit <b>Eingabeparametern</b>.

![Eingabeparameter](exposing-a-parameter.resources/input-parameters-2.png "Eingabeparameter"){width="512px"}

### EINGABEPARAMETER

Alle freigelegte Parameter werden auf der Registerkarte Eingabeparameter aufgelistet. Die folgenden Eigenschaften sind für die meisten gängigen Fälle verfügbar, z. B. Fließkommazahlen und Ganzzahlen mit dem Standard-Editortyp.

1. <b>Identifizierung</b>: Eindeutige Identifizierung für diesen Parameter. Darf keine Leerzeichen oder Sonderzeichen enthalten.
1. <b>Bezeichnung</b>: Bezeichnung nur für Benutzeroberfläche. Wenn kein Label definiert ist, wird die Identifizierung in der Benutzeroberfläche angezeigt. Kann Leerzeichen und Sonderzeichen enthalten
1. <b>Gruppe</b>: Gruppieren Sie Parameter in einem reduzierbaren Abschnitt, damit lange Parameterlisten übersichtlich und verwaltbar bleiben. Die Parameter werden gruppiert, wenn sie den Gruppennamen &quot;*&quot;, der exakt mit dem Gruppennamen &quot;*&quot; übereinstimmt, gemeinsam verwenden. Verwenden Sie das Zeichen `/`, um *Untergruppen* zu erstellen - z. B. 3`My Group/My Sub-group`
1. <b>Beschreibung</b>: Textfeld für die Beschreibung, als QuickInfo verwendet.
1. <b>Typ / Editor</b>: Legen Sie den Datentyp sowie den Typ des UI-Editors fest. Bestimmte Editoren sind nur für bestimmte Datentypen verfügbar (z. B. eine Dropdown-Liste nur für die Ganzzahl). *Das Ändern des Editors löscht in vielen Fällen die Standardwerte, Vorsicht!*
1. <b>Standard</b>: Standardwert, bei dem der Parameter beginnt. Dies ist auch der Wert, der in Ihrem Graphen bei der Knotenvorschau verwendet wird. Versuchen Sie, einen einfachen, nutzbaren Wert hier zu verwenden, vermeiden Sie Extremfälle.
1. <b>Min</b>: Mindestwert für die Benutzeroberfläche
1. <b>Max</b>: Maximalwert für die Benutzeroberfläche
1. <b>Beschränk</b>: Legen Sie fest, ob Min und Max weiche oder harte Grenzen sind (erlauben Sie dem Benutzer, die Grenzen zu überschreiten).
1. <b>Schritt</b>:Set die Präzision oder Granularität des Werts.
1. <b>Benutzerdaten</b>: benutzerdefinierte Benutzerdaten, die für jeden Zweck verfügbar sind.
1. <b>Sichtbar, wenn</b>: spezielles Ausdruckssystem zum Ein- oder Ausblenden von Parametern basierend auf externen Bedingungen. Siehe [Sichtbar, wenn: Kontrollieren der Sichtbarkeit von Eingängen, Ausgängen und Parametern](../../../compositing-graphs/visible-control-vis/visible-if-control-visibility-of-inputs-outputs-and-parameters.md)

![Dropdown-Listeneditor für Ganzzahl-Parameter](exposing-a-parameter.resources/dropdown.gif "Dropdown-Listeneditor für Ganzzahl-Parameter"){width="512px"}

#### Dropdown-Liste

Ein Sonderfall ist die <b>Dropdownliste </b> für Ganzzahlen. Es gibt keine Standard-, Min- oder Max-Werte, sondern nur eine einzelne Werteinstellung, mit der Sie eine Liste von Elementen definieren können.

* Jedes Element entspricht einem Element in der Dropdownliste.
* Der erste Wert für ein Element ist die eigentliche, interne Ganzzahl, die vom Graf verwendet wird. Stellen Sie sicher, dass diese für Ihren [Multiswitch](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md) richtig eingerichtet sind (sie beginnen bei 1, nicht bei 0).
* Der zweite Wert ist die dem Benutzer angezeigte UI-Bezeichnung.
* Mit dem dritten Kontrollkästchen können Sie ein Element als das standardmäßig ausgewählte Element markieren.
* Das X löscht ein Element, das + fügt ein Element hinzu.

![Eingabeparameter neu anordnen](exposing-a-parameter.resources/reorder-2.gif "Eingabeparameter neu anordnen"){width="512px"}

#### Neuanordnung

Sie können die Parameter neu anordnen, indem Sie die dunklen, gestreiften Handles auf die linke Seite des Namens des Eingabeparameters in der Liste ziehen und ablegen. Beachten Sie, dass sich Gruppierungsparameter auf die Reihenfolge auswirken können.

![Vorschau von Eingabeparametern](exposing-a-parameter.resources/parameter-preview-2.gif "Vorschau von Eingabeparametern"){width="512px"}

### VORSCHAU VON PARAMETERN

Da das Einrichten von Parametern schwierig sein kann, ohne das Endergebnis zu sehen, kann ein <b>Vorschaumodus</b> aktiviert werden, um zu überprüfen, wie die Parameterbenutzeroberfläche extern aussehen und sich verhalten wird. Klicken Sie auf die Registerkarte <b>Vorschau</b> oben in der Mitte des Eingabeparameter-Rollouts.

Normalerweise werden alle im <b>Vorschaumodus</b> vorgenommenen Änderungen *verworfen*. Sie können jedoch die <b>Schaltfläche zum Anwenden </b> neben dem Augensymbol verwenden, um die aktuellen Werte des <b>-Vorschaumodus</b> als *neue Standardwerte* festzulegen.

[Im Vorschaumodus können Sie auch eingebettete Vorgaben erstellen.](../../../compositing-graphs/manage-parameters/parameter-presets/parameter-presets.md)

>[!IMPORTANT]
>
> Der Vorschaumodus ist deaktiviert, wenn die [-kontextbezogene Bearbeitung &#x200B;](../../../interface/preferences-window/preferences-window.md) verwendet wird.

>[!WARNING]
>
> Im Vorschaumodus soll das Erlebnis eines [veröffentlichten Substance 3D-Assets (SBSAR)](../../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md) so genau wie möglich dargestellt werden. Daher gelten die auf dieser Seite aufgeführten Einschränkungen in diesem Modus, z. B. *statische Parameter, die in der Liste nicht vorhanden sind*.

![Eingabeparameter werden kopiert und eingefügt](exposing-a-parameter.resources/copy-paste-params-2.gif "Eingabeparameter werden kopiert und eingefügt"){width="512px"}

### KOPIEREN UND EINFÜGEN VON PARAMETERN

Die Parameter können zwischen den Grafen kopiert und eingefügt werden.

Ein einzelner Parameter kann mit der Schaltfläche &quot;Kopieren&quot; ![](exposing-a-parameter.resources/image2019-9-19-11-3-49.png) kopiert werden. Mehrere Parameter können über das Parametermenü &quot;![](exposing-a-parameter.resources/image2020-9-17-15-39-7.png)&quot; kopiert werden. Wählen Sie &quot;Eingaben kopieren&quot;, um alle Eingaben zu kopieren.

Wählen Sie &quot;Eingaben einfügen&quot; ![](exposing-a-parameter.resources/image2020-9-17-16-43-15.png) im Menü &quot;Parameter&quot; ![](exposing-a-parameter.resources/image2020-9-17-15-39-7.png), um einen oder mehrere Parameter einzufügen.

Wenn Sie Werte und nicht den eigentlichen freigelegte Parameter selbst übertragen möchten, [lesen Sie die Informationen zu Parametervorgaben.](../../../compositing-graphs/manage-parameters/parameter-presets/parameter-presets.md)

## Entfernen und Reinigen von freigelegten Parametern

Aufgrund der Art von Parametern können Probleme mit fehlenden oder nicht verwendeten Eingabeparametern auftreten, wenn auf dem Eingabeparameter mehrere Knoten gesteuert werden können oder wenn  vorhanden sein können, ohne einen Knoten zu steuern. Nachfolgend werden häufige Probleme und deren Lösungen beschrieben.

![Fehler bei Knotenparametern](exposing-a-parameter.resources/parameter-error.gif "Fehler bei Knotenparametern"){width="512px"}

### VERFOLGEN VON FEHLERHAFTEN PARAMETERN AUF KNOTEN

Mithilfe des Knotensuche-Tools &quot;![](exposing-a-parameter.resources/image2019-9-19-14-15-53.png)&quot;, das sich in der oberen Leiste der Graphansicht befindet, können Sie nachverfolgen, welcher Parameter von welchem Knoten verwendet wird. Klicken Sie darauf, um Knoten mithilfe bestimmter Parameter zu suchen.

Wenn ein Knoten ein tatsächliches Problem aufweist, zeigt er oben links ein Warnungskennzeichen ![](exposing-a-parameter.resources/image2019-9-19-14-23-54.png) an. Wenn Sie den Mauszeiger über das Abzeichen bewegen, wird eine QuickInfo mit weiteren Informationen angezeigt.

Um ein Problem zurückzusetzen und zu entfernen, klicken Sie für den Parameter, den Sie reparieren oder zurücksetzen möchten, auf die Dropdown-Schaltfläche &quot;![](exposing-a-parameter.resources/image2020-9-17-15-35-59.png)&quot; neben der Schaltfläche &quot;Funktion bearbeiten&quot; und wählen Sie &quot;![](exposing-a-parameter.resources/image2020-9-17-16-56-18.png) <b>Zurücksetzen&quot;. </b>Hiermit wird ein Parameter auf seinen vorherigen, nicht gelegt Zustand zurückgesetzt. Der blaue Name wird wieder grau, um dies widerzuspiegeln.

![Nicht verwendete Eingabeparameter löschen](exposing-a-parameter.resources/clean-inputs-2.gif "Nicht verwendete Eingabeparameter löschen"){width="512px"}

### BEREINIGEN NICHT VERWENDETER EINGABEPARAMETER

Wenn du den Überblick über deine Eingabeparameter verloren hast und nicht mehr weißt, welche davon verwendet werden, kannst du sie mit einem kleinen Tool bereinigen. Klicken Sie auf die Menüschaltfläche &quot;![](exposing-a-parameter.resources/image2020-9-17-15-39-7.png)&quot; des Eingabeparameters und wählen Sie &quot;<b>Eingaben bereinigen&quot; aus.</b>

Ein neues Dialogfeld mit allen nicht verwendeten Parametern wird angezeigt. Aktivieren bzw. deaktivieren Sie die Parameter, die Sie entfernen bzw. beibehalten möchten, und klicken Sie auf &quot;OK&quot;. Wenn kein Dialogfeld angezeigt wird, sind derzeit keine nicht verwendeten Parameter zum Bereinigen vorhanden.

![Parameter werden entfernt](exposing-a-parameter.resources/delete-param-2.gif "Parameter werden entfernt"){width="512px"}

### PARAMETER ENTFERNEN

Um einen verwendeten Parameter tatsächlich zu entfernen, sind zwei unterschiedliche Schritte erforderlich.

1. Klicken Sie auf dem Knoten mit dem offengelegten Parameter auf den Dropdown-Pfeil rechts neben der blau eingefärbten Schaltfläche „Funktion“: ![](exposing-a-parameter.resources/image2019-9-19-14-55-55.png). Wählen Sie dann &quot;Auf Standardwert zurücksetzen&quot;. Dadurch wird die Verwendung des Parameters auf diesem einen Knoten entfernt. für jeden anderen Knoten, der denselben Parameter verwendet, zu wiederholen. &quot;Auf Standardwert zurücksetzen&quot; setzt auch den Bereich des Parameter-Widgets auf den *weichen Bereich* zurück.
1. Klicken Sie in der Liste &quot;Eingabeparameter&quot; des Grafen auf das X rechts neben dem Parametereintrag. Dadurch wird der Parameter vollständig gelöscht. Wenn Knoten versuchen, diesen Parameter zu verwenden, wird ein Warnschild angezeigt (siehe oben).
