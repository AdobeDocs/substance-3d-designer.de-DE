---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/resources/vector-graphics-svg-resource.html"
breadcrumb-title: ""
description: Importieren und verwenden Sie SVG-Vektorgrafiken als Ressourcen in Substance 3D Designer für die Erstellung prozeduraler Materials.
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Vektorgrafiken (SVG)
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '792'
ht-degree: 1%
---

# Vektorgrafiken (SVG)

Substance 3D Designer unterstützt über das SVG-Format (skalierbare Vektorgrafiken) nur bestimmte Typen und Funktionsgruppen von Vektorgrafiken. SVG-Dateien können als externe Ressourcen importiert oder direkt in Designer erstellt werden.

Beim Importieren oder Erstellen werden die Daten direkt in die Paketdaten serialisiert, sodass keine externen Dateien erforderlich sind. Sie können dann mithilfe der [Vektorbearbeitungswerkzeuge](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md) in der 2D-Ansicht bearbeitet werden.

Vektorgrafiken können in Substance-Grafen wie über den [SVG-Knoten](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md) verwendet werden, der sie [in Pixel rasterte](../../learning-tutorials/essentials/glossary/glossary.md#r).

>[!TIP]
>
> **Adobe Illustrator-Dateien** (`.ai`) können in Designer importiert werden, siehe [Bitmap-Ressourcen aus Illustrator-Dateien](#bitmap-resources-from-illustrator-files) weiter unten.


## Attribute

SVG-Ressourcen in einem Paket verfügen über eine Reihe von Attributen, die Sie anpassen können. Die meisten Attribute dienen nicht hauptsächlich der Bibliotheksfilterung, aber eine Minderheit beeinflusst die Rendering-Qualität.

| Attributname | Zweck |
| :-- | :-- |
| **Identifizierung** | Wird zum Verweisen auf die SVG-Ressource in einem Paket verwendet und muss eindeutig sein. |
| **Dateipfad** | Der Pfad der SVG-Datei auf der Festplatte, auf die die Ressource verweist. |
| **Beschreibung** | Die Beschreibung, die in den Tooltips [Explorer](../../interface/the-explorer-window/the-explorer-window.md) und [Library](../../interface/the-library/the-library.md) für diese Ressource angezeigt wird. |
| **Kategorie** | Wird zum [Sortieren und Kuratieren der Ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in der [Bibliothek](../../interface/the-library/the-library.md) verwendet. |
| **Bezeichnung** | Wird zum [Sortieren und Kuratieren der Ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in der [Bibliothek](../../interface/the-library/the-library.md) verwendet. |
| **Autor** | Wird zum [Sortieren und Kuratieren der Ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in der [Bibliothek](../../interface/the-library/the-library.md) verwendet. |
| **Autoren-URL** | Wird zum [Sortieren und Kuratieren der Ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in der [Bibliothek](../../interface/the-library/the-library.md) verwendet. |
| **Tags** | Wird zum [Sortieren und Kuratieren der Ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in der [Bibliothek](../../interface/the-library/the-library.md) verwendet. |
| **Benutzerdaten** | Optionale zusätzliche Daten, nicht für Vektorgrafiken verwendet. |
| **In Bibliothek anzeigen** | Bestimmt, ob die SVG-Ressource in [&#x200B; der Bibliotheksansicht ausgeblendet werden soll.](../../interface/the-library/the-library.md) |
| **Qualität der Vektorgrafiken** | Beeinträchtigt die Rendering-Qualität. Der Bereich ist nicht linear und die beste Qualität wird bei 0,5 erreicht. |


## SVG-Authoring

Da Designer nur eine begrenzte Anzahl von Funktionen unterstützt, müssen Sie die verwendeten visuellen Funktionen beachten.

Im Allgemeinen gilt Folgendes:

* Nur einfache Grundformen und Pfade werden garantiert richtig gezeichnet
* Konturen werden unterstützt, führen jedoch nur zu einer Kontur mit einer Breite von 1 Pixel, und die Konturformatierung wird ignoriert.
* Gestrichelte Linienstile werden definitiv unterbrochen
* Text muss in Pfade/Konturen konvertiert werden, um gerendert zu werden
* Die folgenden Funktionen werden nicht unterstützt:
  * [Zusammengesetzte Pfade](https://helpx.adobe.com/ie/illustrator/desktop/manage-objects/reshape-transform-objects/create-compound-paths.html)
  * Erweiterte Funktionen wie Verläufe
  * Stilelemente für CSS-Eigenschaften


## Empfohlene Exportoptionen

Die Exportoptionen unterscheiden sich leicht von der jeweiligen Anwendung:

<table style="border: 0">
<tr style="border: 0">
<td width="70%" style="border: 0" valign="top">

### Adobe Illustrator

[Adobe Illustrator](https://www.adobe.com/de/products/illustrator.html) bietet die größte Kontrolle über Ihre SVG-Exporte, wenn Sie auf die folgenden Optionen achten.

* **Speichern als**, *nicht* &quot;Exportieren als&quot;!
* **Striche** werden nicht gut unterstützt. Verwenden Sie `Object > Path > Outline Stroke`, um sie zuverlässig anzuzeigen.
* Das **SVG-Profil** spielt keine große Rolle, obwohl das `Tiny`-Profil (hauptsächlich) auf Einstellungen zurückgesetzt wird, die definitiv korrekt sind.
* **Schriften**: In Pfade konvertieren
* **CSS-Eigenschaften:** Beliebige Option *außer* &quot;Stilelemente&quot;
* **Illustrator-Bearbeitungsfunktionen beibehalten**: deaktiviert
* **Responsive**: deaktiviert

Das Bild auf der rechten Seite zeigt die empfohlenen Exportoptionen.

>[!IMPORTANT]
>
> Zeichenflächen können das Ergebnis der generierten SVG-Datei beeinflussen. Einige Illustrator-Dateivorlagen enthalten mehrere Zeichenflächen.\
> Versuchen Sie, nur eine richtig zugeschnittene Zeichenfläche zu haben und diese beim Speichern als SVG im Zeichenflächenfenster auswählen zu lassen.

</td>
<td width="30%" style="border: 0" valign="top">

![Exportoptionen für Illustrator SVG](vector-graphics-svg-resource.resources/svg-export-options-ai.jpg "Exportoptionen für Illustrator SVG"){zoomable="yes" align="center"}
*Zum Vergrößern klicken*

</td>
</tr>
</table>

### Inkscape

Inkscape speichert nativ als SVG, hat jedoch weniger Kontrolle über das Dateiformat. Inkscape-Dateien funktionieren meist nativ in der Anwendung, jedoch mit einigen Einschränkungen:

* Striche werden in Substance 3D Designer nur als 1 px breit angezeigt. Verwenden Sie **Pfad > Kontur zu Pfad**, um sie zum Arbeiten zu bringen.
* Text funktioniert nicht. Verwenden Sie **Pfad > Objekt zu Pfad**, um Text zu bearbeiten.

### Adobe Photoshop

Photoshop verfügt über einen sehr eingeschränkten SVG-Exporter (`File > Export > Export as..`), der derzeit keine korrekten Ergebnisse für Substance 3D Designer erstellen kann. Sie können Ihre Form- und Pfadinformationen abrufen, aber Stil wird immer als Elemente gespeichert, was inkompatibel ist.

Es kann für einfache Schwarzweiß-Formmasken verwendet werden, bei denen eine Lösung darin besteht, das Alpha mithilfe von [Alpha Split](../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md) aus der SVG zu extrahieren.

Alternativ kann eine von Photoshop exportierte SVG [Importiert](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md) sein, sodass Sie die Stilinformationen anschließend [nativ in der Anwendung bearbeiten können.](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)

>[!TIP]
>
> **Photoshop-Dateien** (`.psd`) können in Designer importiert werden. Die Ebenen darin werden extrahiert und in [Bitmapressourcen](../bitmap-resource/bitmap-resource.md) konvertiert.\
> Alle in den Ebenen vorhandenen Vektorgrafiken werden gerastert.
>
> Weitere Informationen finden Sie auf der entsprechenden Seite: [Photoshop-Dateien werden importiert](../psd-resource/psd-resource.md).



## Bitmapressourcen aus Illustrator-Dateien

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ai-filetype-icon.png](vector-graphics-svg-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Adobe Illustrator-Dateien (`.ai`) können in Designer importiert werden. Die in diesen Dateien enthaltenen Zeichenflächen werden extrahiert, gerastert und in Bitmap-Ressourcen konvertiert.

Bei dieser Methode werden die Zeichenflächen mit allen visuellen Funktionen (Verläufe, Konturen, Muster, Effekte usw.) gerastert. auf Kosten des Verwerfens der Vektorinformationen.

Weitere Informationen finden Sie auf der entsprechenden Seite: [Importieren von Illustrator-Dateien](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
