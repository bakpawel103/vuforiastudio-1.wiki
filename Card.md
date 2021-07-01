## Card Widget
The Card allows grouping some 2D widgets in a box with background color. It has also default a scroll property so it's useful for contents which is bigger than the area.

![](img/Card-Widget.png)

[Official Card Widget Documentation](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center%2FWidgetCard.html%23)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Card Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `header` | string | Header | Here you could write some headings which gets displayed as a label<br>*Note: you can't see the properties effect during design time, it only takes effect in preview and Vuforia View* |
| `footer` | string | Footer | Same as the `header` property define here some text for the footer |

### Widget Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `class` | string | Class | Same like HTML class attribute to handel CSS classes. If you want to add more than one class split them with a space "button-positive ion-arrow-up-a". |
| `visible` | boolean | Visible | Changes the visibility depending on the given value.  |
| `padding` | string | Padding | Value for example pixel (px) which generates space inside the widget. It's possible to use it like this: `25px 50px 75px 100px` for top, right, bottom, left padding. |
| `margin` | string | Margin | Value for example pixel (px) which generates space inside the widget. It's possible to use it like this: `25px 50px 75px 100px` for top, right, bottom, left margin. |

---