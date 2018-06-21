Dynamic attributes in Wappler give you powerful option for dynamically binding attributes like - image sources, href attributes, names, input values etc. as well as show/hide or disable elements on the page, based on specific dynamic condition. 

### Binding dynamic image source

In order to bind a dynamic image source, first you need to add an image on your page. We have a repeat region, which we created from a database query. We right click the element we are repeating:

![](https://github.com/Wappler/docs/blob/master/img/imgsrc_1.jpg)

Open Basic:

![](https://github.com/Wappler/docs/blob/master/img/imgsrc_2.jpg)

And add an image:

![](https://github.com/Wappler/docs/blob/master/img/imgsrc_3.jpg)

Then select the image and in the properties panel add new dynamic attribute:

![](https://github.com/Wappler/docs/blob/master/img/imgsrc_4.jpg)

Open Images:

![](https://github.com/Wappler/docs/blob/master/img/imgsrc_5.jpg)

Select Image Source:

![](https://github.com/Wappler/docs/blob/master/img/imgsrc_6.jpg)

And then click the dynamic data picker button for the image source:

![](https://github.com/Wappler/docs/blob/master/img/imgsrc_7.jpg)

If in your database you store the path to your image, just select Field(1) and click the binding, which returns your image path(2):

![](https://github.com/Wappler/docs/blob/master/img/imgsrc_8.jpg)

If in your database you store only the image name and you have to manually enter the path to the image location - select Template and manually enter the path to your images:

![](https://github.com/Wappler/docs/blob/master/img/imgsrc_9.jpg)

Then click after the path you entered, and select the binding which returns your image name:

![](https://github.com/Wappler/docs/blob/master/img/imgsrc_10.jpg)

Click select and you are done. You can see your images rendered in Design View:

![](https://github.com/Wappler/docs/blob/master/img/imgsrc_11.jpg)

### Binding dynamic href / Creating Dynamic Link

