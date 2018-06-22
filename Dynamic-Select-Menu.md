Creating a dynamic select menu is really easy with Wappler. 

First you just need to [create a server action, which pulls the dynamic action from your database.](https://github.com/Wappler/docs/wiki/Creating-Database-Queries)
After you create the query open the App Connect panel and add new component:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_1.jpg)

Open Data:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_2.jpg)

Select Server Connect: 

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_3.jpg)

And then click the select server action button:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_4.jpg)

Select the server action containing your database query:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_5.jpg)

We have a form on our page - that's where we are going to insert our select menu. Right click the form:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_6.jpg)

Open Forms:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_7.jpg)

And add Select Form Group:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_8.jpg)

This adds a static select menu, with a few dummy options:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_9.jpg)

We remove the default dummy options, as we won't need them:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_10.jpg)

Then we need to select the data source for the dynamic select. Click the dynamic data button:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_11.jpg)

Under the server connect component > data select your database query:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_12.jpg)

Then, select the text to be displayed in the select:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_13.jpg)

Select the binding which you need to show here:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_14.jpg)

And finally we select the option value:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_15.jpg)

Click the binding and then the click the select button:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_16.jpg)

Save your page and you are done! Now you have a dynamic select menu, which lists the records from your database table:

![](https://github.com/Wappler/docs/blob/master/img/dyn_select_17.jpg)
