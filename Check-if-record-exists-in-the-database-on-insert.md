Using the server-side data validation you can check if a record already exists in the database. This is useful when creating users so you can check if the email is already registered and if yes, you can show an error message and don't allow insert.

Select your [Insert Record](https://github.com/Wappler/docs/wiki/Insert-Database-Record) action(1) and right click the step before the insert record step(2):

![](https://github.com/Wappler/docs/blob/master/img/validate_1.jpg)

Select Validator:

![](https://github.com/Wappler/docs/blob/master/img/validate_2.jpg)

And then Add Validate Data:

![](https://github.com/Wappler/docs/blob/master/img/validate_3.jpg)

Select validate data step and click validate options:

![](https://github.com/Wappler/docs/blob/master/img/validate_4.jpg)

Click the add new button:

![](https://github.com/Wappler/docs/blob/master/img/validate_5.jpg)

Double click the expression field so that the dynamic data picker appears. Click the dynamic data picker:

![](https://github.com/Wappler/docs/blob/master/img/validate_6.jpg)

And select the POST variable (form input) which value you want to validate. In our case this is the email input:

![](https://github.com/Wappler/docs/blob/master/img/validate_7.jpg)

Then add new validation rule for the selected expression:

![](https://github.com/Wappler/docs/blob/master/img/validate_8.jpg)

Open the Database category:

![](https://github.com/Wappler/docs/blob/master/img/validate_9.jpg)

And select Does not exist in database:

![](https://github.com/Wappler/docs/blob/master/img/validate_10.jpg)

Select your database connection:

![](https://github.com/Wappler/docs/blob/master/img/validate_11.jpg)

Select the database table you insert your data into:

![](https://github.com/Wappler/docs/blob/master/img/validate_12.jpg)

And select the database table column to check for existing record:

![](https://github.com/Wappler/docs/blob/master/img/validate_13.jpg)

Customize the error message that will appear if a record exists:

![](https://github.com/Wappler/docs/blob/master/img/validate_14.jpg)

In the linked field enter the name of the form field, which is on your page. If you don't do this the error message won't appear on the page:

![](https://github.com/Wappler/docs/blob/master/img/validate_15.jpg)

Click Save:

![](https://github.com/Wappler/docs/blob/master/img/validate_16.jpg)

Then save your server action and you are done. The insert won't run if the record already exists in the database.