This command was designed to make notifying every player on the server a walk in the park for administrators.

### Command
`spy` is the base command that gets registered, it is associated with the permission nodes `gssentials.admin.spy` and `gssentials.admin.spy.exempt` and has 2 aliases.

Granting a player `gssentials.admin.spy.exempt` means that their messages will no longer be broadcasted by socialspy.

### Aliases
- `socialspy`
- `gspy`

### Configuration
When you first install BungeeEssentials the command will be enabled, though if you wish you can disable it by removing `spy` from the `enable` section of the config file.

|Key|Default|
|---|-------|
|`spy.message`|`&7[{{ SENDER }} » {{ RECIPIENT }}] &7{{ MESSAGE }}`|

When adjusting the message format you may include any [global variables](https://github.com/Albioncode/BungeeEssentials/wiki/Global-Variables) as well as those listed below.

|Variable|Replacement|
|---------|-----------|
|`{{ SERVER }}`|The name of the [`ServerInfo`](http://ci.md-5.net/job/BungeeCord/ws/api/target/apidocs/net/md_5/bungee/api/config/ServerInfo.html) where the message originated|
|`{{ SENDER }}`|The name of the [`CommandSender`](http://ci.md-5.net/job/BungeeCord/ws/api/target/apidocs/net/md_5/bungee/api/CommandSender.html) that the message originates from|
|`{{ RECIPIENT }}`|The name of the [`ProxiedPlayer`](http://ci.md-5.net/job/BungeeCord/ws/api/target/apidocs/net/md_5/bungee/api/connection/ProxiedPlayer.html) that will receive the message|
|`{{ MESSAGE }}`|The message that was sent|