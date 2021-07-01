This article show one way to extend the TML text widget by using shaders. Creating shaders in Vuforia Studio is not easy and might come with a lot of trail and error due to the fact that there's minimal debugging available. With shaders you're able to visually enhance your AR experiences.

## ![](https://placehold.it/16/5BB73B/ffffff?text=+) Getting Started
Shaders in Vuforia Studio are written in GLSL (openGL Shading Language). If you have no previous knowledge about shaders or HLSL, here are some suggestions to get you started:

- [**The Book of Shaders** by Patricio Gonzales & Jen Lowe](https://thebookofshaders.com/01/)
> A good introduction about what a shader is, why they're so fast and painful to create.

- [**Learn OpenGL** by Joey de Vries](https://learnopengl.com/)
> Provides an introduction and information about advanced topics regarding OpenGL.

- [**Render Pipeline Overview OpenGL**](https://www.khronos.org/opengl/wiki/Rendering_Pipeline_Overview)
> An overview regarding the render pipeline. Find more information here regarding vertex and fragment processes.


## ![](https://placehold.it/16/5BB73B/ffffff?text=+) Simple Color Example
As described in the suggested articles we'll need a vertex and a fragment shader. The vertex shader will go through all [vertices](https://www.mathsisfun.com/geometry/vertices-faces-edges.html) of the model and the fragmant shader will color the model how we want to. We need the vertex shader to calculate the positions of what needs to be colored and that's where we'll start.

### Vertex Shader
When defining a shader inside of the TML widget, you will have to create a script tag with the type of `x-shader`. Since we are creating a vertex shader, we also add the `x-vertex` to the type. Underneath you'll find the entire shader. Go through it and see if you understand anything, underneath the shader you'll find an explanation of the entire code.

```js
<script name="color_change" type="x-shader/x-vertex">

  attribute vec3 vertexPosition; 
  attribute vec3 vertexNormal;

  varying vec3 N;
  varying vec4 vertexCoord;

  uniform mat4 modelMatrix;
  uniform mat4 modelViewProjectionMatrix;

  void main() {

    vec4 vp     = vec4(vertexPosition, 1.0);  
    gl_Position = modelViewProjectionMatrix * vp;
    vertexCoord = modelMatrix*vp;  

    // the surface normal vector
    N = vec3(normalize(modelMatrix* vec4(vertexNormal,0.0)));
  }

</script>
```

Firstly we define properties that we'll use in the vertex shader.

The `vertexPosition` and `vertexNormal` are [attribute properties](https://www.opengl.org/sdk/docs/tutorials/ClockworkCoders/attributes.php) from OpenGL. These define the position and normal of the current vertex.

```
  attribute vec3 vertexPosition; 
  attribute vec3 vertexNormal;
```

After that we define two [varying properties](https://www.opengl.org/sdk/docs/tutorials/ClockworkCoders/varying.php) that we can use in the fragment shader. Varying properties can be used between the vertex and fragment shaders.

```
  varying vec3 N;
  varying vec4 vertexCoord;
```

To draw geometry in a 3D environment we'll need to calculate it's matrix. We also need to calculate the view matrix related to the camera.

```
  uniform mat4 modelMatrix;
  uniform mat4 modelViewProjectionMatrix;
```

The main method will be called for all vertices on the model. We calculate the position by taking the vertex position and multiplying it by the matrix. The `gl_Position` is a global variable that is used by the vertex shader. The `vertexCoord` is calculated and is the vertex position relative to the model. 

```js
 void main() {

    vec4 vp     = vec4(vertexPosition, 1.0);  
    gl_Position = modelViewProjectionMatrix * vp;
    vertexCoord = modelMatrix*vp;  

    // the surface normal vector
    N = vec3(normalize(modelMatrix* vec4(vertexNormal,0.0)));
  }
```

Without the vertex shader, the complete shader will not render anything. It needs the position before it can fragment and color the model.

### Fragment Shader
Now the shader knows exactly where to color the model based on the vertex positions. With the fragment shader we can decide what the color will be. In this example we'll just add a static color. 

```js
<script name="color_change" type="x-shader/x-fragment">

  precision mediump float;

// user defined uniforms
uniform float r;
uniform float g;
uniform float b;

  void main() {
     vec4 color  = vec4(r,g,b,1);
     gl_FragColor = color;   
  }
</script>
```

Before we create a fragment shader we have to decide to use a low, medium or high precision float values. Lower precision will mean faster rendering, but lower quality. For us medium precision is fine. (You can use `lowp`, `mediump`, and `highp`)

```js
  precision mediump float;
```

We'll define a few variables that we can change outside of the shader so we change the color on the fly. These will be the `r`, `g`, and `b` uniform variables. 

```js
uniform float r;
uniform float g;
uniform float b;
```

In the main function we'll create a new vector 4 variable with our defined variables. The final pixel color will be set through a global variable called `gl_FragColor`.

```js
  void main() {
     vec4 color  = vec4(r,g,b,1);
     gl_FragColor = color;   
  }
```
### JS Code
The last step is to assign the shader to a model in the scene. You're able to do that with the `$scope.setWidgetProp` function. 

```js
$scope.$on("$ionicView.afterEnter", function (event) {
    $scope.setWidgetProp('model-1', 'shader', 'color_change; r f 1.0; g f 0.0; b f 0.0');  	
});
```

We're using the auto-start function to set the color of our model when the experience is loaded. We'll first set the model name, after the type of the property we're changing (in this case a shader), and afterwards set all the shader properties. To set the properties of a shader we define first the name `color_change;` and afterwards the shader variables: `r f 1.0;`, `g f 1.0;`, and `b f 1.0;`.

When previewing the experience, we can see the model has changed red. 

<details close>
<summary>Full Shader Code Reference</summary>
<br>

```js

<script name="color_change" type="x-shader/x-vertex">

  attribute vec3 vertexPosition; 
  attribute vec3 vertexNormal;

  varying vec3 N;
  varying vec4 vertexCoord;

  uniform mat4 modelMatrix;
  uniform mat4 modelViewProjectionMatrix;

  void main() {

    vec4 vp     = vec4(vertexPosition, 1.0);  
    gl_Position = modelViewProjectionMatrix * vp;
    vertexCoord = modelMatrix*vp;  

    // the surface normal vector
    N = vec3(normalize(modelMatrix* vec4(vertexNormal,0.0)));
  }

</script>

<script name="color_change" type="x-shader/x-fragment">

  precision mediump float;

// user defined uniforms
uniform float r;
uniform float g;
uniform float b;

  void main() {
     vec4 color  = vec4(r,g,b,1);
     gl_FragColor = color;   
  }
</script>

```
</details>
---

#### Disclaimer
This documentation might not be officially supported by technical support of PTC. 