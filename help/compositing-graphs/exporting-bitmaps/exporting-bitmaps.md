---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/exporting-bitmaps.html"
breadcrumb-title: ""
description: Erfahren Sie, wie Sie Texturen und Bitmaps aus Substance-Compositing-Grafen für die Verwendung in externen Anwendungen und Workflows exportieren.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Exporting Bitmaps
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Exportieren von Bitmaps
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 2%
---

# Exportieren von Bitmaps

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

Auf dieser Seite wird erläutert, wie Substance 3D Designer in viele verschiedene Bitmap-Dateiformate exportieren kann und wie mehrere UV-Tiles stapelweise exportiert werden.Wenn Sie [&#x200B; in PSD-Dateien &#x200B;](../exporting-psd-files/exporting-psd-files.md) exportieren möchten, gibt es eine separate dedizierte Seite dafür.

</td>
<td width="70%" style="border: 0;" valign="top">

![Exportieren vereinfacht](exporting-bitmaps.resources/exportflow.png "Exportieren vereinfacht")

</td>
</tr>
</table>


## Exportieren von Konzepten

Beachten Sie beim Exportieren einer Bitmap Folgendes:

* Sie **exportieren aus einem Graf**, nicht aus einem Paket. Ein Paket generiert keinen Bildinhalt für sich.
* Die Anzahl (und Auflösung) der exportierten Bitmaps wird durch die **Ausgaben** eines Grafen bestimmt.
* Filetype ist für alle Ausgaben/Bitmaps festgelegt.
* Das Exportieren unterscheidet sich von [Veröffentlichen](../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md). Vergewissern Sie sich, dass Sie den Unterschied gut verstehen!

## Anzeigen des Dialogfelds &quot;Ausgaben exportieren&quot;

Sobald Sie zum Exportieren bereit sind, gibt es zwei Möglichkeiten, auf das Dialogfeld &quot;Exportieren&quot; zuzugreifen:

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Klicken Sie im Fenster [Explorer](../../interface/the-explorer-window/the-explorer-window.md) mit der rechten Maustaste auf den zu exportierenden Graf, und wählen Sie **&quot;Ausgaben als Bitmaps exportieren&quot;** aus.

![](exporting-bitmaps.resources/export-explorer.gif){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

Klicken Sie in der [Graphansicht](../../interface/the-graph-view/the-graph-view.md) auf die Schaltfläche &quot;Extras&quot; ![](exporting-bitmaps.resources/tools-button.png) und wählen Sie **&quot;Ausgaben exportieren...&quot;**.

![](exporting-bitmaps.resources/export-graph.gif){zoomable="yes"}

</td>
</tr>
</table>

## Texturen exportieren

Das Dialogfeld &quot;Ausgaben exportieren&quot; wird standardmäßig mit der Registerkarte &quot;Texturen&quot; geöffnet, auf der Sie die vom Graf ausgegebenen Texturen exportieren können.
Hier finden Sie Optionen zum Anpassen des Exports.

1. **Ziel:** Speicherort für alle zu speichernden Dateien.
2. **Format:** Dateityp wird für alle exportierten Dateien verwendet.
3. **Muster:** Generische Methode zum Generieren von Dateitypen basierend auf Metadaten-Schlüsselwörtern. Ein Beispieldateiname, der auf der ersten Ausgabe basiert, wird unten zur Überprüfung angezeigt.\
   Im Folgenden sind alle verfügbaren Optionen aufgeführt:
   * `$(graph)` - Name des aktuellen Grafen
   * `$(identifier)` - Identifizierung der aktuellen Ausgabe
   * `$(description)` - Beschreibung der aktuellen Ausgabe
   * `$(label)` - Bezeichnung der aktuellen Ausgabe
   * `$(user\_data)` - benutzerdefinierte Benutzerdaten der aktuellen Ausgabe
   * `$(group)` - Ausgabegruppe der aktuellen Ausgabe
   * `$(colorspace)` - Farbraum der aktuellen Ausgabe (nur verfügbar für die Modi *OCIO* und *Adobe ACE* [Farbmanagement](../../color-management/color-management.md))
4. **Ausgaben:** Aktivieren oder deaktivieren Sie bestimmte Ausgaben und Ausgabegruppen auf Ihrem Graf. Schaltflächen können alle aktiviert oder deaktiviert werden. Nützlich, wenn nur eine Bitmap geändert wurde.
5. **Automatischer Export:** Schaltfläche zum Umschalten, um den automatischen erneuten Export von Graphausgaben zu aktivieren, sobald eine Änderung vorgenommen wird. Nur für aktuellen Graf. Kann je nach Einstellung schwer und langsam sein.
6. **Exportieren:** Exportiert mit den aktuellen Einstellungen oder schließt das Dialogfeld.

![Dialogfeld für Exportausgaben](exporting-bitmaps.resources/fromgraph-1.png "Dialogfeld für Exportausgaben"){align="center"}

>[!INFO]
> 
> Texturen werden mit der im Graf berechneten Auflösung exportiert, die oft von der übergeordneten Auflösung des Grafen erbt wird. Wechseln Sie zur Seite [Ausgabegröße](../../compositing-graphs/output-size/output-size.md), um mehr darüber zu erfahren, wie die Bildauflösung in Substance-Grafen berechnet wird.

## Batch-Texturen

Bei der Arbeit mit UV-Tile-Meshs in Designer kann das Dialogfeld &quot;Exportieren&quot; etwas anders verwendet werden, sodass mehrere UV-Tiles gleichzeitig exportiert werden können. Vergewissern Sie sich, dass Sie diesen Arbeitsablauf verstehen und einen [Substance-Graf](../../compositing-graphs/substance-compositing-graphs.md) ordnungsgemäß einer oder mehreren UV-Tiles zugewiesen haben.\
Die Registerkarte &quot;Stapel&quot; ist auch eine schnellere Möglichkeit, Ihren Graf mit einer anderen Auflösung als der Arbeitsauflösung (übergeordnete Auflösung) zu exportieren.

Starten Sie das Dialogfeld mit denselben Methoden wie oben beschrieben. Stellen Sie nur sicher, dass Sie mit der rechten Maustaste auf *auf dem UV-Tile-zugeordneten Graf im Explorer* klicken oder dass Sie *den spezifischen UV-Tile-zugeordneten Graf* in der Graphansicht geöffnet haben, wenn Sie die Schaltfläche &quot;Extras&quot; verwenden.

1. **Batch-Texturen:** Stellen Sie sicher, dass Sie diese Registerkarte anstelle der standardmäßigen Registerkarte **Texturen** auswählen. Andernfalls sind die Optionen 2-3 nicht verfügbar.
2. **UV-Kacheln:** Ebenso wie bei den Ausgaben können Sie den Export bestimmter UV-Kacheln aktivieren oder deaktivieren.
3. **[Ausgabegröße](../../compositing-graphs/output-size/output-size.md):** Überschreiben Sie die Exportauflösung, sodass Sie beim Exportieren mit maximaler Größe kleiner und effizienter arbeiten können.

![Dialogfeld für Batch-Exportausgaben](exporting-bitmaps.resources/batch.png "Dialogfeld für Batch-Exportausgaben"){align="center"}

## MaterialX

Auf der [dedizierten Seite](../export-materialx/export-materialx.md) finden Sie Informationen zum Exportieren von Graphausgaben nach [MaterialX](../../learning-tutorials/essentials/glossary/glossary.md#m).
