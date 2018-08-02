You can use JSON files on your server as a data source for your pages.

First in app structure select App and add new component:

![](https://github.com/Wappler/docs/blob/master/img/json_1.jpg)

Open Data:

![](https://github.com/Wappler/docs/blob/master/img/json_2.jpg)

And select JSON Data Source:

![](https://github.com/Wappler/docs/blob/master/img/json_3.jpg)

In the properties panel browse to your JSON file and select it:

![](https://github.com/Wappler/docs/blob/master/img/json_4.jpg)

![](https://github.com/Wappler/docs/blob/master/img/json_5.jpg)

You can now use this JSON Data Source as a source for your repeat regions, you can create a dynamic table or use it as a source for the data view component - just the same way as this is done with the Database Queries.

We will create a repeat region and bind some data to repeat on the page. We'd like to repeat a column with a paragraph, so we select the row(1) and click the make repeat children button(2):

![](https://github.com/Wappler/docs/blob/master/img/json_6.jpg)

Select an expression for the repeat region:

![](https://github.com/Wappler/docs/blob/master/img/json_7.jpg)

This is the repeating object of your JSON file. In our case we select the data object:

![](https://github.com/Wappler/docs/blob/master/img/json_8.jpg)

On the page you can see the column with static data is repeated as many times as the records are in the JSON file. Double click inside it, select the static text and click the dynamic data button:

![](https://github.com/Wappler/docs/blob/master/img/json_9.jpg)

Select the binding you want to insert and click the select button:

![](https://github.com/Wappler/docs/blob/master/img/json_10.jpg)

And you are done. The data is displayed on your page:

![](https://github.com/Wappler/docs/blob/master/img/json_11.jpg)