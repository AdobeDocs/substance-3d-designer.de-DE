---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/working-with-3d-scenes/exporting-scenes.html"
breadcrumb-title: ""
description: Exportieren Sie 3D-Szenen mit allen Bearbeitungen, die in Designer vorgenommen wurden, indem Sie die Aktion Szene exportieren im Menü 3D-Ansicht Szene verwenden.
helpx_creative_field: ""
helpx_description: Designer > Working with 3D scenes > Exporting scenes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Exportieren von Szenen
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: 275f2886ffb55c83739d20ddb5842b9edb1acab6
workflow-type: tm+mt
source-wordcount: '367'
ht-degree: 0%
---

# Exportieren von Szenen

Wenn Sie die Szene mit allen in Designer vorgenommenen Änderungen exportieren müssen, verwenden Sie die Option &quot;Szene exportieren...&quot;. Aktionen im Menü &quot;Szene&quot; von [3D-Ansicht](../../../../interface/3d-view/3d-view.md).

Bei Exporten in USD Formate stimmt der Inhalt der Szene mit der Struktur überein, die im [Szene-Browser](../../../../interface/3d-view/scene-browser/scene-browser.md) angezeigt wird.

Bei anderen Formaten hängen der Inhalt der Szene und ihre Innenstruktur von den vom ausgewählten Dateiformat unterstützten Funktionen ab.

>[!NOTE]
>
> Alle von Designer zur Szene hinzugefügten Elemente werden in die exportierte Szene aufgenommen: die Standard-Kamera, die Standard-Umgebung, alle Material kopiert alle zusätzlichen Lichter.

![Szenen-Exportaktionen](exporting-scenes.resources/exportActions.png "Szenen-Exportaktionen"){zoomable="yes"}

## Szene exportieren

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Die Aktion &quot;Szene exportieren...&quot; im Menü &quot;Szene&quot; exportiert bearbeitete 3D-Szenen destruktiv: Die Szene ist *reduziert*, und alle Verweise auf das Original gehen verloren.

Das bedeutet, dass Änderungen an der ursprünglichen Szene die exportierte Szene überhaupt nicht beeinflussen.

</td>
<td style="border: 0;" valign="top">

![Exportierte Szene-Dateien - Reduziert](exporting-scenes.resources/exportFlattened.png "Exportierte Szene-Dateien - Reduziert"){zoomable="yes"}

</td>
</tr>
</table>

## Szene als Ebenen exportieren

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Die Aktion &quot;Szene als Ebenen exportieren...&quot; wird in <b>USD</b>-Formate (.usd, .usda, .usdc, .usdz) exportiert und ist *nicht destruktiv*: Die exportierte Hauptdatei enthält eine *Verweiskette*, in der alle bearbeiteten Teile der neuen Szene in separaten USD gespeichert werden.

Dies bedeutet, dass Änderungen an der ursprünglichen Szene in die exportierte Szene übernommen werden.

</td>
<td style="border: 0;" valign="top">

![Exportierte Szene-Dateien - Layered](exporting-scenes.resources/exportLayered.png "Exportierte Szene-Dateien - Layered"){zoomable="yes"}

</td>
</tr>
</table>

Die exportierten Dateien folgen dieser Struktur:

* <b>Hauptdatei</b>
  * <b>.layers</b>: Referenziert die Unterebenen unten und deklariert die Geometrieüberschreibungen, die die Material an die von Designer erstellten Geometriekopien binden.
    * <b>.assembly</b>: Verweist auf die .Szene#-Datei und deklariert die Geometrieüberschreibungen, die die von Designer neu berechneten Daten der von überschriebenen Materialien betroffenen Geometrie enthalten.
      * <b>.Szene#</b>: Verweist auf die ursprüngliche Szene.
    * <b>.Kamera</b>: Deklariert die Kamera, die Designer der Szene hinzugefügt hat.
    * <b>.light</b>: Deklariert die von Designer zur Szene hinzugefügten Lichter.
    * <b>.Material</b>: Deklariert die Materialien, die der Szene von Designer hinzugefügt wurden und die exportierten Texturen verwenden.

## Texturen

Texturen werden in ein Verzeichnis neben der exportierten Datei exportiert und mit dem Suffix &quot;<b>\_Texturen</b>&quot; nach dieser benannt.

Sie verwenden das Format <b>PNG</b>, mit Ausnahme von HDR. Texturen (Gleitkommaformat), die das Format <b>EXR</b> verwenden.
