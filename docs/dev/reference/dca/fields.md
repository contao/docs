---
title: "Fields"
description: "Definition of table columns."
weight: 3
---


The `fields` key of the DCA defines the columns of a table. Depending on these 
settings, the Contao core engine decides which type of form field to load, whether 
a user is allowed to access a certain field and whether a field can be used as sort 
or filter criteria.


## Example

```php
// contao/dca/tl_example.php
$GLOBALS['TL_DCA']['tl_example']['fields']['myfield'] = [
    'label' => &$GLOBALS['TL_LANG']['tl_example']['myfield'],
    'exclude' => true,
    'inputType' => 'text',
    'eval' => ['tl_class'=>'w50', 'maxlength'=>255],
    'sql' => "varchar(255) NOT NULL default ''",
];
```


## Reference

| Key                                                            | Value                                           | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|:---------------------------------------------------------------|:------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| label                                                          | `&$GLOBALS['TL_LANG']` (`array`)                | Field label. Typically a reference to the global language array. Needs to be an array containing two elements: the field's label and its description.<sup>1</sup>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| default                                                        | Default value (`mixed`)                         | Default value that is set when a new record is created.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| exclude                                                        | true/false (`bool`)                             | If true, the field will be excluded for non-admins. It can be enabled in the user group module (allowed excluded fields). {{< version-tag "5.3" >}} Default `true`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| toggle                                                         | true/false (`bool`)                             | If true, the field can be used to trigger the `toggle` action.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| reverseToggle                                                  | true/false (`bool`)                             | If true, the `toggle` action is reversed.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| search                                                         | true/false (`bool`)                             | If true, the field will be included in the search menu (see [_Sorting_ » `panelLayout`]({{% relref "reference/dca/list" %}}#:~:text=panelLayout)) as well as the backend search.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| backendSearch                                                  | true/false (`bool`)                             | {{< version-tag "5.7" >}} If set, overrides `search` for the backend search only.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| sorting                                                        | true/false (`bool`)                             | If true, the field will be included in the sorting menu (see [_Sorting_ » `panelLayout`]({{% relref "reference/dca/list" %}}#:~:text=panelLayout)).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| filter                                                         | true/false (`bool`)                             | If true, the field will be included in the filter menu (see [_Sorting_ » `panelLayout`]({{% relref "reference/dca/list" %}}#:~:text=panelLayout)).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| flag                                                           | Sorting mode (`integer`)                        | **1** Sort by initial letter ascending <br>**2** Sort by initial letter descending <br>**3** Sort by initial X letters ascending (see length) <br>**4** Sort by initial X letters descending (see length) <br>**5** Sort by day ascending <br>**6** Sort by day descending <br>**7** Sort by month ascending <br>**8** Sort by month descending <br>**9** Sort by year ascending <br>**10** Sort by year descending <br>**11** Sort ascending <br>**12** Sort descending<br><br><i>Note:</i> flags 5 through 10 will also enable formatting of timestamps in the back end when used as a label somewhere.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| length                                                         | Sorting length (`integer`)                      | Allows to specify the number of characters that are used to build sorting groups (flag **3** and **4**).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| inputType                                                      | Field type (`string`)                           | [`checkbox`][CheckboxWidget] Checkbox <br>[`checkboxWizard`][CheckboxWizardWidget] Checkbox Wizard <br>[`chmod`][ChmodWidget] CHMOD table <br>[`fileTree`][FileTreeWidget] File tree <br>`imageSize` Two text fields with drop-down menu (creates an [Image Size Array]({{% relref "/framework/image-processing/image-sizes#size-array" %}})) <br>`inputUnit` Text field with small unit drop-down menu <br>`keyValueWizard` Key » Value wizard <br>[`listWizard`][ListWizardWidget] List wizard <br>[`metaWizard`][MetaWizardWidget] Used for setting meta information in the file manager <br>`moduleWizard` Module wizard <br>`optionWizard` Option wizard <br>`pageTree` Page tree <br>`password` Password field <br>[`picker`][PickerWidget] General purpose picker <br>`radio` Radio button <br>`radioTable` Table with images and radio buttons <br>`sectionWizard` Used for defining sections in the page layout <br>[`select`][SelectWidget] Drop-down menu <br>`serpPreview` Search Engine Result Preview (SERP) widget <br>`tableWizard` Table wizard <br>`text` Text field <br>`textStore` Text field that will not display its current value <br>[`textarea`][TextareaWidget] Textarea <br>`timePeriod` Text field with drop-down menu <br>`trbl` Four text fields with a small unit drop-down menu |
| options                                                        | Options (`array`)                               | Options of a drop-down menu or radio button menu.<br />Specify as `['opt1', 'opt2', 'opt3']` or `['value1' => 'label1', 'value2' => 'label2']`.<br />Special case **ambiguous numerical value/index**: `[0 => 'label1', 1 => 'label2']` or `['0' => 'label1', '1' => 'label2']`: If option values are integers and starting with 0, the label will also be used as value. Use the eval option `isAssociative` to prevent this.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| [options_callback]({{% relref "callbacks/#fields-field-options" %}}) | Callback function (`array`)               | Callback function that returns an array of options. Please specify as `['Class', 'Method']`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| enum                                                           | `BackendEnum`                                   | {{< version-tag "5.3" >}} Prefill `options` and `reference` with the cases of an enum. See more information [below](#enumerations).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| foreignKey                                                     | table.field (`string`)                          | Get options from a database table. Returns ID as key and the field you specify as value. The field can be a complete SQL expression, e.g.: `tl_member.CONCAT(firstname,' ',lastname)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| reference                                                      | `&$GLOBALS['TL_LANG']` (`array`)                | Array that holds the options labels. Typically a reference to the global language array.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| explanation                                                    | Array key (`string`)                            | Array key that holds the explanation. This is a reference to the `XPL` category of the `explain` translation domain. See more information [below](#explanation).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| [input_field_callback]({{% relref "callbacks/#fields-field-input-field" %}}) | Callback function (`array`)       | Executes a custom function instead of using the default input field routine and passes the the DataContainer object and the label as arguments.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| eval                                                           | Field configuration (`array`)                   | Various configuration options. See next paragraph.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| [wizard]({{% relref "callbacks/#fields-field-wizard" %}})      | Callback functions (`array`)                    | Call a custom function and add its return value to the input field. Please specify each callback as `['Class', 'Method']`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| sql                                                            | Database field definition (`string` or `array`) | Describes data type and its database configuration. (see paragraph [SQL Column Definition](#sql-column-definition)). {{< version-tag "5.7" >}} If omitted, the field will automatically be treated as a virtual field (see [Virtual Fields](#virtual-fields)).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| relation                                                       | Configuration of relations (`array`)            | Describes relation to parent table (see paragraph [Relations](#relations)).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| targetColumn                                                   | Storage column (`string`)                       | {{< version-tag "5.7" >}} Defines the JSON storage column for a virtual field (see paragraph [Virtual Fields](#virtual-fields)). Default `jsonData`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| [load_callback]({{% relref "callbacks/#fields-field-load" %}}) | Callback functions (`array`)                    | These functions will be called when the field is loaded. Please specify each callback function as `['Class', 'Method']`. Passes the field's value and the data container as arguments. Expects the field value as return value.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| [save_callback]({{% relref "callbacks/#fields-field-save" %}}) | Callback functions (`array`)                    | These functions will be called when the field is saved. Please specify each callback function as `['Class', 'Method']`. Passes the field's value and the data container as arguments. Expects the field value as return value. Throw an exception to display an error message.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| [xlabel]({{% relref "callbacks/#fields-field-xlabel" %}})      | Callback functions (`array`)                    | These functions will be called when the widget is rendered and allows you to add additional html after the field label. Please specify each callback function as `['Class', 'Method']`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| [attributes_callback]({{% relref "callbacks#fields-field-attributes" %}}) | Callback functions (`array`)         | Allows you do dynamically adjust the attributes of a field in a DCA before a widget is generated. Please specify as `['Class', 'Method']` or use service tagging.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                

{{% notice tip %}}
<sup>1</sup> Defining a label for a DCA field is optional. If
no label is defined, Contao will automatically look for a translation in `tl_example.field_name`,
e.g. `$GLOBALS['TL_LANG']['tl_example']['field_name']`.
{{% /notice %}}


### Explanation

Explanations are used together with the `helpwizard` `eval` setting. The latter
will show the help wizard icon and the help wizard itself will show the explanation.
`explanation` is a configuration value holding a simple string. It is a reference
to the `$GLOBALS['TL_LANG']['XPL']` translation array, i.e. a reference into the
`XPL` category of the `explain` [translation domain][TranslationDomain].

The explanation itself can be defined in two ways: either as a single string:

```php
// contao/languages/en/explain.php
$GLOBALS['TL_LANG']['XPL']['example'] = 'Content for the help wizard.';
```

or as a multi dimensonal array representing an explanation table:

```php
// contao/languages/en/explain.php
$GLOBALS['TL_LANG']['XPL']['example'] = [
    ['First row header', 'First row content.'],
    ['Second row header', 'Second row content.'],
    ['headspan', 'Use `headspan` to spread this text over the header and the content and style it as a headline.'],
    ['colspan', 'Use `colspan` to spread this text over the header and the content.'],
];
```

{{% expand "Show full example" %}}
```php
// contao/dca/tl_content.php
use Contao\CoreBundle\DataContainer\PaletteManipulator;

$GLOBALS['TL_DCA']['tl_content']['fields']['example'] = [
    'inputType' => 'text',
    'explanation' => 'example',
    'eval' => ['tl_class' => 'w50', 'helpwizard' => true],
    'sql' => ['type' => 'string', 'default' => ''],
];

PaletteManipulator::create()
    ->addField('example', 'text')
    ->applyToPalette('text', 'tl_content')
;
```

```php
// contao/languages/en/tl_content.php
$GLOBALS['TL_LANG']['example'] = [
    'Example field',
    'Field for demonstrating the explanation configuration.'
];
```

```php
// contao/languages/en/explain.php
$GLOBALS['TL_LANG']['XPL']['example'] = 'Explanatory text for the <strong>example</strong> field.';
```
{{% /expand %}}


### Evaluation

The evaluation array (`eval`) configures a particular field in detail. You can e.g.
create mandatory fields, add a date picker or define the rows and columns of a
textarea. You can also modify the field appearance or enable data encryption.
Each field can be validated against a regular expression.

| Key                     | Value                                     | Description                                                                                                                                                                                                                                                                                        |
|:------------------------|:------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| allowHtml               | true/false (`bool`)                       | If true, the current field will accept HTML input (see "Allowed HTML tags" in the back end System => Settings).                                                                                                                                                                                    |
| alwaysSave              | true/false (`bool`)                       | If true, the field will always be saved, even if its value has not changed. This can be useful in conjunction with a [load callback]({{% relref "callbacks#fields-field-load" %}}).                                                                                                                |
| autogrow                | true/false (`bool`)                       | {{< version-tag "5.7" >}} If false, disables the autogrow for the Textarea widget. Default `true`.                                                                                                                                                                                                 |
| basicEntities           | true/false (`bool`)                       | If true, converts basic entities like `&shy;`, `&amp;` etc. back to their Contao representation `[&]`, `[-]` etc. when editing and vice versa when saving.                                                                                                                                         |
| binary                  | true/false (`bool`)                       | {{< version-tag "5.7" >}} If true, stores UUIDs in binary format. If false, stores UUIDs as strings.                                                                                                                                                                                               |
| blankOptionLabel        | Label (`string`)                          | Label for the blank option (defaults to `-`).                                                                                                                                                                                                                                                      |
| chosen                  | true/false (`bool`)                       | Native selects enhanced with [Chosen](http://harvesthq.github.io/chosen/).                                                                                                                                                                                                                         |
| collapseUncheckedGroups | true/false (`bool`)                       | If true, all option groups without at least one checked option will be collapsed. The first group of options will not be collapsed if there are no options selected at all. Applies to checkbox widgets with a nested array of options only.                                                       |
| colorpicker             | true/false (`bool`)                       | If true, the current field will have a color picker.                                                                                                                                                                                                                                               |
| cols                    | Columns (`integer`)                       | Number of columns (used for `textarea`, `radioTable` and `tableWizard` fields).                                                                                                                                                                                                                    |
| csv                     | Delimiter (`string`)                      | The choice of this field will not be stored as serialized string but rather as given delimiter-separated list. Example: `'eval' => ['csv'=>',']`                                                                                                                                                   |
| customRgxp              | Regular expression (`string`)             | Custom regular expression to be used when using `'rgxp' => 'custom'`                                                                                                                                                                                                                               |
| errorMsg                | Custom Message (`string`)                 | Custom error message to be used when using `'rgxp' => 'custom'`                                                                                                                                                                                                                                    |
| customTpl               | Filename (`string`)                       | Use own template for this input field `'customTpl' => 'template-file-name'`                                                                                                                                                                                                                        |
| datepicker              | true/false (`bool`)                       | If true, the current field will have a [MooTools-DatePicker](https://github.com/arian/mootools-datepicker).                                                                                                                                                                                        |
| dcaPicker               | true/false/Configuration (`bool`/`array`) | If true, the general purpose picker will be shown. Allows to pick different records from the system and return them as an insert tag. Can be [customized]({{% relref "/reference/dca/fields#dca-picker-fields" %}}) by passing an array.                                                           |
| decodeEntities          | true/false (`bool`)                       | If true, HTML entities will be decoded. Note that HTML entities are always decoded if allowHtml is true.                                                                                                                                                                                           |
| disabled                | true/false (`bool`)                       | Disables the field (not supported by all field types).                                                                                                                                                                                                                                             |
| doNotCopy               | true/false (`bool`)                       | If true, the current field will not be duplicated if the record is duplicated.                                                                                                                                                                                                                     |
| doNotSaveEmpty          | true/false (`bool`)                       | If true, the field will not be saved if it is empty.                                                                                                                                                                                                                                               |
| doNotShow               | true/false (`bool`)                       | If true, the current field will not be shown in "edit all" or "show details" mode.                                                                                                                                                                                                                 |
| doNotTrim               | true/false (`bool`)                       | If true, the whitespace of the input of this field will not be trimmed before saving.                                                                                                                                                                                                              |
| encrypt                 | true/false (`bool`)                       | If true, the field value will be stored encrypted.                                                                                                                                                                                                                                                 |
| extensions              | File extensions (`string`)                | Limits the file tree to certain file types (comma separated list). Applies to file trees only.                                                                                                                                                                                                     |
| fallback                | true/false (`bool`)                       | If true, the field can only be assigned once per table.                                                                                                                                                                                                                                            |
| feEditable              | true/false (`bool`)                       | If true, the current field can be used in the front end for the registration and personal data modules. Applies to table `tl_member` only.                                                                                                                                                         |
| feGroup                 | Group name (`string`)                     | Defines in which section of the registration and personal data form the field should appear:<br>**personal** personal data <br>**address** address details <br>**contact** contact details <br>**login** login details <br>You can also define your own groups. Applies to table `tl_member` only. |
| fieldType               | Input field type (`string`)               | **checkbox** allow multiple selections <br>**radio** allow a single selection only Applies to file and page trees only.                                                                                                                                                                            |
| files                   | true/false (`bool`)                       | If true, files and folders will be shown. If false, only folders will be shown. Applies to file trees only.                                                                                                                                                                                        |
| filesOnly               | true/false (`bool`)                       | Removes the radio buttons or checkboxes next to folders. Applies to file trees only.                                                                                                                                                                                                               |
| findInSet               | true/false (`bool`)                       | Sort by the actual option values instead of their labels.                                                                                                                                                                                                                                          |
| helpwizard              | true/false (`bool`)                       | If true, the [helpwizard](#explanation) <img src="../images/help-wizard.svg" style="margin:0;display:inline"> icon will appear next to the field label.                                                                                                                                            |
| hideInput               | true/false (`bool`)                       | If true, the field value will be hidden (it is still visible in the page source though!).                                                                                                                                                                                                          |
| includeBlankOption      | true/false (`bool`)                       | If true, a blank option will be added to the options array. Applies to drop-down menus only.                                                                                                                                                                                                       |
| isAssociative           | true/false (`boolean`)                    | Indicates that an array of options is indeed an associative array. Example of an ambiguous array of options: `['0' => 'Zero', '1' => 'One']`.                                                                                                                                                      |
| isBoolean               | true/false (`bool`)                       | Indicates that a particular field is boolean.                                                                                                                                                                                                                                                      |
| isGallery               | true/false (`bool`)                       | Displays selected files of a `fileTree` widget as an image gallery.                                                                                                                                                                                                                                |
| isHexColor              | true/false (`bool`)                       | Defines the input as being a color definition in Hex notation. Invalid characters will automatically be removed.                                                                                                                                                                                   |
| isSortable              | true/false (`bool`)                       | Enable sorting for the selected items. Applies to file trees and pickers.                                                                                                                                                                                                                          |
| mandatory               | true/false (`bool`)                       | If true, the field cannot be empty.                                                                                                                                                                                                                                                                |
| maxlength               | Maximum length (`integer`)                | Maximum number of characters that is allowed in the current field.                                                                                                                                                                                                                                 |
| maxval                  | Maximum value (`integer`)                 | Maximum number value to be checked (upper bound).                                                                                                                                                                                                                                                  |
| metaFields              | `metaWizard` fields (`array`)             | Defines the available fields for the `metaWizard` input type.                                                                                                                                                                                                                                      |
| minlength               | Minimum length (`integer`)                | Minimum number of characters that have to be entered.                                                                                                                                                                                                                                              |
| minval                  | Minimum value (`integer`)                 | Minimum number value to be checked (lower bound).                                                                                                                                                                                                                                                  |
| multiple                | true/false (`bool`)                       | Make the input field multiple. Applies to text fields, select menus, radio buttons and checkboxes. Required for the checkbox wizard.                                                                                                                                                               |
| nospace                 | true/false (`bool`)                       | If true, whitespace characters will not be allowed.                                                                                                                                                                                                                                                |
| orderField              | Order column (`string`)                   | Database column where the order of the selected items gets stored. This is only required if `isGallery` or `isDownloads` is set. Applies to file trees only.                                                                                                                                       |
| path                    | Path (`string`)                           | Custom root directory for file trees. Applies to file trees only.                                                                                                                                                                                                                                  |
| placeholder             | Placeholder (`string`)                    | Displays a placeholder for the respective field.                                                                                                                                                                                                                                                   |
| preserveTags            | true/false (`bool`)                       | If true, no HTML tags will be removed at all.                                                                                                                                                                                                                                                      |
| readonly                | true/false (`bool`)                       | Makes the field read only (not supported by all field types).                                                                                                                                                                                                                                      |
| rgxp                    | Regular expression (`string`)             | Limits the user input to certain rules (see paragraph [Regular Expressions](#regular-expressions)).                                                                                                                                                                                                |
| rows                    | Rows (`integer`)                          | Number of rows (used for `textarea` and `tableWizard` fields).                                                                                                                                                                                                                                     |
| rte                     | Rich text editor file (`string`)          | `ace` or `tinyMCE` for example. For `ace` you can also define the type, e.g. `ace\|js` or `ace\|php`. _Note:_ `allowHtml` and `decodeEntities` is automatically enabled if `rte` equals to `ace\|html` or if it starts with `tiny`.                                                                |
| size                    | Size (`integer`)                          | Size of a multiple select menu or number of input fields.                                                                                                                                                                                                                                          |
| showFilePreview         | true/false (`bool`)                       | If true, regular files within the `fileTree` widget will also be shown as images.                                                                                                                                                                                                                  |
| spaceToUnderscore       | true/false (`bool`)                       | If true, any whitespace character will be replaced by an underscore.                                                                                                                                                                                                                               |
| storeFile               | true/false (`bool`)                       | If true, uploaded files will be stored in the folder configured via `uploadFolder` (see note below).                                                                                                                                                                                               |
| style                   | Style attributes (`string`)               | Style attributes (e.g. `border:2px`).                                                                                                                                                                                                                                                              |
| submitOnChange          | true/false (`bool`)                       | If true, the form will be submitted when the field value changes.                                                                                                                                                                                                                                  |
| titleFields             | Field names (`array`)                     | An ordered list of fields from which the [SERP preview widget]({{% relref "/reference/widgets/serp-preview" %}}) takes its title. The first non-empty value is used.                                                                                                                               |
| tl_class                | CSS class(es) (`string`)                  | Add the given CSS class(es) to the generated HTML. See section [Arranging Fields]({{% relref "/reference/dca/palettes#arranging-fields" %}}) for supported values.                                                                                                                                 |
| trailingSlash           | true/false (`bool`)                       | If true, a trailing slash will be added to the field value. If false, an existing trailing slash will be removed from the field value.                                                                                                                                                             |
| unique                  | true/false (`bool`)                       | If true, the field value cannot be saved if it exists already.                                                                                                                                                                                                                                     |
| uploadFolder            | Path (`string`)                           | The target path for file uploads of the `upload` widget.                                                                                                                                                                                                                                           |
| useRawRequestData       | true/false (`bool`)                       | If true, the raw request data from the Symfony request is used. **Warning:** input filtering is bypassed! Make sure the data is never output anywhere in the back end unescaped which it would if you added the field to a regular back end list view for example.                                 |
| versionize              | true/false (`bool`)                       | If false, skip this field in the versioning. Default `true`.                                                                                                                                                                                                                                       |

{{% notice "note" %}}
The `storeFile` setting only works for DCA fields rendered by `Contao\FormUpload`, such as `tl_member` fields where
Contao automatically uses this class for `fileTree` fields in the front end for the registration form.
{{% /notice %}}


#### Regular Expressions

Regular expressions (`rgxp`) requires the input of a field to match a pre-defined format.
A lot of useful formats are shipped with Contao, but additional formats
can be [registered using a hook][3].


| Key         | Description                                                                                                                                                                                        |
|:------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| digit       | allows numeric characters only, including full stop [.], minus [-] and decimal commas [,] (the latter will be converted automatically)                                                             |
| natural     | allows non-negative natural numbers (including 0)                                                                                                                                                  |
| alpha       | allows alphabetic characters only (including full stop [.] minus [-] and space [ ])                                                                                                                |
| alnum       | allows alphanumeric characters only (including full stop [.] minus [-], underscore [\_] and space [ ])                                                                                             |
| extnd       | disallows `#<>()\\=`                                                                                                                                                                               |
| date        | expects a valid date                                                                                                                                                                               |
| time        | expects a valid time                                                                                                                                                                               |
| datim       | expects a valid date and time                                                                                                                                                                      |
| friendly    | expects a valid "friendly name format" email address (`Lorem Ipsum <foobar@example.com>` or `Lorem Ipsum [foobar@example.com]`)                                                                    |
| email       | expects a valid email address                                                                                                                                                                      |
| emails      | expects a valid list of valid email addresses                                                                                                                                                      |
| url         | expects a valid URL                                                                                                                                                                                |
| alias       | expects a valid alias                                                                                                                                                                              |
| folderalias | expects a valid folder URL alias                                                                                                                                                                   |
| phone       | expects a valid phone number (numeric characters, space [ ], plus [+], minus [-], parentheses [()] and slash [/])                                                                                  |
| prcnt       | allows numbers between 0 and 100                                                                                                                                                                   |
| locale      | expects a valid locale (e.g. "de_CH")                                                                                                                                                              |
| language    | expects a valid language code (e.g. "de-CH")                                                                                                                                                       |
| fieldname   | expects a valid field name (added in version 3.5.16 / 4.2.3)                                                                                                                                       |
| httpurl     | expects a valid absolute URL (beginning with `http://` or `https://`)                                                                                                                              |
| custom      | enables you to define a custom regular expression under the `customRgxp` evaluation key e.g. `'eval' => ['rgxp' => 'custom', 'customRgxp' => '/^[1-9]\d*$/', 'errorMsg'=> 'Custom error message']` |


#### Meta Wizard Fields

When using the `metaWizard` input type, as it is used in `tl_files` within the Contao
core for example, the available fields can be defined through the `metaFields` key
in the `eval` definition of the field. This definition is an associative array,
where the key is the key of the meta field and its value will be used for additional
attributes of the text input field.

{{% notice info %}}
The meta wizard only supports text input fields, and `textarea` fields since Contao
**4.9.10**.
{{% /notice %}}

For example, this is the definition of the `tl_files.meta` field from the Contao
core:

```php
$GLOBALS['TL_DCA']['tl_files']['fields']['meta']['eval']['metaFields'] = [
    'title' => 'maxlength="255"',
    'alt' => 'maxlength="255"',
    'link' => 'maxlength="255"',
    'caption' => 'maxlength="255"',
];
```

Each meta field is always a simple text input, which can be expanded with additional
HTML attributes. In this case, all the meta fields get the attribute `maxlength="255"`.

If you want to add an additional meta field to the file manager of Contao, you could
do it like this:

```php
// contao/dca/tl_files.php
$GLOBALS['TL_DCA']['tl_files']['fields']['meta']['eval']['metaFields']['example'] = 
    'maxlength="255"'
;
```

This will insert the new meta field, however it will have no label in the back end,
as its translation is still missing. The translation key for these meta fields consists
of the name of the field, grouped and prefixed by `MSC.aw_`. So for this new field
the translation definition could look like this:

```php
// contao/languages/en/default.php
$GLOBALS['TL_LANG']['MSC']['aw_example'] = 'My example';
```

#### DCA Picker Fields

A DCA picker can be added to fields with the `dcaPicker` key in the `eval` array.
By default, the selected record is inserted as an insert tag provided by the picker
provider, such as the page, news, FAQ or event picker. You can override this insert
tag template if you need a different insert tag or additional insert tag flags.
To do so, set an array instead of a boolean as value to `dcaPicker`.

The configured insert tag must contain a `%s` placeholder, which will be replaced
with the picked value.

```php
// contao/dca/tl_example.php
$GLOBALS['TL_DCA']['tl_example']['fields']['myfield']['eval']['dcaPicker'] = [
    'insertTag' => '{{link_url::%s|absolute}}',
];
```

This applies the same insert tag template to all DCA picker providers enabled for
the field. To configure individual picker providers separately, use the provider
name as the key:

```php
// contao/dca/tl_example.php
$GLOBALS['TL_DCA']['tl_example']['fields']['myfield']['eval']['dcaPicker'] = [
    'pagePicker' => [
        'insertTag' => '{{link_url::%s|absolute}}',
    ],
    'newsPicker' => [
        'insertTag' => '{{news_url::%s}}',
    ],
];
```

Provider specific options take precedence over the general options. Picker providers
can access these values via `PickerConfig::getExtraForProvider()`, which falls
back to the general configuration if no provider specific value exists.


### Relations

Relations describe, how database fields are related to other tables.
Define the referenced table in the `foreignKey` key. Relations provide
model classes to load referenced data sets efficiently and developer friendly.
(see `\Contao\Model::getRelated()`).

| Key   | Value                           | Description                                                                                                                                                                                                                                                 |
|-------|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| type  | Type of relation (`string`)     | **hasOne** Value references a child data set <br>**hasMany** Value references some child data sets (serialized) <br>**belongsTo** Value references a parent data set (e.g. `pid`) <br>**belongsToMany** Value references some parent data sets (serialized) |
| load  | Load behaviour (`string`)       | **lazy** Loading referenced records only when necessary (default, saves RAM) <br>**eager** Loading referenced records automatically (saves database calls)                                                                                                  |
| table | Relation table (`string`)       | A database table for this relation. Optional, by default Contao tries to extract it from the `foreignKey` attribute.                                                                                                                                        |
| field | Relation table field (`string`) | Override the default relation field (`id`). Useful for relation with `tl_files.uuid` for example.                                                                                                                                                           |

### Enumerations

{{< version "5.3" >}}

By using [Enumerations](https://www.php.net/manual/language.types.enumerations.php), the options of a field can be
generated automatically.

If you store a `BackedEnum` as `enum` in the DCA, Contao will generate a matching `option` item for all `Enum::cases()`.


#### Automatic translations

By implementing the interface `Contao\CoreBundle\Translation\TranslatableLabelInterface`, Contao will also generate
a translation for each option and provide them as `reference`.

{{% expand "Show example" %}}
```php
// String backed enumeration that implements TranslatableLabelInterface
namespace App/Data;

use Contao\CoreBundle\Translation\TranslatableLabelInterface;
use Symfony\Component\Translation\TranslatableMessage;

enum Salutation: string implements TranslatableLabelInterface
{
    case ms = 'ms';
    case mr = 'mr';
    case mx = 'mx';

    public function label(): TranslatableMessage
    {
        return new TranslatableMessage(
            'salutation.label.' . $this->value,
            [],
            'messages',
        );
    }
```

```yaml
# translations/messages.de.yaml
salutation:
    label:
        ms: Frau
        mr: Herr
        mx: ''
```

```php
// contao/dca/tl_member.php
$GLOBALS['TL_DCA']['tl_member']['salutation'] => [
  'inputType' => 'select',
  'enum' => App\Data\Salutation::class,
];

// Will result in:
$GLOBALS['TL_DCA']['tl_member']['salutation'] => [
  'inputType' => 'select',
  'options' => ['ms', 'mr', 'mx'],
  'reference' => [
    'ms' => 'Frau',
    'mr' => 'Herr',
    'mx' => '',
  ],
];
```

{{% notice "info" %}}
In fact, the options are generated via the `options_callback`. In the example above
the generated `options` are used for illustration purposes only.
{{% /notice %}}
{{% /expand %}}

{{% notice "tip" %}}
You can also [resolve the enumeration]({{% relref "framework/models/enumerations" %}}) via the associated model.
{{% /notice %}}


### SQL Column Definition

Since Contao 3.0, the database definition is added using the `sql` key as a string 
to each DCA field, e.g. `varchar(255) NOT NULL default ''`. Starting from Contao 
**4.3**, one can use [Doctrine Schema Representation][2] to take full advantage of
the Doctrine Database Abstraction Layer.

**Examples:**

| Doctrine Schema Representation                                                                                 | SQL Equivalent                                      |
|:---------------------------------------------------------------------------------------------------------------|:----------------------------------------------------|
| `['type' => 'string', 'length' => 32, 'default' => '']`                                                        | `VARCHAR(32) NOT NULL DEFAULT ''`                   |
| `['type' => 'string', 'length' => 1, 'fixed' => true, 'default' => '']`                                        | `CHAR(1) NOT NULL DEFAULT ''`                       |
| `['type' => 'integer', 'notnull' => false, 'unsigned' => true]`                                                | `INT UNSIGNED NULL`                                 |
| `['type' => 'binary', 'length' => 16, 'fixed' => true, 'notnull' => false]`                                    | `BINARY(16) NULL`                                   |
| `['type' => 'string', 'length' => 64, 'default' => '', 'customSchemaOptions' => ['collation' => 'ascii_bin']]`<br>{{< version-tag "5.6" >}} `['type' => 'string', 'length' => 64, 'default' => '', 'platformOptions' => ['collation' => 'ascii_bin']]` | `VARCHAR(64) COLLATE ascii_bin NOT NULL default ''` |

## Virtual Fields

{{< version "5.7" >}}

Virtual fields allow you to define DCA fields without adding a new database column. Instead, their values are
automatically serialized into a single JSON column (default `jsonData`) and are accessible through the
[Model][Model].
This solves a long-standing problem where tables (e.g. `tl_content` and `tl_module`) would eventually hit the technical
database row size limit as more and more fields are added when installing extensions. Storing multiple field values
together in one place removes that constraint entirely.

Any field without an SQL definition will automatically be treated as a virtual field. See
[Automapping limitations](#automapping-limitations) for cases where the `targetColumn` has to be defined manually.

```php
// contao/dca/tl_content.php
$GLOBALS['TL_DCA']['tl_content']['fields']['example1'] = [
    'inputType' => 'text',
];
```

Any virtual field is accessible via the Model (`$objModel->foobar`) and can also be saved using the Model class.

### Automapping Limitations

The following tables and fields are excluded from auto-mapping, the
[`VirtualFieldsMappingListener`][VirtualFieldsMappingListener] will not process them:

- DCAs that are managed via a Doctrine entity
- DCAs set to `notEditable` or that don't have any palettes (e.g., `tl_job`)
- Fields with an `input_field_callback` (as they might not need a storage like `serpPreview`)
- Fields with a `save_callback` (fields might redirect the storage elsewhere)

If virtual field support is still needed in those cases, [targetColumn](#target-column) can be defined manually.

### Target Column

The storage column defaults to `jsonData` but can be overridden using the eval option `targetColumn`. Having a custom
storage column set will automatically create a migration with the `JSON` data type.
This can be useful to group your own fields within an extension, e.g. a foobar column to keep it separated.

```php
// contao/dca/tl_content.php
$GLOBALS['TL_DCA']['tl_content']['fields']['example1'] = [
    'inputType' => 'text',
    'targetColumn' => 'foobar',
];
```

### Known Limitations

{{% notice note %}}
Filtering and searching for virtual fields is only supported within `DC_Table` (see [#9814](https://github.com/contao/contao/pull/9814)).
Fields that require this outside of `DC_Table` still need a dedicated database column.
{{% /notice %}}

[1]: https://docs.contao.org/books/manual/current/en/02-administration-area/listing-records.html
[2]: http://docs.doctrine-project.org/projects/doctrine-dbal/en/latest/reference/schema-representation.html#column
[3]: {{% relref "/framework/hooks" %}}
[TranslationDomain]: {{% relref "/framework/translations#domains" %}}
[CheckboxWidget]: {{% relref "/reference/widgets/checkbox" %}}
[CheckboxWizardWidget]: {{% relref "/reference/widgets/checkbox-wizard" %}}
[FileTreeWidget]: {{% relref "/reference/widgets/file-tree" %}}
[ListWizardWidget]: {{% relref "/reference/widgets/list-wizard" %}}
[MetaWizardWidget]: {{% relref "/reference/widgets/meta-wizard" %}}
[PickerWidget]: {{% relref "/reference/widgets/picker" %}}
[SelectWidget]: {{% relref "/reference/widgets/select" %}}
[TextareaWidget]: {{% relref "/reference/widgets/textarea" %}}
[ChmodWidget]: {{% relref "/reference/widgets/chmod" %}}
[Model]: {{% relref "/framework/models" %}}
[VirtualFieldsMappingListener]: https://github.com/contao/contao/blob/5.7/core-bundle/src/EventListener/VirtualFieldsMappingListener.php
