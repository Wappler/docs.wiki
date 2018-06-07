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

