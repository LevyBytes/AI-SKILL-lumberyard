# Lumberyard glossary

<a id="source-lumberyard-0912"></a> <a id="source-glossary"></a>

#

### Glossary

**actor**
A specialized entity that serves as the foundation for the characters in a game.

**additive animation**
An animation you can layer onto a base animation to extend what it does.

**agent**
An autonomous entity from artificial intelligence (AI) that reads its surroundings through sensors and steers its activity toward one or more goals.

**aim pose**
One pose within a set of parametric-blended poses used to have a character aim at given points in the game.

**alpha channel**
An addition to RGB color values that specifies an object's opacity. A value of 0.0 means fully transparent, while 1.0 means fully opaque.

**Amazon GameLift**
A fully managed AWS service that handles cloud deployment, operation, and scaling of game servers for session-based multiplayer titles.

**archetype entity**
A special entity type whose instances are linked. Change a parameter on the archetype entity and every other instance of that entity parameter updates on its own.

**asset**
Whatever digital data the game presents to the user — artwork, a texture, a 3D model, a sound effect, and the like.

**attachment**
A hierarchical object affixed to characters that obeys real-world physics and can be attached, detached, or swapped at runtime in the game. Character attachments range from clothing, weapons, and tools to whole body parts like heads or hands.

**AWS**
Amazon Web Services, a cloud-based infrastructure web services platform for companies of every size.
See also 

**baked**
Computes and stores every calculation for a scene element ahead of time, so the element needn't be processed or rendered in real time during the game. It's common for lighting or physics, and also goes by *prebaked*.

**bind pose**
The pose in which a character sits at the moment its mesh (skin) is bound to the skeleton; the skeleton dictates that pose.

**blend shape**
A technique that records a deformed mesh as a sequence of vertex positions, then interpolates the vertices between those saved positions at every animation keyframe. It also goes by *morph target animation* and *per-vertex animation*.

**blend space**
Animation blending treated like geometry. The kinematic, physical, and other high-level motion parameters of a character are mapped onto corresponding features held in animation clips, and keeping motion as parameters this way opens the door to controllable, interactive animations. Concretely, each animation gets bound to a 1D, 2D, or 3D position inside the blend space. It also goes by *bspace*.

**bloom**
An effect that mimics an imaging artifact of real-world cameras. It shows up as fringes or feathers of light bleeding out from the edge of a bright region in an image, giving the impression that a bright light is overwhelming the camera.

**boids**
Entities that imitate living animals, with simulated group behavior and obstacle avoidance.

**brush**
A simple 3D shape bound to an entity that lends it a particular look. Brushes serve static objects.

**bspace**
See blend space.

**bump map**
A grayscale image that makes an object render more realistically by adding small displacements to its surface without altering its geometry. It does this by perturbing a rendered object's surface normals during lighting; the bump map's values set how much perturbation occurs.

**Cloud Canvas**
A tool for building connected gameplay using Lumberyard together with AWS services such as Amazon Cognito, Amazon DynamoDB, AWS Lambda, Amazon S3, Amazon SNS, and Amazon SQS.

**collision proxy**
A simplified geometric shape standing in for a more complex piece of geometry to support a fast first-pass collision detection.

**cooking**
A pre-processing step that turns data such as mesh geometry into formats PhysX can use. Cooking also builds data structures and works out intermediate results offline, sparing computation at runtime.

**cubemap**
A set of six squares representing reflections from the environment. The six squares make up the faces of an imaginary cube wrapped around an object.

**cutscene**
A noninteractive cinematic game sequence, usually employed to advance the plot during gameplay.

**damping**
The gradual easing-off of movement, vibration, or intensity.
