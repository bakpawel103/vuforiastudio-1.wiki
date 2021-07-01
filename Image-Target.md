## Image Target
The image target allows you to use an image as the tracking method of the AR experience. This means that all 3D widgets in the scene are relative to the position of the target.

[![](img/Image-Target.gif)](https://starwars-armada.fandom.com/wiki/X-wing_Squadron)

[Official Image Target Documentation](https://support.ptc.com/help/vuforia/studio/en/Studio_Help_Center/WidgetImageTarget.html)
| [Optimizing Target Detection and Tracking Stability](https://library.vuforia.com/content/vuforia-library/en/articles/Solution/Optimizing-Target-Detection-and-Tracking-Stability.html)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Image Target Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `url` | string | Image | Path to the image being used as the image target. (Not changeable during runtime!) |
| `width` | number | Marker Width | The width of the image target. |
| `istracked` | number | Tracked | Is true when the camera has recognized the image target. |
| `trackingIndicator` | boolean | Display Tracking Indicator | If true, it shows a green tracking outline of the marker when tracking. |
| `stationary`* | boolean | Stationary | Comes from underlying Vuforia SDK/Engine. Targets are always in a Tracker Element. A Tracker is like a unique coordinate system. Stationary `true` means the Target is fixed in the coordinate system `false` that it is dynamically in the coordinate system and could be moved with the related widgets. |

**Only available in 3D Eyewear Experiences*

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
| `trackingacquired` | Tracking Acquired | Fired when the image is recognized by the camera. |
| `trackinglost` | Tracking Lost | Fired when the camera no longer recognizes the image. |

---