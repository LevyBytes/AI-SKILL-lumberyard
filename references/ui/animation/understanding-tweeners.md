# Understanding Tweeners

<a id="source-understanding-tweeners-supported-tweener-easing-types-ui-animation-editor-using-the-curve-editor-in-the-ui-animation-editor-"></a> <a id="source-overview"></a> <a id="source-understanding-tweeners"></a> <a id="source-understanding-tweeners-1"></a>

A *tweener* fills in the transition between two images, so it reads as a smooth progression from one frame to the next. In its plainest form, a tweener makes a linear transition. Take a circle that begins at the top of the screen and finishes at the bottom: it moves at one steady, unchanging pace between the two spots, much like something carried along a conveyor belt. To imitate gravity, reach for a quadratic tweener, which starts off accelerating gently and then ramps up sharply toward the end — like dropping an object that does not bounce.

For simulating bounce or elasticity, the bounce and elastic tweeners give you room to maneuver. The animation below demonstrates a bouncing tweener. The ball begins off screen and settles at the bottom, appearing to bounce somewhere between the first and last frames.

Illustration: Ball with bouncing tweener from off-screen to the bottom of the UI screen ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding.md)).

Tweeners apply to more than just position. The animation below pairs a linear tweener on opacity with a bouncing tweener on scale.

Illustration: Linear tweener for opacity (transparent to opaque) and bouncing tweener for scale (small to large) ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-understanding.md)).

There is a lot you can tune on a tweener. Parameters let you change properties like duration, the delay before it starts, how many times it plays, whether it runs from the given value to the current one or the reverse, and more.

To learn what parameters exist and how to apply them, see [Tweener Supported Components](tweener-supported-components/overview.md). You can likewise [create a timeline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-timeline.md) to string animations together using different tween types.
