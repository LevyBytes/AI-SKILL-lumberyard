# Bending: Bending, Gravity Bending

<a id="source-bending"></a> <a id="source-bending-1"></a> <a id="source-gravity-bending"></a>

Beyond combing fur by vertex normal, Lumberyard offers three further bending types: **Wind Bending**, **Gravity Bending**, and **Motion Bending**. Govern how strong the bending is through the [Material Parameter](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-materialsettings.md) **Stiffness**, which sets how strongly the fur resists changing.

### Gravity Bending

Tune gravity bending through the [shader parameter](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-materialsettings.md) **Fur Maximum Gravity**. Gravity weighs in most where the fur points away from the world's surface, and it pulls harder on the tips of the fur pieces.

For instance, the image below shows a fur ball under very little gravity. The next image shows that same fur ball with a higher maximum gravity.

Illustration: Example fur sphere with high maximum gravity applied. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-features-bending.md)).

Illustration: Example fur object with low gravity applied. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-features-bending.md)).
