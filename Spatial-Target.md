## Spatial Target
The spatial target allows you to not use any marker as the tracking method of the AR experience. 
All 3D widgets in the scene are relative to the initial position of the target. The user is able to pan, rotate and scale the initial position with gestures. 

![](https://i.gyazo.com/6a60206a657628298338f150d009926c.gif)

[Official Spatial Target Documentation](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center/WidgetSpatialTarget.html)
| [Supported Devices](https://library.vuforia.com/articles/Solution/vuforia-fusion-supported-devices.html)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Spatial Target Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `istracked` | boolean | Tracked | Is true when the camera has recognized the image target. |
| `enablescalegesture` | boolean | Enable Scale Gesture | Enables the scale gesture. This changes the size of the scene. |
| `enabletranslategesture` | boolean | Enable Pan Gesture | Enables the pan gesture. This allows the user to move the scene around. |
| `enablerotategesture` | boolean | Enable Rotate Gesture | Enables the rotate gesture. With two fingers, the user can rotate the scene. |

### Widget Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `x` | number | X | The X coordinate. |
| `y` | number | Y | The Y coordinate. |

## ![services icon](https://placehold.it/15/912F46/000000?text=+) Services

| Service | Name | Description | 
| :--- | :--- | :--- | 
| `resetGesture` | Reset Gesture Changes | Calling this service resets the spatial target to it's default settings. |

## ![events icon](https://placehold.it/15/F1B434/000000?text=+) Events

| Event | Name | Description | 
| :--- | :--- | :--- | 
| `trackingacquired` | Tracking Acquired | Fired when the image is recognized by the camera. |
| `trackinglost` | Tracking Lost | Fired when the camera no longer recognizes the image. |

---