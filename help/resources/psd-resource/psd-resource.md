---
hold: true
title: Importieren von Photoshop-Dateien
description: Designer > Ressourcen > Photoshop-Dateien importieren
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 0%
---

# Importieren von Photoshop-Dateien

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="psd-resource.resources/psd-filetype-icon.png" alt="Adobe Illustrator-Dateisymbol">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer unterstützt das Extrahieren der Arbeitsfläche und der Ebenen von Adobe Photoshop-Dateien (`.psd`) in [Bitmap-Ressourcen](../../resources/bitmap-resource/bitmap-resource.md).

[Ebenen](https://helpx.adobe.com/de/photoshop/desktop/create-manage-layers/get-started-layers/layers-overview.html) sind die Einzelkomponente eines Bildmaterials in einer Photoshop-Datei. Jede Ebene wird in eine separate Bitmapressource extrahiert.

</td>
</tr>
</table>


## Ebenen importieren

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Die Ebenenextraktion kann wie folgt ausgelöst werden:
* Die Datei &quot;`.psd`&quot; wird in einem Paket oder Ordner im Explorer abgelegt.
* Die Datei &quot;`.psd`&quot; wird auf einem Substance-Graf abgelegt.
* Verwenden der Aktion **Link > Bitmap** im Kontextmenü eines Pakets oder Ordners im Explorer

Das Dialogfeld **Bilder auswählen** wird geöffnet, in dem Sie auswählen können, welche Ebenen in Bitmapressourcen extrahiert werden sollen.\
Das Element der obersten Ebene der Photoshop-Datei ist die Arbeitsfläche (die reduzierte Version des Bildmaterials). Die anderen Elemente sind die einzelnen Ebenen.

Mit der Option **Voller Rahmen** können Sie die Ebenen innerhalb der Begrenzungen der gesamten Arbeitsfläche extrahieren, anstatt ihres diskreten Begrenzungsrahmens.\
Dies ist nützlich, um die relative Position von Ebenen beizubehalten, die die Grenzen der Arbeitsfläche erreichen.

>[!INFO]
> 
> Die Ebenenextraktion wird von einem dedizierten Tool mit dem Namen &quot;`psdparse`&quot; durchgeführt. Sie wird beim Laden einer `.psd`-Datei aufgerufen und wird in den ausgeführten Prozessen auf dem System aufgeführt.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-import-dialog.png" alt="Ebenenextraktion im Dialogfeld &quot;Bilder auswählen&quot;">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Ressource &quot;Ebene zu Bitmap&quot;

Die Bitmapressourcen werden in einem Ordner erstellt, der nach der Datei &quot;`.psd`&quot; mit einem dedizierten Symbol benannt ist, und werden nach den Ebenen in der Photoshop-Datei benannt.

Jede Bitmapressource ist eine [Rasterung](../../learning-tutorials/essentials/glossary/glossary.md#r) der entsprechenden Ebene mit der Auflösung dieser Ebene. Das heißt, Vektoren und Text werden in Pixel gerendert.\
Dies gilt auch für die reduzierte Arbeitsfläche, die nach der Datei &quot;`.psd`&quot; benannt ist.

Wenn Sie die Bitmapressourcen in einem Substance-Graf als [Bitmapknoten](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) verwenden, können Sie den **Größenänderungsmodus**-Parameter des Knotens verwenden, um zu steuern, wie die Ebenen Texturen mit einer Potenz von zwei Auflösungen zugeordnet werden.

Der Bitmap-Knoten wird automatisch mit der kleinsten Zweierpotenz erstellt, die in die Ebene passt, und sein Parameter &quot;**Größenänderungsmodus&quot;**&quot; ist standardmäßig auf &quot;`Stretch`&quot; festgelegt.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-explorer.png" alt="Ebenenextraktion im Dialogfeld &quot;Bilder auswählen&quot;">

</td>
</tr>
</table>

>[!NOTE]
> 
> Wenn die Photoshop-Datei *Schriftarten* verwendet, die nicht auf Ihrem System installiert sind, werden die Ebenen mit fehlenden Glyphen gerastert.\
> In diesem Fall müssen Sie möglicherweise die Schriften installieren oder den Text vor dem Import in Pixel in Photoshop rastern.

### Ebenendatei als Identifizierung

Die Bitmapressource zeigt anhand ihres Dateinamens auf die gerasterte Version der Ebene. E.g. Auf eine Ebene &quot;`my_layer`&quot; wird von der Bitmapressource mit dem Pfad &quot;`<psd_file_path>/my_layer.png`&quot; verwiesen.

Dies bedeutet, dass diese Ressourcen genauso funktionieren wie normale Bitmapressourcen, und durch das Neuanordnen von Ebenen in der Datei &quot;`.psd`&quot; wird die Verknüpfung mit den entsprechenden Bitmapressourcen nicht aufgehoben.

Weitere Informationen dazu, wie Designer Änderungen an der Datei `.psd` behandelt, finden Sie im Abschnitt [Automatische Aktualisierung](#auto-refresh) weiter unten.


## Automatische Aktualisierung

Wenn die Quelldatei &quot;`.psd`&quot; bearbeitet und in Photoshop gespeichert wird, werden die Ebenen automatisch neu extrahiert, und die Bitmapressourcen werden automatisch aktualisiert.

Änderungen der Anzahl oder Namen der Ebenen werden jedoch nicht berücksichtigt. Genauer gesagt:
* Die Namen der Bitmapressourcen werden beim ersten Import festgelegt und nicht aktualisiert, wenn sich die Ebenennamen ändern.
* Gelöschte oder umbenannte Ebenen führen dazu, dass eine Warnung `Linked file not found` für die entsprechenden Bitmapressourcen ausgelöst wird. Die Ressource kann weiterhin manuell gelöscht werden.
* Hinzugefügte Ebenen werden nicht automatisch importiert. Sie können die Datei `.psd` erneut importieren, um die neuen Ebenen in Bitmapressourcen zu extrahieren.

## Photoshop-Dateien in der Bibliothek

Photoshop-Dateien können in der Designer Library aufgelistet werden, wenn sie an einem Speicherort vorhanden sind, der [&#x200B; der Library &#x200B;](../../interface/preferences-window/project-settings/project-settings.md#library) hinzugefügt wurde, und ein Bibliotheksfilter [eingerichtet wurde, um sie auffindbar zu machen](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md).

Die Ebenen der Photoshop-Datei werden auch aufgelistet, wenn die Einstellung **Ebenen in Photoshop-Dokumenten anzeigen** sich über der Liste der hinzugefügten Speicherorte in den Projekteinstellungen befindet.
