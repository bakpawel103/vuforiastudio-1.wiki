## TML Text Widget
The TML widget is a multi-functional widget that allows you to add HTML/OpenGL/HLSL(DirectX11) code and even create custom widgets.
To keep it short, it is a HTML text box. Everything you wrote into the `Text` property has to follow the syntax of HTML.

[Official TML Text Widget Documentation](http://support.ptc.com/help/vuforia/studio/en/index.html#page/Studio_Help_Center%2FWidgetTMLText.html%23) | [TML Shader Tutorial](https://github.com/ptc-ar-sharing/vuforiastudio/wiki/TML-101---Shaders)

## ![examples icon](https://placehold.it/15/32c13b/000000?text=+) Examples

**Add Widgets/Elements via TML**
```html
<button style="" class="button " twx-native-events="">Scan</button>
```

**Add OpenGL/HLSL via TML**
```html
<script name="YOURSHADERNAME" type="x-shader/x-fragment">
  <!-- Fragment Shader here-->
</script>

<script name="YOURSHADERNAME" type="x-shader/x-vertex">
  <!-- Vertex Shader here-->
</script>
```

**Add JS via TML**
```html
<script>
  var some = "Test";
</script>
```