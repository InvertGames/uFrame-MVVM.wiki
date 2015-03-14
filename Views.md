[Watch on YouTube](https://www.youtube.com/watch?v=P4BX0SI9wBk)

# Introduction
View belongs to the original MVVM pattern and serves a s visual representation of your data. Every View is bound to some ViewModel and react to different data changes which happen with the ViewModel. View and ViewModel communicate with each other using bindings and commands.



# Defining a View
To define a View for a particular Element, you should be in the Element diagram. Here you double click and select “Add View”. You can change the name of the newly created View. And you can have more Views defined for a single Element.



Views are MonoBehaviours, so once you Save and Compile, you can go to the Hierarchy -> Add New Empty GameObject, and drop in the View scripts.



# Using Bindings
In this example, I’m going to use PlayerAvatarView with a sprite renderer defined on the same game object. So a View is a visual representation of the data. Once the data changes, you must react and update. That is why we need some sort of a standard way to report any data modifications. uFrame uses bindings to achieve this.



If you have a View defined and you expand it, you’ll see a Bindings ‘+’ button. If you click this, you’ll get a list of all the available bindings. You can bind to any property, collection, or command of your ViewModel in all the different ways. For example, Standard Property Binding only generates a simple handler to handle the change of a certain property. Let’s add this one, and Save and Compile.



Now we’ll look at the generated code, you will see that the class which corresponds to the PlayerAvatarView got a handler generated. So this method is invoked every time the player condition changes, which is exactly this property.



So let me drop some code to cache my sprite renderer, and make sure you use the overridden awake method to cache any components you’re going to use in the bindings. So now we can easily start creating some visual logic here. Let me add a switch label for the value and generate the labels. Now when my player is alive, I’m going to set the color to green. Also I’m going to set color to red.



Now back to the scene and Play. You see my triangle is green because we’re in the alive condition. I can change those right from the inspector, and you see that the handler works.



# Using Commands
At this point we know how to report changes from the ViewModel to the View, but how do we go back? How can we report something from the View to the ViewModel. For this, we can use commands. Let me drop in some code which will draw a button called “Die”. If you remember in my diagram, I have a command called “Die”. That’s why on my View I got a special method generated which is called “ExecuteDie()”. It does nothing more than execute this command on the ViewModel which this View is bound to.



Now in the PlayerController, I can override the Die() method and set my player’s condition to “Dead”. Now back to the scene and Play. I have this button here, as soon as I click it, my state is changed.



# Using View Components
View Components serve to make your View modular. They are MonoBehaviours, so you can drop them as simple scripts and you can reference them from your View. View Components allow you to easily swap implementations for different parts of your View.



To define a View Component, you right-click on the diagram and select Add View Component. You can then link your View to this View Component. And of course, you can change the name. And after you Save and Compile you can drop this component to the same game object with the View.



Now in the PlayerAvatarView, at any point you can reference MyComponent. And in MyComponent class, you can design this component, and you can do anything you want and here you provide some implementations for specific parts of your View, and then, in the main View, you can use it.