
Specify 7 form system is largely compatible with Specify 6. It offers lots of
flexibility for the placement of fields on the form, enabling plugins and adding
subforms/grids. Below is a general overview of how the form definition system
works, which should be a helpful guide for editing form definitions.

## General information

Form definitions are cached by the browser. After any changes to the form
definition, users may be required to clean cache for the changes to be
reflected. To do that, open a form that was changed, then click on your user
name to open the User Tools menu. There, select "Clean Cache" and restart the
page afterward.

When editing forms, it is very helpful to see the data model. Each Specify
instance comes with a data model viewer. To open it, press on your user name to
open the User Tools menu. Then, select "Data Model" under "Developer Tools". The
data model viewer shows data model version that is currently used by your
database. Alternatively, you can use the data model viewer from our demo server:
[https://sp7demofish.specifycloud.org/specify/datamodel/](https://sp7demofish.specifycloud.org/specify/datamodel/)
(username and password are `sp7demofish`).

Forms can be edited using the embedded resource editor or using an external XML
editor. To access form definitions for your database, click on your user name to
open the User Tools menu. Then, select "Resources" from the list and then "View
Sets" in the subsequent dialog. Then, select the appropriate view definition
file from the sidebar (click on any header to expand it)

## Foundational Elements: `<view>` and `<viewdef>`
There are two fundamental elements to a form definition.

The first half of a form definition is a section of `<view>` blocks, contained within a `<views>` tag. The `<view>` elements point to the `<viewdef>` elements and are required so that Specify knows which view definitions it needs to use for a given table.

The second half of a form definition is a section of `<viewdef>` blocks, contained within a `<viewdefs>` tag. 
The `<viewdef>` elements define the column definitions, fields, and appearance of the forms in Specify.

### `<view>` Section

For example, here is the default `<view>` for the Collection Object table in the default Botany form definition.

```xml
<view name="CollectionObject"
    class="edu.ku.brc.specify.datamodel.CollectionObject"
    busrules="edu.ku.brc.specify.datamodel.busrules.CollectionObjectBusRules"
    isinternal="false"
    resourcelabels="false"
    >
    <desc><![CDATA[The Collection Object form.]]></desc>
    <altviews>
        <altview name="Collection Object View" viewdef="Collection Object" mode="view"/>
        <altview name="Collection Object Edit" viewdef="Collection Object" mode="edit" default="true"/>
    </altviews>
</view>
```

Within this view, the main thing to draw attention to is the `viewdef=` reference within the `<altview>` section.

Attributes of the `<view>` tag:
-  `name`: Sets the name of the view as "CollectionObject".
-  `class`: Specifies the Java class associated with this view as "edu.ku.brc.specify.datamodel.CollectionObject"
-  `busrules`: Specifies the associated business rules class as "edu.ku.brc.specify.datamodel.busrules.CollectionObjectBusRules".
-  `isinternal`: Indicates whether the view is internal or not, with a value of "false".
-  `resourcelabels`: Specifies whether resource labels are enabled for this view, with a value of "false".

The `<desc>` tag contains a brief description of the view, which is "The Collection Object form."

The `<altviews>` tag specifies alternative views for the view.
Attributes of the `<altview>` tags within `<altviews>`:
-  `name`: Sets the names of the alternative views.
-  `viewdef`: Specifies the base view for the alternative views, which is "Collection Object".
-  `mode`: Indicates the mode of the view, such as "view" or "edit". (This is only used by Specify 6)
-  `default`: Specifies whether the alternative view is the default view, with a value of "true" for the "Collection Object Edit" view.

### `<viewdef>` Section

For example, here is an abbreviated default `<viewdef>` for the Collection Object table in the default Botany form definition.

```xml
<viewdef
    type="form"
    name="Collection Object"
    class="edu.ku.brc.specify.datamodel.CollectionObject"
    gettable="edu.ku.brc.af.ui.forms.DataGetterForObj"
    settable="edu.ku.brc.af.ui.forms.DataSetterForObj">
    <desc><![CDATA[The Collection Object form.]]></desc>
    <enableRules/>
    
    <columnDef>100px,2px,195px,5px,96px,2px,50px,10px,150px,5px,94px,2px,176px,15px,p:g</columnDef>
    <columnDef os="lnx">115px,2px,195px,5px,125px,2px,60px,10px,140px,5px,125px,2px,181px,15px,p:g</columnDef>
    <columnDef os="mac">130px,2px,215px,5px,128px,2px,105px,10px,145px,5px,138px,2px,195px,15px,p:g</columnDef>
    <columnDef os="exp">p,2px,min(p;250px),5px:g,p,2px,p:g(2),10px,p:g(2),5px:g,p,2px,p:g,p,p:g</columnDef>
    <rowDef auto="true" cell="p" sep="2px"/>

    <rows>
        <row>
            <cell type="label" labelfor="1"/>
            <cell type="field" id="1" name="catalogNumber" uitype="formattedtext"/>
            <cell type="label" labelfor="3"/>
            <cell type="field" id="3" name="accession" uitype="querycbx" initialize="name=AccessionCO;title=AccessionCO" isrequired="false" colspan="3"/>
            <cell type="label" labelfor="14"/>
            <cell type="field" id="14" name="altCatalogNumber" uitype="text"/>
        </row>
        <row>
            <cell type="label" labelfor="4"/>
            <cell type="field" id="4" name="cataloger" uitype="querycbx" initialize="name=Agent;title=Catalog Agent" isrequired="true"/>
            <cell type="label" labelfor="5"/>
            <cell type="field" id="5" uitype="plugin" name="this" initialize="name=PartialDateUI;df=catalogedDate;tp=catalogedDatePrecision" uifieldformatter="Date" colspan="3"/>
            <cell type="label" labelfor="2"/>
            <cell type="field" id="2" name="projectNumber" uitype="text"/>
        </row>
        <row>
            <cell type="subview" viewname="Determination" id="6" name="determinations" colspan="14" rows="5"/>
        </row>
        <row>
            <cell type="subview" viewname="CollectingEventSub" id="21" label="Collection Information" name="collectingEvent" colspan="14" rows="5"/>
        </row>
        <row>
            <cell type="subview" viewname="Preparation" id="8" name="preparations" defaulttype="table" colspan="14" rows="3"/>
        </row>
        <row>
            <cell type="separator" label="Attributes" colspan="14"/>
        </row>
    </rows>
</viewdef>
```

The root element is `<viewdef>`, and it has the following attributes:
- `type`: Specifies the type of the view as "form."
- `name`: Defines the name of the form as "Collection Object."
- `class`: Specifies the Java class associated with this form.
- `gettable`: Specifies the Java class responsible for retrieving data for the form.
- `settable`: Specifies the Java class responsible for setting data in the form.

Next is the `<columnDef>` section that defines the widths of the columns for the form. This and the other components of this definition are explained in great detail below.

## Configure a `<definition>`

To establish an alternative "grid" or (`table` in the XML) (a compact way to see and edit multiple records at once) you can configure a second `<viewdef>` to determine what the columns will display in grid view.

Every table that can be displayed in a grid should have an `<altview>` pointing to a `<viewdef>` where the name is `<Table Name> Table View` and `<Table Name> Table Edit`. This `<viewdef>` will be used when the form is displayed in grid view instead of using the `<Table Name> View` and `<Table Name> Edit`.

> **Note:** This expectation is due to the Specify 6 application expecting a form definition for both edit and view modes. Specify 7 only uses the edit `<altview>`, but the `mode="view"` definitions are preserved to ensure cross-compatibility.

For example, here is the relevant Preparation `<view>`:

```xml
<views>
  <view name="Preparation"
        class="edu.ku.brc.specify.datamodel.Preparation"
        busrules="edu.ku.brc.specify.datamodel.busrules.PreparationBusRules"
         resourcelabels="false">
      <desc><![CDATA[Subform within the Preparation form.]]></desc>
      <altviews>
          <altview name="Preparation Table View" viewdef="Preparation Table" mode="view"/>
          <altview name="Preparation Table Edit" viewdef="Preparation Table" mode="edit"/>
          <altview name="Preparation View" viewdef="Preparation" mode="view"/>
          <altview name="Preparation Edit" viewdef="Preparation" mode="edit" default="true"/>
      </altviews>
  </view>
</views>
```

Now you will need to modify the associated `<viewdef>` to point to a different `<viewdef>` using the `<definition>` tag. By default, the definition used will be the regular `<viewdef>` for the table with no other information.

```xml
<viewdef
    type="formtable"
    name="Preparation Table"
    class="edu.ku.brc.specify.datamodel.Preparation"
    gettable="edu.ku.brc.af.ui.forms.DataGetterForObj"
    settable="edu.ku.brc.af.ui.forms.DataSetterForObj">
    <desc><![CDATA[Preparation subform table for Collection Object form.]]></desc>
    <definition>Preparation</definition>
</viewdef>
```

If you configure this `<definition>` to contain the name of another `<viewdef>`, it will use the fields defined in that `<viewdef>` instead of the ones in the default form definition. [Instructions are available here.](https://discourse.specifysoftware.org/t/edit-the-form-grid-to-display-different-fields-than-the-subform/435)

## Column Definition

In that file, scroll down to the `<viewdef>` tag. It would have several
columnDef tags like this:

```xml
<columnDef>100px,2px,195px,5px,86px,2px,210px,5px,74px,2px,146px,15px,p:g
</columnDef>
<columnDef os="lnx">
115px,2px,195px,5px,125px,2px,210px,5px,125px,2px,131px,15px,p:g
</columnDef>
<columnDef os="mac">
130px,2px,215px,5px,138px,2px,260px,5px,138px,2px,155px,15px,p:g
</columnDef>
<columnDef os="exp">p,2px,min(p;220px),5px:g,p,2px,p,5px:g,p,2px,200px,p,p:g
</columnDef>
```

These would be used by forms and sub forms.

Specify 7 reads column definitions from the `<columnDef os="lnx">` tag ( or
`<columnDef>` as a fallback if the first one is missing).

For compatibility reasons with Specify 6, every other column in the definition
string is ignored (those are used as column separators in Specify 6).

Thus, for the following string
`115px,2px,195px,5px,125px,2px,210px,5px,125px,2px,131px,15px,p:g`, only these
columns would be rendered: `115px,195px,125px,210px,125px,131px,p:g`.

Each column that is defined like `115px` is interpreted as a fixed width in
pixels in Specify 6, but Specify 7 interprets those as fractions instead to make
forms more flexible.
[Somewhat technical introduction to fractions](https://css-tricks.com/introduction-fr-css-unit/).

If column is not defined as a pixel value (i.e, `p:g` or `p` or any other value)
, its size would be dynamically determined based on the content within it. It
may be desirable to define all columns as automatically sized to make column sizes
flexible.

### Customizing form table column widths

Form Tables by default use automatic sizing for all columns. You can optionally overwrite
that by adding a `<columnDef os="table">` tag.

Example:

```xml
<columnDef os="table">100px,0,200px,0,250px,0,p:g,0,p:g</columnDef>
```

## Row definition

Inside the `<viewdef>` flat there is a `<rows>` tag that contains definitions
for all rows.

Each row is defined using the `<row>` tag.

A row may be defined like this:

```xml
<row>
  <cell type="label" labelfor="1" />
  <cell type="field" id="1" name="catalogNumber" uitype="formattedtext" />
  <cell type="label" labelfor="3" />
  <cell
    type="field"
    id="3"
    name="accession"
    uitype="querycbx"
    initialize="name=AccessionCO;title=AccessionCO"
    isrequired="false"
  />
  <cell type="label" labelfor="100" />
  <cell type="field" id="100" name="altCatalogNumber" uitype="querycbx" />
</row>
```

## Cell definition

Each cell contains several attributes (case insensitive).

> Some less-common attributes for various cell types are specified in an encoded
format inside the `initialize` attribute. For example
`initialize="name=AccessionCO;title=AccessionCO"` (key-value pairs are separated
by `;`, with `=` separating key from value. Key names are case-insensitive)

Attributes:

- `id` (string, optional)

  The unique cell identifier within the form or subform. Used to associate label with a cell.

  IDs do not have to be unique to it's parent form other sibling subforms, or its child subforms.

- `colSpan` (number, optional, default: 1)

  Make a cell span multiple columns. When using this attribute, make sure that
  the total colSpan in a given row is not larger than the number of columns. If
  row contains more fields that there are defined columns, extra fields would be
  omitted.

- `invisible` (boolean, optional, default: false)

  **Introduced in Specify 7.7.1**

  If true, the cell is made invisible. Invisible cells still take up space, but can not be edited by the user.

  This is most useful in combination with default values as it allows to set a value for some field when a new record is being created.

- `initialize` (string, optional)

  One or multiple attributes in an encoded format ( i.e.
  `align=left;name=AccessionCO;title=AccessionCO`)

  Attributes:

  - `align` ('left' | 'center' | 'right', optional, default: 'left')

    Alignment of content in the cell

  - `verticalAlign` ('start' | 'end' | 'center' | 'stretch', default: 'stretch'(for subview) 'center' (for the rest))

    Vertical alignment of the cell

- `type` (one of multiple - see options below, required)

  Described the type of the cell. Allowed cell types are described in the
  following section

## Cell Types

Cell type is determined by the `type` attribute (case-insensitive) on a `cell`
tag. A given cell type may expect additional attributes.

### Label

A text label for another cell

Attributes:

- `labelFor` (string, optional)

  ID of the cell this label describes. While optional, this attribute is highly
  encouraged for accessibility and usability reasons.

  This attribute is not needed only in cases when label immediately proceeds a
  field that does not have a label (but has ID), in which case label is
  implicitly associated with the field.

- `label` (string, optional)

  Label text is usually taken automatically from the name of the field the label
  is associated with. `label` attribute can be optionally provided to overwrite
  the text content of the label.

### Separator

A vertical line that visually separates form parts.

This cell type is commonly used in combination with the `colSpan` attribute to
make the Separator span the whole length of the form.

Attributes:

- `label` (string, optional)

  A separator may optionally contain a text label that would be printed right
  above the separator.

- `icon` (string, optional)

  The name of the icon or its file name that will be displayed in the separator.

  [Any icon defined in an `icons_*.xml` file in the Specify 6 config directory can be used.](https://github.com/specify/specify6/blob/master/config/icons.xml).

  OR, you can specify a URL to an image that would be used as an icon.
  Make sure the URL does not include `=` or `;` as that would confuse the form parsing.

- `forClass` (table name, optional, case-insensitive)

  The name of the data model table to get an icon and label from.
  If provided, this overwrites the value of `label` and `icon` attributes.
  You can get the list of table names from the schema config or data model viewer in Specify 7.

### SubView

This cell type allows embedding (e.g. nesting) a form within a different form.

This cell type is commonly used in combination with the `colSpan` attribute to
make the SubView span the whole length of the form.

Attributes:

- `name` (string, required)

  The name of the relationship field from the current table to the table that
  the SubView would be representing

- `defaultType` ('Form' | 'Table', optional, default: 'Form', case-insensitive)

  If equal to `Table`, subView would be displayed in grid view. Grid view is
  a compact way to see and edit multiple records at once.

- `viewName` (string, optional)

  The name of the view the SubView is displaying. If not specified, the default
  view for a related table would be used.

- `initialize` (string, options)

  One or more of the following attributes in an encoded format.

  Attributes:

  - `btn` ('true' | 'false', optional, default: 'false')

    Whether SubView is displayed as a button on the form. Pressing the button
    opens the SubView in a dialog window.

  - `collapse` ('true' | 'false', optional, default: 'false')

    Whether SubView is collapsed or not on the form. Pressing the arrow next to the header of 
    the SubView will collapse or uncollapse it.

  - `icon` (string, optional)

    The name of the icon to display in the button if SubView is displayed as a
    button. If omitted, the default icon for the related table is used.

    [Any icon defined in an `icons_*.xml` file in the Specify 6 config directory can be used.] 
    (https://github.com/specify/specify6/blob/master/config/icons.xml).

    OR, you can specify a URL to an image that would be used as an icon.
    Make sure the URL does not include `=` or `;` as that would confuse the form parsing.

  - `sortField` (string, optional, case-insensitive)

    A name of the field from the related table by which the records inside the
    SubView should be sorted.

    The default sort order is ascending. For descending order, prepend field name
    with a minus sign.

    For example: `-timestampCreated` or `id`.

### Panel

A cell that allows to further divide the table into smaller columns and rows.

Column definitions are specified in the `columnDef` attribute.

An optional "panelType" attribute is supported. If `panelType="buttonbar"`, then Panel would be horizontally centered on the page.

Rows are specified as children of the `<cell>` tag.

Example:

```xml
<cell
  type="panel"
  id="16"
  name="outerPanel"
  coldef="100px,2px,76px"
  colspan="3"
>
  <rows>
    <row>
      <cell type="label" label="Total Residues:" initialize="align=right" />
      <cell
        type="field"
        id="residues"
        name="totalResidues"
        uitype="text"
        readonly="true"
      />
    </row>
    <row>
      <cell type="label" label="Comp A:" initialize="align=right;fg=0,190,0" />
      <cell
        type="field"
        id="compA"
        name="compA"
        uitype="text"
        readonly="true"
      />
    </row>
    <row>
      <cell type="label" label="Comp G:" initialize="align=right;fg=200,70,0" />
      <cell
        type="field"
        id="compG"
        name="compG"
        uitype="text"
        readonly="true"
      />
    </row>
    <row>
      <cell type="label" label="Comp C:" initialize="align=right;fg=0,0,190" />
      <cell
        type="field"
        id="compC"
        name="compC"
        uitype="text"
        readonly="true"
      />
    </row>
    <row>
      <cell type="label" label="Comp T:" initialize="align=right;fg=190,0,0" />
      <cell
        type="field"
        id="compT"
        name="compT"
        uitype="text"
        readonly="true"
      />
    </row>
    <row>
      <cell type="label" label="Ambiguous:" initialize="align=right" />
      <cell
        type="field"
        id="ambiguous"
        name="ambiguousResidues"
        uitype="text"
        readonly="true"
      />
    </row>
  </rows>
</cell>
```

#### Conditional Rendering

> This will be available in the 7.9.4 update. It is not yet released.

You can specify multiple `<rows>` tags. In such case a condition attribute can be added to `<rows>` to help Specify decide which view definition to use. The condition attribute is in a format `fieldName=fieldValue`.

Specify will use the first matching `<rows>` tag. If none match, it will use the first one.

```xml
<cell type="panel" coldef="100px,2px,76px" colspan="6">
  <rows>
    <!-- This view definition will be displayed in Specify 6, or if all other conditions don't match -->
    <row>
      <cell type="label" labelfor="fieldNumber"/>
      <cell type="field" id="fieldNumber" name="fieldNumber" uitype="text" readonly="true"/>
    </row>
  </rows>
  <!-- This definition will only be displayed if fieldNumber is 2 -->
  <rows condition="fieldNumber=2">
    <row>
      <cell type="label" label="Field Number is 2!" />
    </row>
  </rows>
  <!-- Condition can be in a related table. Aggregator and formatter are called automatically when necessary -->
  <!-- Can also override the column definition using the coldef attribute -->
  <rows condition="accession.accessionNumber=1111-11-11" coldef="13px,14px,15px">
    <row>
      <cell type="label" label="Accession Number is 1111-11-11!" />
    </row>
  </rows>
</cell>
```

A real-world use case is the `Agent Identifier` table, where you could display a different web link based on the `Identifier Type` field.

Additionally, you could use conditional rendering to display warning messages or descriptions on the form only when certain conditions are met.

Don't forget that Panel cells can be nested, which allows for defining multiple conditions (i.e, Displaying some field only if `isCurrent=true` and `text1=Some Special Value` on a Determination form).

There is also a special "always" value (`condition="always"`), which is always true. A use case for this is to render different form definition between Specify 6 and Specify 7 (since Specify 6 only renders the first `<rows>`):

```xml
<cell type="panel" coldef="100px">
  <rows>
    <row>
      <cell type="label" label="This will be displayed in Specify 6" />
    </row>
  </rows>
  <rows condition="always">
    <row>
      <cell type="label" label="This will be displayed in Specify 7" />
    </row>
  </rows>
</cell>
```

### Command

A button that would do a certain command on the form it is placed on.

Attributes:

- `name` (string, required)

  The name of the command to display. Can be one of the following:

  - `generateLabelBtn`

    Can be placed on any form. When pressed, would generate a label for a given
    record.

  - `ShowLoansBtn`

    Can be placed on a form that has associated preparations. When pressed,
    would show all interactions/transactions associated with a record in a dialog.

  - `ReturnLoan`

    Can only be placed on the `Loan` form. When pressed, a dialog would open
    with a list of preparation and a prompt to select some of them for return.

- `label` (string, optional)

  Label to be used inside the button.

For reference, there also is a [description of cell types and their attributes as interpreted Specify 6](https://github.com/specify/specify6/blob/master/UIControls.xml)

### Blank

A blank cell. Can be used to adjust spacing when building complex layouts.

### Field

The most commonly used cell type. Represents a single data model field.

Attributes:

- `name` (string, optional, case-insensitive)

  The name of the database field that this field represents. This attribute is
  required for all field types, except for Plugins (some plugins overwrite field
  name. See below for a description of plugins). If fieldName is omitted for a
  non-Plugin field, a read-only field would be rendered.

  The field name can also come from a related table, in which case you would
  combine the relationship name and related table field name with a period in between
  (i.e `agent.lastName`). Such fields would be rendered as read-only.

- `isRequired` ('true' | 'false', optional)

  If true, the field is marked as required. Note, the field may also be required
  if it is marked as required in the Schema Config on Specify Data model.

- `readOnly` ('true' | 'false', optional)

  Whether a field is read-only. Read-only fields are not editable. Note, that
  the field may also be marked as read-only in the Schema Configuration or
  Specify Data Model.

- `uiType` (see possible values below, string, required, case-insensitive)

  Determines how the field would be rendered on the form. See the list of
  possible field types and their attributes below.

## Field Types

Field type is specified in the `uiType` attribute (case-insensitive) on a
`<cell>` that has `type="field"`.

Possible field types:

### Checkbox

If checkbox has an `ignore` attribute that is equal to `true`, and a `name`
attribute equal to one of 'printOnSave', 'generateInvoice' or '
generateLabelChk' (case-insensitive), then that checkbox would be rendered as a
`Print on Save` checkbox, which, if checked, would generate a label for a record
when the record is saved.

Besides that, the following attributes may be specified:

- `default` ('true' | 'false', optional, default: 'false')

  Whether the checkbox is checked by default.

- `label` (string, optional)

  A label that is to be placed next to the checkbox in the same cell.

  If this cell already has a different cell of type Label pointing to it, this
  attribute is ignored.

  If the label is omitted, and the checkbox does not have any other label, the
  field label is used as a label.

### Textarea

A resizable multi-line input field.

Attributes:

- `default` (string, optional)

  The default value for the field.

- `rows` (number, optional, default: 3)

  Specifies the default height of the textarea in the number of lines.

### TextareaBrief

Like `Textarea`, but if the `rows` attribute is committed, its default value is
`1`.

### Text

An input field for text, date, or numeric fields. The field is rendered as a
date picker or a numeric field automatically based on the type of field in the
data model.

Attributes:

- `default` (string, optional)

  The default value for the field.

  For date fields, can set this to `today` to initialize the field to today's date. Relative dates are also supported. Example formats:

  ```
  today + 2 days
  today + 14 weeks
  today + 1 month
  today - 1 year
  today + 3000 seconds
  ```

  Or, can use an absolute date (using full date or partial date format defined in your remote refs)

  ```
  01/01/2022
  2022-01-02
  05/2022
  ```

- `initialize` (string, optional)

  An encoded list of one or multiple of the following attributes:

  - `min` (positive integer, optional)

    If the field is not a numeric field, this attribute is ignored.

    Specifies the minimum number a field can be set to.

  - `max` (positive integer, optional)

    If the field is not a numeric field, this attribute is ignored.

    Specifies the maximum number a field can be set to.

  - `minLength` (positive integer, optional)

    Specifies the minimum length a text field can be set to.

  - `maxLength` (positive integer, optional)

    Specifies the maximum  length a text field can be set to.

  - `step` (positive floating-point number, optional)

    If the field is not a numeric field, this attribute is ignored.

    Specifies the maximum precision for a number field (i.e., the step size).

    For example:

    - `step=0.01` would set the precision to two decimal points.
    - `step=0.000001` would set the precision to two six points.
    - `step=2` would allow only even values
    - `step=3.1415` would allow only values that are multiples of 3.1415

    If the database has a field that is stored with a higher precision, the
    field would be rounded to the nearest value. If form is then saved, a
    rounded version would be saved to the database.

    [More information](https://www.w3schools.com/tags/att_input_step.asp)

  Example: `initialize="min=0;max=100;step=0.1"`

### ComboBox

A picklist (a constrained input box or an input with suggested values).

Attributes:

- `default` (string, optional)

  The default value for the field.

  If the picklist is read-only (a read-only picklist is a picklist where you
  can't add arbitrary values, which is different from a field being read-only),
  the `default` attribute should match the `value` or `title` field for some
  picklist item for the given pick list.

- `pickList` (string, optional)

  The name of the picklist to be used. If omitted, a default picklist for a
  given field is used. You can assign the default picklist in the Schema
  Configurator tool. If the picklist name did not match any existing picklist,
  the field fallbacks to being a `Text` field.

### QueryCbx

A Query Combo Box is an input field that represents a -to-one relationship with
a different table. It allows to create new records from a related table, edit
them in a dialog, clone existing record, or search for a record using the
defined search dialog or the query builder.

Attributes:

- `initialize` (string, optional)

  An encoded list of one or multiple of the following attributes:

  - `cloneBtn` ('true' | 'false', optional, default: 'false')

    Whether Query Combo Box allows to clone a resource (i.e., make a copy).

  - `viewBtn` ('true' | 'false', optional, default: 'false')

    Whether Query Combo Box allows to open a resource in a read-only mode.

> >  This will be available in the 7.9.4 update. It is not yet released.
> 
>   - `newBtn` ('true' | 'false', optional, default: 'true')
> 
>     Whether Query Combo Box allows to add a new resource or not.
> 
>   - `editBtn` ('true' | 'false', optional, default: 'true')
> 
>     Whether Query Combo Box allows to edit the present resource.
> 
>   - `searchBtn` ('true' | 'false', optional, default: 'true')
> 
>     Whether Query Combo Box allows to have a query action button to open the query builder.

  - `name` (string, optional)

    Name of the TypeSearch definition (specified in the `TypeSearches` app
    resource file) to use for doing search in the search dialog. While optional,
    many of the Query Combo Box features depend on this attribute.

  - `searchView` (string, optional, default: `TableNameSearch`, where "TableName" is the name of the table query combo box is searching on)

    Name of the view to use for the Search Dialog. 

### Spinner

A synonym for `Text` for compatibility reasons.

It was previously used to represent numeric fields, but is no longer needed, as
numeric fields are rendered as spinners automatically.

### DspTextField

Like `Text`, but it is always read-only, regardless of the `readOnly` attribute.
It exists for compatibility reasons.

### FormattedText

A synonym for `Text` for compatibility reasons.

### Plugin

Definition for one of the plugins supported by the form system.

Attributes:

- initialize (string, optional)

  An encoded list of one or multiple of the following attributes:

  - `name` (one of the types described below, string, required, case-insensitive)

    The type of the plugin. Some plugins may require additional attributes.

    Plugin types are described below.

## Plugin types

Form system support several plugins. Plugin type is determined by the value of
the `name` attribute (case-insensitive) on the `<cell>` with `type="field"` and
`uitype="plugin"`.

Supported plugins:

### LatLonUI

Plugin for specifying Latitude/Longitude fields.

This plugin can only be placed on the Locality form.

Attributes:

- `initialize` (string, optional)

  Can contain an encoded list of the following attributes:

  - `step` (positive floating-point number, optional)

    Same behaviour as the `step` attribute for the `Text` field. (see
    description above).

    The `step` attribute applies to `Lat1Text`, `Long1Text` `Lat2Text` and
    `Long2Text` fields.

  - `latLongType` ('Point' | 'Line' | 'Rectangle', case-insensitive, optional, default: 'Point')

    **Introduced in Specify 7.7.1**

    Default coordinate type when creating new resources.

### PartialDateUI

Plugin for providing partial dates (for when full date is not known)

Attributes:

- `default` (string, optional)

  Can set this to `today` to initialize the field to today's date. Relative dates are also supported. Example formats:

  ```
  today + 2 days
  today + 14 weeks
  today + 1 month
  today - 1 year
  ```

  Or, can use an absolute date (using full date or partial date format defined in your remote prefs)

  ```
  01/01/2022
  2022-01-02
  05/2022
  ```

- `initialize` (string, optional)

  Can contain an encoded list of the following attributes:

  - `df` (string, optional)

    The name of the field to use to store the date. If omitted, `fieldName`
    attribute would be used.

  - `tp` (string, optional)

    The name of the field to use to store the date precision setting.

  - `defaultPrecision` ('year' | 'month-year' | 'full', optional, default: 'full')

    Default precision to use.

  - `canChangePrecision` (true | false, optional, default: false for read-only fields and when in form table; otherwise true)

    Whether to display the precision picker next to the field

### CollectionRelOneToManyPlugin

A one-to-many relationship between Collection Objects in different collections.

This plugin can only be placed on the Collection Object form.

Attributes:

- `initialize` (string, required)

  Must contain an encoded list of the following attributes:

  - `relName` (string, required)

    The name of the relationship. To see the list of defined collection relationships, Run a query on the `name` field of the `CollectionRelType` table.

- `formatting` (string, optional, case-sensitive)

  The name of the Collection Object formatter to use. If not provided, the default formatter would be used.

### ColRelTypePlugin

Like `CollectionRelOneToManyPlugin`, but relationship is `one-to-one`. Same attributes are supported

### LocalityGeoRef

A button to open the GEOLocate embedded client.

Can only be placed on the Locality form.

### LocalityGoogleEarth

A button to open the Leaflet map.

Can only be placed on the Locality form.

### WebLinkButton

A WebLink field

Attributes:

- `initialize` (string, optional)

  Can contain an encoded list of the following attributes:

  - `webLink` (string, required)

    The name of the web link to use. If omitted, the weblink that is assigned to
    this field in the Schema Configurator would be used.

  - `icon` (string, optional, default: 'WebLink')

    The name of the icon to use.

    [Any icon defined in an `icons_*.xml` file in the Specify 6 config directory can be used.] 
    (https://github.com/specify/specify6/blob/master/config/icons.xml).

    OR, you can specify a URL to an image that would be used as an icon.
    Make sure the URL does not include `=` or `;` as that would confuse the form parsing.

### AttachmentPlugin

A subview button that shows attachments for a given record.

Can only be used with tables that can have associated attachments.

If attachment server is not configured, the plugin would be disabled.

Can be displayed in a `Attachment` table or a table related to attachments (e.g, `CollectionObjectAttachment`)

### HostTaxonPlugin

Displays a Query Combo Box for linking to a different collection.

### PaleoMap

An embedded paleo location map (powered by
[paleolocation.org](https://paleolocation.org/))

Can only be used on the Locality, Collection Object or Collecting Event forms.

## Shortcuts

- Warnings : to display the warning panel at the bottom of the editor press Ctrl-Shift-m (Cmd-Shift-m on macOS).

## Example

Example view definition for Collection Object form:

```xml
<viewdef
  type="form"
  name="Collection Object"
  class="edu.ku.brc.specify.datamodel.CollectionObject"
  gettable="edu.ku.brc.af.ui.forms.DataGetterForObj"
  settable="edu.ku.brc.af.ui.forms.DataSetterForObj"
>
  <desc><![CDATA[The Collection Object form.]]></desc>
  <enableRules />

  <columnDef>
    100px,2px,195px,5px,86px,2px,210px,5px,74px,2px,146px,15px,p:g
  </columnDef>
  <columnDef os="lnx">
    115px,2px,195px,5px,125px,2px,210px,5px,125px,2px,131px,15px,p:g
  </columnDef>
  <columnDef os="mac">
    130px,2px,215px,5px,138px,2px,260px,5px,138px,2px,155px,15px,p:g
  </columnDef>
  <columnDef os="exp">
    p,2px,min(p;220px),5px:g,p,2px,p,5px:g,p,2px,200px,p,p:g
  </columnDef>
  <rowDef auto="true" cell="p" sep="2px" />
  <rows>
    <row>
      <cell type="label" labelfor="1" />
      <cell type="field" id="1" name="catalogNumber" uitype="formattedtext" />
      <cell type="label" labelfor="3" />
      <cell
        type="field"
        id="3"
        name="accession"
        uitype="querycbx"
        initialize="name=AccessionCO;title=AccessionCO"
        isrequired="false"
      />
      <cell type="label" labelfor="100" />
      <cell type="field" id="100" name="altCatalogNumber" uitype="querycbx" />
    </row>
    <row>
      <cell type="label" labelfor="4" />
      <cell
        type="field"
        id="4"
        name="cataloger"
        uitype="querycbx"
        initialize="name=Agent;title=Catalog Agent"
        isrequired="true"
      />
      <cell type="label" labelfor="5" />
      <cell
        type="field"
        id="5"
        uitype="plugin"
        name="this"
        initialize="name=PartialDateUI;df=catalogedDate;tp=catalogedDatePrecision"
        uifieldformatter="Date"
      />
    </row>
    <row>
      <cell
        type="subview"
        viewname="Determination"
        id="6"
        name="determinations"
        colspan="12"
        rows="5"
      />
    </row>
    <row>
      <cell type="label" labelfor="7" />
      <cell
        type="field"
        id="7"
        name="collectingEvent"
        uitype="querycbx"
        initialize="name=CollectingEvent;clonebtn=true"
        colspan="9"
      />
    </row>
    <row>
      <cell
        type="subview"
        viewname="Preparation"
        id="8"
        name="preparations"
        defaulttype="table"
        colspan="12"
        rows="3"
      />
    </row>
    <row>
      <cell type="label" label="Tissues:" initialize="align=left;" />
      <cell
        type="field"
        id="colrel"
        uitype="plugin"
        name="this"
        initialize="name=CollectionRelOneToManyPlugin;relname=Has Tissue;"
        colspan="9"
      />
    </row>
    <row>
      <cell
        type="subview"
        id="15"
        viewname="FishAttributes"
        name="collectionObjectAttribute"
        colspan="12"
      />
    </row>
    <row>
      <cell type="label" label="Total Count:" initialize="align=right" />
      <cell
        type="field"
        id="tq"
        name="totalCountAmt"
        uitype="text"
        readonly="true"
      />
      <cell type="label" label="Actual Count:" initialize="align=right" />
      <cell
        type="field"
        id="ti"
        name="actualTotalCountAmt"
        uitype="text"
        readonly="true"
      />
    </row>
    <row>
      <cell type="separator" label="Attachments" colspan="12" />
    </row>
    <row>
      <cell
        type="subview"
        id="attachments"
        viewname="ObjectAttachment"
        name="collectionObjectAttachments"
        initialize="btn=true;icon=CollectionObjectAttachment"
        colspan="2"
      />
      <cell
        type="field"
        id="113"
        uitype="checkbox"
        name="generateLabelChk"
        label="Generate Label on Save"
        ignore="true"
        default="true"
        initialize="visible=false"
        colspan="2"
      />
      <cell
        type="command"
        id="114"
        name="generateLabelBtn"
        label="Generate Label"
        ignore="true"
        default="true"
        initialize="visible=false"
        colspan="2"
      />
      <cell
        type="subview"
        id="dnas"
        name="dnaSequences"
        viewname="DNASequence"
        initialize="btn=true;align=left"
      />
      <cell
        type="subview"
        id="22"
        name="collectionObjectCitations"
        viewname="CollectionObjectCitation"
        initialize="btn=true;align=left"
      />
    </row>
    <row>
      <cell type="label" labelfor="115" />
      <cell
        type="field"
        id="115"
        name="reservedText"
        uitype="plugin"
        initialize="name=WebLinkButton;weblink=CTScan"
        colspan="3"
      />
    </row>
    <row>
      <cell type="separator" label="" colspan="12" />
    </row>
    <row>
      <cell type="label" labelfor="2" />
      <cell type="field" id="2" name="text2" uitype="text" />
      <cell type="label" labelfor="10" />
      <cell
        type="field"
        id="10"
        name="modifiedByAgent"
        uitype="label"
        readonly="true"
        uifieldformatter="Agent"
      />
      <cell type="label" labelfor="11" />
      <cell
        type="field"
        id="11"
        name="timestampModified"
        uitype="label"
        readonly="true"
      />
      <cell type="label" label="" />
    </row>
    <row>
      <cell type="separator" label="" colspan="12" />
    </row>
    <row>
      <cell type="label" labelfor="150" />
      <cell
        type="field"
        id="150"
        name="guid"
        uitype="text"
        readonly="true"
        colspan="4"
      />
    </row>
  </rows>
</viewdef>
```
