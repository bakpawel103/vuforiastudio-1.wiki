The Camera widget allow you to take screenshots out of the Experience, if you want with or without Augmentations.
<br>*Only available in 3D Eyewear Experiences*

[Official Camera Widget Documentation](http://support.ptc.com/help/vuforia/studio/en/#page/Studio_Help_Center%2FWidget3DCamera.html)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Camera Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `isAugmentationsHidden` | boolean | Hide 3D Augmentations | When selected, 3D augmentations for the screenshot are hidden. |
| `image` | string | Image Data | A base64-encoded string (text) of the resulting JPEG image taken by the camera. |
| `imageUrl` | string | Image URL | Wraps the image data above into a hyperlink which can be embedded in a web page, or bound as the Resource of a 3D Image widget. |

## ![services icon](https://placehold.it/15/912F46/000000?text=+) Services

| Service | Name | Description | 
| :--- | :--- | :--- | 
| `takePicture` | Take Picture | Calling this service create a screenshot. |

## ![events icon](https://placehold.it/15/F1B434/000000?text=+) Events

| Event | Name | Description | 
| :--- | :--- | :--- | 
| `pictureTaken` | Picture Taken | Triggered when the picture is taken. |
| `userCanceled` | User Canceled | Triggered when a user cancels the camera. |

---