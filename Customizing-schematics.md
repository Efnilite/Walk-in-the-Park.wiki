**Contents**
- [Spawn island](https://github.com/Efnilite/Walk-in-the-Park/wiki/Customizing-schematics#Spawn-island)
- [Parkour schematics](https://github.com/Efnilite/Walk-in-the-Park/wiki/Customizing-schematics#Parkour-schematics)


## Spawn island

**Building your spawn island**

Customizing your spawn island isn't hard. There are no limit restrictions (besides that of the structure block, which is 64x64x64).
In a spawn island schematic, there are 2 important things: where the player spawns and where the parkour begins. This are indicated using special blocks. By default, these blocks are a diamond block for players and an emerald block for the parkour begin. This means that the player will spawn at where the diamond block is located. Don't worry, these `special blocks` will be deleted once the schematic has been pasted.

![](https://i.imgur.com/3Ep7vd9.png)

You can change these blocks into whatever you like in `generation.yml`.

```yaml
# Options for the spawn island
island:
    spawn:
        # The block the player will spawn on
        # This block will be set to air once the schematic's been pasted
        player-block: diamond_block
        yaw: 180
        pitch: 0

    parkour:
        # The block from which the parkour begins
        # This block will be set to air once the schematic's been pasted
        begin-block: emerald_block

        # The directional heading of the parkour
        # Possible options: north, south, west and east.
        heading: north
```

You can also change the yaw/pitch (the direction of where the player is looking) once the player spawns, so that the player will be looking in the right direction. 

Another important thing is the `heading` under the parkour section. You're gonna want to make sure the heading is in a direction that goes away from the schematic, or else the blocks might appear in the schematic. It's a good idea to put the special block for the parkour (by default emerald block) 1 block away from the actual island, on the edge (like in the picture). 


***

**Putting it in the folder**

After you've built your spawn island, you can put it in the `structures` folder in the WITP plugin folder.

![](https://i.imgur.com/aZtGDvq.png)

![](https://i.imgur.com/qDEeBV2.png)

Be sure to name your file `spawn-island.nbt`, or else it won't work.

## Parkour schematics

Parkour schematics also have 2 `special blocks` - this time it's **RED WOOL** and **LIME WOOL**. This red wool indicates that the player has completed the schematic, and thus gets awarded 5 points. Be sure to put these red wool blocks at the end of your schematics. A lime wool block is the start of the schematic. This block is used to get where the schematic should be pasted. 

**Example image**

![](https://i.imgur.com/UWMc6wq.png)

***

**Putting it in the folder**

Adding parkour schematics is easier than changing your spawn island. Simply drag your structure in the folder and name it `parkour-***.nbt` with the stars replaced as a number (so for example: `parkour-2.nbt`, `parkour-69`, etc.). The number doesn't matter, as long as it's different from the rest of the schematics.

![](https://i.imgur.com/V5UbtDs.png)