---
title: 'Calendar feed'
description: 'This page type creates an RSS, Atom or JSON feed from your calendars.'
url: 'site-structure/calendar-feed'
weight: 110
---

{{< version "5.6" >}}

This page type creates an RSS, Atom or JSON feed from one or more calendars. For instructions on creating a feed, see
[calendar management]({{% relref "/core-extensions/calendar/calendar-management#rss-feeds" %}}).

To make the feed discoverable, select it in the
[page layout]({{% relref "/layout/theme-manager/manage-page-layouts#rss-atom-feeds" %}}). Contao then adds a link to the
feed in the `<head>` element of the HTML source code.


## Name and type

**Page name:** The page name is used as the feed title and displayed in navigation modules.

**Page type:** Select "Calendar feed" to create a feed from your calendars.


## Routing

**Page alias:** The alias determines the URL of the feed. If you leave this field empty when creating the page,
Contao generates the alias automatically. The URL ends in `.xml` for RSS and Atom and `.json` for JSON feeds.


## Calendars

**Calendars:** Select the calendars whose events you want to include in the feed.


## Feed settings

**Feed format:** Choose between RSS 2.0, Atom and JSON.

**Export settings:** Choose whether to export only the teaser texts or the complete event content.

**Maximum number of items:** Limit the number of events in the feed. The default is 25.

{{< version-tag "5.7.16" >}} **Base URL:** Enter the website's base URL, including the protocol, for example
`https://www.example.com/`. This URL is used as the website link in the feed.

**Maximum number of recurrences:** Limit the number of recurrences for repeating events. The default is 25.

**Featured items:** Include all events, only featured events or only events that are not featured.

**Feed description:** Enter a description of the feed.


## Image settings

**Image size:** Set the dimensions and scaling mode for images included in the feed. You can also select a predefined
image size.


## Cache settings

**Set cache timeouts:** Enable this option to set cache timeouts for the feed. Otherwise, the cache settings are
inherited from a parent page.

**Private cache timeout (Client cache timeout):** Set how long the browser may cache the feed, in seconds.

**Shared cache timeout (Server cache timeout):** Set how long a shared cache may store the feed, in seconds.

**Always load from shared cache:** Allow the feed to be loaded from the shared cache even if a member is logged in.
In this case, the feed cannot be personalized for logged-in members.


## Expert settings

**CSS class:** Assign a CSS class to the page for use in navigation modules.

**Show in HTML sitemap:** Choose whether the page is included in the HTML sitemap. The options are "Default",
"Always display" and "Never display".

**Hide in menu:** Hide the page in navigation menus. The published feed remains accessible via its URL.


## Publication

**Publish page:** Publish the page to make the feed available.

**Show from:** Make the feed available from a specific date and time.

**Show until:** Make the feed unavailable from a specific date and time.
