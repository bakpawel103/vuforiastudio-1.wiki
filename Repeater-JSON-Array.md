# Visualize JSON data in the Repeater Widget
You're relatively easily able to visualize JSON data inside a repeater widget. In this small article you'll see how to visualize a JSON array of names.

We will need to pass on our JSON data into the data property of the repeater and then use an Angular expression to visualize the JSON properties. 

First we need to create an application parameter and [set the parameter](https://github.com/ptc-ar-sharing/vuforiastudio/wiki/Javascript-101#change-application-parameters) to the JSON file in the code like this:
```js

$scope.app.params.repeaterData = [
  {
    "name": "Stone, John"
  },
  {
    "name": "Priya, Ponnappa"
  },
  {
    "name": "nWong, Mia"
  },
  {
    "name": "Stanbrige, Peter"
  },
  {
    "name": "Lee-Walsh, Natalie"
  },
  {
    "name": "Li, Ang"
  }
];
```

Once you set the application parameter, you can bind it to the repeater data property.

<details close>
<summary> JavaScript Alternative </summary>
<br>

This code sets the data property directly of the repeater inside the [`$ionicView.afterEnter`](https://github.com/ptc-ar-sharing/vuforiastudio/wiki/Javascript-101#on-start-function) event which gets fired after the experience finished loading.

```js

$scope.$on("$ionicView.afterEnter", function (event) {
  console.log($scope.view.wdg['repeater-1']);
  $scope.view.wdg['repeater-1']['data'] =[
  {
    "name": "Stone, John"
  },
  {
    "name": "Priya, Ponnappa"
  },
  {
    "name": "nWong, Mia"
  },
  {
    "name": "Stanbrige, Peter"
  },
  {
    "name": "Lee-Walsh, Natalie"
  },
  {
    "name": "Li, Ang"
  }
];
});

```

</details>

![](https://i.gyazo.com/87d9b91f28eef86f28940a5d3bfa3da6.gif)

To visualize the names, we'll have to add a label as a child to the repeater. This is because the repeater repeats everything as a child of it.

![](https://i.gyazo.com/c79d798cd0cc4e1ab81d4b5b8117c49d.gif)

Once the label is added we'll use [Angular interpolation](https://docs.angularjs.org/guide/interpolation) to embed expressions in our text. Once the label is added you have to add the `{{item.name}}` expression to the text property:

![](https://i.gyazo.com/f40ecfb6a5923c8677798f7abc465c36.gif)

Because of the expression the repeater will repeat all the items with the name property with the following result:

![](https://i.gyazo.com/ea227aee7a6ccf688588c3c676cee32e.png)
