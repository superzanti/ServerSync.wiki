From version 4 directories can be configured to be either mirror or push.

Terminology:
* _Client specific file_ - A file that only needs to be on the client and not the server (Optifine is one example)
* _Server specific file_ - A file that only needs to be on the server and not the client (server tools usually)
* _clientmods_ - ServerSyncs specific directory for handling client specific files that the server is suggesting the client should have

ServerSync acts like a mirror.
- The server has; 🎂 🎁 🐟 
- The client has; 🎂 🍥 ⚔

Transfer:
<table>
<tbody>
<tr><th>Server:</th><td>🎂</td><td>🎁</td><td>🐟</td><td></td><td></td></tr>
<tr><th></th><td>❔</td><td>↓</td><td>↓</td><td></td><td></td></tr>
<tr><th>Client:</th><td>🎂</td><td>🎁</td><td>🐟</td><td>🍥</td><td>⚔</td></tr>
</tbody>
</table>

File deletion:
<table>
<tbody>
<tr><th>Client:</th><td>🎂</td><td>🎁</td><td>🐟</td><td>🍥</td><td>⚔</td></tr>
<tr><th></th><td>✔</td><td>✔</td><td>✔</td><td>❌</td><td>❌</td></tr>
</tbody>
</table>

If the server has files in _clientmods_ then these will be added to the list of files to sync but clients have the power to refuse these mods if they do not want them or they want to use their own versions.