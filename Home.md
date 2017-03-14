## Basic Functionality:

Put serversync.jar in base folder of minecraft (folder with mods & configs etc).

![Root Folder](http://i67.tinypic.com/1z5t550.png)

Client: 
- Make sure ServerSync is in minecraft's root folder on the client side
- Run/Double click serversync{ver}.jar (or create shortcut)

Server:
- The server mode can be started from the command line or batch scripts using "java -jar serversync.jar server"
- If you are using the ForgeLoaded version of ServerSync then just put the jar in the mods folder and forge will load it for you, clients still need either version of serversync in their root minecraft folder

If you are on windows you can adapt my lazy server start script:

    @echo off
    SETLOCAL
    for %%f in (forge*.jar) do (SET forge=%%~nxf)
    for %%f in (serversync*.jar) do (SET serversync=%%~nxf)
    start "Minecraft Server" java -Xms2g -Xmx2g -jar %forge% nogui
    start "ServerSync Server" java -jar %serversync% server
    ENDLOCAL

#### Program flow
Update mods on server ----»»[ run Serversync on clients ----»»[ launch Minecraft and connect

