You can delete database records using the built in Delete Database step in server connect. We will add a delete button to an existing repeat region, which shows the records on our page - so when clicked it will delete the record and refresh the data.

First, create a new server action in server connect panel:

![](https://github.com/Wappler/docs/blob/master/img/delete_1.jpg)

We call it "delete":

![](https://github.com/Wappler/docs/blob/master/img/delete_2.jpg)

Select the server action we just created and right click $_POST under Globals:

![](https://github.com/Wappler/docs/blob/master/img/delete_3.jpg)

Add a variable:

![](https://github.com/Wappler/docs/blob/master/img/delete_4.jpg)

We will use this variable to pass the selected record ID to the delete step. Let's call it "deleteid":

![](https://github.com/Wappler/docs/blob/master/img/delete_5.jpg)

Right click steps:

![](https://github.com/Wappler/docs/blob/master/img/delete_6.jpg)

Open the database actions menu:

![](https://github.com/Wappler/docs/blob/master/img/delete_7.jpg)

And add a database connection:

![](https://github.com/Wappler/docs/blob/master/img/delete_8.jpg)

Select the same connection which you are using for your repeat region on the page:

![](https://github.com/Wappler/docs/blob/master/img/delete_9.jpg)

Then, right click the database connection step:

![](https://github.com/Wappler/docs/blob/master/img/delete_10.jpg)

Open database actions:

![](https://github.com/Wappler/docs/blob/master/img/delete_11.jpg)

And add Database Delete:

![](https://github.com/Wappler/docs/blob/master/img/delete_12.jpg)

Click the Delete Options button:

![](https://github.com/Wappler/docs/blob/master/img/delete_13.jpg)

Select the table, you want to delete records from. Usually it is the same as the one, which you are using for the repeat region on your page:

![](https://github.com/Wappler/docs/blob/master/img/delete_14.jpg)

Select the ID column of your database table:

![](https://github.com/Wappler/docs/blob/master/img/delete_15.jpg)

Set the operator to "equal":

![](https://github.com/Wappler/docs/blob/master/img/delete_16.jpg)

And click the dynamic data picker for its value:

![](https://github.com/Wappler/docs/blob/master/img/delete_17.jpg)

Select the "deleteid" POST Variable(1) which we created and click the select button(2):

![](https://github.com/Wappler/docs/blob/master/img/delete_18.jpg)

Click OK:

![](https://github.com/Wappler/docs/blob/master/img/delete_19.jpg)

Save your server action:

![](https://github.com/Wappler/docs/blob/master/img/delete_20.jpg)

On our page we are using a dynamic table, so we will add another column to it where we will place the delete button. If you are not using dynamic table but just a regular repeat region you can skip the following steps related to adding a new column. 

We select the table in app structure(1) and click the run button(2):

![](https://github.com/Wappler/docs/blob/master/img/delete_21.jpg)

Click the add new column button:

![](https://github.com/Wappler/docs/blob/master/img/delete_22.jpg)

Add a name to it, it will be displayed in the table header:

![](https://github.com/Wappler/docs/blob/master/img/delete_23.jpg)

Click OK:

![](https://github.com/Wappler/docs/blob/master/img/delete_24.jpg)

Here's our new column:

![](https://github.com/Wappler/docs/blob/master/img/delete_25.jpg)