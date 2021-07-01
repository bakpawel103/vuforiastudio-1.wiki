## 3D Label Widget
The 3D label widget allows you to place text in the 3D environment.

![](https://i.gyazo.com/download/6031e692e245bc0e5cd2b5edca36dd37.gif)

[Official 3D Label Documentation](https://support.ptc.com/help/vuforia/studio/en/#page/Studio_Help_Center%2FWidget3DLabel.html%23)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Label Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `text` | string | Text | Change the text of the label widget. |
| `fontFamily` | string | Font Family | Sets the font. `Fonts are dependent on the device.`  |
| `fontColor` | string | Font Color | Changes the text color. Change the color by `rgb(255,255,255);` or `rgba(255,255,255, 1);` or `#FFFFFF`. |
| `fontOutlineColor` | string | Outline Color | Changes the outline of the text. Change the color by `rgb(255,255,255);` or `rgba(255,255,255, 1);` or `#FFFFFF`. |
| `class` | string | Class | Sets the CSS class of the text. |
| `height` | number | Height | Beside `scale` there is a value for the height in meter for how big the 3D widget is. (keep in mind this value is manipulated by the `scale` property) |
| `width` | number | Width | Beside `scale` there is a value for the width in meter for how big the 3D widget is. (keep in mind this value is manipulated by the `scale` property) |
| `billboard` | boolean | Billboard | If true, the widget will always face the camera. |
| `pivot` | number | Pivot | Sets the rotation point of the billboarding. A number between 1-9 starting from `Top Left` 1 and ends by `Bottom Right` 9. (It's not changeable during runtime) |


### Widget Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `x` | number | X | The X coordinate. |
| `y` | number | Y | The Y coordinate. |
| `z` | number | Z | The Z coordinate. |
| `rx` | number | X | The X rotation. |
| `ry` | number | Y | The Y rotation. |
| `rz` | number | Z | The Z rotation. |
| `scale` | string | Scale | The scale of the 3D widget. Changing this makes the object bigger, or smaller. |
| `visible` | boolean | Visible | Changes the visibility depending on the given value.  |
| `occlude` | boolean | Occluding | Makes all widgets behind this widget area transparent. |
| `decal` | boolean | Always On Top | Changes the rendering of this widget so that it is always on top, or not depending on the given value. |
| `opacity` | number | Opacity | Changes the transparency of the widget. |

## ![events icon](https://placehold.it/15/F1B434/000000?text=+) Events

| Event | Name | Description | 
| :--- | :--- | :--- | 
| `click` | Click | Fired when the user interacts with the label by clicking/touching on it. |

## ![css icon](https://placehold.it/15/00ACC8/000000?text=+) CSS

| Property | Description | 
| :--- | :--- | 
| `font-family` | Sets the font family. |
| `color` | Sets the font color. |
| `--text-stroke-color` | Sets the stroke color of the font. |
| `--text-stroke-width` | Sets the width of the stroke (border) around the font. |
| `font-weight` | Sets the thickness of the font. |
| `font-style` | Changes the style of the font. _(Normal, Bold, Italic, etc.)_ |
| `background-color` | Sets the (background) color of the 3D label widget. |
| `text-decoration` | Supports underlining of the text. |
| `border-color` | Sets the border color around the 3D label widget. |
| `border-radius` | Sets the border radius around the 3D label widget. |
| `border-style` | Sets the border style around the 3D label widget. |
| `border-width` | Sets the border width around the 3D label widget. |
| `border` | Combines all border settings. |
| `padding` | Applies padding outside of the text. |

---