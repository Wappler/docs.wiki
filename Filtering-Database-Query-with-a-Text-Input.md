You can create a real-time search with Wappler - so the results will be filtered as you type!

We created a database query and displayed the results on our page. You already know how to [create a database query](https://github.com/Wappler/docs/wiki/Creating-Database-Queries) and how to [bind dynamic data on your page](https://github.com/Wappler/docs/wiki/Displaying-Dynamic-Data-on-your-Pages). 

Let's add a dynamic filter option now. First, select your Server Action in Server Connect panel:

![](https://github.com/Wappler/docs/blob/master/img/filter_1.jpg)

Then under Globals right click $_GET:

![](https://github.com/Wappler/docs/blob/master/img/filter_2.jpg)

And create a variable:

![](https://github.com/Wappler/docs/blob/master/img/filter_3.jpg)

Let's call it "filter":

![](https://github.com/Wappler/docs/blob/master/img/filter_4.jpg)

Select your database query (1) and click the query builder button (2) in order to open its options:

![](https://github.com/Wappler/docs/blob/master/img/filter_5.jpg)

Go to Conditions tab:

![](https://github.com/Wappler/docs/blob/master/img/filter_6.jpg)

Select the column which you want to search into / filter by:

![](https://github.com/Wappler/docs/blob/master/img/filter_7.jpg)

Then select the condition. In this case the "Contains" suits best, so whatever is entered and it is contained in the  productName column will be displayed:

![](https://github.com/Wappler/docs/blob/master/img/filter_8.jpg)

Select the dynamic value picker:

![](https://github.com/Wappler/docs/blob/master/img/filter_9.jpg)

And select the filter GET variable, which we created:

![](https://github.com/Wappler/docs/blob/master/img/filter_10.jpg)

Click OK:

![](https://github.com/Wappler/docs/blob/master/img/filter_11.jpg)

And save your server action:

![](https://github.com/Wappler/docs/blob/master/img/filter_12.jpg)

Now back to our page. We inserted a simple text field on the page - it will be used to filter the data.

In app connect panel select the server connect component, used to bind data on the page (1) and you will see our GET variable "filter" (2) listed there under Input Parameters. Click the dynamic data picker:

![](https://github.com/Wappler/docs/blob/master/img/filter_13.jpg)

When the data picker dialog appears, find the text input and select its value (1). Then click the select button (2):

![](https://github.com/Wappler/docs/blob/master/img/filter_14.jpg)

Save your page and you are done:

![](https://github.com/Wappler/docs/blob/master/img/filter_15.jpg) 

Now you have a field which filters the data as you type:

![](https://github.com/Wappler/docs/blob/master/img/filter_16.jpg) 