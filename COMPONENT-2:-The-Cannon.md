# What is The Cannon?

The Cannon is the main enemy in the current build of the game. It creates an instance of certain gameobjects and adds them force towards certain target. The Cannon uses the CannonScript1 script to perform.

# What inputs are given to The Cannon on each level?

On each level The Cannon gets these varying parameters. 

-<code>public int MaxShots</code>, how many cannonballs are getting shot in total

-<code>public int CannonBallBigAmount</code>, how many bigger cannonballs are getting shot

-<code>public GameObject CannonBall</code>, properties of the CannonBall gameobject

-<code>public GameObject CannonBallBig</code>, porperties of the CannonBallBig gameobject

-<code>public float CoordMin, CoordMax, CoordMinBig, CoordMaxBig, Multiplier, MultiplierBig</code>, bunch of coordinates and multipliers

# How does The Cannon know when to shoot and when to stop shooting?

The shooting control is done with a simple <code>if</code> statement:

<code>if (TotalShots <= MaxShots)</code>

If the <code>TotalShots</code> (Shots that have been shot so far) has not yet exceeded the Maximum amount of shots allowed for the level, we create a new shooting vector and a cannon ball instance based on that.

# How does The Cannon know Where to shoot?

If there are still cannonballs left to shoot, we run the function <code>CreateTargetVector();</code>. This function creates a vector with slight randomness. The vector always has a stable x-coordinate of 20. The y-coordinate is created by picking a random float between the <code>CoordMin</code> and the <code>CoordMax</code>. 










 

