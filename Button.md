## Button Widget

The button is a simple HTML button and can fire click events to trigger services on other widgets or external data.
You could also use [Ionicon](https://ionicons.com/v2/) classes on buttons to use Icons instead of just text. See **Class** property for an example.

![](img/Button-Widget.gif)

[Official Button Documentation](https://support.ptc.com/help/vuforia/studio/en/#page/Studio_Help_Center%2FWidgetButton.html%23)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Button Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `disabled` | boolean | Disabled | Dependent on the value the widget is selectable or not. This property adds a CSS class <br><code>.button[disabled] {<br>&emsp;opacity: .4;<br>&emsp;cursor: default !important;<br>&emsp;pointer-events: none;<br>}</code> |

### Widget Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `text` | string | Text | Change the text of the label. |
| `class` | string | Class | Same like HTML class attribute to handel CSS classes. If you want to add more than one class split them with a space "button-positive ion-arrow-up-a". |
| `visible` | boolean | Visible | Changes the visibility depending on the given value.  |
| `margin` | string | Margin | Value for example pixel (px) which generates space around the widget. It's possible to use it like this: `25px 50px 75px 100px` for top, right, bottom, left margin. |

## ![events icon](https://placehold.it/15/F1B434/000000?text=+) Events

| Event | Name | Description | 
| :--- | :--- | :--- | 
| `click` | Click | Fired when the user interacts with the button by clicking/touching on it. |

---