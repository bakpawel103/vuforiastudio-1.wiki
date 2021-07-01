## Popup Widget
The Popup is a wonderful container which allow us to group widgets and create an area in front of all other elements. One of the most useful features is the hide in design time. Which makes it easier to keep a big experience organized.

![](img/Popup-Widget.gif)

[Official Popup Widget Documentation](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center%2FWidgetPopup.html%23)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Popup Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `centered` | boolean | Centered | If `true` the popup container is centered to the horizontal and vertical center depend of the screen. It adds following css: <br>```top: 50%; left: 50%; transform: translate(-50%, -50%);``` <br>If `false` it adds the property `top`, `bottom`, `left` and `right` |
| `type` | string | Type | Sets if content behind the popup should be selectable (floating) or blured and not selectable (modal) values are: <ul><li>`floatingpopup`</li><li>`modal`</li></ul> |

### Popup Properties (`centered` is `false`)
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `top` | string | Top | This property sets the HTML elements `style` attribute and allows you to set a fixed top in units like px, %, vw, vh etc. |
| `bottom` | string | Bottom | This property sets the HTML elements `style` attribute and allows you to set a fixed bottom in units like px, %, vw, vh etc. |
| `left` | string | Left | This property sets the HTML elements `style` attribute and allows you to set a fixed left in units like px, %, vw, vh etc. |
| `right` | string | Right | This property sets the HTML elements `style` attribute and allows you to set a fixed right in units like px, %, vw, vh etc. |


### Widget Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `height` | string | Height | This property sets the HTML elements `style` attribute and allows you to set a fixed height in units like px, %, vw, vh etc. |
| `width` | string | Width | This property sets the HTML elements `style` attribute and allows you to set a fixed width in units like px, %, vw, vh etc. |
| `class` | string | Class | Same like HTML class attribute to handel CSS classes. If you want to add more than one class split them with a space "button-positive ion-arrow-up-a". |
| `visible` | boolean | Visible | Changes the visibility depending on the given value.  |
| `padding` | string | Padding | Value for example pixel (px) which generates space inside the widget. It's possible to use it like this: `25px 50px 75px 100px` for top, right, bottom, left padding. |

## ![services icon](https://placehold.it/15/912F46/000000?text=+) Services

| Service | Name | Description | 
| :--- | :--- | :--- | 
| `hidepopup` | Hide Popup | The service sets the `visible` property of the popup to `false`. |
| `showpopup` | Show Popup | The service sets the `visible` property of the popup to `true`. |

---