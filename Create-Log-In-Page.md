Now after you added the security provide in your server action let's add the login functionality. Right click the security provider step (doesn't matter which security provider type you are using):

![](https://github.com/Wappler/docs/blob/master/img/login_1.jpg)

Open the Security Provider group:

![](https://github.com/Wappler/docs/blob/master/img/login_2.jpg)

And add Security Login:

![](https://github.com/Wappler/docs/blob/master/img/login_3.jpg)

In the login properties you see the Username, Password and Remember fields. Their values contain predefined POST variables - these are just the names of the form fields which this step expects. Of course you can change them, but the easiest way is to create a form with fields using these names instead of changing them later:

![](https://github.com/Wappler/docs/blob/master/img/login_4.jpg)

Select your Security Provider instance:

![](https://github.com/Wappler/docs/blob/master/img/login_5.jpg)

Save your server action, as we are done with the server-side part. 

Then let's go to the page. We included [App Connect](https://github.com/Wappler/docs/wiki/Adding-App-Connect) and [Bootstrap 4](https://github.com/Wappler/docs/wiki/Adding-Bootstrap-4) on our page already. Click the add button, where you'd like to create the login form:

![](https://github.com/Wappler/docs/blob/master/img/login_6.jpg)

[Create a Form](https://github.com/Wappler/docs/wiki/Bootstrap-4-Forms) which contains 3 inputs - username, password and a checkbox. The first field has a Name and ID of "username" and type "text":

![](https://github.com/Wappler/docs/blob/master/img/login_7.jpg)

The second field is 