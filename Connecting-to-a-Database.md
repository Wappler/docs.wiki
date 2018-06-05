It is really easy to connect to your database, using Wappler. The first thing you need to do is to open the Server Connect panel:

![](https://github.com/Wappler/docs/blob/master/img/db_1.jpg)

If you have not selected your server model when defining your project, then you will see a message saying that you need to specify one. Click the project options button:

![](https://github.com/Wappler/docs/blob/master/img/db_2.jpg)

Open the server model drop-down and select one - PHP, ASP.NET or Classic ASP:

![](https://github.com/Wappler/docs/blob/master/img/db_3.jpg)

In order to connect to a database, we also need to setup a target. You can do this by clicking the Targets menu (1) and then the Add new target button (2):

![](https://github.com/Wappler/docs/blob/master/img/db_4.jpg)


Enter the target name and URL:

![](https://github.com/Wappler/docs/blob/master/img/db_7.jpg)

Then select the Target Type. This can be a local folder on your computer, where you are running some server (WAMP, MAMP or IIS) or a remote server which you connect to using the required FTP details:

![](https://github.com/Wappler/docs/blob/master/img/db_6.jpg)

If you select FTP, then you need to enter the address, port, username, password and the remote directory (if this is required). You can test the FTP connection by clicking the Test Connection button:

![](https://github.com/Wappler/docs/blob/master/img/db_8.jpg)

In our case, we are using a local folder and a WAMP server, so we just selected Local Folder and setup the paths:

![](https://github.com/Wappler/docs/blob/master/img/db_9.jpg)

When you select a server model server connect shows you the toolbar and panels. The first thing you need to do, is to create a Server Action. Server Actions store your workflows, and execute the steps you visually set up.
The toolbar allows you to create a server action, create a folder or delete a server action/folder. For a better structuring especially on large sites, using many server actions we recommend to group your server actions in folders. We create a new folder: 

![](https://github.com/Wappler/docs/blob/master/img/db_11.jpg)

We call it "data". Inside it we create a new server action:

![](https://github.com/Wappler/docs/blob/master/img/db_12.jpg)

We add a name for it: "records"

![](https://github.com/Wappler/docs/blob/master/img/db_13.jpg)

When you create the server action you will see the action steps panel, with its options. Right click steps in order to add a new step:

![](https://github.com/Wappler/docs/blob/master/img/db_14.jpg)

We open the database actions menu:

![](https://github.com/Wappler/docs/blob/master/img/db_15.jpg)

Then we Add Database Connection:

![](https://github.com/Wappler/docs/blob/master/img/db_16.jpg)

Before clicking the database connection options, we need to make sure we selected the right target. This is the target we've already setup earlier:

![](https://github.com/Wappler/docs/blob/master/img/db_18.jpg)

Click the Connection Options button:

![](https://github.com/Wappler/docs/blob/master/img/db_19.jpg)

The Database Connection options window appears. Select your database type:

![](https://github.com/Wappler/docs/blob/master/img/db_20.jpg)

Then the database options will be displayed. Enter the sever address, port, username, password and database name:

![](https://github.com/Wappler/docs/blob/master/img/db_21.jpg)

You can test the connection by clicking the Test Connection button. If everything is OK you will see the Connection OK notification:

![](https://github.com/Wappler/docs/blob/master/img/db_22.jpg)

Click the Save button, in order to apply the connection settings:

![](https://github.com/Wappler/docs/blob/master/img/db_23.jpg)

You can see your connection in the server action. The blue link button after the connection name means that this connection is linked to your current site and you can reuse it in all of your action files by just loading it using the folder button:

![](https://github.com/Wappler/docs/blob/master/img/db_24.jpg)

Click the Save button in order to save your server action:

![](https://github.com/Wappler/docs/blob/master/img/db_25.jpg)

You will see a notification saying that the server action has been successfully saved:

![](https://github.com/Wappler/docs/blob/master/img/db_26.jpg)

In the next tutorial you will learn how to setup a database query, using this database connection: [CREATING DATABASE QUERIES](https://github.com/Wappler/docs/wiki/Creating-Database-Queries)