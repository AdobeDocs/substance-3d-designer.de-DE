---
hold: true
title: Importieren von Illustrator-Dateien
description: Designer > Ressourcen > Illustrator-Dateien importieren
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '604'
ht-degree: 0%
---

# Importieren von Illustrator-Dateien

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="ai-artboard-resource.resources/ai-filetype-icon.png" alt="Adobe Illustrator-Dateisymbol">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer unterstützt das Extrahieren der Zeichenflächen von Adobe Illustrator-Dateien (`.ai`) in [Bitmap-Ressourcen](../../resources/bitmap-resource/bitmap-resource.md).

[Zeichenflächen](https://helpx.adobe.com/de/illustrator/desktop/create-manage-artboards/add-edit-artboards/introduction-to-artboards.html) sind die einzelnen Arbeitsflächen in einer Illustrator-Datei. Jede Zeichenfläche wird in eine separate Bitmapressource extrahiert.

</td>
</tr>
</table>

>[!NOTE]
>
> Diese Funktion steht unter Linux nicht zur Verfügung.\
> Auf dieser Plattform werden `.ai` Dateien als generische Ressourcen importiert, und vorhandene Pakete, die auf Zeichenflächen verweisen, werden mit Bitmap-Ressourcen geladen, die `Linked file not found` Warnungen auslösen.

## Zeichenflächen importieren

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Die Zeichenflächenextraktion kann wie folgt ausgelöst werden:
* Die Datei &quot;`.ai`&quot; wird in einem Paket oder Ordner im Explorer abgelegt.
* Die Datei &quot;`.ai`&quot; wird auf einem Substance-Graf abgelegt.
* Verwenden der Aktion **Link > Illustrator-Datei** im Kontextmenü eines Pakets oder Ordners im Explorer

Das Dialogfeld **Bilder auswählen** wird geöffnet, in dem Sie auswählen können, welche Zeichenflächen in Bitmapressourcen extrahiert werden sollen.

>[!INFO]
> 
> Die Zeichenflächenextraktion erfolgt durch ein dediziertes Tool namens `aiserver`. Sie wird aufgerufen, wenn eine `.ai`-Datei zum ersten Mal in einer Sitzung geladen wird, und wird in den laufenden Prozessen auf dem System aufgelistet.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-import-dialog.png" alt="Zeichenflächenextraktion im Dialogfeld &quot;Bilder auswählen&quot;">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### Zeichenfläche in Bitmap-Ressource

Die Bitmapressourcen werden in einem Ordner erstellt, der nach der Datei &quot;`.ai`&quot; mit einem dedizierten Symbol benannt ist, und werden nach den Zeichenflächen in der Illustrator-Datei benannt.

Jede Bitmapressource ist eine [Rasterung](../../learning-tutorials/essentials/glossary/glossary.md#r) der entsprechenden Zeichenfläche mit der Auflösung dieser Zeichenfläche. Vektoren werden in Pixel gerendert.

Wenn Sie die Ressource in einem Substance-Graf als [Bitmapknoten](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) verwenden, können Sie den **Größenänderungsmodus**-Parameter des Knotens verwenden, um zu steuern, wie die Zeichenfläche einer Textur mit einer Potenz von zwei zugeordnet wird.

Der Bitmap-Knoten wird automatisch mit der kleinsten Auflösung von zwei Pixeln erstellt, die in die Zeichenfläche passen, und sein Parameter **Größenänderungsmodus** ist standardmäßig auf `Stretch` festgelegt.

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-explorer.png" alt="Zeichenflächenextraktion im Dialogfeld &quot;Bilder auswählen&quot;">

</td>
</tr>
</table>

>[!NOTE]
> 
> Wenn die Illustrator-Datei *Schriftarten* verwendet, die nicht auf Ihrem System installiert sind, werden die Zeichenflächen mit fehlenden Glyphen gerastert.\
> In diesem Fall müssen Sie möglicherweise die Schriften installieren oder den Text vor dem Import in Illustrator in Konturen konvertieren.

### Als Identifizierung indizieren

Die Bitmapressource verweist anhand ihres Index auf die Zeichenfläche in der Datei &quot;`.ai`&quot;.\
Dies bedeutet zwei Dinge:
* Durch das Umbenennen der Zeichenfläche in der Illustrator-Datei wird der Name der Bitmapressource in Designer nicht geändert.
* Das Neuanordnen oder Löschen von Zeichenflächen in der Datei &quot;`.ai`&quot; führt dazu, dass die Bitmapressourcen auf verschiedene Zeichenflächen verweisen. Dies kann zu Verwirrung führen, da sich die Namen der Bitmapressourcen nicht ändern.

Weitere Informationen dazu, wie Designer Änderungen an der Datei `.ai` behandelt, finden Sie im Abschnitt [Automatische Aktualisierung](#auto-refresh) weiter unten.

## Automatische Aktualisierung

Wenn die Quelldatei &quot;`.ai`&quot; bearbeitet und in Illustrator gespeichert wird, werden die Zeichenflächen automatisch neu extrahiert und die entsprechenden Bitmapressourcen automatisch aktualisiert.

Änderungen an der Anzahl oder den Namen der Zeichenflächen werden jedoch nicht berücksichtigt. Genauer gesagt:
* Die Namen der Bitmap-Ressourcen werden beim ersten Import festgelegt und nicht aktualisiert, wenn sich die Zeichenflächennamen ändern.
* Gelöschte Zeichenflächen führen dazu, dass in den entsprechenden Bitmapressourcen eine Warnung `Linked file not found` ausgelöst wird. Die Ressource kann weiterhin manuell gelöscht werden.
* Hinzugefügte Zeichenflächen werden nicht automatisch importiert. Sie können die Datei `.ai` erneut importieren, um die neuen Zeichenflächen in Bitmapressourcen zu extrahieren.

## Illustrator-Dateien in der Bibliothek

Illustrator-Dateien können in der Designer Library aufgelistet werden, wenn sie an einem Speicherort vorhanden sind, der [&#x200B; der Library &#x200B;](../../interface/preferences-window/project-settings/project-settings.md#library) hinzugefügt wurde, und ein Bibliotheksfilter [eingerichtet wurde, um sie auffindbar zu machen](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md).

Die Zeichenflächen der Illustrator-Datei werden auch aufgelistet, wenn die Einstellung **Ebenen in Photoshop-Dokumenten anzeigen** sich über der Liste der hinzugefügten Speicherorte in den Projekteinstellungen befindet.
