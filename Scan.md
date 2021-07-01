The Scan widget allows you to scan QR or bar codes in an Experience.

[Official Scan Widget Documentation](http://support.ptc.com/help/vuforia/studio/en/#page/Studio_Help_Center%2FWidget3DScan.html%23)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Scan Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `isAugmentationsHidden` | boolean | Hide 3D Augmentations | When selected, 3D augmentations for the screenshot are hidden. |
| `scannedValue` | string | Scanned Value | When bound to a widget that includes text, this property displays the value of the barcode or QR code. For example, if a barcode on a computer is scanned, the serial number is displayed. |

### Additional Widget Properties (Mobile)
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `text` | string | Text | The text that is displayed when scan view appears. |
| `class` | string | Class | Here you add CSS classes to change the appearance (like class attribute in HTML) |

## ![services icon](https://placehold.it/15/912F46/000000?text=+) Services

| Service | Name | Description | 
| :--- | :--- | :--- | 
| `startScan` | Start Scan | Invoking this service will start the camera to scan for a code. |
| `stopScan`* | Stop Scan | Invoking this service will stop the camera to scan for a code. |

**Only available in 3D Eyewear Experiences*

## ![events icon](https://placehold.it/15/F1B434/000000?text=+) Events

| Event | Name | Description | 
| :--- | :--- | :--- | 
| `valueacquired` | Value Acquired | Triggered when the scan value is acquired. |
| `usercanceled` | User Canceled | Triggered when a user cancels the scan. |

---