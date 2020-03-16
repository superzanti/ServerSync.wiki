## Standard usage (recommended)
### Server
Put `ServerSync.jar` or `ServerSync-server.exe` in the root Minecraft folder e.g. Minecraft/ServerSync.jar. This will be the same level that the mods/ folder exists at.

Create a batch/shell script that starts ServerSync like so: `java -jar serversync-{version}.jar server`

### Client
Put `ServerSync.jar` or `ServerSync-client.exe` in the root Minecraft folder e.g. Minecraft/ServerSync.jar. This will be the same level that the mods/ folder exists at.

## Non-standard usage (forge 1.14 +)
### Server
1. Put `ServerSync Forge Loader` in your servers mods
2. Put `ServerSync.jar` or `ServerSync-server.exe` in the root Minecraft folder e.g. Minecraft/ServerSync.jar. This will be the same level that the mods/ folder exists at.

The forge loader mod will start ServerSync for you after the normal Minecraft server has finished starting.

### Client
Put `ServerSync.jar` or `ServerSync-client.exe` in the root Minecraft folder e.g. Minecraft/ServerSync.jar. This will be the same level that the mods/ folder exists at.