Creating an insert record form with Wappler is an easy task as Wappler generates the form for you.
The first thing you need to do is to create a server action, so open the Server Connect panel:

![](https://github.com/Wappler/docs/blob/master/img/insert_1.jpg)

Then, create a new Server Action:

![](https://github.com/Wappler/docs/blob/master/img/insert_2.jpg)

We call it "Insert":

![](https://github.com/Wappler/docs/blob/master/img/insert_3.jpg)

Then right click steps under Action Steps:

![](https://github.com/Wappler/docs/blob/master/img/insert_4.jpg)

Open Database Actions:

![](https://github.com/Wappler/docs/blob/master/img/insert_5.jpg)

And add Database Connection:

![](https://github.com/Wappler/docs/blob/master/img/insert_6.jpg)

Load your database connection, or [setup a new one](https://github.com/Wappler/docs/wiki/Connecting-to-a-Database) if you haven't done this yet:

![](https://github.com/Wappler/docs/blob/master/img/insert_7.jpg)

Then right click the database connection step:

![](https://github.com/Wappler/docs/blob/master/img/insert_8.jpg)

Open Database Actions:

![](https://github.com/Wappler/docs/blob/master/img/insert_9.jpg)

Add Database Insert:

![](https://github.com/Wappler/docs/blob/master/img/insert_10.jpg)

Click the Insert Options button, in order to setup your database insert action:

![](https://github.com/Wappler/docs/blob/master/img/insert_11.jpg)

Select the database table, where you are going to insert records:

![](https://github.com/Wappler/docs/blob/master/img/insert_12.jpg)

All of the database table columns are added. An input field will be generated for each of the column in the Insert Step. If you don't want to generate an input field for any of the columns, just select it and click the Delete icon in order to remove it from the list.
Click Ok when you are done:
![](https://github.com/Wappler/docs/blob/master/img/insert_13.jpg)

Save your server action!

![](https://github.com/Wappler/docs/blob/master/img/insert_14.jpg)

The back-end part of the Database Insert is done. Now let's generate the form. We want to insert it in a Bootstrap 4 Column, so we select the Insert Inside button:

![](https://github.com/Wappler/docs/blob/master/img/insert_15.jpg)

Open the Generators category:

![](https://github.com/Wappler/docs/blob/master/img/insert_16.jpg)

Select Bootstrap 4 Form Generator:

![](https://github.com/Wappler/docs/blob/master/img/insert_17.jpg)

In the Form Generator window click the select button:

![](https://github.com/Wappler/docs/blob/master/img/insert_18.jpg)

And select your Insert Server Action, the one containing the Insert Step:

![](https://github.com/Wappler/docs/blob/master/img/insert_19.jpg)

You can see a list of the form fields which will be included in the form. Select the form layout - horizontal, vertical or inline:

![](https://github.com/Wappler/docs/blob/master/img/insert_21.jpg)

You can change the Name, Label and Type for each of the fields in your form by double clicking any of these properties:

![](https://github.com/Wappler/docs/blob/master/img/insert_22.jpg)

The type drop-down holds all of the available form field types:

![](https://github.com/Wappler/docs/blob/master/img/insert_23.jpg)

You can add a new form input, by clicking the Add button:

![](https://github.com/Wappler/docs/blob/master/img/insert_24.jpg)

Customize the added input. In our example we add a Cancel button, which resets the form:

![](https://github.com/Wappler/docs/blob/master/img/insert_25.jpg)

Click Ok in order to place the form on the page:

![](https://github.com/Wappler/docs/blob/master/img/insert_26.jpg)

And here is the form in Design View:

![](https://github.com/Wappler/docs/blob/master/img/insert_27.jpg)

You can customize each of the form groups and fields settings in the Properties Inspector. Edit or remove the labels, placeholders or help texts for each field:

![](https://github.com/Wappler/docs/blob/master/img/insert_28.jpg)

We will show you how to clear the form fields, after the form has been successfully submitted. Select the form in App structure (1) and add new dynamic event (2):

![](https://github.com/Wappler/docs/blob/master/img/insert_30.jpg)

Select Server Connect:

![](https://github.com/Wappler/docs/blob/master/img/insert_31.jpg)

And then select the success event:

![](https://github.com/Wappler/docs/blob/master/img/insert_32.jpg)

Click the dynamic event picker, in order to select what needs to be done on success:

![](https://github.com/Wappler/docs/blob/master/img/insert_33.jpg)

Under your form select Reset and click the select button:

![](https://github.com/Wappler/docs/blob/master/img/insert_34.jpg)

And you are done. As soon as the submit button is clicked and the data has been submitted to your database, your form fields will be cleared.