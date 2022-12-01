Example would be as so.

#### Updating worlds from Dr Troggs to MCSkyBlock fabric. 

1) Install a [NBT Editor](https://github.com/jaquadro/NBTExplorer) or use on [online](https://irath96.github.io/webNBT/)
2) Install fabric and also fabric-api and MCSkyblockFabric
3) Install [MCA Selector](https://github.com/Querz/mcaselector) (for removing chunks later on). [Troubleshooting link](https://github.com/Querz/mcaselector/wiki/Installation)
4) Backup your world and then create a copy so you can test with this copy. 
5) Go to the world directory and open up ```level.dat``` in the NBT editor
   a) navigate to _Data->worldGenSettings->dimentions->minecraft overworld->generator->type_ and change the value to 
 **mcskyblock:skyblock**
   b) navigate to _Data->worldGenSettings->dimentions->minecraft nether->generator->type_ and change the value to **mcskyblock:skyblock**
6) Save and quit
7) If you have old chunks that got generated from outside the world boarder. You can remove these easily with the program MCA Selector. 
   a) open the World -> overworld(the name of your world) in MCA Selector and find all chunks that are generated select them (left click, right to unselect). click **Selection -> delete Selected Chunks** For pesky single chunks you can zoom in to get better control.
8) Do the same thing(as step seven) but choose DIM-1(the nether) when opening up the world.
9) Now in your save folder navigate to _data -> functions -> skyblock_ and open up _loop.mcfunction_. Make it look like this. Note the # in the start of each line. 

```
#scoreboard players set @a end 0
#scoreboard players set @a end 1 {Dimension:1}

#execute @a[score_end_min=1] ~ ~ ~ worldborder set 39999984
#execute @a[score_end=0] ~ ~ ~ worldborder set 20032
```

**Save the file.**

10) In your save folder navigate to -> skyblockDatapack -> data -> skyblock- >functions and open up world_boarder.mcfunction. Make it look like this.

```
# execute unless entity @s[nbt={Dimension:"minecraft:the_end"}] run tp @s 0 256 0
# advancement revoke @s only skyblock:skyblock/world_boarder
```

**Save the file.**

11) Open up the copy world in minecraft and now you should have ported your world over. If something went wrong use your backup.

Again this is just a suggestion. Let me know if you have any questions. I tested the above method on 1.19.2

