---
title: 'Kalender-Feed'
description: 'Dieser Seitentyp erstellt einen RSS-, Atom- oder JSON-Feed aus deinen Kalendern.'
url: 'seitenstruktur/kalender-feed'
weight: 110
---

{{< version "5.6" >}}

Dieser Seitentyp erstellt einen RSS-, Atom- oder JSON-Feed aus einem oder mehreren Kalendern. Eine Anleitung zum
Erstellen eines Feeds findest du in der
[Kalenderverwaltung]({{% relref "/core-extensions/calendar/calendar-management#rss-feeds" %}}).

Damit der Feed automatisch erkannt werden kann, wähle ihn im
[Seitenlayout]({{% relref "/layout/theme-manager/manage-page-layouts#rss-atom-feeds" %}}) aus. Contao fügt dann einen
Link zum Feed im `<head>`-Element des HTML-Quelltextes ein.


## Name und Typ

**Seitenname:** Der Seitenname wird als Feed-Titel verwendet und in Navigationsmodulen angezeigt.

**Seitentyp:** Wähle »Kalender-Feed«, um einen Feed aus deinen Kalendern zu erstellen.


## Routing

**Seitenalias:** Der Alias bestimmt die URL des Feeds. Wenn du das Feld beim Anlegen der Seite leer lässt, vergibt
Contao den Alias automatisch. Die URL endet für RSS und Atom auf `.xml` und für JSON-Feeds auf `.json`.


## Kalender

**Kalender:** Wähle die Kalender aus, deren Events der Feed enthalten soll.


## Feed-Einstellungen

**Feed-Format:** Wähle zwischen RSS 2.0, Atom und JSON.

**Exporteinstellungen:** Lege fest, ob nur die Teasertexte oder die kompletten Inhalte der Events exportiert werden.

**Maximale Anzahl an Beiträgen:** Beschränke die Anzahl der Events im Feed. Der Standardwert ist 25.

{{< version-tag "5.7.16" >}} **Basis-URL:** Gib die Basis-URL der Webseite inklusive Protokoll ein, zum Beispiel
`https://www.example.com/`. Diese URL wird als Link zur Webseite im Feed verwendet.

**Maximale Anzahl an Wiederholungen:** Beschränke die Anzahl der Wiederholungen wiederkehrender Events. Der
Standardwert ist 25.

**Hervorgehobene Beiträge:** Berücksichtige alle, nur hervorgehobene oder nur nicht hervorgehobene Events.

**Feed-Beschreibung:** Gib eine Beschreibung des Feeds ein.


## Bildeinstellungen

**Bildgröße:** Lege die Abmessungen und den Skalierungsmodus für Bilder im Feed fest. Du kannst auch eine vordefinierte
Bildgröße auswählen.


## Cache-Einstellungen

**Cachezeit festlegen:** Aktiviere diese Option, um Cachezeiten für den Feed festzulegen. Andernfalls werden die
Cache-Einstellungen von einer übergeordneten Seite geerbt.

**Private Cache (Client-Cachezeit):** Lege fest, wie lange der Browser den Feed zwischenspeichern darf, in Sekunden.

**Shared Cache (Server-Cachezeit):** Lege fest, wie lange ein gemeinsam genutzter Cache den Feed zwischenspeichern darf,
in Sekunden.

**Immer aus dem gemeinsam genutzten Cache laden:** Erlaube das Laden des Feeds aus dem gemeinsam genutzten Cache,
auch wenn ein Mitglied angemeldet ist. In diesem Fall kannst du den Feed für eingeloggte Mitglieder nicht
personalisieren.


## Experten-Einstellungen

**CSS-Klasse:** Weise der Seite eine CSS-Klasse für die Verwendung in Navigationsmodulen zu.

**In der HTML-Sitemap zeigen:** Lege fest, ob die Seite in der HTML-Sitemap enthalten ist. Zur Auswahl stehen
»Standard«, »Immer anzeigen« und »Nie anzeigen«.

**Im Menü verstecken:** Blende die Seite in Navigationsmenüs aus. Der veröffentlichte Feed bleibt über seine URL
erreichbar.


## Veröffentlichung

**Seite veröffentlichen:** Veröffentliche die Seite, um den Feed zugänglich zu machen.

**Anzeigen ab:** Mache den Feed ab einem bestimmten Datum und einer bestimmten Uhrzeit zugänglich.

**Anzeigen bis:** Mache den Feed ab einem bestimmten Datum und einer bestimmten Uhrzeit unzugänglich.
