## Panel Widget
This widget combine the [**card**](Card) and [**column**](Grid-Layout#column-widget) widget and have different properties as the default created panels by the **2D-Body**. It has the default scroll overflow and allows you to place content which is larger than the area. 


![](img/Panel-Widget.gif)

[Official Panel Widget Documentation](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center%2FWidgetPanel.html%23)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Widget Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `height` | string | Height | This property sets the HTML elements `style` attribute and allows you to set a fixed height in units like px, %, vw, vh etc. |
| `width` | string | Width | This property sets the HTML elements `style` attribute and allows you to set a fixed width in units like px, %, vw, vh etc. |
| `class` | string | Class | Same like HTML class attribute to handel CSS classes. If you want to add more than one class split them with a space "button-positive ion-arrow-up-a". |
| `visible` | boolean | Visible | Changes the visibility depending on the given value.  |
| `padding` | string | Padding | Value for example pixel (px) which generates space inside the widget. It's possible to use it like this: `25px 50px 75px 100px` for top, right, bottom, left padding. |
| `flexdirection` | string | Flex Direction | Same like the `flex-direction` property in css. Defines if widgets placed into this widget layout like in a `row` or `column`. (see [here](https://www.w3schools.com/cssref/css3_pr_flex-direction.asp) for more information) |
| `justification` | string | Justification | Depending of what is set in `felxdirection` property, it changes the position of included widgets (`row` = horizontally / `column` = vertical). <ul><li>`flex-start`</li><li>`flex-end`</li><li>`center`</li><li>`space-between` widgets align to the borders</li><li>`space-around` widgets align evenly with same space between there center points</li></ul> |
| `alignment` | string | Alignment | Depending of what is set in `felxdirection` property, it changes the position of included widgets (`row` = vertical / `column` = horizontal). <ul><li>`flex-start`</li><li>`flex-end`</li><li>`center`</li><li>`stretch` included widgets with a `width` or `height` property set to `auto` or `100%` will stretched to full width/height of the **Column**</li><li>`baseline` set it to the top of the **Row** or left of the **Column**</li></ul> |
| `wrap` | string | Content Wrap | This property defines, if widgets inside the box are dependent of the box size. It's also dependent of what is set in in `felxdirection` property. To get a better understanding see [here](https://www.w3schools.com/cssref/css3_pr_flex-wrap.asp) for more information. <ul><li>`wrap`</li><li>`nowrap`</li></ul> |

![](img/Wrap.gif)

---