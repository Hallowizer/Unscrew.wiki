To use deobfuscated classes, first add `ModCoderPack` to your `depend` list. This will ensure that non-Unscrew servers won't try to load this plugin, and crash because the deobfuscated classes don't exist.

Getting the deobfuscated server
-------------------------------
Currently, you will need to get a copy of MCP off of [the MCP website](http://www.modcoderpack.com/). Run MCP to generate a deobfuscated server, then take the jar and put it in your build path. We will simplify this when we create the installer so you don't need to get MCP to work.<br><br>

Additionally, we will provide a download for the Spigot server (without NMS), with the version packaging removed, so that you can access CraftBukkit classes.

Using the deobfuscated API
--------------------------
Using this API is just like using the API that is present in Forge workspaces. Currently, we do not have conversion methods between CraftBukkit and Minecraft classes, but we will add them soon.