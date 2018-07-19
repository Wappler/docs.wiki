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