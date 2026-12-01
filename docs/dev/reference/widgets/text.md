---
title: Text
description: Renders one or multiple text fields with validation and optional date, color or link pickers.
---


This widget renders a single-line text input and is one of the most versatile widgets within Contao. Depending on its
configuration it can be used to validate numbers, email addresses and URLs for example. But it can also be used to
pick dates, colors and links to database records. You can also render a fixed number of text fields within the same
widget.

A mandatory text input:

![A mandatory text input]({{% asset "images/dev/reference/widgets/text.png" %}}?classes=shadow)

A text input with a date and time picker:

![A date and time picker]({{% asset "images/dev/reference/widgets/text-datepicker.png" %}}?classes=shadow)

A text input with a color picker:

![A text input with a color picker]({{% asset "images/dev/reference/widgets/text-colorpicker.png" %}}?classes=shadow)

A text input with a link picker:

![A text input with a link picker]({{% asset "images/dev/reference/widgets/text-dca-picker.png" %}}?classes=shadow)

Multiple text inputs within the same widget:

![Multiple text inputs within one widget]({{% asset "images/dev/reference/widgets/text-multiple.png" %}}?classes=shadow)


## Options

This table only shows the options relevant to the core functionality of this widget (albeit in this case the list is
pretty exhaustive). See the DCA reference for a
[full field reference]({{% relref "reference/dca/fields" %}}).

| Key | Value | Description |
| --- | ----- | ----------- |
| `inputType` | `text` | |
| `eval.mandatory` | `bool` | Requires a value in each input field. |
| `eval.minlength` | `integer` | Minimum number of characters. |
| `eval.maxlength` | `integer` | Maximum number of characters. Also sets the HTML `maxlength` attribute. |
| `eval.rgxp` | `string` | [Validation format]({{% relref "reference/dca/fields#regular-expressions" %}}). |
| `eval.customRgxp` | `string` | Custom regular expression used with `'rgxp' => 'custom'`. |
| `eval.errorMsg` | `string` | Custom error message used with `'rgxp' => 'custom'`. |
| `eval.minval` | `integer` | Minimum numeric value. Use together with a numeric `rgxp`. |
| `eval.maxval` | `integer` | Maximum numeric value. Use together with a numeric `rgxp`. |
| `eval.multiple` | `bool` | Renders multiple text fields. Requires `eval.size`. |
| `eval.size` | `integer` | Number of text fields when `eval.multiple` is enabled. |
| `eval.placeholder` | `string\|array` | Placeholder text, or one placeholder per input in multiple mode. |
| `eval.hideInput` | `bool` | Masks the value by rendering an `<input type="password">`. |
| `eval.datepicker` | `bool` | Adds a date and/or time picker, depending on `eval.rgxp`. |
| `eval.colorpicker` | `bool` | Adds a color picker. |
| `eval.isHexColor` | `bool` | Removes non-hexadecimal characters from a color value, including the leading `#`. |
| `eval.dcaPicker` | `bool\|array` | Adds a picker for links to pages, files or other records. |
| `eval.autocomplete` | `string\|bool` | Sets the HTML `autocomplete` attribute, e.g. `email` or `off`. |
| `eval.nospace` | `bool` | Rejects spaces and tabs in the input. |
| `eval.doNotTrim` | `bool` | Preserves leading and trailing whitespace. |
| `eval.spaceToUnderscore` | `bool` | Replaces whitespace with underscores. |
| `eval.trailingSlash` | `bool` | Adds a trailing slash if `true`, removes it if `false`. |
| `eval.decodeEntities` | `bool` | Decodes HTML entities in the submitted value. |
| `eval.allowHtml` | `bool` | Allows the HTML tags configured in the Contao settings. |
| `eval.preserveTags` | `bool` | Preserves all HTML tags. |
| `eval.basicEntities` | `bool` | Converts basic entities to Contao placeholders when editing and back when saving. |
| `eval.readonly` | `bool` | Displays the value without allowing changes. |
| `eval.disabled` | `bool` | Disables the input field. |

The `rgxp` option defines the expected format for validation. For example, use `email` for an email address, `url` for a
URL, `digit` for a number (including negative and decimal values) or `natural` for a non-negative integer.
See the [regular expressions reference]({{% relref "reference/dca/fields#regular-expressions" %}})
for all available formats and custom validation.

With `multiple` enabled, `size` defines a fixed number of inputs. Without `size` the widget does not render any
inputs. Validation options apply to each value individually. A string placeholder is shared by all inputs;
an array such as `['Width', 'Height']` assigns placeholders by index.

For date and time input, combine `datepicker` with `rgxp` set to `date`, `time` or `datim`. The picker then allows
selecting a date, a time or both. Input and display use the date and time formats configured in Contao.

For colors, combine `colorpicker` with `isHexColor` and an appropriate `maxlength`, e.g. `6` for RGB colors. Note that
the color value will be stored without a leading `#`.

The `dcaPicker` option adds a wizard which inserts a reference such as `{{link_url::123}}` into the text field.
Set it to `true` to use the default configuration (thus allowing to pick pages, articles, news or events for example) or
pass an array to [customize the picker]({{% relref "reference/dca/fields#dca-picker-fields" %}}).

The `hideInput` option masks the displayed value, but the value remains visible in the HTML source and is saved
without hashing. However, for passwords, use the [password widget]({{% relref "password" %}}).


## Column Definition

A single text field usually stores a string. Use a `string` column with a length that accommodates the expected
input, e.g. `['type' => 'string', 'length' => 255, 'default' => '']`. Make sure `maxlength` does not exceed the
column length.

For numeric input you can use an appropriate numeric column, e.g. `integer` for natural numbers or `decimal` for
decimal values. Validation via `rgxp` does not choose the database column type for you.

Fields using `rgxp` set to `date`, `time` or `datim` are converted to Unix timestamps when saved in Data Containers
using the `DC_Table` driver and formatted again when editing.

With `multiple` enabled, the values are stored as a serialized array. A `blob` column is recommended so that
all values and the serialization overhead fit into the column.


## Examples

{{< tabs groupid="text-widget-examples" style="code" >}}

{{% tab title="Text" %}}

Provides a mandatory text input field with a maximum length:

```php
// contao/dca/tl_example.php
$GLOBALS['TL_DCA']['tl_example']['fields']['title'] = [
    'label' => ['Title', 'The title of the record'],
    'inputType' => 'text',
    'eval' => [
        'mandatory' => true,
        'maxlength' => 255,
        'tl_class' => 'w50',
    ],
    'sql' => ['type' => 'string', 'length' => 255, 'default' => ''],
];
```

{{% /tab %}}

{{% tab title="Email address" %}}

Validates an email address and provides a hint for browser auto completion:

```php
// contao/dca/tl_example.php
$GLOBALS['TL_DCA']['tl_example']['fields']['email'] = [
    'label' => ['Email address', 'Enter a valid email address'],
    'inputType' => 'text',
    'eval' => [
        'mandatory' => true,
        'rgxp' => 'email',
        'maxlength' => 255,
        'decodeEntities' => true,
        'autocomplete' => 'email',
        'tl_class' => 'w50',
    ],
    'sql' => ['type' => 'string', 'length' => 255, 'default' => ''],
];
```

{{% /tab %}}

{{% tab title="Number" %}}

Accepts a whole number between `1` and `1000`:

```php
// contao/dca/tl_example.php
$GLOBALS['TL_DCA']['tl_example']['fields']['quantity'] = [
    'label' => ['Quantity', 'Enter a quantity between 1 and 1000.'],
    'inputType' => 'text',
    'eval' => [
        'mandatory' => true,
        'rgxp' => 'natural',
        'minval' => 1,
        'maxval' => 1000,
        'tl_class' => 'w50',
    ],
    'sql' => ['type' => 'integer', 'unsigned' => true, 'default' => 1],
];
```

{{% /tab %}}

{{% tab title="Date and time" %}}

Provides an optional date and time input with a picker:

```php
// contao/dca/tl_example.php
$GLOBALS['TL_DCA']['tl_example']['fields']['start'] = [
    'label' => ['Start', 'Select a date and time.'],
    'inputType' => 'text',
    'eval' => [
        'rgxp' => 'datim',
        'datepicker' => true,
        'tl_class' => 'w50 wizard',
    ],
    'sql' => ['type' => 'string', 'length' => 10, 'default' => ''],
];
```

{{% /tab %}}

{{% tab title="Color" %}}

Provides a color picker for a hexadecimal RGB value such as `ff0000`:

```php
// contao/dca/tl_example.php
$GLOBALS['TL_DCA']['tl_example']['fields']['color'] = [
    'label' => ['Color', 'Select a color.'],
    'inputType' => 'text',
    'eval' => [
        'maxlength' => 6,
        'colorpicker' => true,
        'isHexColor' => true,
        'tl_class' => 'w50 wizard',
    ],
    'sql' => ['type' => 'string', 'length' => 6, 'default' => ''],
];
```

{{% /tab %}}

{{% tab title="URL with picker" %}}

Allows a URL to be entered manually or selected through the DCA picker:

```php
// contao/dca/tl_example.php
$GLOBALS['TL_DCA']['tl_example']['fields']['url'] = [
    'label' => ['Link target', 'Enter a URL or select a link target.'],
    'inputType' => 'text',
    'eval' => [
        'rgxp' => 'url',
        'maxlength' => 2048,
        'decodeEntities' => true,
        'dcaPicker' => true,
        'tl_class' => 'w50 wizard',
    ],
    'sql' => ['type' => 'text', 'notnull' => false],
];
```

{{% /tab %}}

{{% tab title="Multiple fields" %}}

To provide two text inputs for a CSS ID and CSS classes within one widget:

```php
// contao/dca/tl_example.php
use Doctrine\DBAL\Platforms\MySQLPlatform;

$GLOBALS['TL_DCA']['tl_example']['fields']['cssID'] = [
    'label' => ['CSS ID/class', 'Enter a CSS ID and CSS classes.'],
    'inputType' => 'text',
    'eval' => [
        'multiple' => true,
        'size' => 2,
        'maxlength' => 255,
        'placeholder' => ['CSS ID', 'CSS classes'],
        'tl_class' => 'w50',
    ],
    'sql' => [
        'type' => 'blob',
        'length' => MySQLPlatform::LENGTH_LIMIT_BLOB,
        'notnull' => false,
    ],
];
```

The stored array contains the CSS ID at index `0` and the CSS classes at index `1`.

{{% /tab %}}

{{< /tabs >}}


## Usage in Contao

The text widget is used throughout the back end, e.g. for page titles, member names and email addresses.
The publishing start and stop fields use the date and time picker. The player color field uses the color picker,
while link targets use the DCA picker. The CSS ID/class setting of content elements uses two text inputs
within a single widget.
