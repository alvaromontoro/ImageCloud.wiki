ImageCloud is super-easy to use. You only need three things:

 * jQuery.
 * The imageCloud plug-in.
 * Some images to create the gallery.

Once that you have included the jQuery library and the imageCloud plug-in into your web page, place all your images into a div (other containers will work too), and add the class "imagecloud" to it. It really is that simple!
````
<div class="imagecloud">
	<img src="./upload/cloud1.jpg"  width="350" height="250" alt="1"  />
	<img src="./upload/cloud2.jpg"  width="200" height="300" alt="2"  />
	<img src="./upload/cloud3.jpg"  width="300" height="200" alt="3"  />
	<img src="./upload/cloud4.jpg"  width="200" height="300" alt="4"  />
	<img src="./upload/cloud5.jpg"  width="250" height="175" alt="5"  />
	<img src="./upload/cloud6.jpg"  width="250" height="200" alt="6"  />
	<img src="./upload/cloud7.jpg"  width="300" height="225" alt="7"  />
	<img src="./upload/cloud8.jpg"  width="300" height="200" alt="8"  />
	<img src="./upload/cloud9.jpg"  width="300" height="200" alt="9"  />
	<img src="./upload/cloud10.jpg" width="300" height="225" alt="10" />
	<img src="./upload/cloud11.jpg" width="300" height="225" alt="11" />
	<img src="./upload/cloud12.jpg" width="250" height="150" alt="12" />
</div>
````
>**Important**: Notice how all the images have the `width` and `height` attributes defined. Webkit powered browsers (ie: Chrome and Safari) need those attributes set for imageCloud to work properly.

You can [open an example on the plugin site by clicking here](http://www.alvaromontoro.com/jquery/imageCloud/demos/demo_simple.html). Reload the page and see how the pictures are placed in different locations every time the page loads, also the pictures will have different sizes and each time a different part will be displayed.

There is a second way of starting the imageCloud plugin without adding the "imagecloud" class. It is by calling it directly on Javascript:

````
$("#myImageCloud").imageCloud();
````

You can see a list of the available modifiers and parameters in the Parameters section of this wiki.