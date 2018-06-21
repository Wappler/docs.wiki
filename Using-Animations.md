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
The other type of animations available in Wappler are the ones applied to your repeat regions. First, create a repeat children region which repeats some elements on the page:

