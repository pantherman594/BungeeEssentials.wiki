BungeeEssentials Wiki
================

Hello and welcome to [BungeeEssentials](http://www.spigotmc.org/resources/bungeeessentials.1488/) by PantherMan594!
This project was originally created by Fireflies as a port of [The-Zip/LilyEssentials](https://github.com/The-Zip/LilyEssentials) for BungeeCord. Since then, it has gone far beyond just a port, thanks to the awesome suggestions made by the community! The latest version of this plugin is always available [here](http://ci.cubexmc.net/job/BungeeEssentials/).

### Modules

BungeeEssentials has many modules that can be enabled, disabled or tweaked to your liking. They can be modified in your [config.yml](https://github.com/PantherMan594/BungeeEssentials/blob/master/src/main/resources/config.yml). Below is a list of the modules, along with a short description of what they do:

|Module|Description|
|------|-----------|
|Staff Chat|Provides an easy place for your staff to communicate privately.|
|Alert|Broadcast a message across all servers, to everyone!|
|Find|Allows players to see what server another player is on.|
|Hide|Hides staff from /glist, the server count (multiplayer menu), and tab completions.|
|Join|Allows players to join the server another player is on.|
|List|Provides a list of servers and the number of players in each.|
|Log|Logs chats and broken (chat) rules.|
|Message|Private message players (works across servers).|
|Multilog|(WIP, disabled by default) Prevent too many players with the same ip (bots prevention)|
|Rules|Prevent swearing and advertising in messages with regex rules.|
|Rules (Chat)|Same as above, but with all chat (except staff chat).|
|Send|Send a player to a server|
|Send All|Send all players (or all on a specific server) to another server.|
|Spam|Prevents players from spamming messages repeatedly.|
|Spam (Chat)|Same as above, but with all chat (except staff chat).|
|Slap|Slap any player!|
|Spy|Watch all private messages from players.|
|Command Spy|Watch all executed commands.|
|Join Announce|Global announcements on player join/quit.|
|Announcement|Automatic broadcasts across all servers.|
|Updater|Automatically downloads BungeeEssentials updates.|
|Aliases|Create your own commands that run other command(s).|
|Chat|Global chat.|
|Lookup|Lookup a player's full name from the first few letters.|
|Ignore|Ignore players from global chat and messages.|
|Mute|Mute all of players' chat.|
|Clean|Removes a player's recent messages (for spam and /r) and status of spy, command spy, and hide (for larger servers).|
|Beta Updates|Downloads **beta** (NOT FULLY TESTED) updates. (Yay if you enabled this! Help me wheedle out bugs!)|

### Commands and Permissions

These commands are all customizable in the config, and are activated if the corresponding module is enabled:

|Module|Command|Permission|
|------|-------|----------|
|Staff Chat|`/staffchat [on|off|msg]`|`gssentials.admin.chat`|
|Alert|`/alert <msg>`|`gssentials.admin.alert`|
|Find|`/find <player>`|`gssentials.find`|
|Hide|`/hide [on|off]`|`gssentials.admin.hide`|
|Join|`/join <player>`|`gssentials.join`|
|List|`/glist`|`gssentials.list`, `gssentials.list.offline` (list offline servers), `gssentials.list.restricted` (list restricted servers)|
|Message|`/message <player> <msg>`, `/reply <msg>`|`gssentials.message`, `gssentials.message.color`|
|Rules|None|`gssentials.admin.notify`, `gssentials.admin.bypass-filter`|
|Send|`/send <player> <server>`|`gssentials.admin.send`|
|Send All|`/sendall [fromServer] <toServer>`|`gssentials.admin.sendall`|
|Slap|`/slap <player>`|`gssentials.slap`|
|Spy|`/spy [on|off]`|`gssentials.admin.spy`, `gssentials.admin.spy.exempt`|
|Command Spy|`/commandspy [on|off]`|`gssentials.admin.spy.command`, `gssentials.admin.spy.exempt`|
|Join Announce|None|`gssentials.announce.join`, `gssentials.announce.quit|
|Aliases|Varies|`gssentials.alias` (all aliases), `gssentials.alias.AliasName` (a specific alias)|
|Chat|`/g [on|off|msg]`|`gssentials.chat`|
|Lookup|`/lookup <beginning of name>`|`gssentials.admin.lookup`|
|Ignore|`/ignore <player>`|`gssentials.admin.ignore`|
|Mute|`/mute <player>`|`gssentials.admin.mute`, `gssentials.admin.mute.exempt`, `gssentials.admin.notify`|
|Reload (reloads BungeeEssentials's config)|`/gssreload`|`gssentials.admin.reload`|

### Support

If you like the project and it's helped you out, please consider donating [here for PantherMan594][donate] (current developer) or [here for Fireflies][donate2] (original author) to show your appreciation, or leave a rating on the resource page [here][resource]. I hope you enjoy using BungeeEssentials!

[donate]: https://www.paypal.me/PantherMan594
[donate2]: https://www.paypal.com/cgi-bin/webscr?hosted_button_id=2GM2W8Z9VHN94&item_name=BungeeEssentials+%28from+github.com%29&cmd=_s-xclick
[suggestion]: https://github.com/PantherMan594/BungeeEssentials/issues/new?title=A%20Suggestion&body=**Commands%3A**%20%3Clist%3E%0A**Permissions%3A**%20%3Clist%3E%0A**Description%3A**%20%3Cdescription%3E&labels=suggestion
[bugs]: https://github.com/PantherMan594/BungeeEssentials/issues/new?title=Bug%20Report&body=**Steps%20to%20replicate%3A**%20%3Csteps%3E%0A**BungeeEssentials%20Version%3A**%20%3Cbeversion%3E%0A**Minecraft%20Version%3A**%20%3Cmcversion%3E%0A**Description%3A**%20%3Cdescription%3E&labels=bug
[resource]: http://www.spigotmc.org/resources/bungeeessentials.1488/