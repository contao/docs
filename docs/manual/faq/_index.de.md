---
title: "Fragen und Antworten"
description: "Antworten zu den häufigsten Fragen."
url: "faq"
aliases:
    - /de/faq/
weight: 90
---

Hier findest du eine Sammlung der häufigsten Fragen mit den passenden Antworten. 

Wenn du selbst einen Vorschlag für diesen Bereich hast, verwende den Link »Diese Seite bearbeiten« oben rechts. 
Besitzt du ein GitHub-Konto und bist angemeldet, erstellt GitHub automatisch einen Fork, in dem du 
deine Vorschläge hinzufügen kannst. Anschließend kannst du über GitHub einen Pull-Request erstellen.


## Allgemein

{{% faq "Ich habe mein Administrator-Passwort vergessen, wie kann ich es zurücksetzen?" %}}
Falls es in der Datenbank-Tabelle »tl_user« mehrere Datensätze gibt, bei denen das Admin-Flag gesetzt ist, kannst du den Wert 
zunächst bei allen zurücksetzen, um anschließend im Contao [Install-Tool]({{% relref "/installation/contao-installtool" %}}) 
einen neuen Administrator anzulegen.
{{% /faq %}}

{{% faq "Kann ich mit Contao mehrere Webseiten pflegen?" %}}
Ja. Contao unterstützt den [Multidomain-Betrieb]({{% relref "/site-structure/multi-domain-operation" %}}) und 
[Mehrsprachige Webseiten]({{% relref "/site-structure/multilingual-websites" %}}).
{{% /faq %}}

{{% faq "Kann ich mit Contao »Mehrsprachige Webseiten« pflegen?" %}}
Ja. Contao unterstützt [Mehrsprachige Webseiten]({{% relref "/site-structure/multilingual-websites" %}}).
{{% /faq %}}

{{% faq "Wie aktiviere ich den Contao Debug-Modus?" %}}
Du kannst den [Contao Debug-Modus]({{% relref "debug-mode" %}}) über das Backend aktivieren.
{{% /faq %}}

{{% faq "Wo finde ich weitere Contao-Ressourcen?" %}}
Weitere Contao-Ressourcen findest du auf der [Projektwebseite](https://contao.org/de/netzwerk.html).
{{% /faq %}}

{{% faq "Darf ich Contao für kommerzielle Projekte verwenden?" %}}
Ja, die [GNU Lesser General Public License](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html) (LGPL), unter der 
Contao seit der Version 2.5 lizenziert ist, erlaubt die Verwendung des Systems für kommerzielle Projekte. Beachte jedoch, 
dass die Copyright-Hinweise in den Contao-Dateien gemäß den Lizenzbedingungen nicht entfernt oder verändert werden dürfen.
{{% /faq %}}

{{% faq "Wie kann ich über die Konsole den »Anwendungs-Cache« erneuern?" %}}
Falls du den »Anwendungs-Cache« erneuern möchtest kannst du dies über die 
[Konsole](https://docs.contao.org/dev/reference/commands/) durchführen: 

```bash
vendor/bin/contao-console cache:clear --no-warmup
vendor/bin/contao-console cache:warmup
```
{{% /faq %}}

{{% faq "Warum bekomme ich bei Bearbeitung eines Datensatzes nur eine weisse Seite?" %}}
{{< version-tag "5.4" >}} Dies kann von Browser-Extensions verursacht werden, die den DOM in einer ungültigen Weise
ändern. Ein bekanntes Beispiel für so eine Extension ist [LanguageTool](https://languagetool.org).
{{% /faq %}}


## Template

{{% faq "Wie kann ich alle Variablen meines Templates anzeigen?" %}}
Die Information hierzu findest du unter [Template-Daten anzeigen]({{% relref "/layout/templates/php/template-data" %}}).
{{% /faq %}}

{{% faq "Wie kann ich den TinyMCE-Editor konfigurieren?" %}}
Die Information hierzu findest du unter [TinyMCE-Editor Konfiguration]({{% relref "/guides/tinymce-configuration" %}}).
{{% /faq %}}

{{% faq "Wie kann ich eine CSS-Klasse zu allen Überschriften hinzufügen?" %}}
Um eine CSS-Klasse zu der Überschrift aller modernen Fragments (Inhaltselemente oder Frontend-Module) im Frontend
hinzuzufügen, können die HTML Attribute des `headline` Objektes in der `_headline`
[Twig Komponente](https://docs.contao.org/dev/framework/templates/creating-templates/#contao-components) angepasst werden:

```twig
{# templates/component/_headline.html.twig #}
{% use "@Contao/component/_headline.html.twig" %}

{% block headline_attributes -%}
    {%- set headline = headline|merge({attributes: attrs().addClass('foobar').mergeWith(headline.attributes|default)}) -%}
    {{ parent() }}
{%- endblock %}
```

Beachte, dass dies bei Inhaltselementen oder Frontend-Modulen, die noch PHP Templates verwenden - oder die `_headline`
Twig Komponente nicht verwenden, keine Auswirkung hat.
{{% /faq %}}


## Installation

{{% faq "Meldung: Ihr Datenbank-Server läuft nicht im Strict-Mode!" %}}
Es handelt sich um einen Hinweis wie du den Strict Mode aktivieren kannst. Weitere Informationen findest du 
[hier]({{% relref "/installation/system-requirements#mysql-mindestanforderungen" %}}).
{{% /faq %}}


## Konfiguration und Einstellung

{{% faq "Kann ich das Verzeichnis »web« nach »public« ändern?" %}}
Ja. Du mußt dazu das Verzeichnis umbenennen. Überprüfe ob in der »composer.json« der Eintrag `"public-dir": "web"` existiert und entferne 
diesen oder ändere den Eintrag auf `public`. Setze dann dieses Verzeichnis als Document Root über das Admin-Panel deines Hosting-Providers. 
Starte anschließend über den Manager oder der Konsole `composer install`.
{{% /faq %}}

{{% faq "Wie kann ich den Contao Backend-Pfad ändern?" %}}
Du kannst in der [config.yaml]({{% relref "/system/settings#config-yml" %}}) den Eintrag `route_prefix` hinzufügen.
Anschließend musst du über den Contao-Manager (»Systemwartung« > »Prod.-Cache erneuern«) oder über die Konsole 
einmalig den Anwendungs-Cache leeren.

```yaml
# config/config.yaml
contao:
    backend:
        route_prefix: '/myadmin'
```
{{% /faq %}}

{{% faq "Es wird keine E-Mail über mein Formular versendet, was muss ich machen?" %}}
Überprüfe in der `parameters.yaml` die [SMTP-Angaben]({{% relref "/system/settings#e-mail-versand-konfiguration" %}}) deines Hosters oder 
füge diese hinzu. Anschließend musst du über den Contao-Manager (»Systemwartung« > »Prod.-Cache erneuern«) oder über die 
Konsole einmalig den Anwendungs-Cache leeren.
{{% /faq %}}

{{% faq "Kann ich eine andere E-Mail-Adresse als Absender für Formulare benutzen?" %}}
Die im Bereich »Einstellungen > E-Mail-Adresse des Systemadministrators« gesetzte E-Mail-Adresse wird u. a. auch als
Absender für Formulare herangezogen. Du kannst im Bereich »Seitenstruktur« für den Seitentyp »Startpunkt einer Webseite«
eine zusätzliche E-Mail-Adresse eintragen. Anschließend wird diese dann als Absender genutzt.
Ab Contao 4.10 kannst du dies [konfigurieren]({{% relref "/system/settings#verschiedene-e-mail-konfigurationen-und-absenderadressen" %}}).
{{% /faq %}}

{{% faq "Wie kann ich das Sprachkürzel der URL hinzufügen?" %}}
Dazu fügst du einen entsprechenden **URL-Präfix** in den Einstellungen deiner »Website-Startseite« hinzu.
{{% /faq %}}

{{% faq "Kann man die URL Suffix ».html« hinzufügen?" %}}
Dazu fügst du einen entsprechenden **URL-Suffix** in den Einstellungen deiner »Website-Startseite« hinzu.
{{% /faq %}}

{{% faq "Warum werden meine HTML-Angaben im TinyMCE-Editor nicht übernommen?" %}}
Antworten findest du im Bereich [TinyMCE-Editor Konfiguration]({{% relref "/guides/tinymce-configuration" %}}).
{{% /faq %}}

## Dateiverwaltung

{{% faq "Meine Bilder werden im Frontend nicht angezeigt, was kann ich machen?" %}}
Überprüfe in der [Dateiverwaltung]({{% relref "/file-manager" %}}), ob das Verzeichnis mit deinen Bildern als »Öffentlich« 
gekennzeichnet ist.
Stelle außerdem sicher, dass sich keine veraltete `.htaccess` Datei im Order `/public` oder einem übergeordneten Ordner deiner Installation befindet.
{{% /faq %}}

{{% faq "Kann man die Suche in der Dateiverwaltung ausblenden?" %}}
Ja. Über einen DCA-Eintrag:

```php
    //contao/dca/tl_files.php
    unset($GLOBALS['TL_DCA']['tl_files']['list']['sorting']['panelLayout']);
```
{{% /faq %}}


## Theme

{{% faq "Warum werden Änderungen an meinen SCSS-Dateien nicht übernommen?" %}}
Bei Änderungen an einer [SCSS Partial-Datei]({{% relref "/guides/sass-less-integration#hinweis-i-umgang-mit-partials" %}}) musst 
du im Anschluss in der »Systemwartung« den Scriptcache leeren.
{{% /faq %}}


## Contao Manager

{{% faq "Wozu benötige ich den Contao Manager?" %}}
Du benötigst den Contao Manager, um Contao und Erweiterung zu installieren/aktualisieren/deinstallieren. Weiterführende Informationen findest du unter [Über den Contao Manager]({{% relref "/installation/contao-manager" %}}).
{{% /faq %}}

{{% faq "Kann ich den Contao Manager einer bestehenden Installation hinzufügen?" %}}
Ja, der [Contao Manager]({{% relref "/installation/contao-manager#kann-der-contao-manager-zu-einer-bestehenden-installation-hinzugefuegt-werden" %}}) 
erkennt bei der Installation deine bestehende Contao Installation.
{{% /faq %}}

{{% faq "Wie kann man den Contao Manager aktualisieren?" %}}
Der [Contao Manager]({{% relref "/installation/contao-manager#haeufige-fragen-zum-contao-manager" %}}) führt beim Aufruf automatisch 
im Hintergrund eine Prüfung durch. Sollte eine neue Version verfügbar sein, aktualisiert sich der Contao Manager selbst.
{{% /faq %}}

{{% faq "Was ist die Composer Resolver Cloud?" %}}
Die [Composer Resolver Cloud](https://composer-resolver.cloud/) erlaubt die Installation von Composer-Abhängigkeiten 
über den [Contao Manager]({{% relref "/installation/contao-manager" %}}), selbst wenn dein Server nicht über genug Arbeitsspeicher verfügt.
{{% /faq %}}

{{% faq "Wie kann ich über den Contao-Manager den »Anwendungs-Cache« erneuern?" %}}
Falls du den »Anwendungs-Cache« erneuern möchtest kannst du dies im [Contao Manager]({{% relref "/installation/contao-manager" %}}) 
im Bereich »Systemwartung/Anwendungs-Cache« durchführen.
{{% /faq %}}

{{% faq "Der Contao Manager hat sich »aufgehangen«" %}}
Sollte es vorkommen, dass der Contao Manager nicht mehr reagiert, das Fenster der Konsolenausgabe sich nicht schließen lässt
oder nach einem Reload der Manager-Seite man immer wieder zur selben Ausgabe kommt, lösche im Verzeichnis `contao-manager`
die Datei `task.json`.

Anschließend sollte der Contao Manager wieder laufen.
{{% /faq %}}

{{% faq "Kann ich die ».phar« Datei umbenennen?" %}}
Ja. Du kannst einen beliebigen Dateinamen verwenden. Allerdings ist der Contao Manager dann nicht mehr über das Backend erreichbar.
In diesem Fall kannst du die [config.yaml]({{% relref "/system/settings#config-yml" %}}) entsprechend anpassen. Anschließend musst du über den 
Contao Manager (»Systemwartung« > »Prod.-Cache erneuern«) oder über die Konsole einmalig den Anwendungs-Cache leeren.

```yaml
# config/config.yaml
contao_manager:
    manager_path: dein-name.phar.php
```
{{% /faq %}}

{{% faq "Wie kann ich eine Contao-Version installieren, die nicht in der Versionsauswahl angezeigt wird?" %}}
Grundsätzlich stehen nur Versionen zur Verfügung, die laut [Release-Plan](https:/to.contao.org/release-plan) aktiven Support haben. Das sind LTS-Versionen und die jeweils aktuellste Contao Version.

Weitere Versionen lassen sich in der Versionsauswahl einblenden, indem du die <kbd>ALT</kbd>-Taste (Windows)
bzw. die <kbd>Option</kbd>-Taste (Mac) gedrückt hältst. So werden z. B. Contao 4.13 oder Release-Candidate-Versionen sichtbar.

Falls du eine Version benötigst, die gar nicht zur Auswahl steht, gehe wie folgt vor:

1. Klicke beim »Installieren«-Button auf den kleinen Pfeil.
2. Wähle »Installation überspringen (Expertenmodus)«.
3. Wechsle zu »Pakete« und klicke dort bei Contao auf das Zahnrad-Symbol.
4. Trage die gewünschte Version ein, z. B. `4.13.*`.
5. Klicke auf »Änderungen anwenden«, um die Version zu installieren.
{{% /faq %}}
