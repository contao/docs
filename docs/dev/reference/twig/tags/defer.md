---
title: defer - Twig Tag
linkTitle: defer
description: Defers rendering of its content to the end of the template.
tags: [Twig]
---

{{< version "5.6" >}}

The `defer` tag allows you to defer the rendering of its content to the end of the template. This can be useful if the
resulting output changes depending on other elements that are rendered in the same template. The output is still kept in
the same place in the template. Contao uses this in its default `page/layout.html.twig` template for example to defer
generating the meta data in the `<head>` as the content elements and frontend modules rendered by the later slots might
add additional meta tags or change the document title.

```twig
{% defer %}
    {{ frontend_module('breadcrumb') }}
{% enddefer %}

{# This content element actually renders first, but its output is kept in place #}
{{ content_element(1) }}
```
