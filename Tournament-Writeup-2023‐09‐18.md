# rlane

## Strategy

The fighter aims to fly in a circle around the origin, choosing the direction that takes it farther from the enemy fighter. The goal is to defeat missiles by running them out of fuel. I found this worked better than attempting to shoot down incoming missiles from a long distance, presumably because the main thrusters are much more powerful than the lateral ones and delaying turning to shoot at missiles means it can keep using the main thrusters to accelerate. It ignores missiles that are more than 2 km away or aren't headed right for us.

After 120 seconds it abandons the evasive strategy and seeks towards the enemy fighter. It also overrides normal movement to avoid the edge of the map.

## Radar

The fighter's radar starts by scanning the line at the other side of the map where the enemy fighter can spawn. This can speed up the initial search versus scanning in a full circle.

Once the enemy fighter is found then the radar alternates between refreshing existing tracks and searching for incoming missiles. The search for missiles is done in an arc centered on the enemy fighter under the assumption that they'll be coming from that direction.

The radar attempts to differentiate targets that are at the same bearing but different ranges. When the search mode finds a contact it will push the sections closer and further than the contact into a stack to be explored next, using the min/max distance filters of the radar.

A simple weighted moving average is used for filtering. I still need to implement a Kalman filter...

## Radio

Radio messages are timestamped, checksummed, and encrypted. It uses frequency hopping to evade jamming. There's only a single message type implemented which contains the position and velocity of the enemy fighter.

Missiles randomly alternate between listening for updates from the friendly fighter and watching random channels for enemy radio messages. Once an enemy radio message is found the missile will spend a portion of its time replaying that message on the channel where it was recorded. My goal was to do a replay attack that would give enemy missiles stale data or at least jam their channel. I assumed the top opponents would have checksums on their messages and so corrupting them wouldn't be effective. I saw the replay attack increased the win rate against stichinksi's AI from the previous tournament by 10%.

## Radar Jamming

The fighter doesn't use its radar for jamming but the missiles do until they get within 12 km and start searching with their own radars. Since the missiles are often between the friendly and enemy fighters this can help break the enemy's lock.

## Miscellaneous

- Missiles consume target updates over radio if the SNR given in the message is higher than what the missile's own radar is returning.
- Missiles fly to a spot slightly offset to the side of target in order to be harder to hit.

# stichinski

TODO

# hopeful-quail

TODO

# derivator

TODO