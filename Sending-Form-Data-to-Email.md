You can send form data to email thanks to the mailer component integrated in Wappler. This is useful for contact forms, inquiry forms, reservation forms or any other form which data needs to be sent to an email.

First [create your form](https://github.com/Wappler/docs/wiki/Bootstrap-4-Forms), the way you need it. We created a really simple form containing two text fields, a text area and a submit button:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_1.jpg)

Open the server connect panel and create a new server action:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_2.jpg)

Let's call it formtoemail:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_3.jpg)

Select Globals under Action Steps:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_4.jpg)

Then in the properties panel, in the linked page field browse to your page, containing the contact form and select it:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_5.jpg)

Then, select your form from the Form menu:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_6.jpg)

Click Import From Form:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_7.jpg)

This imports the form fields under the global POST variables, so they are now available for binding:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_8.jpg)

Right click steps:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_9.jpg)

Open the Mailer category:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_10.jpg)

First we need to setup the mail send component:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_11.jpg)

In the type menu select your mail send component. If you are using SMTP server, enter its details - host, port, username and password. These are usually provided by the mail server provider - so if you are not sure what you should use here, just contact your hosting provider/mail service provider:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_12.jpg)

Most of the hosting providers offer a default mail component, which you can use. Just select Server Default from the dropdown and you won't have to handle complicated SMTP setup:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_13.jpg)

Now, right click the Setup Mailer step:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_14.jpg)

Open the Mailer category:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_15.jpg)

Add Send Mail:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_16.jpg)

Enter the email subject:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_17.jpg)

Then scroll down and under sender for the sender name select the dynamic data picker:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_18.jpg)

We get the sender name from the form name field, so select the name field under POST variables, then click select:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_19.jpg)

For the sender email select the dynamic data picker:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_20.jpg)

We get the sender email from the form email field, so select the email field under POST variables, then click select:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_21.jpg)

Enter the recipient name and email:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_22.jpg)

Now lets bind the textarea content to the content of the mail. Click the pencil icon next to the content field:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_23.jpg)

Then select the dynamic data picker:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_24.jpg)

Select the textarea and click the select button:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_25.jpg)

Click the save button:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_26.jpg)

Save your server action:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_27.jpg)

Then in App Structure panel select your form:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_28.jpg)

Change the handler to DMXzone Server Connect:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_29.jpg)

Select a server action for your form:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_30.jpg)

Here select the server action which we just created:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_31.jpg)

And you are done. Now, additionally you can run some event when the form has been successfully submitted. Add new dynamic event:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_32.jpg)

Select server connect:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_33.jpg)

And select on success:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_34.jpg)

And click the dynamic action picker icon:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_35.jpg)

Under Server Connect Form (your email form) select Reset (1) and add this action (2):

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_36.jpg)

Click Select:

![](https://github.com/Wappler/docs/blob/master/img/form_to_email_37.jpg)

And that's all. Your form will send the email, and the fields will be cleared. You can add as many dynamic events as you like, such as: show an alert, redirect to another page etc.