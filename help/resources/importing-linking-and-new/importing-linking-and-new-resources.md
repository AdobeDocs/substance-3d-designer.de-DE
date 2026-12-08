---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/resources/importing-linking-and-new-resources.html"
breadcrumb-title: ""
description: Hier erfahren Sie, wie Sie in Substance 3D Designer neue Ressourcen für Ihre Material-Projekte importieren, verknüpfen und erstellen.
helpx_creative_field: ""
helpx_description: Designer > Resources > Importing, linking and new resources
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Ressourcen importieren/verknüpfen und neue Ressourcen erstellen
user-guide-description: ""
user-guide-title: ""
source-git-commit: 69c74526c4f4c672e998f67d950ec2a63ada08ae
workflow-type: tm+mt
source-wordcount: '643'
ht-degree: 1%
---

# Ressourcen importieren/verknüpfen und neue Ressourcen erstellen

Designer unterstützt drei Modi zum Einbringen oder Erstellen von Ressourcen für die Verwendung in Ihren Projekten.

Auf alle Methoden kann über das Kontextmenü eines Pakets oder Ordnerelements im Explorer zugegriffen werden.

[Unterstützte Ressourcen](../resources.md#resource-types) können ebenfalls in ein Paket abgelegt werden, um den Importvorgang auszulösen.
Wenn die Ressource importiert werden kann, werden Sie aufgefordert, den Importmodus auszuwählen. Ist dies nicht der Fall, wird die Ressource verknüpft.

Dateien, die keine unterstützten Ressourcen sind oder [Extraktion](#extracted-resources) nicht unterstützen, sind als [generische Ressourcen](../resources.md#resource-types) verknüpft.


## Neue Ressourcen

Wenn Sie eine neue Ressource erstellen, wird eine Ressource in Ihrem Paket von Grund auf neu erstellt.

Dazu gehören Bitmaps, Vektorgrafiken und 3D-Szenen. Die neue Ressource wird in Ihrem Paket erstellt und kann in Designer bearbeitet werden.

Erstellte Bitmaps und Vektorgrafiken funktionieren genauso wie importierte Ressourcen. Für Bitmaps erstellt Designer eine Datei in `<package_name>.resources` neben dem Paket.

3D-Szene-Ressourcen können mithilfe der Aktion &quot;`Scene > Create 3D resource from current scene`&quot; aus den 3D-Ansichten erstellt werden.\
Diese Ressource befindet sich nur in den Paketdaten als Beschreibung der Szene, die auf externe Dateien wie 3D-Szenen und Texturen verweisen kann.


## Importierte Ressourcen

Beim Importieren einer Ressource wird die Quelldatei neben der SBS in einen Ordner &quot;`<package_name>.resources`&quot; (Bitmaps) kopiert oder direkt in die Paketdaten serialisiert (Vektorgrafiken).
Die Kopie wird dann als Ressource in Ihrem Paket verwendet.

Eine importierte Bitmap kann in Designer mit den [Bitmap-Malwerkzeugen](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md) in der 2D-Ansicht bearbeitet werden. Dasselbe gilt für die importierte SVG-Datei mit den [Vektorbearbeitungswerkzeugen](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md).

Importierte Ressourcen sind **nicht mehr mit ihren ursprünglichen Quelldateien verknüpft**: Änderungen an der Quelldatei werden nicht auf die importierte Kopie übertragen.

Im Fall von [AxF-Dateien](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md) ist der Prozess etwas komplizierter. Substance-Graf und Bitmap-Ressourcen werden aus dem AxF-Paket erstellt. Alle diese können jedoch weiterhin in ihren jeweiligen Editoren bearbeitet werden: Graphansicht oder 2D-Ansicht.

>[!WARNING]
>
> Bei neuen Paketen werden importierte und neue Ressourcen erst auf der Festplatte gespeichert, wenn Sie das Paket speichern. Bis dahin lebt alles an einem provisorischen Ort und ist verloren, wenn Designer geschlossen wird.


## Verknüpfte Ressourcen

Das Verknüpfen einer Ressource bedeutet, dass Designer die Quelldatei an ihrem ursprünglichen Speicherort auf der Festplatte referenziert. Diese Quelldatei ist **schreibgeschützt**, was durch ein Vorhängeschlosssymbol auf der Ressource gekennzeichnet ist.

Verknüpfte Ressourcen sind **mit ihren Quelldateien synchron**: Wenn die Quelldatei geändert wird, lädt Designer die Ressource in Ihrem Paket automatisch neu und aktualisiert sie.

Daher können eine Bitmap, die auf dem edited in Photoshop ist, Vektorgrafiken, die in Illustrator bearbeitet werden, oder eine 3D-Szene, die in einer 3D-Anwendung bearbeitet wird, mit Ihrem Paket verknüpft werden und werden beim Speichern der Quelldatei automatisch in Designer aktualisiert.


## Extrahierte Ressourcen

Einige Dateien können in Designer importiert und ihre Inhalte in Ressourcen extrahiert werden, die in Ihrem Paket verwendet werden können.

Dazu gehören:

* [Photoshop-Dateien (PSD)](../../resources/psd-resource/psd-resource.md): Bitmapressourcen aus Ebenen.
* [Illustrator-Dateien (AI)](../../resources/ai-artboard-resource/ai-artboard-resource.md): Bitmap-Ressourcen von Zeichenflächen.
* [AxF-Dateien](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md): Substance von Graf- und Bitmap-Ressourcen aus Material-Daten und -Texturen.


## Ressourcen werden gelöscht

Beim Löschen einer Ressource aus einem Paket wird das Dialogfeld **Entfernen des Elements bestätigen** angezeigt. Wenn Elemente, die gerade entfernt werden, von anderen Ressourcen *referenziert werden (z. B. [Grapheninstanzen](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) und [Bitmapressourcen](../../resources/bitmap-resource/bitmap-resource.md), die in [Substance-Grafen](../../compositing-graphs/substance-compositing-graphs.md) verwendet werden), enthält das Dialogfeld eine* Warnung und eine Liste *dieser Elemente.*

>[!WARNING]
>
> Designer kann Verweise auf Ressourcen in anderen Paketen, die derzeit nicht geladen sind **, nicht nachverfolgen.
>
> Wir empfehlen daher, beim Löschen von Ressourcen und beim Ergreifen von Maßnahmen darauf zu achten, dass Abhängigkeiten in anderen Paketen nicht aufgehoben werden.
> Diese Aktionen umfassen *Entfernen aller Benutzer* dieser Ressourcen vor dem Löschen.

![&#x200B; &#39;Gelöschte verwendete Ressource&#39; Warnung](importing-linking-and-new-resources.resources/confirm-item-removal.png " &#39;Gelöschte verwendete Ressource&#39; Warnung"){width="512px" align="center" zoomable="yes"}
