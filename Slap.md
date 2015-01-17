There's always that one person that gets on our nerves, especially when we're trying to fix a small bug.

### Command
`slap` is the base command that gets registered, it is associated with the permission node `gssentials.slap` and has a single alias.

### Aliases
- `uslap`

### Configuration
When you first install BungeeEssentials the command will be enabled, though if you wish you can disable it by removing `slap` from the `enable` section of the config file.

|Key|Default|
|---|-------|
|`errors.slap`|`&cYou are unworthy of slapping people.`|

When adjusting the message format you may include any [global variables](https://github.com/Albioncode/BungeeEssentials/wiki/Global-Variables), however there are no command specific variables.