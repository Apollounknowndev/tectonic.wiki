## General FAQ



**Q. Should I choose the mod version or the datapack version?**

**A.** The mod version and datapack version are mostly identical, so use whichever you prefer.

**Q. What's the difference between the mod and datapack version?**

**A.** The mod version has a fix for untranslated biome names built in and support for Large Biomes. It also applies itself to all worlds you create. _Due to technical issues, this means you cannot create Superflat worlds with the Tectonic mod installed._



**Q. Where is the config?**

**A.** There is no config, so to modify the pack you will have to directly modify the code of the pack yourself. _A guide on how to modify the pack on your own is coming soon._



**Q. Is there a version for (game version)?**

**A.** Tectonic is build for versions 1.18.2 and above. Due to technical limitations it is impossible to make versions of Tectonic for anything before 1.18.2.



**Q. Is (datapack/mod) compatible with Tectonic?**

**A.** Please read [this wiki page](https://github.com/ApolloDatapacks/tectonic/wiki/1.19-Compatible-Datapacks-Mods).

## Server FAQ



**Q. How do I install Tectonic onto a server?**

**A.** Follow the steps below.
1. If you are using a Vanilla, Spigot, or Paper server, download the datapack version. If you are using a Fabric, Forge, or Quilt server, you can download either the datapack or the mod version. **You cannot install Tectonic onto a server with an existing Overworld.** 
2. If you are using the datapack version (the one that ends with `.zip`), put the file into the `world/datapacks` folder. If you are using the mod version (the one that ends with `.jar`), put the file into the `mods` folder.
3. Start your server. If you log onto it, you'll see that the area around spawn is vanilla terrain while beyond it is Tectonic terrain. This is completely normal. Stop your server.
4. Go into the `world` folder and delete the `region` folder. 
5. Restart your server, and it should be fully generating Tectonic terrain!



**Q. Where can I download the plugin version?**

**A.**
There is no plugin version and there never will be a plugin version. It would be overall a waste of time when the datapack version already exists.



**Q. Do my players have to install Tectonic to join my server if it is running Tectonic?**

**A.**
No. Tectonic is fully serverside, and servers running Tectonic can have vanilla clients join them with zero issues.



**Q. How badly is performance affected?**

**A.**
Performance on servers specifically will take a hit while generating new chunks, but there should be no lag from Tectonic after the chunks are loaded. It is recommended you use a plugin like [Chunky](https://modrinth.com/mod/chunky) to pregenerate terrain, and then set a worldborder so players will not be loading any new chunks.



**Q. How do I install this on Realms?**

**A.**
You can't. Mojang does not allow worldgen datapacks to be installed onto Realms due to custom worldgen being an experimental feature.