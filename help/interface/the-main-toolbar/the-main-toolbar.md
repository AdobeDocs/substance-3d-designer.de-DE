---
helpx_url: "https://helpx.adobe.com/de/substance-3d-designer/interface/the-main-toolbar.html"
breadcrumb-title: ""
description: Erfahren Sie mehr über die Hauptsymbolleiste in Substance 3D Designer, um auf allgemeine Werkzeuge und Befehle für Ihren Arbeitsablauf zuzugreifen.
helpx_creative_field: ""
helpx_description: Designer > Interface > Main toolbar
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Haupt-Werkzeugleiste
user-guide-description: ""
user-guide-title: ""
source-git-commit: dc5c3de1463b822490c6c4270642b7f6fcbbafd3
workflow-type: tm+mt
source-wordcount: '876'
ht-degree: 3%
---

# Die Hauptsymbolleiste

![interface-main-toolbar.png](the-main-toolbar.resources/interface-main-toolbar.png)

Die Hauptsymbolleiste von Designer am oberen Rand des Hauptfensters besteht aus zwei Teilen: Hauptmenü und Schaltflächen für den Schnellzugriff. Auf alle Schaltflächenfunktionen für den Schnellzugriff kann auch über die Menüs **Datei** und **Bearbeiten** zugegriffen werden.

>[!NOTE]
>
> Auf *macOS* wurde das Hauptmenü in die macOS-Menüleiste verschoben.


## Schaltflächen für den Schnellzugriff

| Symbol | Aktion | Beschreibung |
|:--|:--|:--|
| ![](the-main-toolbar.resources/newsubstance.png) | **Neuer Substance-Graf** | Öffnet das Fenster [Neuer Graf](../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md). |
| ![](the-main-toolbar.resources/open.png) | **Offen** | Öffnen Sie ein vorhandenes [Substance-Paket (.SBS, .SBSAR, .SBSASM)](../../before-you-start/overview/overview.md). |
| ![](the-main-toolbar.resources/saveall.png) | **Alle speichern** | Speichert alle Pakete, die im [Explorer](../../interface/the-explorer-window/the-explorer-window.md) aufgeführt sind. |
| ![](the-main-toolbar.resources/undo.png) | **Rückgängig** | Macht den letzten Vorgang rückgängig. |
| ![](the-main-toolbar.resources/redo.png) | **Wiederholen** | Wiederholen Sie den letzten rückgängig gemachten Vorgang. |

## Datei

| Aktion | Beschreibung |
|:--|:--|
| **Neu** | Öffnet ein Untermenü zum Erstellen eines Grafen oder Pakets. <ul><li><b>Neuer Substance-Graf:</b> Zeigt das Fenster <a href="../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md">Neuer Graf</a> an, in dem Sie einen neuen <a href="../../compositing-graphs/substance-compositing-graphs.md">Substance-Graf</a> einrichten können.</li><li><b>Neuer Substance-Funktions-Graf:</b> Erstellt ein neues Paket mit einem <a href="../../function-graphs/function-graphs.md">Funktions-Graf</a></li><li><b>Leer:</b> Erstellt ein leeres Paket.</li></ul> |
| **Offen** | Öffnen Sie ein vorhandenes [Substance-Paket (.SBS, .SBSAR, .SBSASM)](../../before-you-start/overview/overview.md). |
| **Zuletzt verwendete Pakete** | Zeigt eine Liste der zuletzt geöffneten Pakete an. Klicken Sie auf einen Eintrag, um ihn zu öffnen. |
| **Letzte Sitzungspakete öffnen** | Öffnet alle Pakete, die beim Schließen oder Beenden der letzten Sitzung geöffnet waren. |
| **Alle speichern** | Speichert alle offenen Pakete, einschließlich im Hintergrund geladener Pakete. |
| **Alle schließen** | Schließt alle geöffneten Pakete. |
| **Ressourcen neu laden** | Erzwingt, dass Designer [alle Ressourcen, einschließlich Bitmaps und SVG-Daten](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md), neu lädt. |
| **Beenden** | Schließen Sie Substance 3D Designer. |

## Bearbeiten

| Aktion | Beschreibung |
|:--|:--|
| **Rückgängig** | Letzten Vorgang rückgängig machen. |
| **Wiederholen** | Letzten rückgängig gemachten Vorgang wiederholen. |
| **Voreinstellungen** | Öffnet die [Voreinstellungen](../preferences-window/preferences-window.md). |

## Werkzeuge

| Aktion | Beschreibung |
|:--|:--|
| **Rendern abbrechen** | Stoppt den aktuellen Vorgang für das Substance-Engine. Kann verwendet werden, um unerwünschte, schwere Operationen abzubrechen. |
| **Engine anhalten** | Hält das Substance-Engine an. Dies kann die Bearbeitung komplexer [Substance-Graf](../../compositing-graphs/substance-compositing-graphs.md) beschleunigen. |
| **Engine wechseln** | Öffnet ein Fenster, in dem Sie das Render-Engine auswählen können. Folgende Optionen stehen zur Auswahl:<ul><li><b>GPU-Engine:</b> DirectX (Windows)/OpenGL (macOS, Linux).</li><li><b>CPU-Engine:</b> NEON (Apple Silicon)/SSE (alle anderen)</li></ul> |
| **Substance Player** | Integration von Designer mit Substance Player verwalten: <ul><li><b>Player suchen:</b> Teilen Sie Designer mit, wo Player installiert ist.</li><li><b>Player herunterladen:</b> Öffnet die Seite <a href="https://helpx.adobe.com/substance-3d-player/home.html"> der Substance Player-Dokumentation, auf der der Player heruntergeladen werden kann.</a></li></ul> |
| **Plug-in-Manager** | Öffnet das Fenster [Plug-in-Manager](../../scripting/plugin-manager/plugin-manager.md), in dem Sie [Python-Plug-ins für Substance 3D Designer installieren, laden und entladen können.](../../scripting/scripting.md) |


## Windows

| Aktion | Beschreibung |
|:--|:--|
| **Neuer Explorer** | Öffnet ein neues Explorer-Dock. Es können mehrere Explorer-Docks geöffnet sein. |
| **Neue 3D-Ansichten** | Öffnet ein neues 3D-Ansicht-Dock. Es können mehrere 3D-Ansicht-Docks geöffnet sein. |
| **Neue Bibliotheksansicht** | Öffnet ein neues Bibliotheks-Dock. Sie können mehrere Bibliotheks-Docks geöffnet haben. |
| **Python-Editor** | Öffnet den Python-Editor, der zum [Auswerten und Erstellen von Skripts](../../scripting/scripting.md) verwendet wird. |
| **Layout zurücksetzen** | Setzt den Arbeitsbereich auf das Standardlayout zurück. Alle Fenster werden neu angeordnet, und einige Fenster werden möglicherweise wieder ausgeblendet. Anwendung bei Problemen mit dem Programmlayout. |
| **Fenster nicht maximieren** | Wenn ein Fenster *maximiert* ist, wird es durch diese Option nicht maximiert und das Layout wird wiederhergestellt, wie es *vor* war, als das Fenster maximiert wurde. |
| **Explorer** | [Explorer &#x200B;](../the-explorer-window/the-explorer-window.md) ein-/ausblenden. |
| **Graf** | [Graf-Fenster anzeigen/ausblenden](../../interface/the-graph-view/the-graph-view.md)(s). |
| **Parameter** | [Eigenschaften](../properties/properties.md) ein-/ausblenden. |
| **Konsole** | Konsolenfenster ein-/ausblenden. |
| **3D-Ansicht** | [3D-Ansichten](../../interface/3d-view/3d-view.md) ein-/ausblenden. |
| **Abhängigkeitsmanager** | [Abhängigkeitsmanager](../../interface/dependency-manager/dependency-manager.md) ein-/ausblenden. |
| **2D-Ansichten** | [2D-Ansichten](../2d-view/2d-view.md) ein-/ausblenden. |
| **Bibliothek** | Das [Bibliotheksfenster ein-/ausblenden.](../../interface/the-library/the-library.md) |
| **Hauptsymbolleiste** | Hauptsymbolleiste ein-/ausblenden (nur Schnellzugriffsschaltflächen). |

>[!NOTE]
>
> Weitere Informationen über die Bedienfeldverwaltung von Designer, die Anpassungs- und Workflow-optimierenden Funktionen finden Sie auf der Seite [Anpassen Ihres Arbeitsbereichs](../../interface/customizing-your-wor/customizing-your-workspace.md)dieser Dokumentation.

## Hilfe

| Aktion | Beschreibung |
|:--|:--|
| **Tutorials** | Öffnet die Website [Substance 3D tutorials](https://substance3d.adobe.com/tutorials/) (früher Substance Academy). |
| **Versionshinweise** | Öffnet ein Fenster mit dem Änderungsprotokoll der neuesten Version. |
| **Technische Anforderungen** | Zeigt die technischen Anforderungen zum Ausführen der Anwendung an. |
| **Dokumentation** | Öffnet Ihren Standardbrowser auf [dieser Dokumentation](https://www.adobe.com/go/Substance-3D-doc-Designer_de). |
| **Skriptdokumentation** | Öffnet Ihren Webbrowser in den lokalen Python API-Dokumenten. |
| **Foren** | Öffnet Ihren Webbrowser in unserem [Support Community](https://forum.substance3d.com/) Forum, um sich mit der Community in Verbindung zu setzen und Fragen zu stellen. |
| **Fehler melden** | Öffnen Sie das Fenster zur Fehlerberichterstattung. |
| **Protokoll exportieren** | Exportiert die aktuellen Protokolldateien in eine komprimierte ZIP-Datei, um sie dem technischen Support zur Verfügung zu stellen. |
| **Feedback geben** | Öffnet Ihren Webbrowser auf der Startseite der [Support Community](https://www.adobe.com/go/Substance-3D-feedback-Designer_de) von Adobe. |
| **Substance 3D Assets** | [Premium-3D-Inhalte](https://substance3d.adobe.com/assets) nach Abonnenten durchsuchen (früher Substance Source). |
| **Substance 3D Community-Assets** | Ermöglicht das Durchsuchen von [kostenlosen Community-Assets](https://substance3d.adobe.com/community-assets/) (früher Substance share). |
| **Konto verwalten** \* | Öffnet die Webseite für Ihr Adobe-Konto. |
| **Anmelden/Abmelden** \* | Ermöglicht die Anmeldung bei/aus Ihrem Adobe-Konto. |
| **Startbildschirm** | Zeigt das Dialogfeld [Startbildschirm](../../interface/home-screen/home-screen.md) an. |
| **Neue Funktionen** | Zeigt einen Bildschirm an, in dem die Funktionen hervorgehoben werden, die der neuesten Version von Designer hinzugefügt wurden |
| **Begrüßungsbildschirm** \* | Zeigt einen Bildschirm an, der neue Benutzer durch Designers Zweck und seine Position im [Substance 3D-Ökosystem führt](https://helpx.adobe.com/de/substance-3d.html) |
| **Partner** | Hier erhalten Sie Zugriff auf die Haftungsausschlüsse und Hinweise zu Integrationen von Drittanbietern von unseren Partnern in Designer. |
| **Über Substance 3D Designer** | Zeigt Informationen über die Anwendung und ihre Komponenten an, z. B. die Versionsnummer. |

\*: Diese Optionen sind nur in der Designer-Version verfügbar, die über [Adobe Creative Cloud Desktop](https://creativecloud.adobe.com/en/apps/download/creative-cloud) installiert wurde. Hierfür ist ein [Substance 3D-Abonnement](https://www.adobe.com/de/creativecloud/plans.html?amp%3Bplan=individual#filter=3dar) erforderlich.
