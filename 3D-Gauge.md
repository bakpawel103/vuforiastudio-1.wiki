## 3D Gauge Widget
The gauge allows you to visualize a value as a gauge in the 3D environment.

![](https://i.gyazo.com/e2ccc959c06844dcea440a2218e89861.gif)

[Official 3D Gauge Widget Documentation](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center/Widget3DSensor.html)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### 3D Gauge Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `src` | string | Resource | Path to the background gauge icon. There are different presets in Studio to choose from. |
| `font` | string | Font | Name of the font you want to use. Because Studio creates a HTML5 canvas you need to use a custom font in the experience before to let them work. To import custom font see CSS-101 |
| `fontsize` | string | Font Size | Size of the font used on the canvas/image of the gauge |
| `textattrs` | string | Text Attributes | Here you can add text color(fill), stroke/outline color(stroke), decoration and CSS(svg) properties |
| `enableStateFormatting` | boolean | Enable State-Based Formatting | If enabled you could use style definitions of Thingworx. This needs a property of the 3D Gauge itself which become the value like 50°C. (default the `text` property) and a State Definition defined in Thingworx, like predefined one "SimpleAlarm" |
| `stateFormatValue` | string | Dependent Field | Own widget property which becomes the value to result in a style change (default `text`) |
| `stateFormat` | boolean | State Definition | Select here the State Definition defined in Thingworx. This will change default Gauge SVG colors <br><ul><li>Background Color -> Gauge Background</li><li>Foreground -> Gauge Icon and Text color</li><li>Line Color -> Text stroke color</li></ul> |
| `textx` | number | X coord of Text w/r/t Canvas | The value same like pixel where on the on the X axis of canvas (starting on top left side) the text should be placed |
| `texty` | number | Y coord of Text w/r/t Canvas | The value same like pixel where on the on the Y axis of canvas (starting on top left side) the text should be placed |
| `imagex` | number | X coord of Image w/r/t Canvas | The value same like pixel where on the on the X axis of canvas (starting on top left side) the resource image should be placed |
| `imagey` | number | Y coord of Image w/r/t Canvas | The value same like pixel where on the on the Y axis of canvas (starting on top left side) the resource image should be placed |
| `canvasgrowthoverride` | string | Canvas Growth Override | This value will set or override the property `canvasheight` and `canvaswidth` depends on the four input parameter. <br><ul><li>`image+text` (depends if image or text changing during runtime the bigger value will override the canvas height or width)</li><li>`text` (change the size of the canvas only if text gets bigger/smaller)</li><li>`image` (change the size of the canvas only if image gets bigger/smaller</li><li>`canvas` (use the the size defined by properties `canvasheight` and `canvaswidth`</li></ul> |
| `canvasheight` | number | Canvas Height | Defines the height of the HTML5 canvas used by 3D Gauge (only used if `canvasgrowthoverride` is set to `canvas` |
| `canvaswidth` | number | Canvas Width | Defines the width of the HTML5 canvas used by 3D Gauge (only used if `canvasgrowthoverride` is set to `canvas` |
| `height` | number | Height | Beside `scale` there is a value for the height in meter for how big the 3D widget is. (keep in mind this value is manipulated by the `scale` property) |
| `width` | number | Width | Beside `scale` there is a value for the width in meter for how big the 3D widget is. (keep in mind this value is manipulated by the `scale` property) |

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

---