# PhysX Character Controller: Differences Between PhysX and Legacy Character Physics Components

<a id="source-differences-between-physx-and-legacy-character-physics-components"></a>

Character controllers tend to be either **kinematic** or **dynamic**. A dynamic character controller is driven by its velocity or by forces applied to it. A kinematic character controller is driven straight through its position. Both controller types come with trade-offs.

For more, see [Character Controllers] in the NVIDIA documentation.

Within Lumberyard, the **PhysX Character Controller** component is kinematic. By contrast, the legacy character physics component is dynamic.

Because the **PhysX Character Controller** component is kinematic and immune to outside forces, gravity has no effect on it out of the box. That separation lets you script custom gravity behavior with Script Canvas or C++. When dynamic objects strike kinematic controllers, the controllers act as though they carry infinite mass. It's your own gameplay logic that decides how the controller reacts to collisions, such as recoil from heavy hits.


Prerequisites: [owning PhysX Character Controller context](using-the-phys-x-character-controller-component.md).
