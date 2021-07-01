## Model Target

The model target allows you to use a real-life object _(Let it be a toy car, a machine in a factory or your newly bought BMW)_ as the tracking method of the AR experience. This means that all 3D widgets in the scene are relative to the position of the target.

![](https://i.gyazo.com/de9a22db0017f1646800acd4b6953fe9.gif)

[Official Model Target Documentation](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center/WidgetModelTarget.html)
| [Supported Objects & CAD Model Best Practices](https://library.vuforia.com/content/vuforia-library/en/articles/Solution/model-targets-supported-objects.html)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Image Target Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `istracked` | boolean | Tracked | Is true when the camera has recognized the real-life object as the model target. |

### Widget Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `x` | number | X | The X coordinate. |
| `y` | number | Y | The Y coordinate. |
| `z` | number | Z | The Z coordinate. |
| `rx` | number | X | The X rotation. |
| `ry` | number | Y | The Y rotation. |
| `rz` | number | Z | The Z rotation. |

## ![events icon](https://placehold.it/15/F1B434/000000?text=+) Events

| Event | Name | Description | 
| :--- | :--- | :--- | 
| `trackingacquired` | Tracking Acquired | Fired when the object is recognized by the camera. |
| `trackinglost` | Tracking Lost | Fired when the camera no longer recognizes the object. |

---