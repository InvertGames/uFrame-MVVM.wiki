#Computed Properties

[Watch on Youtube](https://www.youtube.com/watch?v=09gPdNbidDs)

These are defined/expressed  using standalone nodes, usually expressing dependency on regular properties by dragging output connectors on regular properties to the computer property. For example, you could have a FullName computed property that is based on a FirstName and LastName property defined on your element. 

![](http://i.imgur.com/smUOT6q.png)

After generating code, you can override methods on the ViewModel. These override methods follow the naming convention of ComputePropertyName(). Here for example, we're using "ComputeFullName"

![](http://i.imgur.com/eocw4Pg.png)

You can remove the base invocation and return your own method for computing the property. 

![](http://i.imgur.com/i45BGku.png)

The corresponding View can then be used to view the computer property in real time. Whenever a dependent property is updated, the computed property gets a notification and is recalculated using the new method defined in the ViewModel.

![](http://i.imgur.com/NcgF9Lu.png)

![](http://i.imgur.com/D0aYCtA.png)

**ADVANCED TECHNIQUE**

uFrame allows computed properties to be made dependent on the child element property of an element. Here we have a link the the employee card. 

![](http://i.imgur.com/Pd7UUwm.png)

Drag the connector from the parent element's property that is going to reference the child element over to the computer property; this will add a "+" button. If you click it, the editor will allow you to choose from  all the properties of the card to use in your computed property. In this example the parent element has a property called "Card" that's connected to the child card element. We want to add the card's ID property.

![](http://i.imgur.com/1aZkbRj.png)

You can then change your computation method to reference the properties of a child element. Here, we still have our full name, but whenever we get our card, we'll also add the ID here.

![](http://i.imgur.com/Mdo5oga.png)

Make sure to then assign the reference ViewModel in the inspector. Here, we assign our card to the proper ViewModel reference.

![](http://i.imgur.com/RlsBTTa.png)

When we hit play, we can see that the employee ID "3" is added to the name. Change this number and you'll see that it updates in real time.

![](http://i.imgur.com/6e0U6Jg.png)

![](http://i.imgur.com/TO1pX2Z.png)

If you really need to do some crazy things like multiple level dependency, you can still do it using the code itself. For example, on your ViewModel, once you've defined a computed property, you'll get two methods. One of these is "GetComputedPropertyNameDependents" ("Get~Dependents"). Here it's "GetFullNameDependents" because our computed property is named "FullName". Our base invocation which returns all the dependencies expressed in the diagram, but you can also add your own here. And of course, you're responsible for keeping track of those.

![](http://i.imgur.com/kgxCXOF.png)

You'll also always get a bind method on the ViewModel, where you can setup any events and observables and invoke the "ResetComputedPropertyName()" (Reset~()), reassigning all the dependents for that computed property and recalculating it. So for example, if you didn't have the ability to setup that dependency in your diagram, you could set it up by resetting your dependency every time that property is changed. In this case, even if you change the card, it's going to work automatically for you.

![](http://i.imgur.com/XAWaZQg.png)

Computed properties can be dependent on regular properties, scene properties, and other computed properties by dragging the output of one computed property to another.

![](http://i.imgur.com/ZYgz8qV.png)

Computed properties can also serve as triggers for state machines, which you can learn more about in the state machines tutorial.