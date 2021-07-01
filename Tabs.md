## Tabs Widget
The Tabs Widget helps if you need multiple containers with many content to clean up your interface and pre sort configurations. It helps also with limited space.

![](img/Tabs-Widget.gif)

[Official Tabs Widget Documentation](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center%2FWidgetTabs.html%23)

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Tabs Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `taborientation` | string | Tab Orientation | Sets if the Tab content is aligned to the right or bottom of the tab button. |
| `tabpadding` | string | Tab Padding | Value for example pixel (px) which generates space inside the widget. It's possible to use it like this: `25px 50px 75px 100px` for top, right, bottom, left padding. |
| `stripclass` | string | Tab Strip Class | Same like HTML class attribute to handel CSS classes. If you want to add more than one class split them with a space "button-positive ion-arrow-up-a". |

### Widget Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `class` | string | Class | Same like HTML class attribute to handel CSS classes. If you want to add more than one class split them with a space "button-positive ion-arrow-up-a". |
| `visible` | boolean | Visible | Changes the visibility depending on the given value.  |
| `margin` | string | Margin | Value for example pixel (px) which generates space around the widget. It's possible to use it like this: `25px 50px 75px 100px` for top, right, bottom, left margin. |

## ![gird actions icon](https://placehold.it/15/8AF2ED/000000?text=+) Tab Actions

| Action Name | Description | 
| :--- | :--- | 
| Add Tab | Adds a **Tab** widget to the **Tabs** and place it in bottom of the last one. |

## ![events icon](https://placehold.it/15/F1B434/000000?text=+) Events

| Event | Name | Description | 
| :--- | :--- | :--- | 
| `clicktab` | Tab Click | Same like the click event of a normal button. |

<br>

---

<br>

## Tab Widget
The Tab widget is a sub widget of the **Tabs** and only creatable with Tab Actions.<br>
*Note: It is not direct possible to change properties dynamically via JS because they don't get a studio ID*

## ![properties icon](https://placehold.it/15/236192/000000?text=+) Properties

### Tab Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `title` | string | Title | This is the name/label shown on the specific tab. |

### Widget Properties
| Property | Type | Name | Description | 
| :--- | :--- | :--- | :--- | 
| `class` | string | Class | Same like HTML class attribute to handel CSS classes. If you want to add more than one class split them with a space "button-positive ion-arrow-up-a". |
| `padding` | string | Padding | Value for example pixel (px) which generates space inside the widget. It's possible to use it like this: `25px 50px 75px 100px` for top, right, bottom, left padding. |

## ![gird actions icon](https://placehold.it/15/8AF2ED/000000?text=+) Tab Actions

| Action Name | Description | 
| :--- | :--- | 
| Add Tab | Adds a **Tab** widget to the **Tabs** and place it in bottom of the last one. |

---