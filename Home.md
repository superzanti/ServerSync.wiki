## Basic Functionality:

Put serversync.jar in base folder of minecraft (one with mods folder & configs folder etc).

![Root Folder](http://i67.tinypic.com/1z5t550.png)

Client: 
- Make sure ServerSync is in minecraft's root folder on the client side
- Run/Double click serversync{ver}.jar (or create shortcut)

Server:
- The server mode can be started from the command line or batch scripts using "java -jar serversync.jar server"
- ServerSync can be placed in the mods folder to be loaded by forge when you start the Minecraft server
- If you are running serversync standalone then make sure to exit using ctrl-c, this lets serversync save it's serverside log properly

If you are on windows you can adapt my lazy server start script:

    @echo off
    SETLOCAL
    for %%f in (forge*.jar) do (SET forge=%%~nxf)
    for %%f in (serversync*.jar) do (SET serversync=%%~nxf)
    start "Minecraft Server" java -Xms2g -Xmx2g -jar %forge% nogui
    start "ServerSync Server" java -jar %serversync% server
    ENDLOCAL

## Program flow
### Server admin
Update mods on server ----»»[ restart server

### Client (user / player)
run ServerSync ----»»[ launch Minecraft and connect


