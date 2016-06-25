# General Protocol Information
The diep.io client and server communicate by means of HTML5 Websockets, a low-overhead
protocol that allows for two-way information exchange and "push notifications". 

By "wrapping" the Javascript WebSocket `send` and `onmessage` methods, the provided Chrome extension 
can snoop on the connection (e.g. view and modify packets to/from the server) without worrying about encryption. A relevant code sample from the extension is as follows:
```
var wsInstances = new Set();
window.WebSocket.prototype.send = function(data) {
	if(!wsInstances.has(this)){
		console.log("New WebSocket Used:");
		console.log(this);
		wsInstances.add(this);
		
		// Snoop on incoming websocket traffic.
		var inst = this;
		var proxiedRecv = inst.onmessage;
		this.onmessage = function(event) {
			event = handleRecvData.call(this, event, proxiedRecv);
			return proxiedRecv.call(this, event);
		};
		console.log("Successfully hijacked onmessage handler.");
	}
	data = handleSendData.call(this, data);
	return proxiedSend.call(this, data);
};
```

# Client-to-Server Communication Protocol

![Diep.io Packet Logs (Client to Server)](http://i.imgur.com/IRS1e7o.png)

The client always sends the server a Javascript `Int8Array` (an array of 8-bit signed integers). These
packets' functionality depends on their length:
* An array of size 1 will simply be an array of size 1 containing only the number 5 (e.g. `[5]`). These appear to be a heartbeat/keep-alive message and do not contain any other information.

* An array of size 2 is sent when you upgrade a parameter (for example, movement speed) and takes the form `[3, X]`. 
 * For actual tank upgrades (e.g. to Twin, Tri-Angle, etc.), a packet of the form `[4, Y]` is sent. We are still mapping Y-values to their tank names. 

 * More information on parameter upgrade packets, including X and Y-values, as well as their corresponding parameters or tanks, is available on the wiki page entitled "Upgrade Packets".
* An array of size 6 seems to be sent whenever the mouse cursor starts moving over the spawn screen (e.g. when it says "this is the tale of...").

* An array of size 7 also is only sent when viewing the spawn screen, but this one is sent when the cursor _is_ moving (as opposed to starting to move).

* An array of size 8 has an unknown purpose, but we have observed length-8 packets (just not sure what they do yet).

* An array of size 9 or 10 is only sent when you are either in the game, or observing it, and appears to contain information about: 
 * Your cursor location and angle (e.g. cursor 120 degrees from the center at point AxB, etc.)

 * Your tank location (we believe the server also keeps track of this, however)

 * And your viewing window. For example, if my top-left corner is at 230x620 and my window size is 1080x1120, I would ask the server to send me all tanks/bullets/etc. in that area).

* An array of variable size, where the first number is 2, contains the name you choose in ASCII followed by a `\0`. For example, if I choose the name "bob", my browser would send the packet `[2, 98, 111, 98, 0]`.

* More to come as soon as we figure it out!

# Server-to-Client Communication Protocol

![Server to client communication samples](http://i.imgur.com/2WxcU8h.png)

The server sends the client an `ArrayBuffer`, with the difference being that these appear to have random length,
but do somehow communicate the locations/types of other tanks/shapes/etc. Note that we have not deciphered 
much of the server-to-client protocol yet.

We have discovered that that the first 2 8-bit categories appear to be a header for the message:
 * The first 8-bit sequence contains either a 0 or a 2. If it contains a 0, it is a "regular" packet, and if it contains 2, it appears to be a special packet.

 * The second 8-bit sequence is used as a "counter" if the first number is 0 (you can observe this in the image above). If the first number is 2, its function is unknown.

Unfortunately, server-to-client communication remains largely undeciphered.

In the client JS code (filename: `d.js`), the (prettified) section of code responsible for
handling server communications is:
```
b.onmessage = function(a) {
	a = new Uint8Array(a.data);
	var c = D(a.length);
	ka(a, c);
	b.events.push([1, c, a.length]);
	va()
}
```
Interestingly enough, the `b.events.push([1, c, a.length])` line always appears to push [1, `INTEGER1`, `INTEGER2`]. `INTEGER1` is computed by the `D(a.length)` method that does some complicated number crunching and returns an 
integer. 

The `ka(a, c)` method appears to simply copy the values in array `a` to array `c`, and `va()` appears to be a handler to redraw or update the interface.

### Leaderboard Packet
This packet appears to be sent by the server to the client when a "violent" change in the leaderboard occurs (e.g. someone on the leaderboard is killed). 

Basic structure of leadership packet is as follows (useful for capturing the leaderboard names as well as their approximate scores).

_Note: You must scan the packet for a value of `x` that satisfies the given conditions._

|Offset   |Size(s)     |Value Type |Explanation or Function            |
| ------- | ---------- | --------- | --------------------------------- |
|+0|1 byte|uint8|Either 0 or 2|
|x|1 byte|uint8|Value at this offset must be 11|
|x+8|1 byte|uint8|Value at this offset must be 17|
|x+9...y|varies|string|Ten null-terminated strings in a row|
|y+7...|4 bytes each|float32|Ten scores in a row|

To correctly decode the strings represented as bytes (which are actually UTF-8 or Unicode), the following
function can be used:
```
function decodeUTF8(bytes) {
	// From: https://gist.github.com/pascaldekloe/62546103a1576803dade9269ccf76330
	var s = '';
	var i = 0;
	while (i < bytes.length) {
		var c = bytes[i++];
		if (c > 127) {
			if (c > 191 && c < 224) {
				if (i >= bytes.length) throw 'UTF-8 decode: incomplete 2-byte sequence';
				c = (c & 31) << 6 | bytes[i] & 63;
			} else if (c > 223 && c < 240) {
				if (i + 1 >= bytes.length) throw 'UTF-8 decode: incomplete 3-byte sequence';
				c = (c & 15) << 12 | (bytes[i] & 63) << 6 | bytes[++i] & 63;
			} else if (c > 239 && c < 248) {
				if (i+2 >= bytes.length) throw 'UTF-8 decode: incomplete 4-byte sequence';
				c = (c & 7) << 18 | (bytes[i] & 63) << 12 | (bytes[++i] & 63) << 6 | bytes[++i] & 63;
			} else throw 'UTF-8 decode: unknown multibyte start 0x' + c.toString(16) + ' at index ' + (i - 1);
			++i;
		}

		if (c <= 0xffff) s += String.fromCharCode(c);
		else if (c <= 0x10ffff) {
			c -= 0x10000;
			s += String.fromCharCode(c >> 10 | 0xd800)
			s += String.fromCharCode(c & 0x3FF | 0xdc00)
		} else throw 'UTF-8 decode: code point 0x' + c.toString(16) + ' exceeds UTF-16 reach';
	}
	return s;
}
```