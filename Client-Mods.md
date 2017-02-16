Create a folder on the server named: "clientmods".
![Server directory](http://s32.postimg.org/dl3toovfp/grab_server.png)

in config/serversync/serversync-server.cfg change: 

    B:PUSH_CLIENT_MODS=false
    to
    B:PUSH_CLIENT_MODS=true

Mods in the clientmods folder will automatically be added to the mod_ignore_list.

Should you as a client wish to refuse client mods from the server then change:

    B:REFUSE_CLIENT_MODS=false
    to
    B:REFUSE_CLIENT_MODS=true