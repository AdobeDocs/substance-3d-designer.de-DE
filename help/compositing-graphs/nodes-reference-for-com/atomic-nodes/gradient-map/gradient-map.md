---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/gradient-map.html"
breadcrumb-title: ""
description: Verwenden Sie den Knoten Verlaufs-Map , um Farben mithilfe von Verlaufsrampen Graustufenwerte für Färbungen und Effekte zuzuordnen.
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Gradient map
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Verlaufsumsetzung
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '1160'
ht-degree: 2%
---

# Verlaufsumsetzung

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![Elementare Knoten: Verlaufsumsetzung](../atomic-nodes.resources/comp_gradient.png "Elementare Knoten: Verlaufsumsetzung"){width="200px"}

<b>In:</b> Elementare Knoten

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

Ordnet die Graustufenwerte in einem Bild mithilfe eines benutzerdefinierten Verlaufs neu zu.

Dieser Knoten erfüllt einen doppelten Zweck: Es kann einfach als <b> verwendet werden. </b>-Knoten für die Konvertierung von Graustufen in Farben oder zum Kolorieren von Graustufen-Eingaben in einer Zuordnung zu einem benutzerdefinierten Farbbalken.

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="gradient-map.resources/gradient-map-tooltip.gif" alt="QuickInfo für Verlaufsumsetzung" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

Der Knoten bietet einen erweiterten und funktionsreichen Verlaufseditor, mit dem Sie mehrere Farben präzise zuordnen können: Weitere Informationen finden Sie im Abschnitt [Verlaufseditor](#gradient-editor) auf dieser Seite.



|  |  |
| --- | --- |
| <b>Farbmodus</b> *Boolesche Wert* | Legt den Ausgabemodus auf &quot;Farbe&quot; oder &quot;Graustufen&quot; fest. |
| <b>Verlaufsadressierung</b> *Boolesche Wert* | Setzt den Verlauf entweder auf die Wiederholung (Kachel) oder auf Klemmwerte, die außerhalb des Bereichs [0, 1] liegen. |
| <b>Verlauf</b> *Array von Verlaufs-Key* | Die benutzerdefinierte Verlaufsrampe, die zum Zuordnen der eingegebenen Graustufenwerte verwendet wird.   Kann an Ort und Stelle oder mit dem [Verlaufseditor](#gradient-editor) bearbeitet werden. |

## Verlaufseditor

Dieses Fenster enthält Steuerelemente zum Bearbeiten des Referenzverlaufs, der vom Verlaufs-Map-Knoten zum Zuordnen von Graustufenwerten zu Farben verwendet wird.

Sie kann auf folgende Weise über die <b>Eigenschaften</b> des Verlaufs-Map-Knotens geöffnet werden:

* Klicken Sie auf der Schaltfläche <b>Verlaufseditor</b> auf LMB.
* Doppelklicken Sie auf LMB auf einer Nadel in der Verlaufsleiste. Die angeklickte Nadel wird dann automatisch im Verlaufseditor ausgewählt, sodass Sie ihre Werte direkt bearbeiten können.

![Verlaufseditor](gradient-map.resources/image2017-2-17-16-13-5.png "Verlaufseditor")

### Bearbeiten der Nadeln für Verläufe

Die Farben und ihre Position entlang des Verlaufs werden durch Nadeln entlang des Verlaufsbalkens festgelegt.

Jede Nadel legt eine Farbe an ihrer Position entlang des Verlaufs fest.

Die Abschnitte des Verlaufs vor und nach der ersten bzw. letzten Nadel werden auf die Farben dieser Nadel festgelegt.

![Verlaufseditor - Verlaufsansicht](gradient-map.resources/image2017-2-17-17-27-46.png "Verlaufseditor - Verlaufsansicht")

Die folgenden Steuerelemente sind zum Bearbeiten von Nadeln verfügbar:

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Nadel hinzufügen</b>

Klicke auf das LMB-Symbol im Farbverlauf oder direkt darunter, um eine Nadel an der Stelle einzufügen, auf die du im Farbverlaufsbalken geklickt hast.

Die neue Nadel wird an dieser Stelle auf die Verlaufsfarbe gesetzt.

</td>
<td style="border: 0;" valign="top">

![Verlaufseditor - Nadel hinzufügen](gradient-map.resources/move-pin.gif "Verlaufseditor - Nadel hinzufügen")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Nadel verschieben</b>

Halten Sie die LMB-Taste gedrückt und ziehen Sie die ausgewählten Nadeln entlang des Verlaufsbalkens, um sie zu verschieben.

Sie können die Position einer Nadel auch mit einem numerischen Wert festlegen, indem Sie sie auswählen und den Parameter <b>Position</b> verwenden. Die Position ist ein Wert im Bereich [0;1], wobei 0 der Anfang des Farbverlaufs und 1 sein Ende ist.

![Verlaufseditor - Parameter für die Nadel](gradient-map.resources/image2015-8-27-13-56-2.png "Verlaufseditor - Parameter für die Nadel")

</td>
<td style="border: 0;" valign="top">

![Verlaufseditor - Nadel verschieben](gradient-map.resources/movepin2.gif "Verlaufseditor - Nadel verschieben")

</td>
</tr>
</table>

Wenn mehrere Nadeln ausgewählt sind, können alle gleichzeitig ** verschoben werden. Wenn eine oder mehrere Nadeln den Verlauf beim Verschieben erreichen und beenden, stehen je nach der für das Verschieben verwendeten Maustaste zwei Verhalten zur Verfügung:

* <b>LMB:</b> Nadeln verbleiben am Ende, d. h. sie werden an dieser Stelle gestapelt, wenn sie das Objekt erreichen, und ihre relative Position wird geändert.
* <b>MMB:</b> Nadeln werden am anderen Ende des Farbverlaufs wiederholt, d. h. ihre Relativpositionen bleiben unverändert.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Nadel löschen</b>

Wählen Sie die Nadeln aus und drücken Sie die Entf-Taste oder ziehen Sie die Nadeln aus dem Verlaufsbalken, um sie zu löschen.

</td>
<td style="border: 0;" valign="top">

![Verlaufseditor - Nadel löschen](gradient-map.resources/removepin.gif "Verlaufseditor - Nadel löschen")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Positionen umkehren</b>

Spiegelt die Positionen der ausgewählten Nadeln auf dem Verlauf.

</td>
<td style="border: 0;" valign="top">

![Verlaufseditor: Umkehren von Positionen](gradient-map.resources/invert.gif "Verlaufseditor: Positionen umkehren")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Alle löschen</b>

Entfernt alle Nadeln aus dem Verlaufsbalken.

</td>
<td style="border: 0;" valign="top">

![Verlaufseditor - Alle löschen](gradient-map.resources/remove.gif "Verlaufseditor - Alle löschen")

</td>
</tr>
</table>

<b>Farben umkehren</b>

Mit dieser Schaltfläche werden die Farben der ausgewählten Nadeln auf ein Negativ gesetzt.

<b>Sättigung verringern</b>

Durch Klicken auf diese Schaltfläche wird die Sättigung der Farben reduziert, die für die ausgewählten Nadeln festgelegt wurden.

### Interpolationsmodi

Sobald die Nadeln eingerichtet sind, können Sie mit den verfügbaren Interpolationsmodi steuern, wie Farben von einer Nadel zur nächsten übergehen:

+++Linear
Standardinterpolationsmodus: wendet eine einfache lineare Interpolation zwischen den einzelnen Nadeln an, sodass der Verlauf gleichmäßig verläuft.

+++

+++Flache Tangenten
Wenn Sie sich den Übergang zwischen Verläufen als Bézier-Kurven vorstellen, bei denen Nadeln Kurvenpunkte sind, legt dieser Modus für diese Punkte horizontale Tangenten fest.

Dies führt zu einem Übergang, der an eine stufenlose Interpolation erinnert.

Wenn dieser Modus ausgewählt ist, ist der Parameter <b>Mittelpunkt</b> aktiviert, mit dem Sie die horizontale Position des vertikalen Mittelpunkts der Kurve zwischen den Punkten versetzen können. Dadurch wird die Skala zwischen der Out- und In-Tangente effektiv geändert.

+++

+++Weich
Wendet auf die Interpolationskurve zwischen den einzelnen Punkten eine Glättung an.

Wenn dieser Modus aktiviert ist, ist der Parameter <b>Smoothness</b> aktiviert. Mit diesem Parameter können Sie die Intensität der Glättung anpassen, wobei ein Wert von 0 dem Interpolationsmodus <b>Linear</b> entspricht.

+++

+++Keine Interpolation
Die Farbe ändert sich nur an der Position einer Nadel und bleibt bis zur nächsten Nadel entlang des Verlaufsbalkens konstant.

Dies führt zu sehr intensiven Farbübergängen, sodass nur die von den Nadeln festgelegten Farben auf dem Verlauf vorhanden sind.

+++

### Farbwähler

![Verlaufseditor - Farbwähler](gradient-map.resources/image2017-2-17-18-21-29.png "Verlaufseditor - Farbwähler")

Mit dem Farbwähler können Sie eine Farbe auf verschiedene Weise festlegen:

* <b>Farbverlauf und Farbtonleiste</b>

  <table>
  <tr style="border: 0;">
  <td style="border: 0;" valign="top">

  Passe die Positionen des Gizmos im Verlauf und der Kerbe in der Farbtonleiste an, um eine Farbe festzulegen.

  </td>
  <td style="border: 0;" valign="top">

  ![Farbwähler - Farbverlaufsbereich und Farbtonleiste](gradient-map.resources/colorpalette.gif "Farbwähler - Farbverlaufsbereich und Farbtonleiste")

  </td>
  </tr>
  </table>

* <b>Schieberegler für RGB, HSV und Alpha</b>

  <table>
  <tr style="border: 0;">
  <td style="border: 0;" valign="top">

  Mit den Reglern &quot;RGB&quot;, &quot;HSV&quot; und &quot;Alpha&quot; können Sie eine Farbe präzise einstellen, indem Sie die Regler anpassen oder ihre numerischen Werte direkt festlegen.

  Alternativ können Sie auch einen Hexadezimalcode in das Eingabefeld unter den Reglern eingeben.

  </td>
  <td style="border: 0;" valign="top">

  ![Farbwähler - RGB-, HSV- und Alpha-Schieberegler](gradient-map.resources/image2017-2-17-18-31-41.png "Farbwähler - RGB-, HSV- und Alpha-Schieberegler")

  </td>
  </tr>
  </table>

* <b>Auf Bildschirm auswählen</b>

  <table>
  <tr style="border: 0;">
  <td style="border: 0;" valign="top">

  Verwenden Sie die Schaltfläche <b>Auswählen</b> und klicken Sie auf LMB an einer beliebigen Stelle auf dem Bildschirm, um die Farbe an dieser Stelle aufzunehmen.

  </td>
  <td style="border: 0;" valign="top">

  ![Farbwähler - Auf Bildschirm auswählen](gradient-map.resources/pick.gif "Farbwähler - Auf Bildschirm auswählen")

  </td>
  </tr>
  </table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Die ausgewählte Farbe wird in der oberen Hälfte der Farbminiatur in der Vorschau angezeigt.\
In der unteren Hälfte wird die zuvor verwendete Farbe angezeigt. Doppelklicken Sie auf LMB, um die bearbeitete Farbe wiederherzustellen.

</td>
<td width="16.67%" style="border: 0;" valign="top">

![Farbwähler - Farbe zurücksetzen](gradient-map.resources/image2015-8-27-14-40-39.png "Farbwähler - Farbe zurücksetzen")

</td>
</tr>
</table>

Wenn mehrere Nadeln ausgewählt sind, werden die Regler &quot;RGB&quot;, &quot;HSV&quot; und &quot;Alpha&quot; zu Delta-Reglern (), d. h., sie werden verwendet, um den Wert jeder Nadel um denselben Wert zu versetzen.

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Darüber hinaus stehen die folgenden Funktionen unter der Farbminiatur als Schaltflächen zur Verfügung:

<b>Umkehren:</b> Ändert die Farbe in ihr Negativ.

<b>Grau:</b> Sättigung der Farbe verringern;

<b>Kopieren </b>*:* Kopieren der aktuell ausgewählten Farbe in die Zwischenablage;

<b>Einfügen:</b> Wechseln zu der Farbe, die sich derzeit in der Zwischenablage befindet;

<b>sRGB</b>: Verwenden Sie den sRGB-Farbraum, um Farben anzuzeigen. Ist die Option deaktiviert, wird der lineare Farbraum verwendet.

<b>Fließkommazahl:</b> Zeigt die Werte der RGB-, HSV- und Alpha-Schieberegler in Gleitkommawerten an.

</td>
<td width="25.00%" style="border: 0;" valign="top">

![Farbwähler - Schaltflächen](gradient-map.resources/invert2.gif "Farbwähler - Schaltflächen")

</td>
</tr>
</table>

### Verlaufspipette

Die Verlaufs-Pipette ist eine der nützlichsten Funktionen dieses Knotens, da Sie komplexe Verläufe erstellen können, indem Sie einfach eine Linie auf einem Referenzbild zeichnen.

![Verlaufseditor - Verlaufsauswahl](gradient-map.resources/pickgradient.gif "Verlaufseditor - Verlaufsauswahl")

Der Regler <b>Genauigkeit</b> hilft Ihnen beim Anpassen des neu erstellten Verlaufs, indem Sie die Anzahl der Tasten erhöhen oder verringern: Je niedriger die Werte sind, desto präziser stimmt der Verlauf mit den ausgewählten Werten überein.

## Eingabe-Verbindungen

|  |  |
| --- | --- |
| <b>Eingabe</b> *Graustufen* PRIMÄR | Das zu verarbeitende Graustufenbild. |


## Beispiele

*Demnächst verfügbar.*
