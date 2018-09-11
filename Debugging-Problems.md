You can easily debug issues related to server-side processing such as - form not sending email, record not inserting or updating, query not showing data etc. 

The first thing you need to do is to open the server connect settings:

![](https://github.com/Wappler/docs/blob/master/img/debug_1.jpg)

And enable the Debug Mode:

![](https://github.com/Wappler/docs/blob/master/img/debug_2.jpg)

Click Save:

![](https://github.com/Wappler/docs/blob/master/img/debug_3.jpg)

In your browser, open the Developer tools. If you don't know how to open them please refer to your browser's documentation. Then open the Network tab(1) and select XHR(2):

![](https://github.com/Wappler/docs/blob/master/img/debug_4.jpg)

Now with the developer tools open reload the page if your server action runs on load, or submit the form if the server action is run on form submit. You will see the error message in the XHR tab, it contains the file which is causing it as well as the error status:

![](https://github.com/Wappler/docs/blob/master/img/debug_5.jpg)

Click the file that is causing the error. You will see the error message, explaining what is wrong. In our case, the database column, which we are trying to insert record into is not found - which probably means it has been renamed or deleted from the database, and we forgot to update the server action accordingly:

![](https://github.com/Wappler/docs/blob/master/img/debug_6.jpg)

Not all errors are that clear, but in many cases they are just helpful enough to find what is wrong.