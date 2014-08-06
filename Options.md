The imageCLoud plug-in is highly customizable. You can provide different parameters:

* **Width**: Number. It sets the width of the area where the image will be displayed. Default value: 600px.
* **Height**: Number. It sets the height of the area where the image will be displayed. Default value: 400px.
* **Color**: Color type. This is the border color for the images, it can be any color format (i.e.: #444, #304050, rgb(100,150,200), etc). Default value: #800000 (dark red).
* **Link**: true|false. If sets to true, then the images will link to the page indicated in the title. Default value: false.
* **Speed**: Number. It indicated the speed of the effect; a lower value means a faster effect, a higher value will result in a slower effect. Default value: 200.
* **BorderSize**: Number. It is the size of the border in pixels. Default value: 6.
* **BorderStyle**: Border-style type (solid|dotted|dashed|inset|...). Default value: "solid".
* **BorderRadius**: Number. Makes the frame border round (similar to border-radius, doesn't work in all versions of IE). Default value: 0.

An example on how to create an imageCloud on your code:

```
<script type="text/javascript">
    $(document).ready(function() {
       $("#Div1").imageCloud({
          width: 600,
          height: 400,
          color: '#aabb44',
          link: true,
          speed: 150,
          borderSize: 3,
          borderStyle: "groove",
          borderRadius: 3
       });
    });
 </script>

 <div id="Div1">
    <img src="..." width="..." height="..." title="http://www.alvaromontoro.com" />
    <img src="..." width="..." height="..." title="http://www.muzaw.com" />
    ...
 </div> 
```