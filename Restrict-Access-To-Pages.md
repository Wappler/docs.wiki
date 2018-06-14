After you created your login page, now you will learn how to restrict access to your pages.

First create a PHP or ASP page (depending on your server model) and save it. Security restrict page does not work on plain HTML pages:

![](https://github.com/Wappler/docs/blob/master/img/restrict_1.jpg)

Select App in the App Structure (1) and click the Security Provider Enforcer button (2):

![](https://github.com/Wappler/docs/blob/master/img/restrict_2.jpg)

When the dialog appears enable Restrict Access:

![](https://github.com/Wappler/docs/blob/master/img/restrict_3.jpg)

And select your security provider from the dropdown. Only the security providers which are linked for the entire project will appear here:

![](https://github.com/Wappler/docs/blob/master/img/restrict_4.jpg)

If you need to restrict access and enable access only for users belonging to a certain access level, then select it:

![](https://github.com/Wappler/docs/blob/master/img/restrict_5.jpg)

We want to allow access for all the logged in users, so we don't select any permission here.

Select a page, where the not logged in users should be redirected to if they try to load this page:

![](https://github.com/Wappler/docs/blob/master/img/restrict_6.jpg)

Then select a page, where the unauthorized(with no access permissions) users should be redirected to if they try to load this page:

![](https://github.com/Wappler/docs/blob/master/img/restrict_7.jpg)

Click OK and you are done. Your page is now fully secured and cannot be accessed from not-authorized users.

NEXT: [Learn how to secure your Server Actions.](https://github.com/Wappler/docs/wiki/Secure-Data-APIs)