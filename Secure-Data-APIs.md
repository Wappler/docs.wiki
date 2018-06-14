Using the security provider tools you can secure your server actions so that no data will be shown to not-authorized users, if they somehow access the link to this server action.

Here's our server action, which contains a database query:

![](https://github.com/Wappler/docs/blob/master/img/restrictApi_1.jpg)

Right click the step before the query:

![](https://github.com/Wappler/docs/blob/master/img/restrictApi_2.jpg)

Open the security provider menu:

![](https://github.com/Wappler/docs/blob/master/img/restrictApi_3.jpg)

And add security provider:

![](https://github.com/Wappler/docs/blob/master/img/restrictApi_4.jpg)

Load the same security provider, which you defined for the login action:

![](https://github.com/Wappler/docs/blob/master/img/restrictApi_5.jpg)

Then right click the security provider step:

![](https://github.com/Wappler/docs/blob/master/img/restrictApi_6.jpg)

Open the security provider group:

![](https://github.com/Wappler/docs/blob/master/img/restrictApi_7.jpg)

And add Security Restrict:

![](https://github.com/Wappler/docs/blob/master/img/restrictApi_8.jpg)

Select your security provider from the dropdown:

![](https://github.com/Wappler/docs/blob/master/img/restrictApi_9.jpg)

And select if this server action requires any specific permissions. In our case it doesn't require any permissions so we select - All Logged In:

![](https://github.com/Wappler/docs/blob/master/img/restrictApi_10.jpg)

Save your server action:

![](https://github.com/Wappler/docs/blob/master/img/restrictApi_11.jpg)

And you are done. You won't be able to preview the server action results (using the preview in browser button) as you are not logged in.

NEXT: [Learn how to log out users using a button.](https://github.com/Wappler/docs/wiki/Log-Out-Users)