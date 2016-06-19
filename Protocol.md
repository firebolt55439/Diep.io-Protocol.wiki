# Client-to-Server Communication Protocol
The client always sends the server a Javascript Int8Array (an array of 8-bit signed integers). These
packets' functionality depends on their length:
* A packet of length 1 will simply be [5] (e.g. array of size 1 with only the number 5). These appears to be a heartbeat/keep-alive message and not relevant for anything else.

* A packet of length 2 appears to be sent twice when you upgrade a parameter (for example, movement speed) and take the forms [3, X] then [3, Y].
 * Each combination of X and Y is a unique upgrade. So far, we have mapped X=0 and Y=12 to be the upgrade for Health Regen, but there is a separate page on this.
* A packet of length 6 seems to be sent whenever the mouse cursor starts moving over the spawn screen (e.g. when it says "this is the tale of...").

* A packet of length 7 also is only sent when viewing the spawn screen, but this one is sent when the cursor _is_ moving (as opposed to starting to move).

* A packet of length 8 has an unknown purpose, but we have observed length-8 packets (just not sure what they do yet).

* A packet of length 9 or 10 is only sent when you are either in the game, or observing it, and appears to contain information about: 
 * Your cursor location and angle (e.g. cursor 120 degrees from the center at point AxB, etc.)
 * Your tank location (I believe the server also keeps track of this though)
 * And your viewing window. For example, if my top-left corner is at 230x620 and my window size is 1080x1120, I would ask the server to send me all tanks/bullets/etc. in that area).

* More to come as soon as we figure them out!