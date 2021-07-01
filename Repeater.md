## Repeater Widget
The Repeater is a powerful widget to display dynamic content. It provides together with a [Gird Layout](Gird-Layout) the possibility to create own customized tables. So you can repeat every widget in the table you want. The only thing you need is an Infotable property on a Thing in Thingworx and an assigned Datashape. 

[Use a JSON Array instead of an Infotable Tutorial](Repeater-JSON-Array)

![](img/Repeater-Widget.gif)

[Official Repeater Widget Documentation](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center%2FWidgetRepeater.html%23)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Repeater Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `repeatercontentclass` | string | Repeater Cell Class | Same like HTML class attribute to handel CSS classes. If you want to add more than one class split them with a space "button-positive ion-arrow-up-a". |
| `repeatercontentwidth` | string | Repeater Cell Width | This property sets the HTML elements `style` attribute and allows you to set a fixed width in units like px, %, vw, vh etc. |
| `repeatercontentheight` | string | Repeater Cell Height | This property sets the HTML elements `style` attribute and allows you to set a fixed height in units like px, %, vw, vh etc. |
| `repeatercontentpadding` | string | Repeater Cell Padding | Value for example pixel (px) which generates space inside the widget. It's possible to use it like this: `25px 50px 75px 100px` for top, right, bottom, left padding. |
| `repeatercontentmargin` | string | Cell Margin | Value for example pixel (px) which generates space around the widget. It's possible to use it like this: `25px 50px 75px 100px` for top, right, bottom, left margin. |
| `selection` | boolean | Selection | Sets if a row or an entry is selectable or not (this is related to the current selected row bindings of a service) |
| `multiselect` | boolean | Multi-Select | Sets if more than one row or an entry is selectable at the same time (this is related to the current selected row bindings of a service and only visible if **selection** is set to `true`) |

### Widget Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `class` | string | Class | Same like HTML class attribute to handel CSS classes. If you want to add more than one class split them with a space "button-positive ion-arrow-up-a". |
| `Data` | infotable | Data | It is the property which handles lists or more structured JSONs so called Infotables. This information coming from Thingworx Service with Infotable Output. |
| `width` | string | Width | This property sets the HTML elements `style` attribute and allows you to set a fixed width in units like px, %, vw, vh etc. |
| `visible` | boolean | Visible | Changes the visibility depending on the given value.  |
| `flexdirection` | string | Flex Direction | Same like the `flex-direction` property in css. Defines if widgets placed into this widget layout like in a `row`, `column`, `row-reversed` or `column-reversed`. (see [here](https://www.w3schools.com/cssref/css3_pr_flex-direction.asp) for more information) |
| `justification` | string | Justification | Depending of what is set in `felxdirection` property, it changes the position of included widgets (`row` = horizontally / `column` = vertical). <ul><li>`flex-start`</li><li>`flex-end`</li><li>`center`</li><li>`space-between` widgets align to the borders</li><li>`space-around` widgets align evenly with same space between there center points</li></ul> |
| `alignment` | string | Alignment | Depending of what is set in `felxdirection` property, it changes the position of included widgets (`row` = vertical / `column` = horizontal). <ul><li>`flex-start`</li><li>`flex-end`</li><li>`center`</li><li>`stretch` included widgets with a `width` or `height` property set to `auto` or `100%` will stretched to full width/height of the **Column**</li><li>`baseline` set it to the top of the **Row** or left of the **Column**</li></ul> |
| `wrap` | string | Content Wrap | This property defines, if widgets inside the box are dependent of the box size. It's also dependent of what is set in in `felxdirection` property. To get a better understanding see [here](https://www.w3schools.com/cssref/css3_pr_flex-wrap.asp) for more information. <ul><li>`wrap`</li><li>`nowrap`</li></ul> |

![](img/Wrap.gif)

## ![events icon](https://placehold.it/15/F1B434/000000?text=+) Events

| Event | Name | Description | 
| :--- | :--- | :--- | 
| `itemclick` | Item Click | Fired when the user interacts with a row or entry of the repeater by clicking/touching on it. |

---