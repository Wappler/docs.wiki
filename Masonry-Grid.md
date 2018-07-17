You know it can be a real problem to create a layout based on columns when you are using elements with different heights in each row. You can see that the elements are not properly aligned. This is where the app connect masonry is really helpful.
You can use App Connect Masonry with static or dynamic content.

### Masonry with Static Content 
We added App Connect and Bootstrap 4 on our page and built a simple layout with a row and columns with images. As you can see they don't look good because of the different heights:

![](https://github.com/Wappler/docs/blob/master/img/masonry_1.jpg)

We select the parent element which wraps our columns. In our case, this is the Bootstrap 4 Row(1) and then we click the Make Masonry button(2):

![](https://github.com/Wappler/docs/blob/master/img/masonry_2.jpg)

In the expression field we enter '1' - this is because we are using a static layout, and not dynamic images from a database:

![](https://github.com/Wappler/docs/blob/master/img/masonry_3.jpg)

We enable the animation options. This way the elements get nicely animated on resize:

![](https://github.com/Wappler/docs/blob/master/img/masonry_4.jpg)

Then we setup the columns of the masonry grid for different screens. Just enter the number of the columns which you need for small, medium, large and extra large screens:

![](https://github.com/Wappler/docs/blob/master/img/masonry_5.jpg)

Do the same for gutter options. Here we enter 10 as a default value and leave the rest empty, so that gutter size of 10px will be applied to all of them:

![](https://github.com/Wappler/docs/blob/master/img/masonry_6.jpg)

You can see the results in Design View:

![](https://github.com/Wappler/docs/blob/master/img/masonry_7.jpg)

### Masonry with Dynamic Content 

If you are using a dynamic data source to show images on the page - the same problem appears when the images have different heights:

![](https://github.com/Wappler/docs/blob/master/img/masonry_8.jpg)

Select the repeat children component in the app structure:

![](https://github.com/Wappler/docs/blob/master/img/masonry_9.jpg)

And then click Make Masonry:

![](https://github.com/Wappler/docs/blob/master/img/masonry_10.jpg)

We enable the animation options. This way the elements get nicely animated on resize:

![](https://github.com/Wappler/docs/blob/master/img/masonry_11.jpg)

Then we setup the columns of the masonry grid for different screens. Just enter the number of the columns which you need for small, medium, large and extra large screens:

![](https://github.com/Wappler/docs/blob/master/img/masonry_12.jpg)

Do the same for gutter options. Here we enter 15 as a default value and leave the rest empty, so that gutter size of 15px will be applied to all of them:

![](https://github.com/Wappler/docs/blob/master/img/masonry_13.jpg)

You can see the results in Design View:

![](https://github.com/Wappler/docs/blob/master/img/masonry_14.jpg)