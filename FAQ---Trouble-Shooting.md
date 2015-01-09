### Frequently asked Questions, Problems and possible solutions...

Questions that frequently come up in IRC.
Reminders of approaches to take when trouble-shooting or bug fixing.

Please add more.

***

**The bindings on my view don't seem to be working?  
I alter them and the 'changed' methods don't seem to be called...**

* The binds are ticked on the view inspector?

* The view definitely contains the relevant binds and is saved, compiled?

* Have you overridden the Bind() method in the view?
<pre><code>
public override void Bind ()
{
 base.Bind(); // Essential!
}
</code></pre>
If yes, ensure that the base.Bind(); is present






***