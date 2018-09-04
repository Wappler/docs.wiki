There are some cases where you need to get the inserted record ID, for example - use it in another insert step, filter a query, update some data in another table etc.

In our example we will show you how to use the inserted record ID in another insert step, which inserts data in another database table. The logic for accessing the inserted record ID is always the same - it doesn't matter if you need it for filtering a query, updating record, sending an email or any other server action step.

We have our insert record action, with an insert record step. Right click the insert record step, to add your other step, which needs to use the ID of the inserted record:

![](https://github.com/Wappler/docs/blob/master/img/insert_id_1.jpg)

We select database actions: 

![](https://github.com/Wappler/docs/blob/master/img/insert_id_2.jpg)

Then add database insert:

![](https://github.com/Wappler/docs/blob/master/img/insert_id_3.jpg)

Open the insert options:

![](https://github.com/Wappler/docs/blob/master/img/insert_id_4.jpg)

And add the table you want to insert data into:

![](https://github.com/Wappler/docs/blob/master/img/insert_id_5.jpg)

Click the dynamic data picker, for the column you want to insert the inserted record ID:

![](https://github.com/Wappler/docs/blob/master/img/insert_id_6.jpg)

And in the dynamic data picker dialog, you will find the identity binding, under the first insert record step. Select it:

![](https://github.com/Wappler/docs/blob/master/img/insert_id_7.jpg)

And you are done. Now the second insert record step will use the ID returned by the first step:

![](https://github.com/Wappler/docs/blob/master/img/insert_id_8.jpg)

The same way you can access the inserted record ID in any other server action step, where you need it.