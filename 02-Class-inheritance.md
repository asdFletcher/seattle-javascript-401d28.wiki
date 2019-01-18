## Class inheritance


### Object composition vs Class inheritance
##### Audience: 301 student

It is widely argued (at least in our 401 reading material) that object composition is superior to classical inheritance, and even the JS implementation of classes.


##### What you know
You already know how to create objects

`var obj = { prop1: 'val1', prop2: 'val2' }`

##### What you haven't needed to do

In most 301 projects, you won't have needed to use a variety of different objects that do similar things.

Watch this short, entertaining video:
https://www.youtube.com/watch?v=wfMtDGfHWpA


It is hard to grasp what 'typical' programming languages do to create objects that do almost the same thing as each other. It is usually done with an inheritance model , where the object inherits functionality from a parent. The problem arises when the functionality that a NEW object needs is stored in another object, so that, essentially, many different objects are inherted "into" the new object. This is the reference to the "bannana, gorilla, forest" saying. These inherited objects bring along with them potentially un-needed or un-wanted functionality. Which makes the entire idea of inheritance less flexible. 


Object comopsition is the combination of multiple objects from 'disparate' locations. Essentially meaning that we get to pick and choose which functionality we want to add to our object. We can grab functions from a variety of different locations, and receive ONLY what we ask for. The resulting object is perfect for our needs and our FUTURE needs as well, because we can easily create a new object with similar but slightly different functionality in the same way. This is what is meant when people say that object composition allows the code to be flexible.

The best way to do object composition is to use something called factories:

A factory is sort-of like the constructor functions that you've been using except that it has different syntax, and allows you to use the `Object.assign()` method.

Read this:
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign

The magic step in factories is this `Object.assign()` method. This is where the functions or attributes that we want to add to our object are added. They are "layered" like transparencies in order of parameter, with the later ones over-writing the earlier ones.


Also, Read this semi-long, helpful article:
https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9