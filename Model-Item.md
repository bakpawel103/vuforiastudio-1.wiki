## Model Item Widget
The model item allows you to divide a model in different parts, depending on the model structure. With this you can change the color of only one part, instead of the whole model.

[![](https://i.gyazo.com/download/5bf3ef39f979d52a70e6e62240f2cdb6.gif)](https://grabcad.com/library/x-wing-fighter-4)

[Official Model Item Widget Documentation](https://support.ptc.com/help/vuforia/studio/en/#page/Studio_Help_Center%2FWidget3DModelItem.html%23)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Model Item Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `model` | string | Model ID | Path to the model which the item depends on. |
| `idpath` | string | Component Occurrence | This is the index structure of the model item. |
| `color` | string | Color | Current color of the model item. Change the color by `rgb(255,255,255);` or `rgba(255,255,255, 1);` or `#FFFFFF`. |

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
| `click` | Click | Fired when the user interacts with the model item by clicking/touching on it. |

---