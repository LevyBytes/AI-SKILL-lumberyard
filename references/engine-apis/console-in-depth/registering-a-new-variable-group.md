# Console in Depth

<a id="source-registering-a-new-variable-group"></a> <a id="source-console-variable-group-documentation"></a> <a id="source-checking-if-a-console-variable-group-value-represents-the-state-of-the-variables-it-controls"></a> <a id="source-from-the-console"></a> <a id="source-from-c-code"></a> <a id="source-deferred-execution-of-command-line-console-commands"></a>

Register a new variable group by adding a fresh `.cfg` text file to the `GameSDK\config\CVarGroups` directory.

`sys_spec_Particles.cfg`

```
[default]
; default of this CVarGroup
= 4
e_particles_lod=1
e_particles_max_emitter_draw_screen=64

[1]
e_particles_lod=0.75
e_particles_max_emitter_draw_screen=1

[2]
e_particles_max_emitter_draw_screen=4

[3]
e_particles_max_emitter_draw_screen=16
```

This builds a new console variable group called `sys_spec_Particles` that acts like an integer console variable. Its default state is `4` (set on the line after the comment in the example).

Changing the variable applies the new state. Console variables absent from the `.cfg` file go unset. Every console variable must appear in the default section; breaking this rule prints an error message.

When a console variable isn't listed in a custom section, the value from the default section applies.

### Console variable group documentation

Documentation for the console variable group is produced automatically.

`sys_spec_Particles`

```
Console variable group to apply settings to multiple variables

sys_spec_Particles [1/2/3/4/x]:
 ... e_particles_lod = 0.75/1/1/1/1
 ... e_particles_max_screen_fill = 16/32/64/128/128
 ... e_particles_object_collisions = 0/1/1/1/1
 ... e_particles_quality = 1/2/3/4/4
 ... e_water_ocean_soft_particles = 0/1/1/1/1
 ... r_UseSoftParticles = 0/1/1/1/1
```

### Checking if a console variable group value represents the state of the variables it controls

#### From the console

From the console, type the console variable group name and press tab. When the variable value isn't represented, the console prints the value of `RealState`.

```
sys_spec_Particles=2 [REQUIRE_NET_SYNC] RealState=3
sys_spec_Sound=1 [REQUIRE_NET_SYNC] RealState=CUSTOM
sys_spec_Texture=1 [REQUIRE_NET_SYNC]
```

Run the console command `sys_RestoreSpec` to find out why the `sys_spec_` variables aren't representing the correct states.

#### From C++ code

From code, call the `GetRealIVal()` member function and compare what it returns against the result of `GetIVal()` on `ICVar`.

### Deferred execution of command line console commands

Commands passed through the command line with the `+` prefix land in a separate list, apart from the other console commands.

That list lets the application spread the execution of those commands across several frames instead of running them all in one go.
