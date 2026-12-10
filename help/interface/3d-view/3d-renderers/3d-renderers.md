---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/interface/3d-view/3d-renderers.html"
breadcrumb-title: ""
description: Wählen Sie in der 3D-Ansicht zwischen Renderern für Raster und Pathtracer für unterschiedliche Vorschauqualität und -leistung.
helpx_creative_field: ""
helpx_description: Designer > Interface > 3D view > 3D renderers
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 3D-Renderer
user-guide-description: ""
user-guide-title: ""
source-git-commit: 8c00de634e31b4f71866b51f65904f33d032fe70
workflow-type: tm+mt
source-wordcount: '1638'
ht-degree: 7%
---

# 3D-Renderer

Die 3D-Ansicht bietet vier Renderer:

* Zwei Versionen des internen 3D-Renderers von Adobe: Rasterfunktion für Echtzeit-Visualisierung mit Unterstützung für Schatten und GPU-Pfadverfolgung für präzises Rendern von Schatten, Reflexionen, komplexen Material-Eigenschaften und mehr.
* Zwei veraltete Renderer von Drittanbietern: OpenGL- und NVIDIA-Iray.

>[!NOTE]
>
> Halten Sie die Grafiktreiber auf dem neuesten Stand!
> 
> Die neuen 3D-Renderer werden regelmäßig aktualisiert, und einige dieser Aktualisierungen erfordern aktuelle GPU-Treiber. Bitte aktualisieren Sie die GPU-Treiber Ihres Systems auf die neueste Version, um die beste Zuverlässigkeit und Unterstützung von Rendering-Funktionen zu erhalten.
> 
> Hier finden Sie Treiber: [NVIDIA](https://www.nvidia.com/Download/index.aspx?lang=en-us) [AMD](https://www.amd.com/en/support) [Intel](https://downloadcenter.intel.com/product/80939/Graphics-Drivers)

+++ Vergleich von Rasterprogramm und GPU-Pfadverfolgung

<table>
  <tr>
    <td>
      <img src="3d-renderers.resources/3dRendererRasterizer-2.jpg" alt="3dRendererRasterizer-2">
      <br><i>Rasterizer</i>
    </td>
    <td>
      <img src="3d-renderers.resources/3dRendererPathtracer-2.jpg" alt="3dRendererPathtracer-2">
      <br><i>GPU-Pfadverfolgung</i>
    </td>
  </tr>
</table>

+++

Der 3D-Renderer von Adobe wurde vom Boden bis zur Unterstützung moderner Technologien wie der Schattierung [MaterialX](https://materialx.org/) und der Beschreibung der [USD](https://openusd.org/release/index.html)-Szene erstellt und ist bereit, im gesamten Substance 3D-Ökosystem vollständige visuelle Konsistenz zu bieten.

Dank seiner Abhängigkeit von USD kann es das [USDFileFormat-Plugin von Adobe &#x200B;](https://github.com/adobe/USD-Fileformat-plugins) nutzen, um viele Datenformate wie FBX und GLTF zu importieren und diese Szenen vollständig zu rendern, einschließlich Materials, Texturen, Kameras und 3D-Szenen.

+++ Import von Szenen: Rasterizer und OpenGL im Vergleich

<table>
  <tr>
    <td>
      <img src="3d-renderers.resources/3dRendererRasterizer-2.jpg" alt="3dRendererRasterizer-2">
      <br><i>Rasterizer</i>
    </td>
    <td>
      <img src="3d-renderers.resources/3dRendererOpenGL-2.jpg" alt="3dRendererOpenGL-2">
      <br><i>OpenGL</i>
    </td>
  </tr>
</table>

+++

>[!TIP]
>
> Sie können den standardmäßig verwendeten Renderer auswählen, wenn Sie eine neue 3D-Ansicht im Abschnitt &quot;[&quot;3D view&quot; der Projekteinstellungen &quot;](../../../interface/preferences-window/project-settings/project-settings.md)&quot; starten.

<a name="rasterizer"></a>

## Rastern

+++ Parameter

|                                                                 |                                                                                                                                                                                                                                                                             |
|-----------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Beispiele** Fließkommazahl | Gibt die Anzahl der Pixel-Samples an, die berechnet werden müssen, bevor das Bild als konvergiert gilt. |
| **Fließkommazahl der Ambient occlusion-Deckkraft** | Gibt den Wert der Deckkraft für die Umgebungsverdeckung an. |
| **Versatz aktivieren** Boolesche Wert | Gibt an, ob Versatz aktiviert werden soll. |
| **Versatz-Schwellenwert** Fließkommazahl | Legt einen Schwellenwert zum Aktivieren/Deaktivieren der GPU-Tesselierung fest. |
| **Rückseiten-Ausblendung aktivieren** Boolesche Wert | Ein True-Wert ermöglicht die Keulung von dreieckigen Meshs mit Normalen, die von der Kamera weg Fläche werden. Mit dem Wert false wird die Rückseiten-Ausblendung deaktiviert. |
| **Diagnosemodus** Ganzzahl | Gibt den Diagnosemodus vor, der gerendert werden soll. |
| **Rasterizer-Schattenmodus** Ganzzahl | Gibt die Technik zum Rendern von Schatten an:<ul data-preserve-html="true"> <li data-preserve-html="true"><i>Keine Schatten:</i> Es werden keine Schatten gerendert.</li> <li data-preserve-html="true"><i>Voxel marschierte:</i> März-Schattenstrahlen in eine voxelisierte Szene.</li> </ul> |
| **Anzahl der Rasterizer-Schattenbeispiele** Ganzzahl | Legt fest, wie viele Schattenstrahlen pro Pixel verfolgt werden. |
| **Rasterizer-Schattendeckkraft** Fließkommazahl | Legt die Deckkraft der Schatten fest, von 0,0 (keine Schatten) bis 1,0 (volle Schatten). |
| **Rasterizer Order Independent Transparency aktiviert** Boolesche Wert | Berücksichtigt beim Rendern nicht die Reihenfolge der transparenten Flächen. Dadurch wird eine gewisse Genauigkeit für ein schnelleres Rendern transparenter Oberflächen eingebüßt. |
| **Rastern SSS aktivieren** Boolesche Wert | Schaltet den Effekt Volumenstreuung um. |
| **Rasterizer SSS-Beispielanzahl** Ganzzahl | Gibt an, wie viele Samples pro Pixel für die Rendering-Volumenstreuung aufgenommen werden. |
| **Rasterakkumulations-Antialiasing aktivieren** Boolesche Wert | Schaltet das Akkumulations-Antialiasing um, das die Smoothness oder Kanten im gerenderten Bild verbessert, indem Renderings durcheinander gerendert und die lokale Durchschnittsfarbe jedes Pixels kumulativ berechnet wird. D.h. es sammelt Werte, aus denen ein Mittelwert berechnet wird. |
| **Rasterizer voxel Raster Resolution** Ganzzahl | Legt die Auflösung des Voxel-Rasters fest, der beim Marschieren des Voxels durch den Raster verwendet wird.   Höhere Werte führen zu präziseren Schatten auf Kosten der Leistung. |
| **Anzahl der IBL-Laufzeitbeispiele für Rasterizer** Ganzzahl | Gibt an, wie viele Samples verwendet werden, um die Specular-Reflexionen von IBL zu berechnen, wenn die Technik auf `runtimeSampled` festgelegt ist. |

+++

+++ Grundebene

|                               |                                                                                                                                                              |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Boolesche Wert aktiviert** | Schaltet den Boden in der gerenderten Szene um. |
| **Height** Fließkommazahl | Steuert den Height-Versatz der Boden-Ebene.   Bei der Erstellung wird erwartet, dass dem Wert basierend auf der Skala der Szene die entsprechende Voreinstellung Baking geführt wird. |
| **Schattenintensität** Fließkommazahl | Wenn &quot;Schatten&quot; aktiviert ist, wird die Deckkraft der Geworfen Boden auf der Schattenebene von 0,0 (keine Schatten) bis 1,0 (Vollschatten) gesteuert. |

+++

![Rasterizer - Beispiel 1](3d-renderers.resources/3dRendererRasterizer.jpg "Rasterizer - Beispiel 1"){zoomable="yes"}

<a name="gpu-pathtracer"></a>

## GPU-Pfadverfolgung

+++ Parameter

|                                                     |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|-----------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Beispiele** Fließkommazahl | Gibt die Anzahl der Pixel-Samples an, die berechnet werden müssen, bevor das Bild als konvergiert gilt. |
| **Versatz aktivieren** Boolesche Wert | Gibt an, ob Versatz aktiviert werden soll. |
| **Versatz-Schwellenwert** Fließkommazahl | Legt einen Schwellenwert zum Aktivieren/Deaktivieren der GPU-Tesselierung fest. |
| **Rückseiten-Ausblendung aktivieren** Boolesche Wert | Ein True-Wert ermöglicht die Keulung von dreieckigen Meshs mit Normalen, die von der Kamera weg Fläche werden. Mit dem Wert false wird die Rückseiten-Ausblendung deaktiviert. |
| **Ganzzahl für Pixelzyklustyp** | Gibt die Technik an, die zum Verringern der Rechenauflösung für interaktives Rendering verwendet werden soll:<ul data-preserve-html="true"> <li data-preserve-html="true"><i>Kein Durchlauf:</i> Deaktiviert den Pixeldurchlauf und berechnet jedes vollständige Pixelmuster.</li> <li data-preserve-html="true"><i>Optimales Gerät:</i> Wählt die ideale Auflösung für den Pixelzyklus basierend auf dem Gerät aus, das zum Rendern verwendet wird.</li> <li data-preserve-html="true"><i>4x4:</i> Samples 1/16 der Pixel pro Zyklusdurchgang.</li> <li data-preserve-html="true"><i>8x8:</i> Samples 1/64 der Pixel pro Zyklusdurchgang.</li><li data-preserve-html="true"><i>Blue Rauschen:</i> Samples adaptiv eine Anzahl von Rahmen und teilen sie auf eine objektive Pixelrate.</li> </ul> |
| **Diagnosemodus** Ganzzahl | Gibt den Diagnosemodus vor, der gerendert werden soll. |
| **Hintergrund durch Übertragung anzeigen** Boolesche Wert | Ein echter Wert ermöglicht es, das Hintergrundbild durch transmissive oder refraktive Objekte zu sehen.   Wenn dieser Wert falsch ist, zeigen transmissive-Objekte das gebrochene Bild der Umgebung der Szene. |

+++

+++ Grundebene

|                                    |                                                                                                                                                                  |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Boolesche Wert aktiviert** | Schaltet den Boden in der gerenderten Szene um. |
| **Height** Fließkommazahl | Steuert den Height-Versatz der Boden-Ebene.   Bei der Erstellung wird erwartet, dass dem Wert basierend auf der Skala der Szene die entsprechende Voreinstellung Baking geführt wird. |
| **Schattenintensität** Fließkommazahl | Wenn &quot;Schatten&quot; aktiviert ist, wird die Deckkraft der Geworfen Boden auf der Schattenebene von 0,0 (keine Schatten) bis 1,0 (Vollschatten) gesteuert. |
| **Lokale Beleuchtung aktivieren** Boolesche Wert | Steuert, ob die direkte Beleuchtung durch lokale Lichter zu Schattenfängern beiträgt. |
| **Reflexionen aktivieren** Boolesche Wert | Steuert die Sichtbarkeit aller Reflexionen auf der Ebene des Bodens. |
| **Fließkommazahl der Deckkraft der Spiegelungen** | Wenn Reflexionen aktiviert sind, wird die Deckkraft der Reflexionen zwischen 0,0 (keine Reflexionen) und 1,0 (vollständige Reflexionen) gesteuert. |
| **Rauheit der Spiegelungen** Fließkommazahl | Wenn Reflexionen aktiviert sind, wird die Rauheit des Materials der Boden-Ebene gesteuert, die zu den Reflexionen beiträgt, von 0,0 (vollständig glänzend) bis 1,0 (vollständig rau). |

+++

![GPU-Pfadverfolgung - Beispiel 1](3d-renderers.resources/3dRendererPathtracer.jpg "GPU-Pfadverfolgung - Beispiel 1"){zoomable="yes"}

<a name="opengl"></a>

## OpenGL

Der OpenGL-Renderer bietet schnelles Echtzeit-Rendering, wobei je nach Anwendungsfall standardmäßig einige Shader verfügbar sind: finden Sie in der Liste unten.

+++ OpenPBR

Ein Materialmodell mit wachsender Unterstützung, das von großen Branchenakteuren, einschließlich Adobe, unterstützt wird und über die meisten Funktionen verfügt.

Zur Visualisierung des Heights stehen zwei Techniken zur Verfügung:

<b>Parallax Verdeckung</b> - Fakes Height-Versatz ohne Änderung der Geometrie durch lokalisierte UV-Deformation und Verdeckung.

<b>Tesselation + Versatz</b> - Unterteilt die Geometrie und verschiebt die Scheitelpunkt entlang ihrer Normalen.

Weitere Informationen zu OpenPBR in Designer [finden Sie hier](../material-properties/material-properties.md#openpbr).

+++


+++ Adobe-Standardmaterial

Adobe ist standardisierter Shader. Sorgt für ein korrektes Aussehen zwischen allen Adobe Substance 3D-Anwendungen und unterstützt eine Vielzahl von Funktionen.

Zur Visualisierung des Heights stehen zwei Techniken zur Verfügung:

<b>Parallax Verdeckung</b> - Fakes Height-Versatz ohne Änderung der Geometrie durch lokalisierte UV-Deformation und Verdeckung.

<b>Tesselation + Versatz</b> - Unterteilt die Geometrie und verschiebt die Scheitelpunkt entlang ihrer Normalen.

Das Adobe Standard Material ist in [diesem Abschnitt](https://experienceleague.adobe.com/de/docs/substance-3d/general-knowledge/asm/adobe-standard-material) unserer Dokumentation ausführlich dokumentiert.

+++

+++ AxF SVBRDF

Ein Shader zum Visualisieren von Materialien, die aus [AxF-Dateien](../../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md) extrahiert wurden, und zum Verwenden der <b>SVBRDF</b>-Darstellung.

Zur Visualisierung des Heights stehen zwei Techniken zur Verfügung:

<b>Parallax Verdeckung</b> - Fakes Height-Versatz ohne Änderung der Geometrie durch lokalisierte UV-Deformation und Verdeckung.

<b>Tesselation + Versatz</b> - Unterteilt die Geometrie und verschiebt die Scheitelpunkt entlang ihrer Normalen.

Dieser Shader ist derzeit *in Bearbeitung* und bietet einen Überblick über die Merkmale der Material, sollte jedoch nicht für Feinanpassungen verwendet werden, und einige Funktionen werden noch nicht unterstützt.

+++

+++ Blinn

&quot;Alte Generation&quot;, nicht PBR richtiger Shader. Verwendet Diffuse-, Specular- und Glanz-Kanäle neben Standardkanälen wie Deckkraft, Height und Normal.

Zur Visualisierung des Heights stehen zwei Techniken zur Verfügung:

<b>Parallax Verdeckung</b> - Fakes Height-Versatz ohne Änderung der Geometrie durch lokalisierte UV-Deformation und Verdeckung.

<b>Tesselation + Versatz</b> - Unterteilt die Geometrie und verschiebt die Scheitelpunkt entlang ihrer Normalen.

+++

+++ Lambert

Sehr simple Lambert-Beleuchtung Shader, unterstützt nur Diffuse-Kanal. Verwendet das alte Punktlichtsystem und unterstützt keine HDR. Bildbeleuchtung.

+++

+++ Informationen zum Mesh

Debuggen Sie unbeleuchteten Shader, um die folgenden Geometriedaten zu visualisieren:

* Normale

* Tangent

* Binormal

* UV

* UV-Wiederholung

* Vertexfarben

* Position (Welt-Raum)

Die Visualisierung ist auf [0, 1] geklemmt. Es ist daher nicht möglich, eine direkte Ablesung von Werten außerhalb dieses Bereichs auf dem Bildschirm zu erhalten.

+++

+++ Metallische Rauheit

PBR-Standardmodell für die Metallische Rauheit Material. Nutzt Kanäle für Grundfarbe, Metallic und Rauheit.

Zur Visualisierung des Heights stehen zwei Techniken zur Verfügung:

<b>Parallax Verdeckung</b> - Fakes Height-Versatz ohne Änderung der Geometrie durch lokalisierte UV-Deformation und Verdeckung.

<b>Tesselation + Versatz</b> - Unterteilt die Geometrie und verschiebt die Scheitelpunkt entlang ihrer Normalen.

+++

+++ Metallische Rauheit - beschichtet

Beschichtetes PBR-Material für die Metallische Rauheit. Verwendet Grundfarbe-, Metallic und Rauheit-Kanäle sowie zusätzliche &quot;Coat&quot;-Kanäle.

Zur Visualisierung des Heights stehen zwei Techniken zur Verfügung:

<b>Parallax Verdeckung</b> - Fakes Height-Versatz ohne Änderung der Geometrie durch lokalisierte UV-Deformation und Verdeckung.

<b>Tesselation + Versatz</b> - Unterteilt die Geometrie und verschiebt die Scheitelpunkt entlang ihrer Normalen.

+++

+++ METALLISCHE RAUHEIT - SSS

PBR-Material für das Metallische Rauheit-Modell mit Sub-Oberflächenstreuung. Verwendet Grundfarbe-, Metallic und Rauheit-Kanäle sowie zusätzliche Streukanäle.

Zur Visualisierung des Heights stehen zwei Techniken zur Verfügung:

<b>Parallax Verdeckung</b> - Fakes Height-Versatz ohne Änderung der Geometrie durch lokalisierte UV-Deformation und Verdeckung.

<b>Tesselation + Versatz</b> - Unterteilt die Geometrie und verschiebt die Scheitelpunkt entlang ihrer Normalen.

+++

+++ Spiegelglanz

Standard-PBR-Material für das Specular-Glanz-Modell. Nutzt Diffuse-, Specular- und Glanz-Kanäle.

Zur Visualisierung des Heights stehen zwei Techniken zur Verfügung:

<b>Parallax Verdeckung</b> - Fakes Height-Versatz ohne Änderung der Geometrie durch lokalisierte UV-Deformation und Verdeckung.

<b>Tesselation + Versatz</b> - Unterteilt die Geometrie und verschiebt die Scheitelpunkt entlang ihrer Normalen.

+++

+++ Unlit

Unlit Debug Shader zur Visualisierung von Textur Maps ohne Beleuchtung. Verwendet nur einen Farbkanal.

+++

Designer bietet außerdem die Möglichkeit, eigene Shader für den OpenGL-Renderer &quot;[&quot; mithilfe von GLSLFX &quot;](../../../interface/3d-view/glslfx-shaders/glslfx-shaders.md)&quot; zu konfigurieren.

>[!IMPORTANT]
> 
> Dieser Renderer ist **veraltet**: Es wird keine neuen Funktionen erhalten und in einer zukünftigen Version von Designer ausgemustert.

![OpenGL - Beispiel 1](3d-renderers.resources/3dRendererOpenGL.jpg "OpenGL - Beispiel 1"){zoomable="yes"}
