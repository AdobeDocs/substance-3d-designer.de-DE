---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/graph-parameters.html"
breadcrumb-title: ""
description: Erfahren Sie, wie Sie in Substance 3D Designer Graf-Parameter erstellen und verwalten, um Material-Eigenschaften und -Verhaltensweisen zu steuern.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Graph parameters
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Graphenparameter
user-guide-description: ""
user-guide-title: ""
source-git-commit: d4c661f684d4f1b5e6a62a3efc712310b6943785
workflow-type: tm+mt
source-wordcount: '1492'
ht-degree: 1%
---

# Graphenparameter

Auf dieser Seite werden die Standardparameter für den <b>Substance-Graf </b> beschrieben.

Ein Graf verfügt über mehrere Parameter, die Sie ändern können. Sie können sie entweder durch Klicken auf *Leerraum* im Graf oder durch Auswählen des *Graf-Elements* im Bereich <b>Explorer</b> suchen. Die Parameter werden dann in der Parameteransicht angezeigt.

<a name="base-parameters"></a>

## Basisparameter

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Dieser Abschnitt enthält Parameter, die Auswirkungen auf *alle darin enthaltenen Knoten haben*.

Jeder Graf in diesem Knoten, für den die Basisparameter auf die [&#128279;](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)-Vererbung &quot;Relativ zum übergeordneten Element&quot;  festgelegt sind, erhält seine Werte aus den *Basisparametern des*-Grafen.

Die Basisparameterwerte des Grafen hängen wiederum vom Kontext ab, in dem der Graf verwendet wird.

</td>
<td style="border: 0;" valign="top">

![Basisparameter](graph-parameters.resources/doc-graph-props-base-params.png "Basisparameter"){width="512px" zoomable="yes"}

</td>
</tr>
</table>

Wenn der Graf beispielsweise in einem anderen Graf als Instanzknoten verwendet wird, verwenden seine Basisparameter standardmäßig die Methode &quot;Relativ zur Eingabe&quot;-Vererbung. Dies bedeutet, dass sie ihre Werte vom Knoten erhalten, der mit seinem primären Eingang verbunden ist. (außer sie wurden [überschrieben](#input-parameters))

In den meisten Fällen spielt die Vererbung eine wichtige Rolle bei der Definition dieser Werte und bei der Art und Weise, wie sich diese Werte im gesamten Graf ändern. Es wird daher dringend empfohlen, vor der Verwendung dieser Graf ein gutes Verständnis von [Vererbung in Substance-Parametern](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) zu erwerben.

|                      |                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|:---------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <b>Ausgabegröße</b> | Mit diesem Parameter können Sie die *Basisauflösung* von Bildern im Graf auswählen.  Verwenden Sie die <div><img data-preserve-html="true" height="22" src="graph-parameters.resources/props-output-size-lock.jpg"/></div> Sperrschaltfläche, damit die Höhen- und Breitenwerte übereinstimmen und das Bild quadratisch bleibt, wenn Größenanpassungen vorgenommen werden.<br><br>*Standard: (0,0) - Relativ zum übergeordneten Element* [Weitere Informationen](../../compositing-graphs/output-size/output-size.md) |
| <b>Ausgabeformat</b> | Ermöglicht die Auswahl von *base Bittiefe* im Graf aus den folgenden Optionen:<ul data-preserve-html="true"><li data-preserve-html="true">8 Bit</li><li data-preserve-html="true">16 Bit</li><li data-preserve-html="true">HDR. Low Precision 16F (16-Bit-Gleitkomma)</li><li data-preserve-html="true">HDR. High Precision 32F (32-Bit-Gleitkomma)</li></ul>*Standard: 8 Bit pro Kanal - Relativ zum übergeordneten Element* |
| <b>Pixelgröße</b> | Definiert die Pixelgröße. Es wird empfohlen, die **Width**- und **Height**-Werte auf **1** festzulegen.*Standard: (1,1) - Relativ zum übergeordneten Element* |
| <b>Kachelung-Modus</b> | Definiert den Basismodus &quot;*Kachelung&quot; &quot;*&quot; im Graf anhand der folgenden Optionen:<ul data-preserve-html="true"> <li data-preserve-html="true">Kein Wiederholen</li> <li data-preserve-html="true">Horizontales Wiederholen</li> <li data-preserve-html="true">Vertikales Wiederholen</li> <li data-preserve-html="true">H+V-Kachelung (horizontal und vertikal)</li> </ul>*Standard: H- und V-Kachelung - Relativ zum übergeordneten Element* |
| <b>Zufallswert</b> | Definiert die Basis *Zufallswert* für den Graf.  Verwenden Sie die <div><img data-preserve-html="true" height="22" src="graph-parameters.resources/prop-randomise.jpg"/></div> Schaltfläche, um dem zufälligen Seed einen neuen zufälligen Wert zuzuweisen.<br><br>*Standard: 0 - Relativ zum übergeordneten Element* |

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

<a name="attributes"></a>

## Attribute

Der Abschnitt <b>Attribute</b> enthält *Metadaten* für den Graf, der Informationen zum *Identifizieren*, zum *Kategorisieren* und zum *Anwenden* des Grafen, wie vom Autor entworfen, enthält.

</td>
<td width="33.33%" style="border: 0;" valign="top">

![Graf-Attribute](graph-parameters.resources/doc-graph-props-attributes.png "Graf-Attribute"){zoomable="yes"}

</td>
</tr>
</table>

+++Liste der Attribute

|                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|:---------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identifizierung** | Dies ist der Name des Grafen und muss *eindeutig* sein. Sie können nicht zwei oder mehr Graf mit der gleichen <b>Identifizierung</b> im selben Paket haben. Es wird als *Name* des Grafen im Bereich [Explorer](../../interface/the-explorer-window/the-explorer-window.md) verwendet.<br><br>*Hinweis:* Die Identifizierung *darf keine leere Zeichenfolge* sein. Leere Zeichenfolgen werden automatisch durch `_` oder `Substance_graph` ersetzt. Für diesen Wert können Sie *nur* der folgenden Zeichen verwenden: 2.**`A-Z, 1-9, @$%[{]}_-` Nicht autorisierte Zeichen werden automatisch durch `_` ersetzt.<br><br>*Standard: Neuer\_Graf oder vom Benutzer bei der Benutzererstellung festgelegt* |
| **Bezeichnung** | Die <b>Bezeichnung</b> wird anstelle der <b>Identifizierung</b> verwendet, um den *Namen* des Grafen anzuzeigen, um die Lesbarkeit in *Benutzerszenarien* zu verbessern - z. B. [Library](../../interface/the-library/the-library.md)-Eintrag oder [Instanzknoten](../creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)-Beschriftung.  Eine Beschriftung kann *nicht eindeutig* sein und Sonderzeichen enthalten.<br><br>*Tipp:* Wenn Sie einen Graf umbenennen - z. B. im [Explorer](../../interface/the-explorer-window/the-explorer-window.md) - möchten Sie möglicherweise auch seine Beschriftung ändern!<br><br>*Standard: Leer* |
| **Typ** | Der <b>Typ</b> wird verwendet, um den beabsichtigten Zweck eines [Substance-Grafen](../../compositing-graphs/substance-compositing-graphs.md) zu definieren. Es ist hauptsächlich für das [-Interoperabilitätsfeature &quot;Senden&quot; vorgesehen &#x200B;](../../interface/the-explorer-window/send-to-interoperability/send-to-interoperability.md). |
| **Materialmodell** | Durch das Festlegen des Materialmodells des Grafen wird sichergestellt, dass der entsprechende Shader in der 3D-Ansicht verwendet wird, wenn ein Shader *verfügbar ist, der dem Modell* entspricht.<br>Beispiel: Wenn Sie einen Graf mit dem Materialmodi &quot;`OpenPBR v1.1`&quot; in der 3D-Ansicht anzeigen, wird der Shader &quot;`OpenPBR Surface`&quot; für das Ziel-Material ausgewählt.<br><br>Wenn kein passender Shader gefunden wird oder das Modell des Grafen auf `Undefined` festgelegt ist, ist der für das Ziel-Material in der 3D-Ansicht verwendete Shader *unverändert*. |
| **Physische Größe** | Dieser Wert gibt die Dimension der Textur in der *physischen Welt* in X (Länge), Y (Breite) und Z (Height) an. Es steht daher in engem Zusammenhang mit dem Material, das im Graf hergestellt wird. Die Physische Größe kann zum Beispiel verwendet werden, um die Textur in ihrem richtigen Verhältnis in den <b>2D-Ansichten</b> und <b>3D-Ansichten</b> anzuzeigen.<br><br>*Tipp:* Die Physische Größe eines Substance-Grafen kann als Fließkommazahl3-Wert in Substance-Funktionsknoten abgerufen werden, die auf einen beliebigen Graf in diesem Graf angewendet wurden, wobei die [integrierte $physicalsize -Variable &#x200B;](../../function-graphs/variables/system-variables/system-variables.md) verwendet wird.<br><br>*Hinweis:* Der **Z**-Wert wird derzeit *nicht verwendet. in Konto* in der **3D-Ansicht**. Der **Height Scale**-Wert für das Material sollte daher mithilfe eines **Output**-Knotens festgelegt werden, der auf die **Höhenskala**-Nutzung festgelegt ist, oder direkt in den **Material Properties**.<br><br>*Standard: (0,0,0)* |
| **Symbol** | In diesem Bereich können Sie ein *Symbol* definieren, das von **Library** verwendet wird, um den Eintrag dieses Grafen anzuzeigen. (Sowohl als SBS als auch als SBSAR) Das Symbol wird auch in anderen Situationen verwendet, z. B. im Regal von [Substance 3D Painter](https://www.adobe.com/de/products/substance3d-painter.html). Der Bereich bietet die folgenden Optionen:<ul data-preserve-html="true"> <li data-preserve-html="true"><b>Durchsuchen</b>: Ermöglicht es Ihnen, Ihre Systemdateien nach dem <i>vorhandenen Bild</i> zu durchsuchen, das als Symbol verwendet werden soll</li> <li data-preserve-html="true"><b>Generieren</b>: Dadurch wird mithilfe unserer <a href="../../interface/3d-view/3d-renderers/3d-renderers.md">internen 3D-Renderer ein Symbol generiert</a></li> <li data-preserve-html="true"><b>Einfügen</b>: Ermöglicht das Einfügen der aktuell in der <i>Zwischenablage</i> enthaltenen Bilddaten als Symbol.</li> <li data-preserve-html="true"><b>Entfernen</b>: Mit dieser Option <i>wird das vorhandene Symbol entfernt</i>. Der Symbolsteckplatz <i>bleibt leer</i>.</li></ul>*Hinweis 1:* Die Option **Generieren** verwendet die **Physische Größe** des Grafen, um den `Height scale`-Wert für seinen Versatz-Effekt zu bestimmen. Wenn im Graf ein **Output**-Knoten vorhanden ist, der auf die `physicalSize`-Verwendung festgelegt ist, wird diese Ausgabe verwendet. Wenn keine solche Ausgabe vorhanden ist, wird stattdessen der Wert aus den **Attributen** des Grafen verwendet. Wenn der Wert des Attributs (0,0,0) ist, wird der Standardwert 10 verwendet.<br><br>*Hinweis 2:* Wenn in der Bibliothek kein Symbol definiert ist, wird stattdessen der *erste Bildausgang* des Grafen verwendet.<br><br>*Standard: Leer* |
| **Paket** | Der *absolute*-Dateiname für das **Paket**, zu dem dieser Graf gehört.Mit der Schaltfläche **Ordner** können Sie ein neues System *Dateibrowser-Fenster* an diesem Speicherort öffnen.*Standard: Paketdateiname/Leer, wenn das Paket nie gespeichert wurde* |
| **in SBSAR Gelegt** | Dadurch wird gesteuert, ob der Graf und seine Ausgaben in der **SBSAR**-Datei, die aus dem **Package** des Grafen veröffentlicht wurde, *angezeigt* werden können. Dies ist hilfreich, wenn einige Graf im Package nur als *Untergraph* für den Hauptpaket des Grafen verwendet werden und *nicht* in der **SBSAR** angezeigt werden soll.*Standard: Ja* |
| **In Bibliothek anzeigen** | Steuert, ob der Graf *sichtbar* in der **Library** sein soll, wenn das Paket in einem Speicherort gespeichert ist, der von **Library** *überwacht* wird.*Standard: Auf der Registerkarte &quot;Bibliothek&quot; in den Projekteinstellungen festgelegt* |
| **Beschreibung** | Dies ist der *Beschreibungstext* des Grafen.Sie wird in der *QuickInfo* für den Graf-Eintrag in der **Library**, in einem beliebigen **Instance**-Knoten für diesen Graf sowie in Software mit einer bestehenden **Substance-Integration**.*Standard: Leer* |
| **Kategorie** | Sie können dieses Feld verwenden, um eine *Kategorie* für dieses Graf-Element in der **Bibliothek** festzulegen.*Standard: Leer* |
| **Autor** | Sie können dieses Feld verwenden, um den *Namen* des Autors zu platzieren.*Standard: Leer* |
| **Autoren-URL** | In dieses Feld können Sie eine *URL* eingeben - z. B. die Website des Autors.*Standard: Leer* |
| **Tags** | Sie können dieses Feld verwenden, um Ihre eigenen *Tags* hinzuzufügen, um die *Durchsuchbarkeit* und die *Auffindbarkeit* des Grafen zu verbessern.*Standard: Leer* |
| **Gruppe** | Aktiviert die Gruppierung von Elementen im Menü Knoten. Ressourcen wie Graf oder Bitmaps, die einen gemeinsamen Gruppenwert verwenden, werden in einem nach der Gruppe benannten Abschnitt gruppiert. *Standard: Leer* |
| **Benutzerdaten** | Sie können dieses Feld verwenden, um Ihre eigenen zusätzlichen Daten hinzuzufügen. Dies ist nützlich für benutzerdefinierte Integrationen in Software von Drittanbietern. Substance 3D Painter und Sampler verwenden diese Benutzerdaten, um bestimmte Verhaltensweisen festzulegen.*Standard: Leer* |
| **Vorlagendaten** | Wenn ein Substance-Graf als Vorlage verwendet wird, legt dieses Attribut die Kategorie und den Untertitel [&#128279;](../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md) der Vorlage fest. Sie sind folgendermaßen voneinander getrennt: &lt;category>;&lt;subtitle> <br><br>*Standard: Leer* |

+++
<a name="input-parameters"></a>

## Eingabeparameter

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Alle für den Graf spezifischen Parameter, einschließlich [freigelegte Parameter](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md), sind [verwaltet](../../compositing-graphs/manage-parameters/manage-parameters.md), hier bearbeitet und in der Vorschau angezeigt.

[Parametervorgaben](../../compositing-graphs/manage-parameters/parameter-presets/parameter-presets.md) können auch für einige oder alle Parameter erstellt werden.

</td>
<td style="border: 0;" valign="top">

![Eingabeparameter](graph-parameters.resources/doc-graph-props-input-parameters.png "Eingabeparameter"){zoomable="yes"}

</td>
</tr>
</table>

+++Grundparameter überschreiben
Wenn Sie einen Graf in einem anderen Graf als [Instanzknoten](../creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) verwenden, können Sie den Standardwert für jeden Basisparameter auf diesem neuen Instanzknoten steuern.

Öffnen Sie das Hamburger-Menü oben im Abschnitt &quot;Eingabeparameter&quot; und gehen Sie zum Untermenü &quot;Basisparameter überschreiben&quot;, um einen Basisparameter auszuwählen, für den Sie einen beliebigen Standardwert festlegen möchten.

Der Editor des ausgewählten Grafen wird über der Liste der Parameterparameter angezeigt. Sie können dann ihren Wert und die [Vererbung &#x200B;](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md) wie gewünscht anpassen.

+++

>[!IMPORTANT]
>
> Die Registerkarten &quot;<b>Vorschau</b>&quot; und &quot;<b>Vorgaben</b>&quot; sind deaktiviert, wenn Sie die [-kontextbezogene Bearbeitung &#x200B;](../../interface/preferences-window/preferences-window.md) verwenden.

<a name="inputs"></a>

## Eingaben

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

In diesem Teil werden alle [Input](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md)-Knoten des Grafen aufgelistet.

Sie können die Reihenfolge der Elemente ändern, indem Sie ganz links auf den Auswahlpunkt klicken.

</td>
<td style="border: 0;" valign="top">

![Eingaben](graph-parameters.resources/doc-graph-props-inputs.png "Eingaben"){zoomable="yes"}

</td>
</tr>
</table>

<a name="outputs"></a>

## Ausgaben

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

In diesem Teil werden alle [Ausgabeknoten](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md) des Grafen angezeigt.

Sie können die Reihenfolge der Elemente ändern, indem Sie ganz links auf den Auswahlpunkt klicken.

</td>
<td style="border: 0;" valign="top">

![Ausgaben](graph-parameters.resources/doc-graph-props-outputs.png "Ausgaben"){zoomable="yes"}

</td>
</tr>
</table>
