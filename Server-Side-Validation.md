You can validate your forms on the server-side if you need stronger security.

First create a server action, which will use your form and click Globals:

![](https://github.com/Wappler/docs/blob/master/img/server_valid_1.jpg)

In the linked page field browse to your page, containing the form:

![](https://github.com/Wappler/docs/blob/master/img/server_valid_2.jpg)

Then, open the form menu and select your form. NOTE that if you don't see your form here, most probably it does not have an ID or NAME, so fixing this will make it appear:

![](https://github.com/Wappler/docs/blob/master/img/server_valid_3.jpg)

Then click the Import From Form button:

![](https://github.com/Wappler/docs/blob/master/img/server_valid_4.jpg)

This imports the form fields under the POST vars. It also imports the client-side validation rules which you have applied to them, so you won't have to add the same validation rules again for the server-side:

![](https://github.com/Wappler/docs/blob/master/img/server_valid_5.jpg)

Selecting a form input under POST will show its validation rules:

![](https://github.com/Wappler/docs/blob/master/img/server_valid_6.jpg)

You can add more validation rules by clicking add validation rule button:

![](https://github.com/Wappler/docs/blob/master/img/server_valid_7.jpg)

Select any of the categories:

![](https://github.com/Wappler/docs/blob/master/img/server_valid_8.jpg)

And then select a rule to be applied:

![](https://github.com/Wappler/docs/blob/master/img/server_valid_9.jpg)

You can also export server-side validation rules to the client-side (to your form) by clicking the export validations to form button. Auto export on save is also available:

![](https://github.com/Wappler/docs/blob/master/img/server_valid_10.jpg)