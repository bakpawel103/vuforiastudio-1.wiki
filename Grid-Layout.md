## Grid Layout Widget
The Grid Layout helps to align and justify your content right. The widget based on the [flex concept of CSS](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) and provides many functions to help layouting.

![](img/Grid-Layout-Widget.gif)

[Official Gird Layout Widget Documentation](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center%2FWidgetGridLayout.html%23)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Grid Layout Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `evenlyspacedrows` | boolean | Rows Divide Available Height Evenly | Dependent on the height of the **Grid Layout** (if you set one via css) all **Row** widgets inside the Grid gets the same height (for best results don't set the `rowheight` property of the **Row** widget). |

### Widget Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `class` | string | Class | Same like HTML class attribute to handel CSS classes. If you want to add more than one class split them with a space "button-positive ion-arrow-up-a". |
| `visible` | boolean | Visible | Changes the visibility depending on the given value.  |
| `margin` | string | Margin | Value for example pixel (px) which generates space around the widget. It's possible to use it like this: `25px 50px 75px 100px` for top, right, bottom, left margin. |

## ![gird actions icon](https://placehold.it/15/8AF2ED/000000?text=+) Grid Actions

| Action Name | Description | 
| :--- | :--- | 
| Add Row | Adds a **Row** widget to the **Gird Layout** and place it in bottom of the last one. |

<br>

---

<br>

## Row Widget
The row widget is a sub widget of the **Grid Layout** and only creatable with Grid Actions.<br>
*Note: It is not direct possible to change properties dynamically via JS because they get a random studio ID*

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Row Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `rowclass` | string | Class | Same like HTML class attribute to handel CSS classes. If you want to add more than one class split them with a space "button-positive ion-arrow-up-a". |
| `rowheight` | string | Row Height | This property sets the HTML elements `height` attribute and allows you to set a fixed height to the specific row. |

## ![gird actions icon](https://placehold.it/15/8AF2ED/000000?text=+) Grid Actions

| Action Name | Description | 
| :--- | :--- | 
| Add Column | Adds a **Column** widget to the **Row** widget by default the columns dividing the row evenly.  |
| Add Row | Adds a **Row** widget to the **Gird Layout** and place it in bottom of the last one. |

<br>

---

<br>

## Column Widget
The column widget is a sub widget of the **Grid Layout** and only creatable with Grid Actions of a **Row** or **Column** itself<br>
*Note: It is not direct possible to change properties dynamically via JS because they get a random studio ID*

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Column Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `fixedcolsize` | string | Fixed Column Size | This property sets the HTML elements `width` attribute and allows you to set a fixed width to the specific column.<br>*Note: This is not perfect visible in design time!*  |

### Widget Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `class` | string | Class | Same like HTML class attribute to handel CSS classes. If you want to add more than one class split them with a space "button-positive ion-arrow-up-a". |
| `padding` | string | Padding | Value for example pixel (px) which generates space inside the widget. It's possible to use it like this: `25px 50px 75px 100px` for top, right, bottom, left padding. |
| `flexdirection` | string | Flex Direction | Same like the `flex-direction` property in css. Defines if widgets placed into this widget layout like in a `row` or `column`. (see [here](https://www.w3schools.com/cssref/css3_pr_flex-direction.asp) for more information) |
| `justification` | string | Justification | Depending of what is set in `felxdirection` property, it changes the position of included widgets (`row` = horizontally / `column` = vertical). <ul><li>`flex-start`</li><li>`flex-end`</li><li>`center`</li><li>`space-between` widgets align to the borders</li><li>`space-around` widgets align evenly with same space between there center points</li></ul> |
| `alignment` | string | Alignment | Depending of what is set in `felxdirection` property, it changes the position of included widgets (`row` = vertical / `column` = horizontal). <ul><li>`flex-start`</li><li>`flex-end`</li><li>`center`</li><li>`stretch` included widgets with a `width` or `height` property set to `auto` or `100%` will stretched to full width/height of the **Column**</li><li>`baseline` set it to the top of the **Row** or left of the **Column**    </li></ul> |
| `wrap` | string | Content Wrap | This property defines, if widgets inside the box are dependent of the box size. It's also dependent of what is set in in `felxdirection` property. To get a better understanding see [here](https://www.w3schools.com/cssref/css3_pr_flex-wrap.asp) for more information. <ul><li>`wrap`</li><li>`no-wrap`</li></ul> |

![](img/Wrap.gif)

## ![gird actions icon](https://placehold.it/15/8AF2ED/000000?text=+) Grid Actions

| Action Name | Description | 
| :--- | :--- | 
| Add Column | Adds a **Column** widget to the **Row** widget by default the columns dividing the row evenly.  |