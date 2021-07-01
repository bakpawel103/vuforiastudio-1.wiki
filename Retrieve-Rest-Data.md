This small article shows you how to retrieve rest data via the XMLHttpRequest object. Despite it's name, it can be used to retrieve any type of data, not only XML.

## ![](https://placehold.it/16/5BB73B/ffffff?text=+) Example

Retrieves all timezones inside of Europe on start of the experience.

```js

$scope.$on("$ionicView.afterEnter", function (event) {
  let xhr = new XMLHttpRequest();

  xhr.open('GET', 'http://worldtimeapi.org/api/timezone/Europe');
  xhr.withCredentials = false;  

  xhr.send();

  xhr.onload = function() {
    if (xhr.status != 200) { // analyze HTTP status of the response
      $scope.view.wdg['resultText'].text = xhr.status + " " + xhr.statusText;
    } 
    else { // show the result
      $scope.view.wdg['resultText'].text = xhr.response;
    }
  };
});

```

## ![](https://placehold.it/16/5BB73B/ffffff?text=+) Explanation

We first create subscribe to the [`$ionicView.afterEnter`](https://github.com/ptc-ar-sharing/vuforiastudio/wiki/Javascript-101#on-start-function) event which gets fired after the experience finished loading.
```js
$scope.$on("$ionicView.afterEnter", function (event) {...
```
Afterwards we create a new `XMLHttpRequest` object.
```js
  let xhr = new XMLHttpRequest();
```
Then we open the link and add additional credentials if needed and send the request.
```js
  xhr.open('GET', 'http://worldtimeapi.org/api/timezone/Europe');
  xhr.withCredentials = false;  

  xhr.send();
```
Once sent we can listen to the [`onload`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequestEventTarget/onload) function. Once it's ready we should check if the [HTTP response status](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) is successful. We can put our logic into that, in this case, setting a text with the response.
```js
  xhr.onload = function() {
    if (xhr.status != 200) 
    { 
      //setting the text to the status, if it's not successful.
      $scope.view.wdg['resultText'].text = xhr.status + " " + xhr.statusText;
    } 
    else { 
      //setting the text to the successful response.
      $scope.view.wdg['resultText'].text = xhr.response;
    }
  };
```










## ![](https://placehold.it/16/5BB73B/ffffff?text=+) Moving On
Here are a few more resources that will come in handy trying to retrieve data from a URL:

- [**XMLHttpRequest Examples** by w3schools](https://www.w3schools.com/xml/xml_http.asp)
> Easy to follow practical examples regarding the `XMLHttpRequest` object.

- [**Using XMLHttpRequest** from Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest)
> Extensive examples how to use the `XMLHttpRequest` object.

- [**XMLHttpRequest** from Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest)
> Documentation regarding each property of the the `XMLHttpRequest` object.



