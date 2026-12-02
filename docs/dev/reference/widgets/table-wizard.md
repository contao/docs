---
title: Table Wizard
description: Renders an editable table with controls to copy, delete and reorder rows and columns.
---


This widget renders a table with a textarea in each cell. There are operations for each column and row to copy, move
or delete it. Copying a row or column also copies its cell values.

Without an initial value, the wizard starts with one empty cell:

![An empty table wizard]({{% asset "images/dev/reference/widgets/table-wizard-empty.png" %}}?classes=shadow)

You can also provide initial table data, for example a price list:

![A table wizard with data]({{% asset "images/dev/reference/widgets/table-wizard.png" %}}?classes=shadow)


## Options

This table only shows the options relevant to the core functionality of this widget. See the DCA reference for a
[full field reference]({{% relref "reference/dca/fields" %}}).

| Key | Value | Description |
| --- | ----- | ----------- |
| `inputType` | `tableWizard` | |
| `default` | `array` | Initial table data as an array of rows, each containing an array of cell values. |
| `eval.multiple` | `bool` | Marks the field as containing multiple values in the DCA. |
| `eval.rows` | `integer` (default `12`) | The `rows` attribute of each cell's textarea. |
| `eval.cols` | `integer` (default `80`) | The `cols` attribute of each cell's textarea. |
| `eval.style` | `string` | Inline CSS applied to each textarea, e.g. `width:142px;height:66px`. |
| `eval.allowHtml` | `bool` | Allows the HTML tags configured in the Contao settings within the cells. |
| `eval.mandatory` | `bool` | Requires a value in every cell. |
| `eval.minlength` | `integer` | Minimum number of characters per cell. |
| `eval.maxlength` | `integer` | Maximum number of characters per cell. |
| `eval.rgxp` | `string` | [Cell validation]({{% relref "reference/dca/fields#regular-expressions" %}}). |

Use `default` to define the initial rows and columns when a new record is created. Each row should contain the
same number of cells. The `rows` and `cols` options define the textarea dimensions within each cell; the displayed
size can be overridden by the back end theme's CSS or by `eval.style`.

Editors can add rows and columns by copying existing ones. The controls keep at least one row and one column.
Validation options such as `mandatory`, `maxlength` and `rgxp` apply to every cell individually.


## Column Definition

The values are stored as a PHP serialized two-dimensional array. The outer array contains the rows, and each
row contains its cell values in column order. For example:

```php
[
    ['Product', 'Price', 'Availability'],
    ['Coffee', '3.50', 'In stock'],
    ['Tea', '2.50', 'In stock'],
];
```

Since editors can add rows and columns, a `blob` column is recommended. Choose a column size that accommodates
the cell contents and the serialization overhead.


## Examples

{{< tabs groupid="table-wizard-examples" style="code" >}}

{{% tab title="Empty table" %}}

Provides an editable table which starts with one empty cell and allows HTML in its cells:

```php
// contao/dca/tl_example.php
use Doctrine\DBAL\Platforms\MySQLPlatform;

$GLOBALS['TL_DCA']['tl_example']['fields']['tableData'] = [
    'label' => ['Table entries', 'Enter the contents of the table'],
    'inputType' => 'tableWizard',
    'eval' => [
        'multiple' => true,
        'allowHtml' => true,
        'style' => 'width:142px;height:66px',
        'tl_class' => 'clr',
    ],
    'sql' => [
        'type' => 'blob',
        'length' => MySQLPlatform::LENGTH_LIMIT_BLOB,
        'notnull' => false,
    ],
];
```

{{% /tab %}}

{{% tab title="Initial table data" %}}

Provides a table with three initial rows and three columns, and limits each cell to 255 characters:

```php
// contao/dca/tl_example.php
use Doctrine\DBAL\Platforms\MySQLPlatform;

$GLOBALS['TL_DCA']['tl_example']['fields']['priceList'] = [
    'label' => ['Price list', 'Enter products, prices and availability'],
    'inputType' => 'tableWizard',
    'default' => [
        ['Product', 'Price', 'Availability'],
        ['Coffee', '3.50', 'In stock'],
        ['Tea', '2.50', 'In stock'],
    ],
    'eval' => [
        'multiple' => true,
        'maxlength' => 255,
        'style' => 'width:142px;height:66px',
        'tl_class' => 'clr',
    ],
    'sql' => [
        'type' => 'blob',
        'length' => MySQLPlatform::LENGTH_LIMIT_BLOB,
        'notnull' => false,
    ],
];
```

{{% /tab %}}

{{< /tabs >}}


## Usage in Contao

The table wizard is used for the `tableitems` field of the _Table_ content element. This field also adds controls
to import a CSV file and resize the textareas through an
[`xlabel` callback]({{% relref "reference/dca/callbacks#fields-field-xlabel" %}}).
