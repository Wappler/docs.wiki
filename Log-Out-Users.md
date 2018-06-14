In order to log users out you need to create a server action and link it to a Log Out button, so that when clicked it logs users out.

First, create a new server action:

![](https://github.com/Wappler/docs/blob/master/img/logout_1.jpg)

We call it logOut:

![](https://github.com/Wappler/docs/blob/master/img/logout_2.jpg)

Right click its steps:

![](https://github.com/Wappler/docs/blob/master/img/logout_3.jpg)

Open security provider group:

![](https://github.com/Wappler/docs/blob/master/img/logout_4.jpg)

And add Security Provider:

![](https://github.com/Wappler/docs/blob/master/img/logout_5.jpg)

Click the load icon (1) and select the security provider you linked for your site (2):

![](https://github.com/Wappler/docs/blob/master/img/logout_6.jpg)

Then right click the security provider step:

![](https://github.com/Wappler/docs/blob/master/img/logout_7.jpg)

Open the security provider group:

![](https://github.com/Wappler/docs/blob/master/img/logout_8.jpg)

And add Security Log Out:

![](https://github.com/Wappler/docs/blob/master/img/logout_9.jpg)

Save your server action and we are done with the server-side part:

![](https://github.com/Wappler/docs/blob/master/img/logout_10.jpg)

On your page select App in the App Structure:

![](https://github.com/Wappler/docs/blob/master/img/logout_11.jpg)

Add new component (1) and open the Data group (2):

![](https://github.com/Wappler/docs/blob/master/img/logout_12.jpg)

Add server connect:

![](https://github.com/Wappler/docs/blob/master/img/logout_13.jpg)

Then click the select server action button:

![](https://github.com/Wappler/docs/blob/master/img/logout_14.jpg)

And select the logOut action we've just created:

![](https://github.com/Wappler/docs/blob/master/img/logout_15.jpg)

This is really important - do not forget to turn the **NO AUTO LOAD** option on. This will prevent server action from auto executing when the page loads. You don't want to load the log out action, when the people load your page, right?

![](https://github.com/Wappler/docs/blob/master/img/logout_16.jpg)

We want it to run only, when the log out button is clicked. So - select the log out button (1) and add dynamic event (2):

![](https://github.com/Wappler/docs/blob/master/img/logout_17.jpg)

Select mouse:

![](https://github.com/Wappler/docs/blob/master/img/logout_18.jpg)

And then on click:

![](https://github.com/Wappler/docs/blob/master/img/logout_19.jpg)

Click the dynamic action picker button:

![](https://github.com/Wappler/docs/blob/master/img/logout_20.jpg)

And under the logout server connect component, select Load (1) and click the Add button (2):

![](https://github.com/Wappler/docs/blob/master/img/logout_21.jpg)

Click the select button, when you are done:

![](https://github.com/Wappler/docs/blob/master/img/logout_22.jpg)

Now, as we are done setting up the log out action and button - let's add a redirect when the user logs out. Select App in the App structure:

![](https://github.com/Wappler/docs/blob/master/img/logout_23.jpg)

Add new component (1) and open the Browser group:

![](https://github.com/Wappler/docs/blob/master/img/logout_24.jpg)

Add Browser component:

![](https://github.com/Wappler/docs/blob/master/img/logout_25.jpg)

And select your logOut server action:

![](https://github.com/Wappler/docs/blob/master/img/logout_26.jpg)

Add new dynamic event:

![](https://github.com/Wappler/docs/blob/master/img/logout_27.jpg)

Open the server connect group:

![](https://github.com/Wappler/docs/blob/master/img/logout_28.jpg)

And select on Success:

![](https://github.com/Wappler/docs/blob/master/img/logout_29.jpg)

Select a dynamic event to run on success:

![](https://github.com/Wappler/docs/blob/master/img/logout_30.jpg)

Under the Browser component select Go To (1) and click the Add button (2):

![](https://github.com/Wappler/docs/blob/master/img/logout_31.jpg)

Enter the page where users should be redirected on log out. If you are entering a static value, you must wrap it in single quotes like: 'page.html':

![](https://github.com/Wappler/docs/blob/master/img/logout_32.jpg)

And you are done!