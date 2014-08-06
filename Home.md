# ImageCloud
## Description
ImageCloud is a jQuery plug-in based on Google's Doodle designed for the Christmas holidays on 2010. "Basically" it was a bunch of frames with images that, when you mouse over, grow to their real size:
![Original Google Doodle 2010](http://alvaromontoro.com/jquery/imageCloud/upload/doodle.png)
I saw it and I said to myself "Wow! This is pretty cool"... and it seems that I was not the only thinking that (You can watch videos on Youtube from people that liked it too). I also thought, it would be great to have something like that on my Web site, so I started looking for it online, but I didn't find anything online. So I decided to do it myself :)
ImageCloud, takes all the images within a DIV tag (it could be any other though) and creates random smaller frames that grow when the mouse goes over them, and shrink when the mouse goes out. This frames are randomly positioned so you get a different imageCloud every time that you reload the page!
Although it is fully functional and working, it is far from finished yet (I wished it looked exactly like the Google Doodle). There are still a lot of things to develop, so if you decide to use it, I will really appreciate if you send me a message with any bug or thing that you notice.
## Options
The imageCLoud plug-in is highly customizable. You can provide different parameters:
* Width: Number. It sets the width of the area where the image will be displayed. Default value: 600px.
* Height: Number. It sets the height of the area where the image will be displayed. Default value: 400px.
* Color: Color type. This is the border color for the images. Default value: #800000 (dark red).
* Link: true|false. If sets to true, then the images will link to the page indicated in the title. Default value: false
* Speed: Number. It indicated the speed of the effect; a lower value means a faster effect. Default value: 200.
* BorderSize: Number. It is the size of the border in pixels. DEfault value: 6.
* BorderStyle: Border-style type (solid|dotted|dashed|inset|...). Default value: "solid".
* BorderRadius: Number. Makes the frame border round (similar to border-radius, oesn't work in IE). Default value: 0.
