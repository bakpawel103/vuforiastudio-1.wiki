## 3D Button Widget

> Note: Only available in 3D Eyewear experiences.

The 3D button acts as a button in the 3D environment. 

![](https://i.gyazo.com/360bbdfe4fed65626b2f09a47f573b9a.gif)

[Official 3D Button Documentation](https://support.ptc.com/help/vuforia/studio/en/#page/Studio_Help_Center%2FWidget3DButton.html%23)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Button Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `text` | string | Text | Change the text of the label. |
| `src` | string | Resource | Path to the image. This replaces the text. |
| `height` | number | Height | Change the button height in Meters. |
| `width` | number | Width | Change the button width in Meters |
| `fontColor` | string | Font Color | Changes the text color. Change the color by `rgb(255,255,255);` or `rgba(255,255,255, 1);` or `#FFFFFF`. |
| `buttonColor` | string | Button Color | Changes the button color. Change the color by `rgb(255,255,255);` or `rgba(255,255,255, 1);` or `#FFFFFF`. |

### Widget Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `x` | number | X | The X coordinate. |
| `y` | number | Y | The Y coordinate. |
| `z` | number | Z | The Z coordinate. |
| `rx` | number | X | The X rotation. |
| `ry` | number | Y | The Y rotation. |
| `rz` | number | Z | The Z rotation. |
| `visible` | boolean | Visible | Changes the visibility depending on the given value.  |

## ![events icon](https://placehold.it/15/F1B434/000000?text=+) Events

| Event | Name | Description | 
| :--- | :--- | :--- | 
| `click` | Click | Fired when the user interacts with the button by clicking/touching on it. |

---