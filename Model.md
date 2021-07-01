## Model Widget
The model widget allows you to add 3D models to your experiences.

[![](https://i.gyazo.com/download/81273191cbd6fbe9d2e35e8db4ab11d5.gif)](https://grabcad.com/library/x-wing-fighter-4)

[Official Model Widget Documentation](https://support.ptc.com/help/vuforia/studio/en/#page/Studio_Help_Center%2FWidget3DModel.html%23)
| [Supported 3D Model Formats](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center/SupportedCADFileFormats.html)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Model Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `src` | string | Resource | Path to the model which is displayed via the model widget. |
| `sequence` | string | Sequence | Path to the animation sequence which is played via the model widget. |
| `currentStep` | number | Current Step | The current step of the animation sequence. |
| `steps` | number | Steps | Total step count of the animation sequence. |
| `playing` | boolean | Playing | Is true when the animation sequence is playing. <br/> (If not, it's `undefined`) |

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

## ![services icon](https://placehold.it/15/912F46/000000?text=+) Services

| Service | Name | Description | 
| :--- | :--- | :--- | 
| `forward` | Forward | Calling this service jumps to the next step of the animation sequence. |
| `play` | Play | Triggers the current step of the animation sequence. |
| `playAll` | PlayAll | Plays all steps of the animation sequence without stopping. |
| `reset` | Reset | Resets all models in the view to the first step. |
| `rewind` | Rewind | Sets the current step to the previous one. |
| `stop` | Stop | This interrupts the current playing step of the animation sequence. |

## ![events icon](https://placehold.it/15/F1B434/000000?text=+) Events

| Event | Name | Description | 
| :--- | :--- | :--- | 
| `playstarted` | Play Started | Fired when ['Play'](#services) or ['Play All'](#services) is fired as a service. |
| `playstopped` | Play Stopped | Fired when the 'Play', 'Play All' or 'Stop' services are fired. |
| `modelLoaded` | Model Loaded | Fired when a model is fully loaded. |
| `click` | Click | Fired when the user interacts with the model by clicking/touching on it. |

---