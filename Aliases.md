Aliases are an extremely powerful way to "make" your own commands.

### Command
Put in your own commands. There are two examples in the config. When players run the main command (under `aliases.alias`) the `commands` are all run. This may be used to support multiple `COMMAND` handles for messaging filters, to simplify a long command, or anything else you want! Note: this works ONLY with Bungee commands.

|Variable|Replacement|
|--------|-----------|
|`{0}`, `{1}`, ...|These are replaced with arguments the player uses when running the command.|
|`{{ SERVER }}`|The server of the command sender|
|`{{ PLAYER }}`|The player who ran the command|

### Specifiers
There are 2 special specifiers to change the command.

|Specifier|Output|
|---------|------|
|`CONSOLE: ...`|Runs the command as console.|
|`TELL: ...`|Tells the [`CommandSender`](http://ci.md-5.net/job/BungeeCord/ws/api/target/apidocs/net/md_5/bungee/api/CommandSender.html) the message.|
|`TELL name: ...`|Tells a specific player the message.|
|`TELL ALL: ...`|Tells all players the message.|