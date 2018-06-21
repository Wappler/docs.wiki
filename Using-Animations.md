With Wappler you can apply different animation effects to any of the elements on the page. There are two types of anymations included - inview (or onscroll) animations, and enter/leave animations.

The inview animation is applied to your elements so that when you scroll, they get animated when they enter the viewport.
The enter/leave animations can be applied to your repeat regions, so that the repeat elements get animated when rendered on the page or when the data is filtered.

### Inview/Outview Onscroll Animations
First we will show you how to use the inview animations. Open your page and select the element, which you want to animate:

![](https://github.com/Wappler/docs/blob/master/img/animate_1.jpg)

You can also select it in the App Structure:

![](https://github.com/Wappler/docs/blob/master/img/animate_2.jpg)

Then add new dynamic attribute:

![](https://github.com/Wappler/docs/blob/master/img/animate_3.jpg)

Open the Animation menu:

![](https://github.com/Wappler/docs/blob/master/img/animate_.jpg)

And add inview animation:

![](https://github.com/Wappler/docs/blob/master/img/animate_4.jpg)

Open the Name dropdown in order to select the animation type:

![](https://github.com/Wappler/docs/blob/master/img/animate_5.jpg)

There are many different animation options available. Just select the one you need:

![](https://github.com/Wappler/docs/blob/master/img/animate_6.jpg)

Then select when to start the animation. 100% visible means, that the animation will start when the element is fully visible in the viewport, while 10% visible means that the animation starts when 10% of the element is in the viewport:

![](https://github.com/Wappler/docs/blob/master/img/animate_7.jpg)

Just select the right amount for your needs:

![](https://github.com/Wappler/docs/blob/master/img/animate_8.jpg)

The same way as you added an inview animation you can add an outview animation. It runs when the element leaves the viewport. Add new dynamic attribute:

![](https://github.com/Wappler/docs/blob/master/img/animate_9.jpg)

Open Animation:

![](https://github.com/Wappler/docs/blob/master/img/animate_10.jpg)

Select outview animation:

![](https://github.com/Wappler/docs/blob/master/img/animate_11.jpg)

And select the type of the outview animation:

![](https://github.com/Wappler/docs/blob/master/img/animate_12.jpg)

We select Zoom Out:

![](https://github.com/Wappler/docs/blob/master/img/animate_13.jpg)

And you are done. Your element will fade in on scroll, when it enters the veiwport and then it will zoom out when leaving the viewport:

![](https://github.com/Wappler/docs/blob/master/img/animate_14.jpg)


***

### Enter/Leave and Move Animations
The other type of animations available in Wappler are the ones applied to your repeat regions. 

First, create a repeat children region which repeats some elements on the page. Make sure you've selected a value in the unique key field, usually this is the ID field of your data source:

![](https://github.com/Wappler/docs/blob/master/img/animate_15.jpg)

Then select the child element, which you are repeating:

![](https://github.com/Wappler/docs/blob/master/img/animate_16.jpg)

Add new dynamic attribute:

![](https://github.com/Wappler/docs/blob/master/img/animate_17.jpg)

Open Animation:

![](https://github.com/Wappler/docs/blob/master/img/animate_18.jpg)

And select Enter Animation. This animation is applied when the elements are rendered on the page:

![](https://github.com/Wappler/docs/blob/master/img/animate_19.jpg)

Select the animation type:

![](https://github.com/Wappler/docs/blob/master/img/animate_20.jpg)

Then set the animation duration (in milliseconds):

![](https://github.com/Wappler/docs/blob/master/img/animate_21.jpg)

Set a delay if you want the elements to be animated one after another and not all at once. 100 milliseconds allows a nice smooth delay:

![](https://github.com/Wappler/docs/blob/master/img/animate_22.jpg)

You can enable the Random option if you want to animate the elements randomly instead of one after another:

![](https://github.com/Wappler/docs/blob/master/img/animate_23.jpg)

Now add another dynamic attribute: 

![](https://github.com/Wappler/docs/blob/master/img/animate_24.jpg)

Open Animation:

![](https://github.com/Wappler/docs/blob/master/img/animate_25.jpg)

And add Leave Animation:

![](https://github.com/Wappler/docs/blob/master/img/animate_26.jpg)

The Leave Animation is applied when filtering the records or when changing the current page, i.e. when there is an event making some of the records disappear from your page. Setup the Leave Animation settings as you wish:

![](https://github.com/Wappler/docs/blob/master/img/animate_27.jpg)

We are going to add one more animation attribute to our repeat region elements. Add new dynamic attribute:

![](https://github.com/Wappler/docs/blob/master/img/animate_28.jpg)

Open Animation:

![](https://github.com/Wappler/docs/blob/master/img/animate_29.jpg)

And add Move Animation:

![](https://github.com/Wappler/docs/blob/master/img/animate_30.jpg)

The Move Animation makes the elements, left on the page after filtering the data source, move smoothly next to each other. Setup this animation settings as you need:

![](https://github.com/Wappler/docs/blob/master/img/animate_30.jpg)

And you are done!