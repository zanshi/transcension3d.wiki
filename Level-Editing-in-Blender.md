## Level Editing in Blender
***

### Objects

####Naming conventions

**Dimension**

As a default, all objects in the scene are located in both dimensions of the game-world (i.e. DIMENSION_BOTH). If the object must be in either the first or the second dimension, name it like so:
'[object name]_dim#', where '#' is replaced by either '1' or '2'.

**Physics**

//TODO (bwiberg): expand on this section
***

### Lights

####Naming conventions

Both the "light node" and its child (i.e. the actual light itself) should be named like so:
'light_[light name]'. So a light belonging to only dimension 2 can be named: 'light_crappy_dim2'.

####Light types

**Point lights**

Point lights are created as basic "Point lights" in Blender. Nothing fancy there.

**Directional lights**

Directional lights are created as "Sun lights" in Blender. Currently the engine specifies the light's direction as the vector from the light in the scene to the origin, i.e. the light shines toward the origin in Blender. Keep this in mind.

**Spot lights [NOT YET IMPLEMENTED]**

Spot lights will be implemented if needed.
***

### The Player

The Player is represented by a single camera in the scene, named 'Camera'. Its position and rotation is important, its perspective attributes in Blender are discarded and reset from the engine itself.

***

### Materials

Materials in the engine have four components: **diffuse**, **specular**, **ambient** (all vec3's) and **shininess** (float).

#### Specularity

To set the specularity in blender go to the object's material tab and scroll down to the Specularity section.

![](https://dl-web.dropbox.com/get/Screenshots/Sk%C3%A4rmklipp%202015-05-13%2016.30.00.png?_subject_uid=33665120&w=AACoJ-FlQwNQ6apmn2iOvRfKwTPAjJOO5LM8D0-fWl-EQw)

