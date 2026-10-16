# Adding Vegetation Bending Effects: Adding Vegetation Bending Effects

<a id="source-adding-vegetation-bending-effects"></a> <a id="source-adding-vegetation-bending-effects-1"></a>

Three techniques are available in Lumberyard for giving vegetation believable bending motion:
+ **Touch (Collision) Bending** – sway on bigger plants triggered when players bump or push through the branches
+ **Detail (Wind) Bending** – true-to-life wind motion on bigger plants, driven by painted vertex colors together with the environment's wind settings
+ **Automerged (Wind) Bending** – true-to-life wind motion on grass, driven by the vegetation's own properties plus the environment's wind settings

Touch and detail bending effects can be combined; a player might, for instance, push past a branch that's also swaying in the breeze. For objects such as grass, use automerged bending on its own.

In terms of cost, detail bending is the cheapest, touch bending costs more, and automerged bending is the most expensive of the three.

**Topics**
+ [Adding Touch (Collision) Bending Effects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-touch-intro.md)
+ [Adding Detail Bending Effects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-detail-intro.md)
+ [Using AutoMerged Wind Bending Effects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-bending-automerged-intro.md)
