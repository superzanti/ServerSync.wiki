````
java -jar serversync.jar server
````
Passing arguments on the command line (or in batch files) is done after you call the item in question, in our case we are calling java and passing it serversync as an argument, however we are also passing server as an argument to serversync. Basically all this does is send a string into the main program which we can use to change the behavior slightly (such as running in server mode).

````
@echo off
SETLOCAL
for %%f in (forge*.jar) do (SET forge=%%~nxf)
for %%f in (serversync*.jar) do (SET serversync=%%~nxf)
start "Minecraft Server" java -Xms2g -Xmx2g -jar %forge% nogui
start "ServerSync Server" java -jar %serversync% server
ENDLOCAL
````
Here we have a script, the problem we want to solve: 
- Run forge with server related arguments
- Run serversync in server mode

Considerations:
- We dont want to have to update the script every time versions change

````
for %%f in (forge*.jar) do (SET forge=%%~nxf)
````
Loop through files that match (forge(anything).jar) and put the filename in the variable "forge"

````
start "Minecraft Server" java -Xms2g -Xmx2g -jar %forge% nogui
````
Start is a program like java or serversync, it has a required first argument which becomes the title of the started window "Minecraft Server".
%forge% <- Access the variable we created earlier and place it here

This script uses start as we need to open two processes, if we had our script like so:
````
@echo off
SETLOCAL
for %%f in (forge*.jar) do (SET forge=%%~nxf)
for %%f in (serversync*.jar) do (SET serversync=%%~nxf)
java -Xms2g -Xmx2g -jar %forge% nogui <-- blocks here until completion
java -jar %serversync% server
ENDLOCAL
```` 

Then the script would block on execution of the forge command and ServerSync would only run after forge shuts down, not really what we want.