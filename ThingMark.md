## ThingMark

A ThingMark functions similar to an image target, but also is a uniquely identifiable market that is universally recognizable by the Vuforia View app. It's used as a tracking method of the AR experience. This means that all 3D widgets in the scene are relative to the position of the target.

![](https://i.gyazo.com/780dd12492166bfe64ac93654e3f3fb3.gif)

[Official ThingMark Documentation](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center%2FWidget3DMarker.html%23)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### ThingMark Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `markerId` | string | ThingMark | This is the ThingMark ID. |
| `width` | number | Marker Width | This is the width of the marker. |
| `trackingIndicator` | boolean | Display Tracking Indicator | If true, it shows a green tracking outline of the marker when tracking. |
| `istracked` | boolean | Tracked | Is true when the camera has recognized the ThingMark. |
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
| `trackingacquired` | Tracking Acquired | Fired when the object is recognized by the camera. |
| `trackinglost` | Tracking Lost | Fired when the camera no longer recognizes the object. |

---