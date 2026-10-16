# Supported Tweener Easing Types: Supported Tweener Easing Types

<a id="source-supported-tweener-easing-types"></a> <a id="source-supported-tweener-easing-types-1"></a>

The simplest way to picture Scripted Entity Tweener easing types is to plot them on a graph of position against time. You can read the resulting line as speed, even if that is not strictly what it represents.

Real-world objects seldom move uniformly. A rocket lifting off the ground builds momentum slowly at first, then accelerates hard as it climbs toward the sky; charted on a position-versus-time graph, that motion would resemble a quartic or quintic easing-in function. Picture instead a bouncy ball let go from some height: it speeds up toward the floor and strikes it at a given velocity, rebounds upward at that same velocity, slows as it nears the peak of its arc, and then gravity hauls it back down for another bounce; on a position-versus-time graph that resembles the bounce easing-out function.

The [tweener ease methods](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-parameters.md#ui-animating-tweener-easemethod) that Lumberyard supports work as [easing in, easing out, and easing in-out](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-parameters.md#ui-animating-tweener-easetype) functions (ease type).

**Note**
The images that follow are taken from .

**Linear**
No easing in or out at all. Nothing accelerates or decelerates. Movement stays constant, like a conveyor belt running.

Illustration: Linear easing function ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding-types.md)).

**Quadratic**
The easing-in function begins from zero velocity and then speeds up.
The easing-out function begins at some velocity and slows to zero.
The easing-in-out function begins at zero velocity, accelerates to the midpoint, and then slows back to zero.
The graphs below depict quadratic ease in, quadratic ease out, and quadratic ease in-out functions.

Illustration: Quadratic easing in, out, and in-out functions ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding-types.md)).

**Cubic**
Resembles quadratic but with a steeper curve, meaning a gentler rate of acceleration or deceleration up front followed by a swift one.
The graphs below depict cubic ease in, cubic ease out, and cubic ease in-out functions.

Illustration: Cubic easing in, out, and in-out functions ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding-types.md)).

**Quart**
Resembles cubic but with an even gentler rate of acceleration or deceleration followed by an even quicker one.
The graphs below depict quartic ease in, quartic ease out, and quartic ease in-out functions.

Illustration: Quartic easing in, out, and in-out functions ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding-types.md)).

**Quint**
Resembles quart but with an even gentler rate of acceleration or deceleration followed by an even quicker one.
The graphs below depict quintic ease in, quintic ease out, and quintic ease in-out functions.

Illustration: Quintic easing in, out, and in-out functions ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding-types.md)).

**Sine**
Built on a sine or cosine function. Eases in or out gently, holding a nearly steady speed much like the linear function.
The graphs below depict sinusoidal ease in, sinusoidal ease out, and sinusoidal ease in-out functions.

Illustration: Sinusoidal easing in, out, and in-out functions ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding-types.md)).

**Exponential**
Resembles cubic.
The graphs below depict exponential ease in, exponential ease out, and exponential ease in-out functions.

Illustration: Exponential easing in, out, and in-out functions ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding-types.md)).

**Circular**
Built on the equation for half a circle. The graph in the image below is stretched vertically so you can make out how it traces part of a circle.
The graphs below depict circular ease in, circular ease out, and circular ease in-out functions.

Illustration: Circular easing in, out, and in-out functions ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding-types.md)).

**Elastic**
Think of an elastic easing-out function as a plucked guitar string. The string oscillates up and down with shrinking frequency until it settles. Easing in is that same motion run in reverse.
The graphs below depict elastic ease in, elastic ease out, and elastic ease in-out functions.

Illustration: Elastic easing in, out, and in-out functions ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding-types.md)).

**Back**
Picture a back easing-in function as a toy car dragged backward to wind up its springs and then let go.
The graphs below depict back ease in, back ease out, and back ease in-out functions.

Illustration: Back easing in, out, and in-out functions ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding-types.md)).

**Bounce**
Portrays a bouncing motion. A rubber ball dropped from height, for instance, follows a bounce easing-out function as it bounces and finally settles.
The graphs below depict bounce ease in, bounce ease out, and bounce ease in out functions.

Illustration: Bounce easing in, out, and in-out functions ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding-types.md)).
