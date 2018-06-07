After you created your database query let's bind the data on your page.
First you need to add the server action containing your database query to your page. Select App in the App Structure and click the add new component button:

![](https://github.com/Wappler/docs/blob/master/img/bind_1.jpg)

Open the Data category:

![](https://github.com/Wappler/docs/blob/master/img/bind_2.jpg)

And select Server Connect component:

![](https://github.com/Wappler/docs/blob/master/img/bind_3.jpg)

Once you add it, select your server action:

![](https://github.com/Wappler/docs/blob/master/img/bind_4.jpg)

The Server Action picker appears. It shows the server actions defined for your site. Click your server action containing the database query (1) and then click the select button (2):

![](https://github.com/Wappler/docs/blob/master/img/bind_5.jpg)

Now when the page loads, the server action with the data will also be loaded. We need to bind the data on the page, so we can see it. We will create a simple data table, showing the query results. We click add component in a column on the page:

![](https://github.com/Wappler/docs/blob/master/img/bind_6.jpg)

Open the Tables category:

![](https://github.com/Wappler/docs/blob/master/img/bind_7.jpg)

And add a Table:

![](https://github.com/Wappler/docs/blob/master/img/bind_8.jpg)

The table contains some dummy static data. You can see it both in design view and in the app structure. 

![](https://github.com/Wappler/docs/blob/master/img/bind_9.jpg)

We only need one table row, so we remove the rest of them. 
Then, we select Table Body (1) in App Structure and click the Make Repeat Children button (2). Repeat children will repeat the children in a parent>child structure as many times as records are returned by the query. A good example of a parent>child structures are lists (ul/ol), tables (body>row) or any other HTML structure having children elements inside a parent one:

![](https://github.com/Wappler/docs/blob/master/img/bind_10.jpg)

Then, choose an expression for the repeater:

![](https://github.com/Wappler/docs/blob/master/img/bind_11.jpg)

The expression should be the database query in your server action - the one we included on the page. So select the query and then click select.

![](https://github.com/Wappler/docs/blob/master/img/bind_12.jpg)

You see the table rows are repeated as many times as records are returned. Table cells have static data, so let's bind the dynamic data instead. You can do this in two ways - one is to double click in the table cell and select the text:

![](https://github.com/Wappler/docs/blob/master/img/bind_13.jpg)

And then click the dynamic data button:

![](https://github.com/Wappler/docs/blob/master/img/bind_14.jpg)

Then under the repeat component select the binding which you want to insert in this cell:

![](https://github.com/Wappler/docs/blob/master/img/bind_15.jpg)

You can see your data rendered immediately:

![](https://github.com/Wappler/docs/blob/master/img/bind_16.jpg)

The other way is to select the cell in the App Structure, and then use the dynamic data picker for Text:

![](https://github.com/Wappler/docs/blob/master/img/bind_17.jpg)

Then just select the binding you need here, and click Select:

![](https://github.com/Wappler/docs/blob/master/img/bind_18.jpg)

Do this for all of your table cells. Once you finish binding the data, you will see it rendered in Design View:

![](https://github.com/Wappler/docs/blob/master/img/bind_19.jpg)

NEXT: [Learn how format dynamic data](https://github.com/Wappler/docs/wiki/Formatting-Data)