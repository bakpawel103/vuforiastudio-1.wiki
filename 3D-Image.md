## 3D Image Widget
The image widget allows you to visualize an image in the 3D environment.

[![](https://i.gyazo.com/2e797a126392b1874aa66e298279ba27.gif)](https://upload.wikimedia.org/wikipedia/en/f/f9/Death_star1.png)

[Official 3D Image Widget Documentation](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center%2FWidget3DImage.html%23) | [Supported File Formats](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center%2FWidget3DImage.html%23)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### 3D Image Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `src` | string | Resource | Path to the background gauge icon. There are different presets in Studio to choose from. |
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
| `click` | Click | Fired when the user interacts with the gauge by clicking/touching on it. |

## ![css icon](https://placehold.it/15/00ACC8/000000?text=+) CSS

| Property | Description | 
| :--- | :--- | 
| `background-color` | Sets the (background) color of the 3D image widget. |
| `border-color` | Sets the border color around the 3D image widget. |
| `border-radius` | Sets the border radius around the 3D image widget. |
| `border-style` | Sets the border style around the 3D image widget. |
| `border-width` | Sets the border width around the 3D image widget. |
| `border` | Combines all border settings. |
| `padding` | Applies padding outside of the image. |

---