![](https://boards.aaemu.pw/assets/files/2018-10-11/1539288486-150348-aaemu-blank-text.png)
__*First be sure you download and install [MySQL 8](https://www.mysql.com/downloads/ "MySQL 8") and [.Net Core 2.2](https://dotnet.microsoft.com/download/dotnet-core/2.2".Net Core 2.2")*__

1. Download AAEmu from [release](https://github.com/atel0/AAEmu/releases) or compile project.
2. Create 2 databases with mysql and name them "aaemu_login" & "aaemu_game".
3. Import to db: aaemu_login -> [aaemu_login.sql](https://github.com/atel0/AAEmu/blob/master/SQL/aaemu_login.sql), aaemu_game-> [aaemu_game.sql](https://github.com/atel0/AAEmu/blob/master/SQL/aaemu_game.sql)
4. Add game server to aaemu_login database:
```sql
INSERT INTO `game_servers` (`id`, `name`, `host`, `port`, `hidden`) VALUES ('1', 'AAEmu.Game', '127.0.0.1', '1239', '0');
```
5. If u have test account:
```sql
INSERT INTO `users` (`id`, `username`, `password`, `email`, `last_login`, `last_ip`, `created_at`, `updated_at`) VALUES (NULL, 'test', 'n4bQgYhMfWWaL+qgxVrQFaO/TxsrC4Is0V1sFbDwCgg=', '', '0', '', '0', '0');
```
Login: test, Password: test

6. Set Config AAEmu.Login, copy AAEmu.Login/ExampleConfig.json to AAEmu.Login/Config.json
```json
{
  "SecretKey": "test",
  "InternalNetwork": {
    "Host": "127.0.0.1",
    "Port": 1234
  },
  "Network": {
    "Host": "*",
    "Port": 1237
  },
  "Connections": {
    "MySQLProvider": {
      "Host": "localhost",
      "Port": "3306",
      "User": "root",
      "Password": "",
      "Database": "aaemu_login"
    }
  }
}
```
7. Set Config AAEmu.Game, copy AAEmu.Game/ExampleConfig.json to AAEmu.Game/Config.json
```json
{
  "Id": 1,
  "AdditionalesId": [],
  "SecretKey": "test",
  "Network": {
    "Host": "*",
    "Port": 1239
  },
  "StreamNetwork": {
    "Host": "*",
    "Port": 1250
  },
  "LoginNetwork": {
    "Host": "127.0.0.1",
    "Port": 1234
  },
  "Connections": {
    "MySQLProvider": {
      "Host": "localhost",
      "Port": "3306",
      "User": "root",
      "Password": "",
      "Database": "aaemu_game"
    }
  },
  "CharacterNameRegex": "^[a-zA-Z0-9а-яА-Я]{1,18}$",
  "MaxConcurencyThreadPool": 8
}
```