Below is a list of most common errors people have and how to usually solve them.

| Issue | How to solve |
|-----------|-------------|
| Table `xxxx` does not exists when starting the game server | Make sure you are using the server version of the `compact.sqlite3`files |
| Game starts but keeps playing intro movie | Make sure your login server is running and that you are connecting to the correct IP in the game launcher |
| Crash after selecting server | Most likely the configured IP in your MySQL `aaemu_login.game_servers` table is wrong, make sure it's the correct one that the game client can reach. |
| Crash after selecting server, but IP *is* correct | It's possible that the login server didn't resolve the IP correctly. If this happens (mostly on Linux), then change `"SkipHostResolve"` to `true,` so that it will pass on the defined IP without trying to adjust it. |
| Game crashes after selecting character | This often happens if you have multiple versions on ArcheAge that you play. In most cases this is a issue with shader cache. Delete the shader cache and try again. |
| `[ERROR] xxx - No file descriptors available` when starting the server | This happens if your OS does not allow enough file handles to exist at the same time. Check your OS manual on how to increase this value. While booting, the server can have several thousands of file handles open at the same time. |
| `DataAnnotation validation failed for 'AppConfiguration' members: 'GameServers'` error when starting the login server | One of the recent updates changed how game servers are defined for the login server. They are no longer stored in the MySQL, but rather inside the `Config.local.json` file (or other means). Check the new installation instruction on how to make this change |

If this mini guide didn't help you, you can try to check the [[FAQ]] or ask somebody on our [Discord server](https://discord.gg/tVEVtbA).