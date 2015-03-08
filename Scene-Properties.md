#Scene Properties

[Watch on Youtube](https://www.youtube.com/watch?v=shlvL6Fhq8o)

Sometimes when designing your logic, you want to rely on values that come from a view, like position, rotation, or distance to something. Scene properties act almost like regular properties, except that its value is set in the view.

![](http://i.imgur.com/CwP86Nb.png)

For example, you have two elements, one containing a property of the other type that you want to reference. This is created by simply creating a property and then dragging the connector from the property to your target element. Both elements have their views defined. Additionally, your main element view has a "~Changed" binding to the property that you are using to reference your secondary element. In your scene, you could use a few objects prepared utilizing the main view, along with a single object that has the secondary view you are referencing.

![](http://i.imgur.com/HtbAkFI.png)

For example, you have your enemies that you want to always face your target, and you need to somehow transfer the position of the target to your enemies. This is certainly a property that belongs to a View, so you first need to define a scene property on your square. To do this, you need to first create a regular property on your square called AvatarPosition of type Vector, and then link it to the view by dragging the output connector to the View. Save and compile.


Open your controller file for the secondary element. If you refer to your elementName.AvatarPosition property, you should now see that it is available.

![](http://i.imgur.com/4nBynfY.png)

Now open your secondary element View. You should have also have access to a very special method generated called "CalculateAvatarPosition()" (CalculateScenePropertyName()). If you override this, you can explicitly tell uFrame how to get the value for this property. In this instance, you could cache Transform _transform = transform in your start method, then in your Calculate method, return _transform.position. Under the hood, this will be invoked every Update() method so that uFrame can keep track of this and update the property on the ViewModel accordingly.

![](http://i.imgur.com/LedtH9D.png)

Now look at your main element View. It should already have generated a TargetChanged handler for you when you created the binding. Inside of this, leave the base invocation and bind the property using 

    this.BindProperty(MainElementName.Target.AvatarPositionProperty, p =>
        transform.up = (p - transform.position).normalized;
        )).DisposeWhenChanged(Triangle.TargetProperty);

![](http://i.imgur.com/JJW2DPJ.png)

***NOTE*** the p above is you specifying a handler, which is also of type Vector3 and equal to your AvatarPosition value at the time of binding invocation. The DisposeWhenChanged method will unbind the property whenever the target has changed. The transform.up = (p - transform.position).normalized; bit will just face your main element sprite to face the specified p point

This is a good example of how you can kind of access the view properties without actually getting a reference to the view; you didn't have to explicitly find the target view. Instead, you can just have a reference to the target ViewModel.  However, you could also use scene properties to describe some logic in the controller, or you could create some computed properties based on your scene properties.

Your CalculateAvatarPosition method is going to be invoked every update cycle to the the AvatarPosition variable up to date, bringing possible performance issues to mind. This can be tweaked to be as efficient and flexible as you want. On your secondary element View, you have another method availabel called GetAvatarPositionObservable() (Get~Observable). If you override this, you can explicitly specify what kind of observable you want to be used in order to update your AvatarPosition.

![](http://i.imgur.com/60UMpKl.png)

    protected override IObservable<Vector3>GetAvatarPositionObservable()
    {
        return PositionAsObservable;
    }


Whatever you return here will NOT necessarily use CalculateAvatarPosition; in fact, if you're familiar with reactive extensions and observables, you can get as creative as you want here and create your own observables. If you're not familiar with UniRX, then uFrame provides you with some helper properties which are in fact observables, one of which is PositionAsObservable. It's an observable object which belongs to that particular View, and you can subscribe to this using a handler with a Vector3 argument (PositionAsObservable.Subscribe...). If you return this, uFrame will automatically subscribe to this and instead of using CalculateAvatarPosition every frame, it's going to use that observable to update your AvatarPosition. The good thing about this property/observable is that it only invokes its handlers when the position of the View has actually changed, so it's really efficient when it comes to updating your scene properties. 

![](http://i.imgur.com/6N1vYSk.png)

It's also really flexible; with an observable you can easily create other observables using some handy chaining methods. For example, if you only want your position updating when it's changing, but only once per second, you can easily do this by using the sample extension method, with TimeSpace interval taken from seconds. This way your property will only be updated once per second, and only if it's actually changed.

![](http://i.imgur.com/rNXDowY.png)

    protected override IObservable<Vector3>GetAvatarPositionObservable()
    {
         return PositionAsObservable.Sample(TimeSpan.FromSeconds(1f));
    }


This new observable is not going to use the CalculateAvatarPosition. To force it to do so,  you can just select whatever comes in and return CalculateAvatarPosition. In this case, you're not going to use whatever comes from your position obersvable. Instead, you'll want to return your CalculateAvatarPosition, but this will only be invoked once your actual position has changed. So basically, you can divide it into when to do it and actually what to do, so here you can provide any kinds of calculations given that you actually use this method.

![](http://i.imgur.com/1KcOnOW.png)

    protected override IObservable<Vector3>GetAvatarPositionObservable()
    {
        return PositionAsObservable.Sample(TimeSpan.FromSeconds(1f)).Select(p=>CalculateAvatarPosition());
    }