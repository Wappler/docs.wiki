Open your HTML file, and add App Connect and Bootstrap 4 frameworks to your page. Please check the [How To Guide](https://github.com/Wappler/docs/wiki/How-to-Guides) of the documentation to see how to include them.

First, let's add a container. Containers are the most basic layout element in Bootstrap and are required when using its grid system. Click on the add element button on your page:

![](https://github.com/Wappler/docs/blob/master/img/bs4_1.jpg)

Select Container:

![](https://github.com/Wappler/docs/blob/master/img/bs4_2.jpg)

Then, click the insert inside button:

![](https://github.com/Wappler/docs/blob/master/img/bs4_3.jpg)

The smart insert element dialog suggests you the most suitable elements to add inside the container. In order to create a multi-column layout using the Bootstrap grid, we should add a row inside the container:

![](https://github.com/Wappler/docs/blob/master/img/bs4_4.jpg)

Then, inside the row we should nest the columns. Click the add inside button:

![](https://github.com/Wappler/docs/blob/master/img/bs4_5.jpg)

And select column:

![](https://github.com/Wappler/docs/blob/master/img/bs4_6.jpg)

And now we have the column inserted in the row, on our page. You can see the column bot on the page, and in the App Structure Tree. Select it by clicking it either in Design view or in the App Structure tree:

![](https://github.com/Wappler/docs/blob/master/img/bs4_8.jpg)

In order to change the default column size check the properties inspector and under Column Properties (1) you will see the Column Sizing options (2). Here you can assign different column sizes for all device sizes or define a specific size for each of them: 

![](https://github.com/Wappler/docs/blob/master/img/bs4_13.jpg)

We set the default size to 12. This means that if no specific size is defined for any of the screen sizes the column will always take 100% of the row width:

![](https://github.com/Wappler/docs/blob/master/img/bs4_9.jpg)

However we want to have the column width to change on tablet devices. Click the tablet size:

![](https://github.com/Wappler/docs/blob/master/img/bs4_10.jpg)

And change the size to 6:

![](https://github.com/Wappler/docs/blob/master/img/bs4_11.jpg)

We do the same for the large devices, such as laptops and computers but set the size to 4 for them:

![](https://github.com/Wappler/docs/blob/master/img/bs4_12.jpg)
