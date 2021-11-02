**Contents**
- [Spawn island](https://github.com/Efnilite/Walk-in-the-Park/wiki/Customizing-schematics#Spawn-island)
- [Parkour schematics](https://github.com/Efnilite/Walk-in-the-Park/wiki/Customizing-schematics#Parkour-schematics)


## Spawn island

**Building your spawn island**

Customizing your spawn island isn't hard. There are no limit restrictions.
In a spawn island schematic, there are 2 important things: where the player spawns and where the parkour begins. This are indicated using special blocks. By default, these blocks are a diamond block for players and an emerald block for the parkour begin. This means that the player will spawn at where the diamond block is located. Don't worry, these special blocks will be deleted once the schematic has been pasted.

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

### Use `/witp schematic` to select and save the file!

After you've built your spawn island and save it, **rename the file to `spawn-island.witp`**, delete the old spawn island, and you're done!

Be sure to reload the plugin (`/witp reload`) once you've added all your schematics!

## Parkour schematics

Parkour schematics also have 2 special blocks - this time it's **`RED WOOL`** and **`LIME WOOL`**. This red wool indicates that the player has completed the schematic, and thus gets awarded 10 points. Be sure to put these red wool blocks at the end of your schematics. A lime wool block is the start of the schematic. This block is used to get where the schematic should be pasted. 

Currently, the pasting system only works properly if you build your schematics in the **`NORTH`** direction. This means when you go to the lime wool block, and look at the red wool block, the direction should be north.

**Example image**

![](https://i.imgur.com/UWMc6wq.png)

**Putting it in the folder**

### Use `/witp schematic` to select and save the file!

After saving, you don't have to do anything except for 1 thing, besides change the random number (if you want).

**You have to add your schematic to `schematics.yml`! Explanation is provided in the file.**

Be sure to reload the plugin (`/witp reload`) once you've added all your schematics!