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

Right click the cell of our new column:

![](https://github.com/Wappler/docs/blob/master/img/delete_26.jpg)

And open the Forms menu:

![](https://github.com/Wappler/docs/blob/master/img/delete_27.jpg)

Add a form:

![](https://github.com/Wappler/docs/blob/master/img/delete_28.jpg)

Set the form method to POST in the properties panel:

![](https://github.com/Wappler/docs/blob/master/img/delete_29.jpg)

Then set the form handler to Server Connect:

![](https://github.com/Wappler/docs/blob/master/img/delete_30.jpg)

Click the Select Server Action Button:

![](https://github.com/Wappler/docs/blob/master/img/delete_31.jpg)

And select the Delete Server Action, which we created:

![](https://github.com/Wappler/docs/blob/master/img/delete_32.jpg)

Now, as our form is ready we need to add a hidden field inside it, which will pass the ID to the server action. Its name/id should be the same as the POST variable which we created in the Delete Server Action - "deleteid".

Right click the form:

![](https://github.com/Wappler/docs/blob/master/img/delete_33.jpg)

Open the Forms menu:

![](https://github.com/Wappler/docs/blob/master/img/delete_34.jpg)

And add text input:

![](https://github.com/Wappler/docs/blob/master/img/delete_35.jpg)

Set its name and ID to "deleteid" (the same as the name of POST variable in the delete server action):

![](https://github.com/Wappler/docs/blob/master/img/delete_36.jpg)

Then, change its type to hidden:

![](https://github.com/Wappler/docs/blob/master/img/delete_37.jpg)

With the hidden field selected, add new dynamic attribute:

![](https://github.com/Wappler/docs/blob/master/img/delete_38.jpg)

Open the input menu:

![](https://github.com/Wappler/docs/blob/master/img/delete_39.jpg)

And select Value:

![](https://github.com/Wappler/docs/blob/master/img/delete_40.jpg)

Click the dynamic data picker for the value:

![](https://github.com/Wappler/docs/blob/master/img/delete_41.jpg)

And select the table ID column:

![](https://github.com/Wappler/docs/blob/master/img/delete_42.jpg)

Our hidden field is properly setup, now let's add a submit button inside the form. Right click the form:

![](https://github.com/Wappler/docs/blob/master/img/delete_43.jpg)

Open the Forms menu:

![](https://github.com/Wappler/docs/blob/master/img/delete_44.jpg)

And add Button:

![](https://github.com/Wappler/docs/blob/master/img/delete_45.jpg)

Change the button type to Submit:

![](https://github.com/Wappler/docs/blob/master/img/delete_46.jpg)

Double click the button in design view and enter the text you need there:

![](https://github.com/Wappler/docs/blob/master/img/delete_47.jpg)

We enter "Delete" as it is a delete button:

![](https://github.com/Wappler/docs/blob/master/img/delete_48.jpg)

You want your users to see when a record is deleted, so you need to reload the data source which shows the data on the page. Right click the form(1) and add new dynamic event(2):

![](https://github.com/Wappler/docs/blob/master/img/delete_49.jpg)

Open the server connect menu:

![](https://github.com/Wappler/docs/blob/master/img/delete_50.jpg)

And select on success:

![](https://github.com/Wappler/docs/blob/master/img/delete_51.jpg)

Pick and action to be executed, when a record has been successfully deleted:

![](https://github.com/Wappler/docs/blob/master/img/delete_52.jpg)

Under the server action, which repeats the data on the page select Load(1) and click the add button(2). 
Make sure **not to select the delete record server action**!

![](https://github.com/Wappler/docs/blob/master/img/delete_53.jpg)

Then click select:

![](https://github.com/Wappler/docs/blob/master/img/delete_54.jpg)

And you are done. As soon as you click the Delete button, the record will be deleted and the data on the page will be reloaded.