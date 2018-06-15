You can get the logged in user details by filtering the user table, by the logged user ID.
First you need to create a new server action:

![](https://github.com/Wappler/docs/blob/master/img/udata_1.jpg)

We call it userDetails:

![](https://github.com/Wappler/docs/blob/master/img/udata_2.jpg)

Right click steps:

![](https://github.com/Wappler/docs/blob/master/img/udata_3.jpg)

Select Database Actions:

![](https://github.com/Wappler/docs/blob/master/img/udata_4.jpg)

And add a Database Connection:

![](https://github.com/Wappler/docs/blob/master/img/udata_5.jpg)

Load your database connection:

![](https://github.com/Wappler/docs/blob/master/img/udata_6.jpg)

Then right click database connection step and open Security Provider:

![](https://github.com/Wappler/docs/blob/master/img/udata_7.jpg)

Add security provider:

![](https://github.com/Wappler/docs/blob/master/img/udata_8.jpg)

And load the security provider instance, which you are using for your site:

![](https://github.com/Wappler/docs/blob/master/img/udata_9.jpg)

Right click the security provider step and open security provider:

![](https://github.com/Wappler/docs/blob/master/img/udata_10.jpg)

Then add security restrict. This is to protect our data from unauthorized access:

![](https://github.com/Wappler/docs/blob/master/img/udata_11.jpg)

Now as the protection is set up, let's add a database query. Right click the security restrict step:

![](https://github.com/Wappler/docs/blob/master/img/udata_12.jpg)

Open Database Actions:

![](https://github.com/Wappler/docs/blob/master/img/udata_13.jpg)

And add database query:

![](https://github.com/Wappler/docs/blob/master/img/udata_14.jpg)

Then click the query builder button:

![](https://github.com/Wappler/docs/blob/master/img/udata_15.jpg)

And add the table storing your users details:

![](https://github.com/Wappler/docs/blob/master/img/udata_16.jpg)

Open the conditions tab:

![](https://github.com/Wappler/docs/blob/master/img/udata_17.jpg)

And select the user ID column:

![](https://github.com/Wappler/docs/blob/master/img/udata_18.jpg)

Select equal:

![](https://github.com/Wappler/docs/blob/master/img/udata_19.jpg)

And select the dynamic data picker button, to select a dynamic value:

![](https://github.com/Wappler/docs/blob/master/img/udata_20.jpg)

This dynamic value must be the identity returned by the security provider:

![](https://github.com/Wappler/docs/blob/master/img/udata_21.jpg)

Click select:

![](https://github.com/Wappler/docs/blob/master/img/udata_22.jpg)

And click ok in order to apply query settings:

![](https://github.com/Wappler/docs/blob/master/img/udata_23.jpg)

Save your server action:

![](https://github.com/Wappler/docs/blob/master/img/udata_24.jpg)

Now on your page, in app connect panel add new component:

![](https://github.com/Wappler/docs/blob/master/img/udata_25.jpg)

Open Data:

![](https://github.com/Wappler/docs/blob/master/img/udata_26.jpg)

And select Server Connect:

![](https://github.com/Wappler/docs/blob/master/img/udata_27.jpg)

We call it userdetails (1) and then click the server action button (2):

![](https://github.com/Wappler/docs/blob/master/img/udata_28.jpg)

Select the userDetails server action, and click Select:

![](https://github.com/Wappler/docs/blob/master/img/udata_29.jpg)

Then, on the page - double click where you need to populate some of the users data and select the dynamic data picker:

![](https://github.com/Wappler/docs/blob/master/img/udata_30.jpg)

Under the userdetails server connect, select the data you want to bind and click the select button:

![](https://github.com/Wappler/docs/blob/master/img/udata_31.jpg)

Do the same for every binding you need to insert on the page:

![](https://github.com/Wappler/docs/blob/master/img/udata_34.jpg)

Then, when the user logs in he will see his details:

![](https://github.com/Wappler/docs/blob/master/img/udata_35.jpg)

NEXT: Learn how to toggle elements on the page based on security level.