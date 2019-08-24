Terminology:
* Client specific file - A file that only needs to be on the client and not the server (Optifine is one example)
* Server specific file - A file that only needs to be on the server and not the client (server tools usually)
* clientmods - ServerSyncs specific directory for handling client specific files that the server is suggesting the client should have

ServerSync acts like a mirror:
Server has: 🎂 🎁 🐟
Client has : 🎂 🍥 ⚔

Transfer:
<table>
<tbody>
<tr><td>🎂</td><td>🎁</td><td>🐟</td><td></td><td></td></tr>
<tr><td>❔</td><td>↓</td><td>↓</td><td></td><td></td></tr>
<tr><td>🎂</td><td>🎁</td><td>🐟</td><td>🍥</td><td>⚔</td></tr>
</tbody>
</table>

File deletion:
<table>
<tbody>
<tr><td>🎂</td><td>🎁</td><td>🐟</td><td>🍥</td><td>⚔</td></tr>
<tr><td>✔</td><td>✔</td><td>✔</td><td>❌</td><td>❌</td></tr>
</tbody>
</table>

If the server has files in _clientmods_ then these will be added to the list of files to sync but clients have the power to refuse these mods if they do not want them or they want to use their own versions.