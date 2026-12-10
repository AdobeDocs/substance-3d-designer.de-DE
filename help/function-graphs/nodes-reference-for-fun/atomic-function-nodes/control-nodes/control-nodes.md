---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/control-nodes.html"
breadcrumb-title: ""
description: Greifen Sie in Substance 3D Designer-Funktionsknoten zu, um Flow- und Ausführungslogik zu steuern. Graf
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Control
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Steuerung
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '502'
ht-degree: 1%
---

# Steuerungsknoten

Auf dieser Seite werden Graf von [Function Knoten](../../../../function-graphs/the-function-graph/the-function-graph.md) beschrieben, die den *Ausführungsfluss* steuern.

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![If...Else node](../../../../assets/IfElse_Node.jpg "If...Else node")

</td>
<td width="75%" style="border: 0;" valign="top">

## If...Else

Ähnlich wie bei Programmiersprachen wird die If... Andernfalls wird die Möglichkeit eingeführt, das Ergebnis nach vordefinierten Bedingungen zu filtern.

</td>
</tr>
</table>

Sie verwenden diesen Knoten in Verbindung mit den [logischen Knoten](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md) und den [Vergleichsknoten](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/comparison-nodes/comparison-nodes.md), die Sie beim Erstellen der zu überprüfenden Bedingung unterstützen.

+++ Eingabe-Verbindungen

**Bedingung** *Boolesche Wert*\
Die Bedingung, die die Ausgabe des Knotens steuert.

**If** *Variablentyp*\
Der vom Knoten ausgegebene Wert, wenn **Bedingung** *Wahr* ist.

**Else** *Variablentyp*\
Der vom Knoten ausgegebene Wert, wenn **Bedingung** *Falsch* ist.

+++

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Sequenzknoten](../../../../assets/Sequence_Node.jpg "Sequenzknoten")

</td>
<td width="75%" style="border: 0;" valign="top">

## Abfolge

Stellt sicher, dass ein Teil des Grafen vor einem anderen berechnet wird.

</td>
</tr>
</table>

Dies ist entscheidend für die Steuerung des Status von Variablen, wenn sie erstellt, gelesen und aktualisiert werden.

Weitere Informationen zum Sequenzknoten finden Sie auf der Seite [Verwenden der Set-/Sequenzknoten](../../../../function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence/using-the-set-sequence-nodes.md) dieser Dokumentation.

+++ Eingabe-Verbindungen

**In** *Variablentyp*\
Der Teil des Grafen, der zuerst berechnet werden soll

**Last** *Variablentyp*\
Der Teil des Grafen, der zuletzt berechnet werden soll

+++

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Knoten &quot;Ganze Schleife&quot;](../../../../assets/WhileLoop-Node.jpg "Knoten &quot;Ganze Schleife&quot;")

</td>
<td width="75%" style="border: 0;" valign="top">

## Während-Schleife

Führt die Verzweigung **Init** einmal aus, und iteriert dann die Verzweigung **Exit Cond.**. und **Schleifentext** verzweigt bis zur **Exit-Kond.** Branch gibt *True* zurück.

Sobald die Schleife abgeschlossen ist, gibt der Knoten das Ergebnis der letzten Iteration des **Schleifentextes** aus.

</td>
</tr>
</table>

Loops verfügen über eine implizite maximale Anzahl von Iterationen, die durch Setzen auf -1 deaktiviert werden können.

Variablen behalten ihren Wert über Iterationen hinweg bei und können in der Exitbedingung (Exitbedingung) aufgerufen werden.\
Dies bedeutet, dass Sie jede Iteration zu einem Indexwert hinzufügen und seinen Wert in der Beendigungsbedingung überprüfen können, um die Anzahl der erforderlichen Schleifen zu steuern.

>[!IMPORTANT]
>
> Mit **Exit Cond.** verbundene Knoten und **Schleifenbody**-Verzweigungen können nicht mit anderen Verzweigungen des Grafen verbunden werden.

+++ Eingabe-Verbindungen

**Init.** *Variablentyp*\
Der Teil des Grafen, der vor der ersten Iteration berechnet wird, d. h. der Beginn der Schleife.

**Abschlusskennung** *Boolesche Wert*\
Die Bedingung, die &quot;true&quot; sein muss, damit die Schleife beendet wird. Er wird auf jeder Iteration neu berechnet.\
*Hinweis:* Die maximale Anzahl von Iterationen ist weiterhin auf den Parameter **Max. Iterationen** beschränkt.

**Schleifentext** *Variablentyp*\
Der Graf, der von der Schleife profitiert. Er wird auf jeder Iteration neu berechnet.

+++

+++ Parameter

**Max. Iterationen** *Ganzzahl*\
Die maximale Anzahl der vom Knoten ausgeführten Iterationen.\
Der Knoten beendet die Iteration, wenn eines der folgenden Kriterien zuerst erfüllt wird: Diese maximale Anzahl wird erreicht oder die Beendigungsbedingung wird wahr .\
Dieser Höchstwert kann deaktiviert werden, indem der Wert auf *-1* festgelegt wird. Zu diesem Zeitpunkt kann nur die Ausgangsbedingung die Iterationen stoppen.

Einstellung &quot;Max. Iterationen zu -1 verbessert die Leistung in kleinen Schleifen, da es einen Zähler weniger gibt, um den Überblick zu behalten und zu aktualisieren.

Beachten Sie jedoch, wie der Knoten konfiguriert ist, da es möglich ist, eine **Endlosschleife** zu erstellen, die dazu führen kann, dass Designer nicht mehr reagiert.

+++
