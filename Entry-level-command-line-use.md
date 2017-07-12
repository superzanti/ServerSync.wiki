````batchfile
java -jar serversync.jar
````
Passing arguments on the command line (or in batch files) is done after you call the program in question. 

In our case we are calling java and passing it a flag "-jar" (java run a jar file if you could).

Then we pass what we want java to run, serversync (java run serversync please).

The second part of the call: 
````batchfile
serversync.jar server
````
Much the same, we are calling serversync and passing it the argument "server" (serversync run as a server bro)

All together we get: (java kind sir run serversync in server mode if you could my good hotmun), or in boring syntax:
````batchfile
java -jar serversync.jar server
````

````batchfile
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

````batchfile
for %%f in (forge*.jar) do (SET forge=%%~nxf)
````
Loop through files that match (forge(anything).jar) and put the filename in the variable "forge"

````batchfile
start "Minecraft Server" java -Xms2g -Xmx2g -jar %forge% nogui
````
Start is a program like java or serversync, it has a required first argument which becomes the title of the started window "Minecraft Server".
%forge% <- Access the variable we created earlier and place it here

This script uses start as we need to open two processes, if we had our script like so:
````batchfile
@echo off
SETLOCAL
for %%f in (forge*.jar) do (SET forge=%%~nxf)
for %%f in (serversync*.jar) do (SET serversync=%%~nxf)
java -Xms2g -Xmx2g -jar %forge% nogui <-- blocks here until completion
java -jar %serversync% server
ENDLOCAL
```` 

Then the script would block on execution of the forge command and ServerSync would only run after forge shuts down, not really what we want.