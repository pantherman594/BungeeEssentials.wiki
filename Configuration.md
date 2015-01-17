This page acts as a clarification of how I've formatted configuration data on the wiki, though really it is only to clear up one point that people who haven't tried making a plugin may not understand.

```yaml
keyOne:
    keyTwo: 'Hello world'
```

If I am trying to talk about `keyTwo` which is "inside" (_for lack of a better word_) of `keyOne` then I will write it as `keyOne.keyTwo` which is also how configuration values are accessed using code.

### Global Variables

Global configuration variables can be found [here][https://github.com/Albioncode/BungeeEssentials/wiki/Global-Variables], it does not matter where you place them as they should always be formatted appropriately.

### Default configuration

The most up to date configuration file can always be found [here][updated-config].
I will try to post the latest configuration file here whenever I update BungeeEssentials, hopefully there shouldn't be any changed for a while though.

#### 1.0.5 configuration
```yml
enable:
    - admin
    - alert
    - find
    - hide
    - list
    - message
    - send
    - sendall
    - slap
    - spy
format:
    admin: '&c{{ SERVER }} - {{ SENDER }} » &7{{ MESSAGE }}'
    alert: '&8[&a+&8] &7{{ MESSAGE }}'
    find: '&e{{ PLAYER }} &ais playing on &e{{ SERVER }}'
    message: '&a({{ SERVER }}) &7[{{ SENDER }} » {{ RECIPIENT }}] &f{{ MESSAGE }}'
    send: '&aSending &e{{ PLAYER }} &ato server &e{{ SERVER }}'
list:
    header: '&aServers:'
    body: '&a- {{ SERVER }} {{ DENSITY }}'
spy:
    message: '&7[{{ SENDER }} » {{ RECIPIENT }}] &7{{ MESSAGE }}'
    enabled: '&aSocialspy has been enabled'
    disabled: '&cSocialspy has been disabled'
hide:
    enabled: '&aYou are now hidden from all players!'
    disabled: '&cYou are now visible to all players!'
errors:
    invalid: '&cInvalid arguments provided.'
    offline: '&cSorry, that player is offline.'
    slap: '&cYou are unworthy of slapping people.'
    messages: '&cNobody has messaged you recently.'
```

[updated-config]: https://github.com/Albioncode/BungeeEssentials/blob/master/src/main/resources/config.yml