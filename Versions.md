Here there is a list of the different updates and versions that the imageCloud has gone through since I started developing it in January 2011 (and before I published it on Github):

### Version 3.1 (11/16/2014)
* Added "random" option: the initial picture will be in a random location (as opposite to the top-left corner from before). Default value: `true`. If set to `false`, it will work as earlier versions.
* Users can specify the position of the image within the box by using attributes `data-posx` and `data-posy`.
* Better scoped the settings variable (no longer used as a "global")
* Added new demo page (specific for the defined sizes/positions).
* Updated and renamed the minified version.

### Version 3.0 (11/13/2014)
**WARNING: FROM THIS PLUGIN VERSION, IT MAY NOT WORK IN OLDER BROWSERS AS IT NEEDS HTML5 SUPPORT**
* Clean old version
* Replaced the use of JavaScript variables with `data-` attributes.
 * No need to inject JavaScript into the user's page.
 * No need to use _evil eval_.
* Replaced arrays with more readable objects.
* Re-scoped variables, deleted unnecessary variables
* Updated the animation so the active frame is always in front.
* Bug fixes:
 * Move the `numImageClouds` variable to a greater scope so it also works when the plug-in is called in different ways.
 * Fix bug that made all the imageClouds have the same speed.

### Version 2.0 (02/05/2011)
* Uses one DIV with an image inside (instead of one with a background image).
* Does not use the backgroundPosition jQuery plug-in anymore.
* Applies the CSS within the JS file, so the CSS file is no longer required
* Corrects the bug with the background-position in all the cases and all the browsers.
* More options to customize the effect: speed, border size, border style, border radius.
* Reduced to a single file smaller in size.
* A mini-version is included (5K instead of 13K).

### Version 1.0 (01/22/2011)
* Uses one DIV instead of two for displaying the images.
* It uses the [backgroundPosition jQuery plug-in by Alexander Farkas].(http://plugins.jquery.com/project/backgroundPosition-Effect), that fixes the issue of the plug-in in Internet Explorer.
* Corrects some cases of the issue of the image moving one pixel up/left.
* To Do:
    * Add more options (border width, speed...)
    * Fix completly the pixel that the image moves up/left in some cases.
    * Write a better manual.

### Version 0.2 (01/21/2011)
* The first real jQuery version of imageCloud is developed.
* It allows to add imageCloud to any div with images inside, also options can be chosen. Two versions are released: the original file to develop and a mini version.
* To Do:
    * Add more options (border width, speed...).
    * Fix the pixel that the image moves up/left in some cases.
    * Write a better manual.

### Version 0.1 (12/29/2010)
* The first mini version of imageCloud is developed.
* It is not really using jQuery, just a static version.