#### 2.2.0 (Current): Auto updater, toggleable commands, announcements! (Update your config!)
> **Added**
* Auto (time-based) announcements (Customizable multi-line messages, delay, and interval)
* Update checker (will automatically download if there are no config changes, otherwise will notify players with the `gssentials.admin.update` permission on login)
* Command aliases

> **Improved**
* Staff chat is now toggleable (if you run `/staffchat` without arguments, it will toggle on/of)
* `/hide`, `/spy`, `/cspy`, and `/staffchat` now have an on and off switch (`/hide on`, etc)
* Custom commands are only checked for if enabled in the config
* Hiders, Spies, and Command Spies, and Staff Chatters are now saved on Bungee shutdown and BungeeEssentials reload (can't do anything about crashes, sorry)

> **Fixed**
* Error when there is no command set: instead it now warns in the console and reverts to default
* Rules now are reloaded with `/gssreload`

> **[Config changes](https://github.com/Fireflies/BungeeEssentials/commit/cd4e2bc557dcf252961dc577467d75de6d01dbfa)**

#### 2.1.4: Fixed rules with spaces
* Fixed rules with spaces not being detected

#### 2.1.3: Fixed spies removed on logout
Sorry guys for so many updates and bugs :blush:
* Fixed spies being removed on logout by default (thanks for the report @HYPExMon5ter)
* Added `clean` module in enabled section (removes spies on logout, for larger servers, not enabled by default)

#### 2.1.2: Fixed quit messages
* Fixed quit messages, which weren't affected by the enabled section of the config (no need to change anything in your config, thanks to @MeMyself for bringing up the issue!)

#### 2.1.1: Fixed Multilog for CDNS
* Fixed [issue number 7](https://github.com/Albioncode/BungeeEssentials/issues/7) (so many, right?), where BungeeEssentials would grab a player's ip before a CDN plugin reroutes it (if you don't know what a [CDN](https://en.wikipedia.org/wiki/Content_delivery_network) is, this update probably doesn't affect you)

#### 2.1.0
* Improved Command Spy to have its own command (by default `/commandspy` and `/cspy`) at the request of @BlackBeltPanda
* Added permissions for Command Spy (`gssentials.admin.spy.command`)
* Added a join and quit announcer (Thanks @KADIKA661 for the suggestion)
* Improved custom commands system (they can now be updated with the plugin's reload command)

#### 2.0.0
This update is a mark of a new era for this plugin, with a new developer!
- Improved [[social spy]] to also listen for _any_ command
- Improved all the commands - well, I didn't. You can change them to fit your own needs now, in the config!
- Added the COMMAND handler (Thanks to @Bryan and @Darkwingx1999 for the suggestion), where it can execute any one **BUNGEE** command.

#### 1.0.9
- Added the `gssentials.message.color` permission node for sending color messages.
- Added `/a` and `/sc` added as aliases for staff chat

#### 1.0.8a
- Added an option for rule logging  
- Fixed rules so they will not affect chat unless `spam-chat` and/or `rules-chat` are found in the `enable` list

#### 1.0.8
- Added a simple bot prevention system
- Changed `rules` and `spam` in the `enabled` section of the config to now affect chat as well

#### 1.0.7
- Improved antispam

#### 1.0.6
- Fixed a few bugs over previous version

#### 1.0.5
- Added some new commands
    - [[Reload]]
    - [[Join]]
    - [[Hide]]
- Added user exemption to [[social spy]]
- Improved the [[server list]] command
    - Allow users to see offline servers via permissions
    - Allow users to see restricted servers via permissions
- Removed the `-a` flag from [[server list]] command
- Changed configuration dramatically

#### 1.0.4
- Improved permission system to be class and static field based  
- Added [[social spy]] command  
- Fixed reply system (actually works :stuck_out_tongue_closed_eyes:)  
- Changed handling of invalid configurations (will now warn users)

#### 1.0.3
- Adding `gssentials.find` to permission list
- Introduction of `/staff` command to allow cross-server staff discussion
- Add the `-a` flag to the [[server list]] command

#### 1.0.2
- Fix Bukkit listener plugin for `/dispatch <command>`
- Fix Bungee plugin dispatch method
- Permission node changes

#### 1.0.1
- Implementation of dispatch command
- Toggleable commands
- Use the permission system provided by BungeeCord rather than manually testing for permissions
- Chat utility class

#### 1.0.0
- Initial release
- Introduction of cross server messaging system
- Introduction of alert command
- Introduction of slap command
- Enum based command system