## Getting Started
- [Quick Start](https://github.com/superzanti/ServerSync/wiki/Quick-start)

### Clients (i.e. the players)
#### Basic
- Put the app in the Minecraft root folder
- Run ServerSync.jar (or ServerSyncClient.exe)
#### Advanced
- [Ignoring files during sync, e.g. don't delete my client mod](https://github.com/superzanti/ServerSync/wiki/Ignore-&-include-lists-examples)
- [Automatic Sync at startup](https://github.com/superzanti/ServerSync/wiki/Using-with-MultiMC)

### Servers (i.e. the hosts)
#### Basic
- [Server Setup](https://github.com/superzanti/ServerSync/wiki/Server-setup)
#### Advanced
- [Redirecting where files end up on the clients](https://github.com/superzanti/ServerSync/wiki/Redirecting-files)
- [Command Line Arguments](https://github.com/superzanti/ServerSync/wiki/Command-line-arguments)
- [Blocking users](https://github.com/superzanti/ServerSync/wiki/Banning-clients-from-using-ServerSync)

## Common Problems
[Troubleshooting](https://github.com/superzanti/ServerSync/wiki/troubleshooting)

## Bonus optionals
Example batch script for starting ServerySync in parallel with Forge Server.

````
@echo off
SETLOCAL
SET server_name=My Fancy Server
SET forge_java_arguments=-Xms2g -Xmx2g
SET serversync_java_arguments=

for %%f in (forge*.jar) do (SET forge=%%~nxf)
for %%f in (serversync*.jar) do (SET serversync=%%~nxf)
start "Forge - %server_name%" java %forge_java_arguments% -jar %forge% nogui
start "ServerSync - %server_name%" java %serversync_java_arguments% -jar %serversync% --server
ENDLOCAL
````

## Program flow
### Server admin
Update mods on server ----»»[ restart server

### Client (user / player)
run ServerSync ----»»[ launch Minecraft and connect


