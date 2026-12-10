---
source-git-commit: cf20f309f28927258bf28a9cef3123650eb55c4a
workflow-type: tm+mt
source-wordcount: '795'
ht-degree: 0%
---
# AGENTS.md

Diese Datei ist die gemeinsame Quelle für Repository-Richtlinien für AI-Agenten und Code-Assistenten.

## Substance 3D Designer - Dokumentation

Dieses Repository enthält die Dokumentation für Substance 3D Designer, die in Markdown geschrieben und auf [Adobe Experience League](https://experienceleague.adobe.com/docs/substance3d-designer.html?lang=en) veröffentlicht wurde. Es ist kein Anwendungserstellungsschritt vorhanden. Kleine Python-Authoring-Dienstprogramme und ihre Komponententests sind neben dem Inhalt enthalten.

## Repository-Struktur

* `help/` - Dokumentationsseiten, wiederverwendbare Inhalte und Medien.
* `help/guide/TOC.md` - das Inhaltsverzeichnis. Seiteneinträge verwenden zum Repository-Stammordner relative Links (`/help/...`); Gruppierungseinträge können reine Beschriftungen mit Abschnittsankern sein. `TOC.md` enthält auch Seitenstruktur-Metadaten (`user-guide-title`, `breadcrumb-title`, `nudge`).
* `help/assets/` - freigegebene Elemente, einschließlich Symbole und Vorlagen, sowie ältere Bilder. Legen Sie neue seitenspezifische Medien im Ordner &quot;`.resources`&quot; der Seite &quot;&quot; ab, nicht hier. freigegebene Elemente und ihre Referenzen beibehalten.
* `help/learning-tutorials/essentials/glossary/glossary.md` - Das Glossar, alphabetisch geordnet mit Ankern für Buchstabenkopfzeilen wie `#a` und `#m`.
* `help/_includes/snippets.md` - Wiederverwendbare Snippets, einschließlich Beispielkatalogzeilen, auf die mit `{{sample-<slug>}}` verwiesen wird.
* `metadata.md` - Titelblatt auf Repo-Ebene (Cloud/Lösung/Produkt-IDs, `git-repo` usw.) die von jedem `TOC.md` geerbt wird. Nur für repo-weite Metadatenänderungen bearbeiten; seitenspezifische Metadaten gehören zum eigenen Titelblatt der Seite.
* `redirects.csv`, `linkcheckexclude.json`, `markdownlint_custom.json`, `pipeline.opts` — Konfiguration der Publishing-Pipeline (Umleitungen, Ausnahmen bei der Linkprüfung, Überschreibungen der Lint-Regel, Pipelineoptionen).
* `.agents/skills/` - Repository-lokale Authoring-Kenntnisse für Experience League Markdown und Knotenverweisseiten.
* `scripts/generate-sample.py` - Python-Dienstprogramm, das ein Beispielfragment hinzufügt oder ersetzt, seinen Katalogverweis einfügt und seinen Download und seine Abbildung in den Ressourcenordner des Katalogs kopiert.
* `tests/test_generate_sample.py` — Komponententests für den Beispielgenerator.
* `fix-image-names.py` - Einmaliges Dienstprogramm, das `help/assets` Bilder mit in Klammern gesetzten Suffixen umbenennt (z. B. `foo(1).png` → `foo_1.png`) und schreibt jeden Markdown-Verweis entsprechend neu. Nicht Teil eines regulären Workflows; nur dann manuell ausgeführt werden, wenn diese Dateinamen wieder angezeigt werden.

## Ordner-/Inhaltsverzeichniskonvention

Verwenden Sie das Ordnerlayout des vorhandenen Abschnitts, anstatt Pfade von Inhaltsverzeichnisbeschriftungen abzuleiten. Einige vorhandene Verzeichnisse verwenden gekürzte oder historische Namen, und einige Seiten befinden sich direkt in einem Abschnittsordner.

* Neue eigenständige Seiten verwenden normalerweise &quot;`<page-name>/<page-name>.md`&quot; mit Namen von Kebab-Groß-/Kleinschreibung.
* Auf Knotenreferenzseiten wird die nachfolgend beschriebene strengere Konvention für jeden Knoten verwendet.
* Seitenspezifische Medien (Bilder, GIF, Videos) befinden sich neben der Markdown-Datei in `<md-file-name>.resources/`.

Wenn Sie eine navigierbare Seite hinzufügen oder verschieben, aktualisieren Sie `help/guide/TOC.md` und die betroffenen internen Links gemeinsam. Wiederverwendbare Includes sind keine Navigationsseiten. Überprüfen Sie `redirects.csv`, wenn Sie den Pfad einer vorhandenen veröffentlichten Seite ändern.

## Knotenreferenzseiten

Die Knotenbibliotheksbäume (z. B. `help/compositing-graphs/nodes-reference-for-com/node-library/<category>/<node>/<node>.md`) sind ein eigenständiger Seitentyp mit einem eigenen, konsistenten Layout: eine Symbol-/Beschreibungstabelle, gefolgt von verankerten `## Inputs` / `## Outputs` / `## Parameters` HTML (`#inputs`/`#outputs`/`#parameters`) und einer `## Examples`-Galerie. Sie verwenden das **minimal**-Titelblatt (nur `title` + `description`), nicht den unten stehenden regulären Inhaltsseitenblock, der `.../texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md` nachempfunden ist. Eingebettete Medien (Symbol, Beispielbilder/GIF) befinden sich in einem gleichrangigen Ordner &quot;`<node-name>.resources/`&quot; neben der Seite, auf den relativ verwiesen wird. Verwenden Sie die `generate-node-documentation`-Kenntnisse (sofern vorhanden) für die vollständige Authoring-Vorlage.

## Titelblatt der Seite

Beibehalten des Titelblatts vorhandener Seiten, sofern für die Aufgabe keine Metadatenänderung erforderlich ist Neuere Seiten dürfen nur `title` und `description` verwenden. Viele reguläre Inhaltsseiten behalten diesen alten Block bei:

```yaml
---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/<section>/<page>.html"
breadcrumb-title: ""
description: <one/two sentence SEO description>
helpx_creative_field: ""
helpx_description: Designer > <Section> > <Page>
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: <Page title>
user-guide-description: ""
user-guide-title: ""
---
```

`description` ist präzise und prägnant - wird für SEO-/Such-Snippets verwendet.

## Regeln für Content-Authoring

* Englisch ist die Quelle der Wahrheit; alle anderen Sprachen sind davon Kamera bewogen.
* Alle Links zu anderen Dokumentationsseiten müssen **relative** Links sein. Alle Verknüpfungen zu externen Ressourcen müssen **absolute** Verknüpfungen sein.
* Der Inhalt ist in Markdown mit GitHub-Geschmack mit benutzerdefinierten Erweiterungen/Gotchas von Experience League geschrieben und [hier](https://experienceleague.adobe.com/de/docs/contributor/contributor-guide/writing-essentials/markdown) dokumentiert. Lesen Sie `.agents/skills/write-experience-league-markdown/SKILL.md`, bevor Sie Seiten unter `help/` bearbeiten. Lesen Sie außerdem `.agents/skills/generate-node-documentation/SKILL.md` für Änderungen an Knotenverweisen.
* Jede übermittelte Änderung durchläuft automatisierte Lint-Prüfungen und Link-Validierung in CI (siehe unten). Überprüfen Sie `markdownlint_custom.json` und `linkcheckexclude.json`, bevor Sie davon ausgehen, dass eine Regel gilt oder ein Link repariert werden muss.

## Validierung/CI

* `.github/workflows/validate-articles.yml` wird auf PRs ausgeführt, die auf `main` abzielen, an `main` übertragen, manuell gesendet und PR-Kommentare mit `retest` gesendet, wobei der freigegebene wiederverwendbare Arbeitsablauf von `Adobe-Enterprise-Docs/workflows` aufgerufen wird, um Markdown zu verknüpfen und Links zu validieren. In diesem Repo gibt es kein lokales äquivalentes Skript für die Veröffentlichungsvalidierung — CI ist die Quelle der Wahrheit für diese Prüfungen.
* Wenn Sie Änderungen am Beispielgenerator vornehmen möchten, führen Sie &quot;`python3 -m unittest discover -s tests -p 'test_generate_sample.py'`&quot; aus dem Repository-Stammordner aus. Der Generator und seine Tests erfordern PyYAML (`import yaml`). Es ist kein Abhängigkeitsmanifest vorhanden. Diese Tests sind unabhängig vom Arbeitsablauf für die Artikelvalidierung.
* `.github/workflows/mirror.yml` spiegelt `main` auf Push in den öffentlichen Repo. Es ist Infrastruktur, nicht etwas, das Content-Änderungen berühren müssen.
* `markdownlint_custom.json` erweitert den freigegebenen `markdownlint.json`-Regelsatz und deaktiviert mehrere Regeln (MD005, MD007, MD018, MD032, MD033, MD034, MD037, MD040), die mit den benutzerdefinierten Markdown-Erweiterungen von Experience League in Konflikt stehen (z. B. Inline-HTML, nicht standardmäßige Hervorhebung). Beheben Sie keine Inhalte, um diese deaktivierten Regeln zu erfüllen.
* `linkcheckexclude.json` Whitelists für Linkmuster (derzeit `example.com`/`example-end.com`), die von der Linkprüfung übersprungen werden sollten.

## Arbeitskonventionen

* Dies ist eine Dokumentation mit vielen Versionshinweisen — Versionshinweise befinden sich unter `help/release-notes/`, einem Ordner pro Version (z. B. `version-16-0`) plus `all-changes` und `old-versions` Aggregationsseiten. Befolgen Sie beim Hinzufügen einer neuen Version den vorhandenen Versionsordner als Vorlage.
* Führen Sie `python3 scripts/generate-sample.py <sample.yml>` aus, um ein Beispiel mit dem Dienstprogramm hinzuzufügen. YAML erfordert nicht leere Zeichenfolgenfelder `Title`, `File` (`.sbs` oder `.zip`), `Description`, `Illustration` (`.png`, `.jpg` oder `.jpeg`) und `Minimum version` (`<int>.<int>.<int>`). Asset-Pfade werden relativ zur YAML-Datei aufgelöst. Das Dienstprogramm fordert Sie auf, bevor Sie vorhandene Beispiele oder Assets ersetzen.
* Speichern Sie die Beispieldefinitionen in &quot;`help/_includes/snippets.md`&quot;, die Verweise in &quot;`help/learning-tutorials/all-samples/all-samples.md`&quot; und die Assets im Verzeichnis &quot;`all-samples.resources/`&quot; auf dem aktuellen Stand. Einfügemarke &quot;`<!-- sample-item -->`&quot; beibehalten.
