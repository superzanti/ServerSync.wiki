NOTE: Clients can refuse client-only mods, so do not rely on this for critical sync files.

## What type of files are client mods?
Mods that only run on the client side, e.g. ([Optifine](https://optifine.net/home), [Neat](https://minecraft.curseforge.com/projects/neat))

## How does it work?
Create a folder on the server named: "clientmods" in the root minecraft directory.
e.g. .minecraft/clientmods

This folder should **not** be added to the directory include list.

### Server
Switch push client mods to true
```
{
  "general": {
    "push_client_mods": true
  }
}
```

### Client
Make sure refuse client mods is false (default). If you want to use your own client side mods instead of the servers suggestions then set refuse client mods to true and install your own preferred mods.
```
{
  "general": {
    "refuse_client_mods": false
  }
}
```

<details>
<summary>Pre 4.0 config</summary>
in config/serversync/serversync-server.cfg change: 

    B:PUSH_CLIENT_MODS=false
    to
    B:PUSH_CLIENT_MODS=true

Should you as a client wish to refuse client mods from the server then change:

    B:REFUSE_CLIENT_MODS=false
    to
    B:REFUSE_CLIENT_MODS=true
</details>