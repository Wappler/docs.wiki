With Wappler you can create responsive, sortable data tables. First, you need to [create a server action which contains a database query](https://github.com/Wappler/docs/wiki/Creating-Database-Queries) which will be used as a data source.

In App connect panel add new component:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_2.jpg)

Open the data menu:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_3.jpg)

And add server connect component:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_4.jpg)

Then select your server action, which contains the database query:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_5.jpg)

Select the server action and click the select button:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_6.jpg)

We will show you how to store the sort order and direction in URL parameters so that on page refresh they won't get lost. Add new component:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_7.jpg)

Open the state management menu:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_8.jpg)

And add query manager:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_9.jpg)

Then, define the query parameters:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_10.jpg)

Click the add new button:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_11.jpg)

And select add variable:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_12.jpg)

We call this query parameter - sort. It will be used to store the column we sort the table by:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_14.jpg)

Then we add another one:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_15.jpg)

We call it - dir. It will be used to store the sort order (ascending or descending):

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_16.jpg)

Click save:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_17.jpg)

Then select your server action and in the properties panel, under input parameters, select the dynamic data picker for the sort parameter:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_33.jpg)

Pick the sort query parameter we just defined(1) and click save(2):

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_34.jpg)

We do the same for the Dir parameter:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_35.jpg)

Select the dir query parameter for it:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_36.jpg)

And then click the add button, where you want to insert the table:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_18.jpg)

Open the generators menu:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_19.jpg)

And select table generator:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_20.jpg)

Select your data source:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_21.jpg)

This is the database query from your server action:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_22.jpg)

Then, select the table styling options:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_23.jpg)

Enable the sortable headers option. This way your table headers become sortable on click:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_24.jpg)

Select the query manager instance, which we created a few steps back:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_25.jpg)

And set the sort query parameter in the Sort Parameter menu:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_26.jpg)

Then select the dir query parameter in the Order Parameter menu:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_28.jpg)

You can remove columns by selecting them and clicking the remove button. You can also double click the header fields, to edit the text. Click a column number and drag it up/down to rearrange columns:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_29.jpg)

Click Ok in order to insert the table on the page:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_30.jpg)

You can see your table, with sortable headers directly in design view:

![](https://github.com/Wappler/docs/blob/master/img/dyn_tbl_31.jpg)

Select the table in App Structure, then click the Run button if you need to edit it. This will bring the UI so you can edit the options.

