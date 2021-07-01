## General

### On Start Function

**Syntax:**
```js
$scope.$on("$ionicView.afterEnter", function (event) {
  //Autostart function
});
```

**Example:**
```js
$scope.$on("$ionicView.afterEnter", function (event) {
  $scope.view.wdg['label-1'].text = "View Loaded";
});
```
---

### Timeout Function

If you want something to happen after some time passes. You can put your code within a timeout function.

A timeout function gets called after the milliseconds stated afterwards. If you want the function to fire after 1 second pass, set the milliseconds to 1000.

**Syntax:**
```js
$timeout(function() {

}, 1000);
```

**Example:**
```js
$timeout(function() {
  console.log("Using Javascript is really cool!");
}, 1000);
```
[Offical AngularJS Documenation](https://code.angularjs.org/1.5.3/docs/api/ng/service/$timeout)

---

### Change Application Parameters
You're able to get and set the global parameters that you've defined in the [application parameters pane](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center/AppAndDevicePropPanel.html).

**Syntax:**
```js
$scope.app.params['parameterName'] = ""; 
```

**Example:**
```js
$scope.app.params['nextButtonActive'] = true; 
```



## Widgets

### Change Properties
You're able to change the widget properties via the following syntax. You need to define the Studio ID in the first brackets and seen in the example.

**Syntax:**
```js
$scope.view.wdg['studioID']['propertyName'] = ""; 
```

**Example:**
```js
$scope.view.wdg['model-1']['visible'] = true;
```

### Call Widget Services
You can call services of widgets that support a specific event (see widget doc for more information) by built in API. Once called, it will fire that service.

**Syntax:**
```js
twx.app.fn.triggerWidgetService(widgetId, serviceName);
```

**Example:**
```js
twx.app.fn.triggerWidgetService('audio-1', 'play');
```

### Trigger Widget Events
You can trigger events of widgets that support a specific event (see widget doc for more information) by built in API. Once called, it will emit that event.

**Syntax:**
```js
twx.app.fn.triggerStudioEvent(widgetId, serviceName);
```

**Example:**
```js
twx.app.fn.triggerStudioEvent('button-1', 'click');
```

---

### Functions
You're able to add a Javascript function to any widget that has an event. For that you need to setup a Javascript function and match the name in the inspector. Below you'll find an example with a button click event.

**Syntax:**
```js
$scope.eventFunction = function () {

};
```

**Example:**
```js
$scope.buttonPress = function () {
  $scope.view.wdg['button-1']['disabled'] = false;  
};
```

![](img/Click-Event.gif)

---

## ThingWorx

### Data Services

### Trigger Data Service
You're able to trigger all added *External Data* Services

**Syntax:**
```js
twx.app.fn.triggerDataService(thingName, dataServiceName, inputData)
```

**Example:**
```js
twx.app.fn.triggerDataService("Raspberry-Pi", "setName", {'name':'Model B+'});
```

### Listen on Data Service Events
You're able to listen on the Events of Data Services. Available are `serviceInvokeComplete` and `serviceFailure`

**Syntax:**
```js
$scope.$on('dataServiceName.serviceInvokeComplete', function(evt, arg) {

});
```

**Example:**
```js
$scope.$on('WindchillPartQueryJSON.serviceInvokeComplete', function(evt, arg) {
  let data = twx.app.mdl["Extractor"].svc["WindchillPartQueryJSON"].data;
  $scope.view.wdg['label-1'].text = data.parts;
});
```

Should still be added: Where do I find the 3dcontainerName.js?


$scope.$on('newStep', function(evt, arg) {
  // $scope.setWidgetProp( "Label-1", "text", arg);  
  console.log(evt);
});

`$scope, $element, $attrs, $injector, $sce, $timeout, $http, $ionicPopup, and $ionicPopover`

