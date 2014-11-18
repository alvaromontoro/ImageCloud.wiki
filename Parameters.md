The imageCloud plug-in is highly customizable, and provides de user with many different parameters to get the desired effect:

| Parameter | Type | Default Value | Description |
|-----------|------|---------------|-------------|
| width | Numeric | 600 | It sets the width of the area where the image will be displayed. It is defined in pixels. |
| height | Numeric | 400 | It sets the height of the area where the image will be displayed. It is defined in pixels. |
| color| Color Type | #cc0000 | This is the border color for the images. Examples of correct values: "#ff00ff", "#ccc", "rgb(128,128,0)", etc. |
| link | Boolean | false | If sets to true, then the images will link to the page indicated in the title attribute. |
| speed | Numeric | 200 | It indicated the speed of the effect in milliseconds; a lower value means a faster effect. |
| borderSize | Numeric | 6 | It is the size of the box border in pixels. |
| borderStyle | Border-style Type | solid | Defines the border style that the generated boxes will have. It is a border-style type (solid|dotted|dashed|inset|...). |
| borderRadius | Numeric | 0 | Makes the frame border rounded (similar to border-radius, it doesn't work in older versions of IE). |
| boxWidth | Numeric | -1 | If a positive number is provided, all the images will have the same specified width. |
| boxHeight | Numeric | -1 | If a positive number is provided, all the images will have the same specified height. |
| random | Numeric | true | If set to true, the boxes will start displaying from a random location in the frame; If set to false, the pictures will start displaying from the top-left corner. |

If you set the "imagecloud" class to the box that contains the images, all the default values will be applied. If you want to modify them, you'll have to make a JavaScript call to the imageCloud function and specify the values that you want to change:

````
<script type="text/javascript">
	$(document).ready(function() {
		$("#myImageCloud").imageCloud({
			width: 500,
			height: 500,
			color: '#aabb44',
			link: true,
			speed: 150,
			borderSize: 3,
			borderStyle: "groove",
			borderRadius: 3
		});
	});
</script>

<div id="myImageCloud">
	<img src="..." width="..." height="..." title="http://www.alvaromontoro.com" />
	<img src="..." width="..." height="..." title="http://www.improvedin.com" />
	...
</div>
````

[Visit this demo page](http://alvaromontoro.com/jquery/imageCloud/demos/demo_custom.html) that will allow you to check how changing the different values would affect the animation.

You may have noticed already that not only the pictures are displayed at random positions, with random sizes, but also the part of the picture that is shown changes every time that the page is loaded. This may be inconvenient in some cases as the displayed area may not be of interest.

Wouldn't it be great to be able to choose the size of the picture and the part that would be displayed? You can do that too! Apart from the parameters listed above, there are four attributes that can be set in the images and that turn imageCloud into an even more porwerful tool:

 * **data-width**: width of the generated picture (in pixels).
 * **data-height**: height of the generated picture (in pixels).
 * **data-posx**: the top position of the area that you want to display from the image (in pixels). It only works if data-posy is specified too, and both are positive numbers.
 * **data-posy**: the left position of the area that you want to display from the image (in pixels). It only works if data-posx is specified too and both are positive numbers

For example, imagine that we have this picture of a woman riding a horse, and we want to make sure that we display it with the same size and the same area every single time. For that we need to identify the size of the area to be shown (width and height), and the top corner of it within the picture (posx and posy):

>![Example of the data- attributes](http://www.alvaromontoro.com/jquery/imageCloud/images/example.png)

So if we add the attributes `data-width="93" data-height="115" data-posx="98" data-posy="38"` to the image, the generated picture will always be the same.

You can [see an example of the use of these attributes on this demo page](http://alvaromontoro.com/jquery/imageCloud/demos/demo_defined.html). Notice that even when you reload the page, the displayed area is always the same.