Mods are complicated things, but I've done my best to make developing new objects much easier. To make a new mod, you should start with a file. The file system in Goblins Inc requires that mods are placed inside the Mods folder. You can create a new file, or modify the existing 'StandardItems' file. 
The standard items file should never be deleted, however if you do be sure to replace the items with objects of similar use. For example, if you were to replace the desk with an equivalent workable object. This would be to ensure that gameplay is always achievable, even when the default objects aren't available. Each mod pack is a simple .xml file. There are other files associated with the mods, however we'll get to those later on. 

Assuming you're creating a new mod pack, and not modifying the default StandardItems package. You should create a new xml file, and place it inside the Mods folder.

Once you have a file, open it. Objects are defined using markup language, and are limited in extensibility. However, a great deal of work has gone into allowing you to extend the game as much as possible. 

Every object must be defined using the ModObject tag. Additionally, all objects must have a name.

`
<ModObject name="My fancy new mod">
</ModObject>
`

When creating a purchasable object, you will simply need to add a price attribute to the tag. 

`
<ModObject name="My fancy new mod" price="50">
</ModObject>
`

You can look at the standard items for more examples of attributes you can use with the ModObject tag.

Any object that should be rendered should have a sprite, assign the location of the sprite using the name attribute. Be sure to add the file extension in the name, as it ensures that the file will be loaded properly. Any sprite added should be placed in the Sprites folder, so that the game can automatically detect and load in the appropriate sprites.

`
<ModObject name="My fancy new mod" price="50">
 <sprite name="MissingTexture.png"></sprite>
</ModObject>
`

The sprite tag also allows for dimension attributes for rendering purposes. For example you may use the `dimX="16"` attribute with the `dimY="32"` attribute to set the dimensions of the sprite to 16x32.

If this is a growable, like a tree or flower, add the growable tag. Of course, if you do this, you will need more than one sprite in your sprite sheet.

`
<ModObject name="My fancy new mod" price="50">
 <sprite name="MissingTexture.png"></sprite>
 <growable length="3" rate="2"></growable>
</ModObject>
`

In the above example, the mod object would grow at a rate of once every 2 days, and would have a total of 3 states, or 2 growths. 

If you want to be able to pickup an item, then add the pickup tag.

`
<ModObject name="My fancy new mod" price="50">
 <sprite name="MissingTexture.png"></sprite>
 <growable length="3" rate="2"></growable>
 <pickup></pickup>
</ModObject>
`

If an object should be able to be placed using the construction menu, add the placeable tag. The layer attribute is used to define what layer this object can be placed on.

`
<ModObject name="My fancy new mod" price="50">
 <sprite name="MissingTexture.png"></sprite>
 <growable length="3" rate="2"></growable>
 <placable layer="grass" multi="false"></placable>
</ModObject>
`

The placeable tag has many attributes, that apply to specific situations.

linear(true/false): Defines if an object can only be placed in a line if true, or grid based if false.
ex. `linear="true"'

multi(true/false): Defines if an object can be placed more than one at a time.
ex. `multi="true"'


(WIP) ALL OF THE FEATURES BELOW ARE WORKS IN PROGRESS
If the object should be workable, then you should attach the workable tag. This tag allows goblins to use the object for work.

`
<ModObject name="My fancy new mod" price="50">
 <sprite name="MissingTexture.png"></sprite>
 <workable></workable>
</ModObject>
`

The need tag applies to objects that fulfill a goblin's needs. For example, the default hunger need.
`<need type="hunger">10</need>`