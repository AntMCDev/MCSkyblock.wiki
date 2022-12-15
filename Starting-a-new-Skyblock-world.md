# Installing
To use this mod, first download the JAR and its necessary dependencies from one of the following Curseforge or Modrinth links:
- Curseforge (Forge): [https://www.curseforge.com/minecraft/mc-mods/mcskyblock](https://www.curseforge.com/minecraft/mc-mods/mcskyblock)
- Curseforge (Fabric): [https://www.curseforge.com/minecraft/mc-mods/mcskyblock-fabric](https://www.curseforge.com/minecraft/mc-mods/mcskyblock-fabric)
- Modrinth (Both): [https://modrinth.com/mod/mcskyblock](https://modrinth.com/mod/mcskyblock)

If downloading from Modrinth, make sure to pick the JAR for the correct modloader. Please defer to the dependency information on those pages for information on which other JARs to install. While optional dependencies are optional - we do recommend installing anyway to make configuring the mod easier. Copy all of these JARs into your /mods/ folder under the Minecraft directory.

# Configuration
Choose one of the following methods for updating the mod configuration.

## [Option 1] Cloth Config
Under the mod configuration menu, choose MC Skyblock and adjust the configuration options to suit your playstyle. We recommend starting with one of the presets (Classic / Hybrid / OneBlock). Most of these changes will automatically be applied when saving, but certain ones that are applied on startup may require a client restart - so we recommend doing so before creating the world.

Example Cloth Config preset (One Block)
[https://media.forgecdn.net/attachments/549/438/example4.png](https://media.forgecdn.net/attachments/549/438/example4.png)

## [Option 2] Raw JSON
After starting the game for the first time with this mod installed, it will generate a JSON configuration file. You will now need to shut down the client and make changes to the file - then restart. The config file is located at /config/mcskyblock.json. Note that presets will override any custom settings (so if you want to play custom, set the preset to Custom) - example:
```json
{
  "preset": "OneBlock"
}
```

# Starting a skyblock server
See [https://github.com/AntMCDev/MCSkyblock/wiki/Creating-a-server](https://github.com/AntMCDev/MCSkyblock/wiki/Creating-a-server)
