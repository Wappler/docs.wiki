It is very common in web development that you reuse a component on different pages, so that when you change something it is being updated everywhere. In Wappler you can create and re-use server side includes (ssi) on different pages across your site.

This could be any element from your page - for example your header with the navbar:

![](https://github.com/Wappler/docs/blob/master/img/ssi_1.jpg)

The first thing you need to do is to select the component:

![](https://github.com/Wappler/docs/blob/master/img/ssi_2.jpg)

Then click the move to include file button:

![](https://github.com/Wappler/docs/blob/master/img/ssi_3.jpg)

A confirmation dialog appears. Select Yes:

![](https://github.com/Wappler/docs/blob/master/img/ssi_4.jpg)

Enter the include file name(1), which in our case is 'header.php' and then click the save button(2):

![](https://github.com/Wappler/docs/blob/master/img/ssi_5.jpg)

The include file has been successfully saved, and then it has been included on your page:

![](https://github.com/Wappler/docs/blob/master/img/ssi_6.jpg)

You can see its settings in the properties panel:

![](https://github.com/Wappler/docs/blob/master/img/ssi_7.jpg)

You can open the include file for editing, by clicking the open file button:

![](https://github.com/Wappler/docs/blob/master/img/ssi_8.jpg)

When the include file is loaded in wappler, you can make changes as on any other page and also it renders nicely in design view:

![](https://github.com/Wappler/docs/blob/master/img/ssi_9.jpg)

In order to add your SSI files on other pages, first open the page you want to include it on and click the add component button, where you need to put the include:

![](https://github.com/Wappler/docs/blob/master/img/ssi_10.jpg)

Select Server Side Include:

![](https://github.com/Wappler/docs/blob/master/img/ssi_11.jpg)

Then click the browse button:

![](https://github.com/Wappler/docs/blob/master/img/ssi_12.jpg)

Select your include file and open it:

![](https://github.com/Wappler/docs/blob/master/img/ssi_14.jpg)

Then you can select what type of SSI it should be:

![](https://github.com/Wappler/docs/blob/master/img/ssi_15.jpg)

And you are done, your header SSI has been included on the page:

![](https://github.com/Wappler/docs/blob/master/img/ssi_16.jpg)
