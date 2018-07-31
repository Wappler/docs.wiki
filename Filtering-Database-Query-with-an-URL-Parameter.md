If you don't know how to define an URL parameter on your page, [please check this tutorial.](https://github.com/Wappler/docs/blob/master/img/url_filter_1.jpg) as you will need this later.

First, we need to create a server action. Open the server connect panel and click the add new button:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_1.jpg)

We call it product_details:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_2.jpg)

Then right click GET under Globals menu:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_3.jpg)

Add variable:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_4.jpg)

This variable will be used to filter our database query. Let's call it: productid (NOTE - it needs to be lowercase).

![](https://github.com/Wappler/docs/blob/master/img/url_filter_5.jpg)

Right click steps:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_6.jpg)

Open database actions menu:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_7.jpg)

Add a database connection:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_8.jpg)

Load your database connection, or create one if you have not defined one yet. Then right click the database connection step:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_9.jpg)

Open the database actions menu:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_10.jpg)

And add database query:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_11.jpg)

Open the query options:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_12.jpg)

Add your database table:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_13.jpg)

Then add the database table columns you need:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_14.jpg)

Open the conditions tab:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_15.jpg)

And select the column you want to filter your database query by:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_16.jpg)

Select the equal operator:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_17.jpg)

And click the dynamic data picker for the filter value:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_18.jpg)

Select the GET variable we created - productid:

![](https://github.com/Wappler/docs/blob/master/img/url_filter_19.jpg)
