---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/resources/bitmap-resource.html"
breadcrumb-title: ""
description: Erfahre, wie du in Substance 3D Designer Bitmap-Ressourcen importieren, erstellen und verwenden kannst, um Materialien auf Basis von Texturen zu erstellen.
helpx_creative_field: ""
helpx_description: Designer > Resources > Bitmap resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Bitmaps
user-guide-description: ""
user-guide-title: ""
source-git-commit: 321f200d947104d22d1df19522750b4cb060bbf0
workflow-type: tm+mt
source-wordcount: '545'
ht-degree: 1%
---

# Bitmaps

Eine Bitmapressource ist eine Ressource in einem [Paket](../../learning-tutorials/essentials/glossary/glossary.md#p).

Es kann beim Substance von Grafen über den [Bitmapknoten](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) verwendet, als Eingabe in den [Baker](../../bakers/bakers.md) eingespeist, direkt als Textur in den [3D-Ansichten](../../interface/3d-view/3d-view.md) angewendet, ...


## Speicher

Bitmaps sind in der Regel die größte Ressource, mit der sich Designer beschäftigt. Deshalb ist es gut zu verstehen, wie Designer diese Dateien mit seinen zwei Hauptdateitypen behandelt.

### In Substance 3D-Dateien (SBS)

Wie Bitmaps in SBS gespeichert werden, hängt davon ab, ob Sie [einen Link erstellen oder sie importieren](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md). Stellen Sie sicher, dass Sie mit dem Konzept vertraut sind.\
Erstellte oder importierte Bitmaps können mit den [Bitmap-Malwerkzeugen](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) bearbeitet werden.

Im Gegensatz zu SVG-Ressourcen (Vektorgrafiken) werden Bitmaps immer extern gespeichert:
* Auf **verknüpfte** Bitmaps wird an ihrem aktuellen Speicherort auf dem Datenträger verwiesen, und Designer speichert einen Verweis auf diesen Speicherort in den Paketdaten.
* **Erstellte oder importierte** Bitmaps in neuen Paketen werden an einem temporären Speicherort gespeichert, bis die Paketdatei auf dem Datenträger gespeichert wird. Nach dem Speichern auf dem Datenträger werden Bitmaps in einem Ordner &quot;`<package_name>.resources`&quot; neben dem Paket gespeichert.

### In Substance 3D Assets (SBSAR)

In [SBSAR-Dateien](../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md) sind Bitmaps, die aktiv am Ergebnis von Grafen beteiligt sind, *eingebettet* in die Datei. Dies bedeutet, dass sie einen großen Einfluss auf die endgültige SBSAR-Dateigröße haben.

>[!TIP]
>
> Weitere Informationen zu diesen Auswirkungen finden Sie auf der Seite [Richtlinien zur Dateigrößenreduzierung](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md) im Abschnitt [Best Practices](../../learning-tutorials/essentials/best-practices/best-practices.md).\
> Die Seite enthält Empfehlungen zur Minimierung der Dateigröße von Bitmaps, die in SBSAR-Dateien eingebettet sind.


## Dateityp, Farbmodus und Auflösung

Es werden zwar viele Bilddateitypen unterstützt, aber für jeden Anwendungsfall ist die passende Option die richtige.\
Zu den relevanten Kriterien gehören:
* **Komprimierung:** Verlustfrei vs. verlustbehaftet, sowie Auswirkungen auf die Dateigröße.
* **Bittiefe:** Unterstützung für glatte Verläufe, Gleitkomma-Präzision und HDR.
* **Farbmodus:** RGB, RGBA, Graustufen.


## Attribute

Bitmapressourcen in einem Paket verfügen über eine Reihe von Attributen, die Sie anpassen können.\
Die meisten Attribute dienen keinem Hauptzweck und sind für Bibliotheksfilter vorgesehen, obwohl eine Minderheit die Dateigröße beeinflusst.

| Name | Beschreibung |
| :-- | :-- |
| **Identifizierung** | Wird zum Verweisen auf die Bitmapressource in einem Paket verwendet, muss eindeutig sein. |
| **Dateipfad** | Der Pfad der Bitmap, auf die die Ressource verweist, auf dem Datenträger. |
| **Beschreibung** | Die Beschreibung, die in den Tooltips [Explorer](../../interface/the-explorer-window/the-explorer-window.md) und [Library](../../interface/the-library/the-library.md) für diese Ressource angezeigt wird. |
| **Kategorie** | Wird zum [Sortieren und Kuratieren der Ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in der [Bibliothek](../../interface/the-library/the-library.md) verwendet. |
| **Bezeichnung** | Wird zum [Sortieren und Kuratieren der Ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in der [Bibliothek](../../interface/the-library/the-library.md) verwendet. |
| **Autor** | Wird zum [Sortieren und Kuratieren der Ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in der [Bibliothek](../../interface/the-library/the-library.md) verwendet. |
| **Autoren-URL** | Wird zum [Sortieren und Kuratieren der Ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in der [Bibliothek](../../interface/the-library/the-library.md) verwendet. |
| **Tags** | Wird zum [Sortieren und Kuratieren der Ressource](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md) in der [Bibliothek](../../interface/the-library/the-library.md) verwendet. |
| **Benutzerdaten** | Optionale zusätzliche Daten, nicht für Bitmaps verwendet. |
| **In Bibliothek anzeigen** | Bestimmt, ob die Bitmap in [der Bibliotheksansicht ausgeblendet werden soll.](../../interface/the-library/the-library.md) |
| **Bitmapformat** | Raw oder Jpeg hat einen großen Einfluss auf die SBSAR-Dateigröße. Weitere Informationen finden Sie in unseren [Richtlinien zur Dateigrößenreduzierung](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md). |
| **Bitmapkomprimierungsqualität** | Hat nur Auswirkungen auf die JPEG-Komprimierung und bestimmt die Balance zwischen Qualität und Dateigröße. |


## Bitmapressourcen aus Photoshop- und Illustrator-Dateien

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![psd-filetype-icon.png](bitmap-resource.resources/psd-filetype-icon.png){width="64"}
![ai-filetype-icon.png](bitmap-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Adobe Photoshop (`.psd`)- und Adobe Illustrator (`.ai`)-Dateien können in Designer importiert werden. Die in diesen Dateien enthaltenen Ebenen und Zeichenflächen werden extrahiert und in Bitmap-Ressourcen konvertiert.

Weitere Informationen finden Sie auf den entsprechenden Seiten:
* [Importieren von Photoshop-Dateien](../psd-resource/psd-resource.md)
* [Importieren von Illustrator-Dateien](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
