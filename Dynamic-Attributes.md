Dynamic attributes in Wappler give you powerful option for dynamically binding attributes like - image sources, href attributes, names, input values etc., as well as show/hide or disable elements on the page, based on specific dynamic condition. 
* [Dynamic Image Source](#binding-dynamic-image-source)
* [Dynamic Links](#creating-dynamic-link)
* [Dynamic Show/Hide](#showhide-elements-with-dynamic-expressions)
* [Dynamic CSS Classes](#dynamic-css-class)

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

### Creating Dynamic Link

In order to add a dynamic link value you need to select your link/anchor button first, either in design view or in the App Structure:

![](https://github.com/Wappler/docs/blob/master/img/dyn_link_1.jpg)

Then add new dynamic attribute:

![](https://github.com/Wappler/docs/blob/master/img/dyn_link_2.jpg)

Open Links:

![](https://github.com/Wappler/docs/blob/master/img/dyn_link_3.jpg)

And select Link:

![](https://github.com/Wappler/docs/blob/master/img/dyn_link_4.jpg)

Click the dynamic data picker button for the dynamic link value:

![](https://github.com/Wappler/docs/blob/master/img/dyn_link_5.jpg)

If your dynamic binding returns the whole link, then from the drop-down make sure Field is selected(1) and select your binding:

![](https://github.com/Wappler/docs/blob/master/img/dyn_link_6.jpg)

If you need to mix static and dynamic data for the link, i.e. point to a page and pass an URL variable then select Template from the drop-down and enter the static part of your link manually:

![](https://github.com/Wappler/docs/blob/master/img/dyn_link_7.jpg)

Then click after the static link and select your binding:

![](https://github.com/Wappler/docs/blob/master/img/dyn_link_8.jpg)

Click the select button:

![](https://github.com/Wappler/docs/blob/master/img/dyn_link_9.jpg)

And you are done. Now your links in the repeat region are dynamic, and point to the selected record ID:

![](https://github.com/Wappler/docs/blob/master/img/dyn_link_10.jpg)

### Show/Hide Elements with Dynamic Expressions

You can show or hide different elements on the page depending different on dynamic expressions. In our case, we want to show the State drop-down only if the selected country is United States:

![](https://github.com/Wappler/docs/blob/master/img/dyn_show_1.jpg)

Select the element you want to show/hide(1) and add new dynamic attribute(2):

![](https://github.com/Wappler/docs/blob/master/img/dyn_show_2.jpg)

Open Display:

![](https://github.com/Wappler/docs/blob/master/img/dyn_show_3.jpg)

And select Show:

![](https://github.com/Wappler/docs/blob/master/img/dyn_show_4.jpg)

Click the dynamic data picker button, to select when to show the element:

![](https://github.com/Wappler/docs/blob/master/img/dyn_show_5.jpg)

We want the state drop-down to depend on the country drop-down value, so we select value(1) under the country select and then we click the format data button(2):

![](https://github.com/Wappler/docs/blob/master/img/dyn_show_6.jpg)

Right click the country.value expression and click Operation:

![](https://github.com/Wappler/docs/blob/master/img/dyn_show_7.jpg)

Open the operation drop-down(1) and select == (2):

![](https://github.com/Wappler/docs/blob/master/img/dyn_show_8.jpg)

Click the equals to field:

![](https://github.com/Wappler/docs/blob/master/img/dyn_show_9.jpg)

And enter the value, when the state drop-down should be displayed. In our case the value should be - **us**:

![](https://github.com/Wappler/docs/blob/master/img/dyn_show_10.jpg)

Click Select and you are done:

![](https://github.com/Wappler/docs/blob/master/img/dyn_show_11.jpg)

Now the state drop-down will only be displayed, when the country is set to United States:

![](https://github.com/Wappler/docs/blob/master/img/dyn_show_12.jpg)

The same way you can show/hide different elements, defining different expressions.

### Dynamic CSS Class

You can apply different dynamic CSS Classes to your elements, depending on different conditions. In our example we will apply a custom class if a value returned by our database query is less than 5000.

We have a dynamic table, listing our products:

![](https://github.com/Wappler/docs/blob/master/img/dyn_class_1.jpg)

We want to add a custom class to the table row. Select the row:

![](https://github.com/Wappler/docs/blob/master/img/dyn_class_2.jpg)

Add new dynamic attribute:

![](https://github.com/Wappler/docs/blob/master/img/dyn_class_3.jpg)

Open Styling:

![](https://github.com/Wappler/docs/blob/master/img/dyn_class_4.jpg)

And select Class Toggle:

![](https://github.com/Wappler/docs/blob/master/img/dyn_class_5.jpg)

Enter the class name that should be applied:

![](https://github.com/Wappler/docs/blob/master/img/dyn_class_6.jpg)

Then click the dynamic data picker button, to setup the condition:

![](https://github.com/Wappler/docs/blob/master/img/dyn_class_7.jpg)

We select the binding which returns the quantity from our database(1) and then we click the format data button (2):

![](https://github.com/Wappler/docs/blob/master/img/dyn_class_8.jpg)

Right click the expression and select operation:

![](https://github.com/Wappler/docs/blob/master/img/dyn_class_9.jpg)

Open the Operation drop-down and select less than **<**

![](https://github.com/Wappler/docs/blob/master/img/dyn_class_10.jpg)

Enter a value to compare with, in our case we want to check if the quantity is less than 5000:

![](https://github.com/Wappler/docs/blob/master/img/dyn_class_12.jpg)

Click Select and you are done:

![](https://github.com/Wappler/docs/blob/master/img/dyn_class_13.jpg)

You can see our custom class applied to the table rows based on the condition we set. This way you can apply multiple classes based on multiple conditions.

