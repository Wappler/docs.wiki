You can add paging to your dynamic data, using the paging generator included in Wappler.
First, you need to create a server action:

![](https://github.com/Wappler/docs/blob/master/img/paging_1.jpg)

And add a name for it. We call it - records_paged:

![](https://github.com/Wappler/docs/blob/master/img/paging_2.jpg)

Right click steps:

![](https://github.com/Wappler/docs/blob/master/img/paging_3.jpg)

Open Database Actions:

![](https://github.com/Wappler/docs/blob/master/img/paging_4.jpg)

Add Database Connection:

![](https://github.com/Wappler/docs/blob/master/img/paging_5.jpg)

Select your database connection or create a new one, if you have not defined one yet:

![](https://github.com/Wappler/docs/blob/master/img/paging_6.jpg)

Then right click database connection step (1) and open the database actions menu (2):

![](https://github.com/Wappler/docs/blob/master/img/paging_7.jpg)

Add Database Paged Query:

![](https://github.com/Wappler/docs/blob/master/img/paging_8.jpg)

Then click the query options button:

![](https://github.com/Wappler/docs/blob/master/img/paging_9.jpg)

Open the add table menu:

![](https://github.com/Wappler/docs/blob/master/img/paging_10.jpg)

And select your database table:

![](https://github.com/Wappler/docs/blob/master/img/paging_11.jpg)

Then select the tables you need and click the add button:

![](https://github.com/Wappler/docs/blob/master/img/paging_12.jpg)

Click Ok when you are done:

![](https://github.com/Wappler/docs/blob/master/img/paging_13.jpg)

Save your server action:

![](https://github.com/Wappler/docs/blob/master/img/paging_14.jpg)

In app structure panel add new component:

![](https://github.com/Wappler/docs/blob/master/img/paging_15.jpg)

Open Data:

![](https://github.com/Wappler/docs/blob/master/img/paging_16.jpg)

And add server connect component:

![](https://github.com/Wappler/docs/blob/master/img/paging_17.jpg)

Then click the select server action button:

![](https://github.com/Wappler/docs/blob/master/img/paging_18.jpg)

Here we select the server action with the paged database query which we just created:

![](https://github.com/Wappler/docs/blob/master/img/paging_19.jpg)

We [add a dynamic table, displaying our records on the page](https://github.com/Wappler/docs/wiki/Dynamic-Sortable-Table). Make sure to select the data object, under database query as an expression for it:

![](https://github.com/Wappler/docs/blob/master/img/paging_20.jpg)

Then, we add new component: 

![](https://github.com/Wappler/docs/blob/master/img/paging_21.jpg)

Open the state management menu:

![](https://github.com/Wappler/docs/blob/master/img/paging_22.jpg)

And add query manager:

![](https://github.com/Wappler/docs/blob/master/img/paging_23.jpg)

We are going to define a query parameter, which will store the current paging state. This way the current page won't be lost on page refresh:

![](https://github.com/Wappler/docs/blob/master/img/paging_24.jpg)

Click the add new button:

![](https://github.com/Wappler/docs/blob/master/img/paging_25.jpg)

Add variable:

![](https://github.com/Wappler/docs/blob/master/img/paging_26.jpg)

Call it offset and click the save button:

![](https://github.com/Wappler/docs/blob/master/img/paging_27.jpg)

Then select the server connect component (1) and click the dynamic data picker for the offset parameter (2):

![](https://github.com/Wappler/docs/blob/master/img/paging_28.jpg)

Bind the query parameter called offset which we just created:

![](https://github.com/Wappler/docs/blob/master/img/paging_29.jpg)

We right click the table, displaying our records:

![](https://github.com/Wappler/docs/blob/master/img/paging_30.jpg)