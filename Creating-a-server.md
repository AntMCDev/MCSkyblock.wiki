# Forge
1. Download the version of the Forge installer that you want to run this mod for: [https://files.minecraftforge.net/net/minecraftforge/forge/](https://files.minecraftforge.net/net/minecraftforge/forge/)
2. Run the JAR, choosing "Install Server". It's usually a good idea to install into a sub-directory (e.g. /forge_server)
3. Drop this mod's JAR file into the /mods folder in the installation directory, along with it's dependency of Cloth Config (make sure to use the Forge version):
- (Optional) [https://www.curseforge.com/minecraft/mc-mods/cloth-config](https://www.curseforge.com/minecraft/mc-mods/cloth-config)


# Fabric
1. Download the the Fabric installer: [https://fabricmc.net/use/installer/](https://fabricmc.net/use/installer/)
2. Run the installer, choosing "Server" > "Install". It's usually a good idea to install into a sub-directory (e.g. /fabric_server)
3. Drop this mod's JAR file into the /mods folder in the installation directory, along with it's dependencies:
- [https://www.curseforge.com/minecraft/mc-mods/fabric-api](https://www.curseforge.com/minecraft/mc-mods/fabric-api)
- (Optional) [https://www.curseforge.com/minecraft/mc-mods/cloth-config](https://www.curseforge.com/minecraft/mc-mods/cloth-config)
- (Optional) [https://www.curseforge.com/minecraft/mc-mods/modmenu](https://www.curseforge.com/minecraft/mc-mods/modmenu)

# General
4. Run the server for the first time, and it will generate a **eula.txt** file that you will need to agree to under the installation directory. Open that file and set eula=true.
5. Run the server for a 2nd time - this time let it finish generating a new world so that all the required vanilla stuff is fully initialized. Close the server and delete the /world folder.
6. Now you should have a server.properties file in the installation directory. Open that up and set **level-type=mcskyblock\:skyblock**
7. Run the server again, now it will create a skyblock world.
8. If you want to change the settings, shut the server down and open up the config file: **/config/mcskyblock.json** and change the desired settings. Once you're happy with them, you can optionally delete the /world folder again and restart the server