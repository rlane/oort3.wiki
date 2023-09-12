https://oort.rs/tournament/fighter_duel.20230911.9705

# stichinksi

## Radar
This time I used a 'unified' radar setup.
The radar will always scan in an arc defined by a heading and max angle from that heading. 
If the max angle is greater than Pi, the scan is like a normal radar, scanning the whole circle.
While doing this the radar will keep track of contacts for as long as their seen again within 0.5 seconds and assign them some id.
Like in the previous tournament it tries to match radar contacts with the existing known contacts.

Unlike the last time, instead of switching to track mode, the radar has a list of tracked ids.
Every tick the radar makes one step through this list and aims the radar beam at the contact with that id.
When the iteration is done, one scan tick is performed before the iteration repeats.
This way the radar can track many targets and scan for new ones simultaneously.
I also experimented a bit more with track quality / confidence, and have since implemented [kalman filtering](https://en.wikipedia.org/wiki/Kalman_filter) for radar contacts.
Kalman filtering is not used in the tournament AI.

Overall, this design worked very well under the right conditions, but there is still a lot of room for improvement with contact matching and using proper filtering to estimate contact position, velocity and acceleration.
The missiles used this as well, but I think it would have been better if they used the old track mode instead.


## Missiles
A lot of work was done on missiles.
The gist is that missile work with 3 Stages now: Boost, Cruise and Terminal, where the Terminal stage is most similar to the entire missile guidance setup from last time.

During Boost the missile will estimate time to impact (tti) based on closing speed and if tti is negative or larger than 5 seconds, use 5 seconds as tti instead.
The it will accelerate towards the estimated position of the target in tti seconds until the boost fuel budget is exhausted or tti is smaller than 1 second.

In the Cruise stage, which is were the missile spends most of the time in long range engagements, the missile will lazily correct its trajectory until terminal phase is reached.
It calculates tti and clamps it to a maximum of 5 seconds again to estimate the target position on impact.
It also calculates terminal tti, where acceleration towards the target is taken into account.
Then it estimates by how much it will miss the target, how much fuel a correction would cost, and how much acceleration would be necessary to correct for the miss within the terminal tti.
Only when this acceleration exceeds our maximum acceleration or there isn't enough fuel, does the missile actually do the correction.
This lazy mechanism worked quite well to conserve fuel when the target accelerates back and forth during cruise.
Once the terminal tti is less than 5 seconds, or there is more fuel than it can use within the terminal tti, the missile enters the terminal phase.

During the terminal phase, tti is calculate with closing speed and available acceleration.
An acceleration budget is estimated based on fuel and tti.
Then the AI calculate how much sideways acceleration is needed to cancel out any perpendicular velocity within tti.
Any 'leftover' acceleration is used to accelerate towards the target.
If fuel reaches less than 10, the missile coasts.
The missile explodes if it is damaged, the tti is less than TICK_LENGTH or the missile is within the explode distance.
This distance varies, I believe 25 for missiles and 250 for fighters.
Against fighters, ShapedCharge is always used, which sometimes caused a missile that should've hit to miss, because it wasn't pointed towards the target.

That was the main missile guidance, but there are some tricks.
During all stage, except the terminal stage, the missiles send and receive radio messages.
In order to avoid message collisions, most message are sent randomly with 10% or 2% probability each tick.
- MissileInit: Sent from the fighter when a missile is launched. Assigns the launched missile a target and an id.
- TargetUpdate: Sent from fighter and missiles. Gives the receiver an update on target location, velocity and class, in case they haven't seen the target on their radar.
- PotentialTarget: Sent from fighter. If any receiver happens to be on a good intercept path towards the potential target, they switch to that target. This is used to make missile intercept other missiles.
- Pair: Sent from Fighter. Contains two missile ids. Instructs the two missiles to pair up.
- PaitTTI: Sent from missile. Contains sender missile id and sender tti(unclamped).

The pairing is done to have to missile try to sync their time to impact in order to reach the target at the same time and only allow one missile to be shot down.
During the cruise stage, a paired missile would slow down or speed up slightly  depending on whether their own tti was smaller or larger than the received tti of their partner.

The target update and potential target message allow the ship to address specific missiles by id, but this isn't used in the tournament AI.

A lot of this is exposed in the debug text and shapes. Any time a ship sends a message is triangle is drawn around them.


## Point defense
Only missiles that are predicted to fly within 200 distance of the fighter are engaged.
From those missile the one with the smallest intercept time is prioritised.
The calculated lead angle is deflected clockwise or counterclockwise by very small amounts periodically to simulate some bullet spread and account for rotation lag and estimation inaccuracies.
For rotation, a proportional and derivative controller is used with the torque api.
Additionally all threatening missile are also engaged with missiles using the potential target message.

If there are no missiles to shoot, the AI shoots at the enemy fighter.


## Movement
A closing speed of 100 is maintained towards the opponent fighter, while accelerating up and down.
The idea was that constant acceleration would force enemy missiles to use more fuel.
If the fighter got too close to the edge of the arena it accelerates towards the origin.
Again, the edge avoidance seems subpar.
I have also been thinking about using the boost ability to dodge missiles, but I don't see that being any more effective than just shooting the missile instead.

# hopeful-quail

TODO

# rlane

My AI was largely the same as last time but had some bugs fixed:

- Turn towards the center of the map instead of to 0 degrees when we haven't found the enemy yet.
- Launch missiles from outside of guns range.
- Missiles only lock on to enemy fighters.
- Before radar contact, missiles fly toward target's predicted position assuming constant velocity.

Next time it will get a bigger update!

# derivator

TODO