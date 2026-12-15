---
title: Zu MaterialX exportieren
description: Designer > Substance-Compositing-Graf > Nach MaterialX exportieren
source-git-commit: 6f3e9950e0e1c167d959d40cd07d9994c03c0f8a
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 1%
---

# Zu MaterialX exportieren


<table style="border: 0;">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Designer kann die Ausgaben von Substance-Grafen in MaterialX-Dateien exportieren.

MaterialX ist ein Standard zur Beschreibung des Erscheinungsbilds einer Oberfläche oder eines Volumes in einem tragbaren, austauschbaren Format, das von 3D-Renderern für die Schattierung verwendet wird.\
Das Erscheinungsbild wird durch einen Graf mit einer Standardknotenbibliothek definiert, die erweitert werden kann.

Es verwendet das [XML](../../learning-tutorials/essentials/glossary/glossary.md#x)-Format und wird von vielen Anwendungen und Renderern unterstützt, einschließlich Autodesk Maya, Pixar RenderMan und NVIDIA Omniverse.

Weitere Informationen: [Offizielle Website](https://materialx.org/)

</td>
<td width="25%" style="border: 0;" valign="top">

![MaterialX-Logo](export-materialx.resources/materialx-logo.png){width="256"}

</td>
</tr>
</table>


## So exportieren Sie nach MaterialX

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Der Export in MaterialX erfolgt über das Dialogfeld [Ausgaben exportieren](../exporting-bitmaps/exporting-bitmaps.md#displaying-the-export-outputs-dialog).\
Auf die Registerkarte &quot;`MaterialX`&quot; kann direkt über eine dedizierte Aktion im Explorer zugegriffen werden.

Die ausgewählten Graphausgaben werden in die exportierte MaterialX-Datei aufgenommen, sofern sie *alle* dieser Anforderungen erfüllen:

1. Die Ausgabe ist aktiviert
2. Der Ausgang ist mit einem Node im Graf verbunden.
3. Die Ausgabe verfügt über mindestens eine definierte Verwendung, die in der Definition des Ziel-Materials enthalten ist
4. Die Ausgabe enthält einen Wert, dessen Typ von der Verwendung in der Definition des Ziel-Materials unterstützt wird.

Für aktivierte Ausgaben, die diese Anforderungen nicht erfüllen, werden Warnungen ausgelöst. Bewegen Sie den Mauszeiger über eine Warnung, um mehr über das Problem zu erfahren.

Die Anforderungen 3 und 4 werden im folgenden Abschnitt näher erläutert.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-explorer.png" alt="MaterialX-Exportoption im Explorer" />

</td>
</tr>
</table>

### Exportdialogfeld

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

Auf der Registerkarte &quot;`MaterialX`&quot; des Dialogfelds &quot;**Exportausgaben**&quot; können Sie den Export der ausgewählten Graphausgaben in eine MaterialX-Datei einrichten.

Die Exportoptionen sind unten aufgeführt.

Im Abschnitt &quot;`Outputs`&quot; werden die Graphausgaben aufgelistet, die unter ihrer Gruppe verschachtelt sind.\
Jede Ausgabe wird nach ihrer Identifizierung aufgelistet, und jede Ausgabe, die die oben aufgeführten Anforderungen nicht erfüllt, wird mit einem Warnsymbol daneben angezeigt. Bewegen Sie die Maus über das Symbol, um mehr über das Problem zu erfahren.

Wenn keine Ausgabe aktiviert ist oder keine Ausgabe die Anforderungen erfüllt, wird die Schaltfläche &quot;`Export MaterialX`&quot; deaktiviert.

Ähnlich wie bei den Registerkarten &quot;`Textures`&quot; und &quot;`Batch textures`&quot; werden die Einstellungen in der SBS gespeichert, in der sich der Graf befindet. Die Exportoptionen bleiben also sitzungs- und systemübergreifend erhalten.

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-dialog.png" alt="Dialogfeld &quot;MaterialX-Export&quot;" />

</td>
</tr>
</table>

| Option | Beschreibung |
|:--|:--|
| **MaterialX-Datei** | Der Pfad zur zu exportierenden MaterialX-Datei.<br><br>Das Feld kann manuell bearbeitet werden und löst einen Fehler aus, wenn der Pfad ungültig ist, und deaktiviert die Schaltfläche `Export MaterialX`.<br>Die Erweiterung &quot;`.mtlx`&quot; wird automatisch dem Dateinamen hinzugefügt. |
| **Zuordnungsordner** | Der Name des Ordners, in den Textur Maps exportiert werden.<br>Wenn dieses Feld leer ist, wird es standardmäßig nach der MaterialX-Datei benannt.<br><br>Dieser Pfad ist *relativ* und unterstützt die folgenden Operatoren: <br>`/`, um die Ordnerhierarchie nach unten zu verschieben, <br>`../`, um die Ordnerhierarchie nach oben zu verschieben, <br>`.`, um den aktuellen Speicherort anzugeben.<br><br>Wenn der angegebene Speicherort derzeit nicht vorhanden ist, wird er automatisch erstellt.<br>Ein ungültiger Pfad löst einen Fehler aus und deaktiviert die Schaltfläche &quot;`Export MaterialX`&quot;. |
| **Format** | Das Dateiformat der exportierten Texturen. Stellen Sie sicher, dass Sie ein Format auswählen, das die für die Textur erforderliche Präzision unterstützt. |
| **Muster** | Das Muster, mit dem die exportierten Texturen benannt werden.<br><br>Die Makros sind verfügbar, indem Sie auf die Pfeilschaltfläche des Felds klicken.<br><br>Der Makrosatz `{usages}` fügt standardmäßig alle Ausgabenutzungen an, getrennt durch einen Unterstrich `_`.<br><br>Das Feld **Pattern** unten bietet eine Vorschau des Namens der exportierten Textur ohne Erweiterung. Wählen Sie eine Ausgabe aus, um die Vorschau des Dateinamens anzuzeigen. |

## Einhaltung der Definition des Ziel-Materials

Um die Kompatibilität mit dem Ziel-Renderer sicherzustellen, muss die exportierte MaterialX-Datei Material-Eigenschaften definieren, die einer angegebenen Material-Definition entsprechen.

Dies wird erzwungen, indem Sie Folgendes für jede Ausgabe aktivieren:

>[!INFO]
>
>Derzeit unterstützt Designer *only* [OpenPBR](../../learning-tutorials/essentials/glossary/glossary.md#o) als Materialdefinition für den MaterialX-Export.

### Verwendungen

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

[Ausgabeknoten &#x200B;](../nodes-reference-for-com/atomic-nodes/output/output.md) verfügen über ein `Usages`-Attribut, das definiert, mit welchen Material-Eigenschaften die Ausgabe verbunden werden soll.

Für OpenPBR werden die Identifizierungen dieser Eigenschaften [hier](../../interface/3d-view/material-properties/material-properties.md#openpbr) aufgelistet.

Beispiel: Damit eine Ausgabe mit der Eigenschaft &quot;Specular Rauheit Anisotropie&quot; eines OpenPBR-Materials verbunden werden kann, muss sie die `specularRoughnessAnisotropy`-Verwendung aufweisen.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-usages.png" alt="Ausgabenutzungen im MaterialX-Exportdialogfeld" />

</td>
</tr>
</table>

Wenn eine Ausgabe über *mehrere* unterstützte Verwendungen verfügt, wird sie mit allen entsprechenden Eigenschaften in der exportierten MaterialX-Datei verbunden, vorausgesetzt, der Werttyp ist kompatibel. (Siehe unten)\
Wenn eine Ausgabe *keine* unterstützten Verwendungen enthält, ist die Ausgabe in der exportierten MaterialX-Datei vollständig nicht vorhanden.

Wenn mehrere Ausgaben die *gleiche* Nutzung haben, wird nur die *erste* Ausgabe mit der entsprechenden Eigenschaft in der exportierten MaterialX-Datei verbunden.\
Die Reihenfolge der Ausgaben ist in den [Graf-Eigenschaften](../graph-parameters/graph-parameters.md#outputs) definiert.

### Werttypen

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

Der Wert einer Ausgabe wird durch den Knoten definiert, mit dem sie verbunden ist.

Der Typ dieses Werts muss *kompatibel* mit dem Typ der Material-Eigenschaften sein, mit denen die Ausgabe verbunden ist.\
Für OpenPBR sind diese Typen hier [&#128279;](../../interface/3d-view/material-properties/material-properties.md#openpbr) aufgeführt.

Bei Bildern können die Werte folgenden Typen zugeordnet werden:
* Farbe: `float3`, `vector3`
* Graustufen: `float`

Für RAW-Werte (z. B. von einem [Constant](../nodes-reference-for-com/node-library/values/constant.md)-Knoten) wird der Typ strikt unverändert angewendet.

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-value-type.png" alt="Ausgabewerttypen beim MaterialX-Export" />
<i>Ausgabewerttypen beim MaterialX-Export: <code>Color</code> ist dem Typ der Grundfarbe zugeordnet, <code>float</code> stimmt mit dem Typ der Metalität überein, <code>Color</code> kann dem Typ der Specular-Rauheit nicht zugeordnet werden und löst eine Warnung aus.</i>

</td>
</tr>
</table>


## Technische Daten

Designer verwendet MaterialX **Version 1.38**.

Das Material ist in der Verzweigung &quot;`surfaceshader`&quot; eines `surfacematerial`-Stammelements definiert.

Diese Verzweigung verwendet einen `SurfaceShader_ND_open_pbr_surface_surfaceshader`-Knoten zum Beschreiben eines OpenPBR-Materials.\
Versatz ist in einer dedizierten `displacementshader`-Verzweigung desselben `surfacematerial`-Stammelements definiert, [siehe unten](#displacement).

+++ Surface Material Root-Beispiel

```
<surfacematerial name="Material" type="material">
  <input name="surfaceshader" type="surfaceshader" nodename="SurfaceShader_ND_open_pbr_surface_surfaceshader" />
  <input name="displacementshader" type="displacementshader" nodename="geometry_height_displacement" />
</surfacematerial>
```

+++

### Texturen und Werte

Die Ausgänge des Grafen sind entsprechend ihrer [Verwendung](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md#attributes) mit den Eingängen dieses Knotens verbunden. (Die Liste der Zuordnung zwischen Benutzern und OpenPBR-Material-Eigenschaften finden Sie auf [dieser Seite](../../interface/3d-view/material-properties/material-properties.md#openpbr).)

Wenn die Graphausgabe mit einer *Textur* versehen ist, ist diese Eingabe mit einem `UsdUVTexture`-Knoten in einem `SurfaceShader_ND_open_pbr_surface_surfaceshader`-Untergraph verbunden, der auf diese Textur verweist.

+++ Beispiel für die Eingabe von Texturen

```
<open_pbr_surface name="SurfaceShader_ND_open_pbr_surface_surfaceshader" type="surfaceshader" nodedef="ND_open_pbr_surface_surfaceshader">
  <input name="base_color" type="color3" output="rgb" nodename="base_color_ImageTexture" />
  <input name="base_metalness" type="float" output="r" nodename="base_metalness_ImageTexture" />
  <input name="geometry_coat_tangent" type="vector3" nodename="geometry_coat_tangent_tangentmap" />
  <input name="geometry_normal" type="vector3" nodename="geometry_normal_normalmap" />
  <input name="geometry_tangent" type="vector3" nodename="geometry_tangent_tangentmap" />
  <input name="specular_roughness" type="float" output="r" nodename="specular_roughness_ImageTexture" />
</open_pbr_surface>
```

+++

Wenn die Graphausgabe mit einem *Raw-Wert* versehen ist, wird diese Eingabe direkt mit einer Konstanten versehen.

+++ Beispiel für die Werteingabe

```
<open_pbr_surface name="SurfaceShader_ND_open_pbr_surface_surfaceshader" type="surfaceshader" nodedef="ND_open_pbr_surface_surfaceshader">
  <input name="base_metalness" type="float" value="0.65" />
  <input name="geometry_coat_normal" type="vector3" value="0.5, 0.5, 1" />
</open_pbr_surface>
```

+++

### Verschiebung

Wenn ein Graf eine Ausgabe mit der `height`-Verwendung hat und sein Wert eine *Textur* ist, verwendet das `surfacematerial`-Material seine `displacementshader`-Eingabe zur Beschreibung des Versatzes.

Dieser Eingang ist mit einem `geometry_height_displacement`-Knoten verbunden (Definition: `ND_displacement_float`), der die Graf **Height** (Verwendung:`height`) und **Height-Skalierung** (Verwendung: `heightScale`).
Diese Ausgänge sind mit den Eingängen `displacement` und `scale` des Knotens verbunden.

+++ Beispiel für Versatz-Eingänge

```
<displacement name="geometry_height_displacement" type="displacementshader" nodedef="ND_displacement_float">
  <input name="displacement" type="float" nodename="geometry_height_subtract" />
  <input name="scale" type="float" value="2.5" />
</displacement>
```

+++

Der `displacement`-Eingang (Height-Textur) ist mit einem `geometry_height_subtract`-Knoten verbunden (Definition: `ND_subtract_float`), wodurch die Ausgabe der **Height-Ebene des Grafen** (Verwendung:`heightLevel`) an die Height-Textur subtrahiert wird.
Wenn eine Ausgabe mit dieser Verwendung nicht im Graf vorhanden ist, wird der Standardwert 0,5 verwendet.

+++ Beispiel für Height-Subtraktion

```
<subtract name="geometry_height_subtract" type="float" nodedef="ND_subtract_float">
  <input name="in1" type="float" output="r" nodename="geometry_height_ImageTexture" />
  <input name="in2" type="float" value="0.5" />
</subtract>
```

+++

>[!INFO]
> 
> Solange der Graf eine &#39;Height&#39;-Ausgabe aufweist, ist die `displacementshader`-Verzweigung in der MaterialX-Datei vorhanden.
> 
> Die Ausgaben &quot;Height scale&quot; und &quot;Height level&quot; sind jedoch *nicht erforderlich*, damit der Versatz exportiert werden kann.\
> In diesen Fällen werden die Standardwerte 1,0 bzw. 0,5 verwendet:
>
> * Der Graf enthält keine Ausgaben mit einer `heightScale`/`heightLevel`-Verwendung.
> * Der Graf verfügt über Ausgaben mit den erwarteten Verwendungen, aber ihr Wert ist eine *Textur*, die derzeit nicht unterstützt wird.

Im Folgenden finden Sie ein Beispiel für Graphausgaben, die die Versatz-Einstellungen explizit über die `height`-, `heightScale`- und `heightLevel`-Verwendung festlegen:

![materialx-export-Height-outputs.png](export-materialx.resources/materialx-export-height-outputs.png){align="center" width="80%" zoomable="yes"}\
*Beachten Sie, dass die `heightScale`-Verwendung für die Ausgabe &quot;Height Scale&quot; eingerichtet ist.*

### Farbmanagement

Um die visuelle Konsistenz zwischen Renderern sicherzustellen, definieren MaterialX-Dateien, die von Designer exportiert werden, Farbräume für Texturen und Werte.

#### Mit Farbraum arbeiten

Es ist in der Kopfzeile definiert und wird für alle Eingaben verwendet, die keinen expliziten Farbraum angeben.

```
<materialx version="1.38" colorspace="lin_rec709_scene">
```

#### Farbräume für Texturen und Werte

In den meisten Fällen definieren die Eingaben ein `colorspace`-Attribut, um den Farbraum des Werts oder der Textur anzugeben.\
Dieses Attribut überschreibt den in der Kopfzeile definierten Arbeitsfarbraum.

Für **Texturen** wird sie auf der Eingabeebene `UsdUVTexture` neben dem Dateipfad definiert.

```
# Base color
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
  <input name="file" type="filename" value="openPBRCoat/baseColor.tif" colorspace="srgb_rec709_scene" />
  <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
(...)
# Metalness
<UsdUVTexture name="base_metalness_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openPBRCoat/metalness_metallic.tif" colorspace="raw" />
      <input name="st" type="vector2" nodename="base_metalness_PrimvarReader" />
    </UsdUVTexture>
```

Für **Werte** wird sie auf der Eingabeebene `surfaceshader` neben dem konstanten Wert definiert, und für *nur gerenderte Farben*. (D. h. der Farbraum &quot;`raw`&quot; wird ausgelassen.)

```
<open_pbr_surface name="Surface" type="surfaceshader">
  <input name="base_color" type="color3" value="0.2, 0.35, 0.6" colorspace="srgb_rec709_scene" />
  <input name="base_metalness" type="float" value="0.65" />
```

#### Farbräume und Farbmanagementsysteme

Für Texturen und Werte werden zwei Hauptfarbräume verwendet, je nachdem, ob sie *Rohdaten* (z. B. Normal-, Rauheit-, Metalitätsfarben) oder *gerenderte Farben* (z. B. Grundfarbe, Emissionsfarbe) darstellen.\
Obwohl `raw` immer für Rohdaten verwendet wird, hängt der Farbraum für gerenderte Farben von dem in Designer verwendeten Farbmanagementsystem (CMS) ab.

Zusammenfassung der in exportierten MaterialX-Dateien verwendeten Farbräume:

| CMS | Mit Farbraum arbeiten | Dateneingaben | Farbeingaben |
|:--|:--|:--|:--|
| **Veraltet** | `lin_rec709_scene` | `raw` | `srgb_rec709_scene` |
| **OCIO** | Aus der Konfigurationsdatei | `raw` | Aus der Konfigurationsdatei |
