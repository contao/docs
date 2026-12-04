---
title: "Template Studio"
description: Adding the "Create variant" operation for custom template groups.
weight: 600
tags: [Twig]
---

{{< version "5.7" >}}

The Template Studio's **Create variant** operation creates a new
[variant template]({{% relref "/framework/templates/architecture#variant-templates" %}}) based on the selected template.
Contao provides this operation for the Twig template prefix `content_element/`, `frontend_module/` and `page/`. To offer
it for your own template groups, register an operation for their identifier prefix.


## Adding a Create Variant Operation

Extend `Contao\CoreBundle\Twig\Studio\Operation\AbstractCreateVariantOperation`, add the
`#[AsOperationForTemplateStudioElement]` attribute and return your template identifier prefix in `getPrefix()`.
For example, to support templates such as `@Contao/foobar/latest.html.twig`:

```php
// src/Twig/Studio/Operation/CreateFoobarVariantOperation.php
namespace App\Twig\Studio\Operation;

use Contao\CoreBundle\DependencyInjection\Attribute\AsOperationForTemplateStudioElement;
use Contao\CoreBundle\Twig\Studio\Operation\AbstractCreateVariantOperation;

#[AsOperationForTemplateStudioElement]
final class CreateFoobarVariantOperation extends AbstractCreateVariantOperation
{
    protected function getPrefix(): string
    {
        return 'foobar';
    }
}
```

The operation must be registered as a service with autoconfiguration enabled. The Contao Managed Edition does this
automatically for classes in the `App\` namespace under `src/`. In a bundle, use your bundle's namespace and
[register the service]({{% relref "/getting-started/extension#service-configuration" %}}) in its service configuration
and enable `autoconfigure`.

The operation name is derived from the class name: `CreateFoobarVariantOperation` becomes `create_foobar_variant`.
Provide its button label and tooltip in the `contao_template_studio` translation domain:

```yaml
# translations/contao_template_studio.en.yaml
template_studio:
    operation:
        create_foobar_variant:
            - 'Create variant'
            - 'Create a new variant template for %s'
```

Selecting **Create variant** for `foobar/latest.html.twig` and entering `highlight` creates
`templates/foobar/latest/highlight.html.twig`. The generated template extends `@Contao/foobar/latest.html.twig` and can
then be edited in the Template Studio.


## Matching Template Identifiers

By default, `AbstractCreateVariantOperation::canExecute()` offers the operation only outside a theme context and for
identifiers with exactly one segment below the prefix. With the prefix `foobar`, this includes `foobar/latest`, but
excludes `foobar`, `foobar/_base` and `foobar/latest/highlight`. Identifiers do not include the `@Contao/` namespace or
file extension.

The prefix can contain multiple segments. For example, return `foo/bar` to support templates such as
`@Contao/foo/bar/file.html.twig`.

If you also want to support a template whose identifier equals the prefix itself, such as `@Contao/foobar.html.twig`,
import `OperationContext` and override `canExecute()` in your operation:

```php
// src/Twig/Studio/Operation/CreateFoobarVariantOperation.php
use Contao\CoreBundle\Twig\Studio\Operation\OperationContext;

// ...

public function canExecute(OperationContext $context): bool
{
    if ($context->getIdentifier() === $this->getPrefix()) {
        return !$context->isThemeContext();
    }

    return parent::canExecute($context);
}
```
