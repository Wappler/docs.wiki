Now after you added the security provider in your server action let's add the login functionality. Right click the security provider step (doesn't matter which security provider type you are using):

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

[Create a Form](https://github.com/Wappler/docs/wiki/Bootstrap-4-Forms) which contains 3 inputs - username, password and a checkbox. The first field has a Name and ID of "username" and Type "text":

![](https://github.com/Wappler/docs/blob/master/img/login_7.jpg)

The second field has a Name and ID of "password" and Type "password":

![](https://github.com/Wappler/docs/blob/master/img/login_8.jpg)

The third input is a checkbox with a Name and ID of "remember" it also has a Static Value 1:

![](https://github.com/Wappler/docs/blob/master/img/login_9.jpg)

We also created a button and its Type is "submit":

![](https://github.com/Wappler/docs/blob/master/img/login_19.jpg)

Now, select your form:

![](https://github.com/Wappler/docs/blob/master/img/login_10.jpg)

And change its method to POST:

![](https://github.com/Wappler/docs/blob/master/img/login_11.jpg)

Then, open the Handler menu (1) and select DMXzone Server Connect (2). This is where we connect the form with the back-end, which expects the values of our form fields:

![](https://github.com/Wappler/docs/blob/master/img/login_12.jpg)

Click the select server action button:

![](https://github.com/Wappler/docs/blob/master/img/login_13.jpg)

And select the login server action:

![](https://github.com/Wappler/docs/blob/master/img/login_14.jpg)

We are done with the login part. Let's setup the redirect on success and an alert message, when wrong user details are provided. Select App in the App Structure and add a new component:

![](https://github.com/Wappler/docs/blob/master/img/login_15.jpg)

Open the Browser category:

![](https://github.com/Wappler/docs/blob/master/img/login_16.jpg)

And select Browser:

![](https://github.com/Wappler/docs/blob/master/img/login_17.jpg)

Select your Server Connect Form (1) and add new Dynamic Event (2):

![](https://github.com/Wappler/docs/blob/master/img/login_18.jpg)

Open Server Connect category:

![](https://github.com/Wappler/docs/blob/master/img/login_20.jpg)

And select on Success event:

![](https://github.com/Wappler/docs/blob/master/img/login_21.jpg)

Click the dynamic action picker button, in order to assign an action on success:

![](https://github.com/Wappler/docs/blob/master/img/login_22.jpg)

Under the Browser component, select Go To and click the Add button:

![](https://github.com/Wappler/docs/blob/master/img/login_23.jpg)

Enter the page where the user should be redirected after a successful log in. If you are entering a static URL, make sure to wrap it inside single quotes like: 'your-page.php'. If you are using the dynamic data picker to retrieve the URL from a dynamic data source, then quotes should not be used:

![](https://github.com/Wappler/docs/blob/master/img/login_24.jpg) 

With the form still selected add a new Dynamic Event:

![](https://github.com/Wappler/docs/blob/master/img/login_25.jpg)

Open the server connect category:

![](https://github.com/Wappler/docs/blob/master/img/login_26.jpg)

And select on Unauthorized. This event is being triggered, when wrong user details are provided:

![](https://github.com/Wappler/docs/blob/master/img/login_27.jpg)

Click the dynamic action picker button:

![](https://github.com/Wappler/docs/blob/master/img/login_28.jpg)

Under Browser select Alert(1) and click the Add button (2):

![](https://github.com/Wappler/docs/blob/master/img/login_29.jpg)

Enter the alert text wrapped in single quotes, like "Wrong login details!":

![](https://github.com/Wappler/docs/blob/master/img/login_30.jpg)

And you are done! If the user provides correct login details he will be redirected and if the login details are wrong the alert will be displayed.

NEXT: [Learn how to protect your pages and redirect unauthorized or not logged in users.](https://github.com/Wappler/docs/wiki/Restrict-Access-To-Pages)