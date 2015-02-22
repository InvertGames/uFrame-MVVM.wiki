### Snippets, references, samples of UniRX Observables usage in uFrame.

Inspired by http://rxwiki.wikidot.com/101samples

Please feel free to add more!

***

Simple RX Time. Should be self explanatory.

<pre><code>
this.UpdateAsObservable().Subscribe(_=>{ Debug.Log("THIS IS CALLED EVERY FRAME") });
</code></pre>

<pre><code>
this.UpdateAsObservable().Where(_=>Input.GetMouseButtonDown(0)).Subscribe(_=>{ Debug.Log("THIS IS CALLED when the mouse button is down") });
</code></pre>

<pre><code>
this.UpdateAsObservable().Where(_=>Input.GetMouseButtonDown(0)).Throttle(TimeSpan.FromSeconds(1)).Subscribe(_=>{ Debug.Log("This is only called once person second. This keeps many clicks from firing this to quickly") });
</code></pre>

***



Once per second, execute command to damage player
<pre><code>
Observable.Interval(TimeSpan.FromMilliseconds(1000))
	.Subscribe(_ => {
			ExecutedamagePerSecondTick(); 
	}).DisposeWhenChanged(Player.healthStateProperty);

</code></pre>


***

Time based functionality without co-routines in controller to trigger waves.
<pre><code>
if (state is Wave)
{
	// Wait for the alloted amount of time
	Observable.Interval(TimeSpan.FromSeconds(wavesFPSGame.SpawnWaitSeconds))
	.Where(_ => wavesFPSGame.WavesState is Wave)
	.Take(wavesFPSGame.KillsToNextWave)
	.Subscribe(l => {
		SpawnEnemy();
	});
}
</code></pre>


***

uGUI events as observables.  A button as an event stream in your view. 
<pre><code>

Button poorButton;  // Our button.
 
poorButton.AsClickObservable()
	.Where(_ => YOUR FILTER )
	.Throttle(_ => PREVENT SPAMMING )
	.DelayFrame( FRAMES TO DELAY )
	.SkipWhile( SKIP FIRST TAPS IF CONDITION IS NOT MET )
	.Subscribe(_ =>
	{
		USE LIKE SIMPLE OBSERVABLE
	});

</code></pre>




***

Flash sprites on and off rapidly.
<pre><code>
	var sprites = GetComponentsInChildren<SpriteRenderer>().ToList ();

	if(value){
		Observable.Interval(TimeSpan.FromMilliseconds(100))
				.Subscribe(l => 
				{
					if (Character.isInvulnerable)
						sprites.ForEach(s => s.enabled = 1 % 2 == 0);
				}).DisposeWhenChanged(Character._isInvulnerableProperty);
		}
		else
		{
			sprites.ForEach(s => s.enabled = true);
		}

</code></pre>

***

Bind to state machines last state
<pre><code>
{StateMachineProperty}Property.Subscribe(_=>{  {StateMachineProperty}Property.LastState });
</code></pre>

***

Setting up a subscription for when a state changes 
```
// Do something on state changes
myViewModel.myStateMachine.StateMachine
    .Subscribe(newState => {
       // Do something now that state has changed
    });

// Listen for a single state change then stop listening
myViewModel.myStateMachine.StateMachine
    .Single()
    .Subscribe(newState => {
       // Do something once
    });
```

***

Bind to various trigger and collision events. Filter by the type of view specified.

Triggers.
<pre><code>
this.BindViewTriggerWith<PlayerViewBase>(CollisionEventType.Enter, (_ )=> ExecutePlayerEntered() );
</code></pre>

Collision events. Requires at least one non-kinematic rigidbody.
http://docs.unity3d.com/ScriptReference/Collider.OnCollisionEnter.html
<pre><code>
this.BindViewCollisionWith<PlayerViewBase>(CollisionEventType.Enter, (_ )=> ExecutePlayerEntered() );
</code></pre>



***

Bind to various trigger and collision events, and subscribe to changes on the ViewModel of the object that entered your trigger.

On the view attached to your game object with the trigger:

<pre><code>
this.BindViewTriggerWith<ThingyView>(CollisionEventType.Enter, _thingyView => ExecuteSubscribeToViewModel(_thingyView.ViewModelObject as ThingyViewModel));

this.BindViewTriggerWith<ThingyBarView>(CollisionEventType.Exit, _thingyView => ExecuteUnsubscribeFromThingy(_thingyView.ViewModelObject as ThingyViewModel));
</code></pre>


In your element's controller:

<pre><code>
public override void SubscribeToViewModel (ThisViewModel this, ThingyViewModel arg)
{
    base.SubscribeToThingy (this, arg);
		
    this.Thingy = arg;
    this.Thingy.StateProperty
    .Where(s => s == ThingyState.Dead)
    .Subscribe( _ => ExecuteCommand(this.Idle))
    .DisposeWhenChanged(this.ThingyProperty);
}
	
public override void UnsubscribeFromViewModel (ThisViewModel this, ThingyViewModel arg)
{
    base.UnsubscribeFromViewModel (this, arg);
		
    this.Thingy = null;
}
</code></pre>