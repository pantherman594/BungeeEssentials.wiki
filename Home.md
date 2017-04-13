BungeeEssentials Wiki
================

Hello, welcome to [BungeeEssentials](http://www.spigotmc.org/resources/bungeeessentials.1488/) by PantherMan594!
This project was originally created by csh as a port of [The-Zip/LilyEssentials](https://github.com/The-Zip/LilyEssentials) for BungeeCord. Since then, it has gone far beyond just a port, thanks to the awesome suggestions made by the community! The latest version of this plugin is always available [here](https://ci.pantherman594.com/job/BungeeEssentials/).

### Modules

BungeeEssentials has many modules that can be enabled, disabled or tweaked to your liking. They can be modified in your [config.yml](https://github.com/PantherMan594/BungeeEssentials/blob/master/src/main/resources/config.yml). Below is a list of the modules, along with a short description of what they do:

|Module|Description|
|------|-----------|
|[[Alert]]|Broadcast a message across all servers, to everyone!|
|[[Announcement]]|Automatic broadcasts across all servers.|
|[[Auto redirect]]|Automatically redirect players who connected with an ip like `[NAME].your.server` to that server.|
|[Command Spy](Social-Spy)|Watch all executed commands.|
|[[Fast relog]]|Prevents players from quickly disconnecting and reconnecting.|
|[[Friend]]|Friend system!|
|[[Hide]]|Hides staff from /glist, the server count (multiplayer menu), and tab completions.|
|[[Hover list]]|Shows friends, staff, and other players in the server's MOTD when hovering over the player number.|
|[[Join Announce]]|Global announcements on player join/quit.|
|[[Lookup]]|Lookup a player's full name from a few letters, or find out all the information about a player.|
|[[Mute]]|Mute all of players' chat.|
|[[Send]]|Send a player to a server|
|[Send All](Send)|Send all players (or all on a specific server) to another server.|
|[Spy](Social-Spy)|Watch all private messages from players.|
|[[Staff Chat]]|Provides an easy place for your staff to communicate privately.|
|[[Chat]]|Global chat.|
|[[Find]]|Allows players to see what server another player is on.|
|[[Ignore]]|Ignore players from global chat and messages.|
|[[Join]]|Allows players to join the server another player is on.|
|[List](Server-List)|Provides a list of servers and the number of players in each.|
|[Message](Messaging)|Private message players (works across servers).|
|[[Message group]]|Message in private groups.|
|[[Slap]]|Slap any player!|
|[[Aliases]]|Create your own commands that run other command(s).|
|[[Server]]|Override the default `/server` command to display the `/glist` if without arguments.|
|Beta Updates|Downloads **beta** (NOT FULLY TESTED) updates. (Yay if you enabled this! Help me wheedle out bugs!)|
|[Full Log](Log)|Logs chats, commands, joins/quits, and server changes to console.|
|[Log](Message-Filtering#logging)|Logs chats and broken (chat) rules to chat.log.|
|[Rules](Message-Filtering)|Prevent swearing and advertising in private messages with regex rules.|
|[Rules](Message-Filtering) (Chat)|Same as above, but with all chat (except staff chat).|
|[Spam](Message-Filtering)|Prevents players from spamming private messages repeatedly.|
|[Spam](Message-Filtering) (Chat)|Same as above, but with all public chat.|
|[Spam](Message-Filtering)|Prevents players from spamming commands repeatedly.|
|[[Updater]]|Automatically downloads BungeeEssentials updates.|

### Commands and Permissions

These commands are all customizable in the config, and are activated if the corresponding module is enabled:
< > = required argument, [ ] = optional argument

|Module|Command|Permission|
|------|-------|----------|
|[[Alert]]|`/alert <msg>`|`gssentials.admin.alert`|
|[[Aliases]]|Varies|`gssentials.alias` (all aliases), `gssentials.alias.AliasName` (a specific alias)|
|[[Announcement]]|None|`gssentials.announcement` (all announcements), `gssentials.announcement.AnnouncementName` (a specific announcement)|
|[[Chat]]|`/g [on/off msg]`|`gssentials.chat`|
|[Command Spy](Social-Spy)|`/commandspy [on/off]`|`gssentials.admin.spy` (message spy), `gssentials.admin.spy.command` (command spy), `gssentials.admin.spy.exempt` (can't be spied)|
|[[Find]]|`/find <player>`|`gssentials.find`|
|[[Friend]]|`/friend        [list/add <player>] [accept <player>] [remove <player>] [deny <player>]`|`gssentials.friend`|
|[[Hide]]|`/hide [on/off]`|`gssentials.admin.hide`, `gssentials.admin.hide.bypass` (Can see hidden)|
|[[Ignore]]|`/bignore <player>`|`gssentials.ignore`|
|[[Join]]|`/join <player>`|`gssentials.join`|
|[[Join Announce]]|None|`gssentials.announce.join`, `gssentials.announce.quit`|
|[List](Server-List)|`/glist`|`gssentials.list`, `gssentials.list.offline` (list offline servers), `gssentials.list.restricted` (list restricted servers)|
|[[Lookup]]|`/lookup <part of name/ip> <-b -m -e -a -ip>, /lookup <full name>`|`gssentials.admin.lookup`, `gssentials.admin.lookup.info` (general info about player), `gssentials.admin.lookup.(ip|spy|hidden|all)` (some specific information that requires more permissions)|
|[Message](Messaging)|`/message <on/off/toggle <player> <msg>>`, `/reply <msg>`|`gssentials.message`, `gssentials.message.color`, `gssentials.message.global`, `gssentials.message.hover`, `gssentials.message.click`|
|[[Message group]]|Too many to list here :O|`gssentials.gmessage` (Use msg groups), `gssentials.gmessage.create` (create msg groups), `gssentials.admin.gmessage.(forcejoin|makeowner|kick|disband|all)` (msg group admin commands)|
|[[Mute]]|`/bmute <player>`|`gssentials.admin.mute`, `gssentials.admin.mute.exempt` (can't be muted), `gssentials.admin.notify` (will be notified on mute)|
|[[Reload]] (reloads BungeeEssentials's config)|`/gssreload`|`gssentials.admin.reload`|
|[Rules](Message-Filtering)|None|`gssentials.admin.notify` (will be notified on chat rule broken), `gssentials.admin.bypass-filter`|
|[[Send]]|`/send <player> <server>`|`gssentials.admin.send`|
|[Send All](Send)|`/sendall [fromServer] <toServer>`|`gssentials.admin.sendall`|
|[Spy](Social-Spy)|`/spy [on/off]`|`gssentials.admin.spy`, `gssentials.admin.spy.exempt`|
|[[Slap]]|`/slap <player>`|`gssentials.slap`|
|[[Staff Chat]]|`/staffchat [on/off msg]`|`gssentials.admin.chat`|

### Support

If you like the project and it's helped you out, please consider donating [here for PantherMan594][donate] (current developer) or [here for csh][donate2] (original author) to show your appreciation, or leave a rating on the resource page [here][resource]. I hope you enjoy using BungeeEssentials!

[donate]: https://www.paypal.me/PantherMan594
[donate2]: https://www.paypal.com/cgi-bin/webscr?hosted_button_id=2GM2W8Z9VHN94&item_name=BungeeEssentials+%28from+github.com%29&cmd=_s-xclick
[suggestion]: https://github.com/PantherMan594/BungeeEssentials/issues/new?title=A%20Suggestion&body=**Commands%3A**%20%3Clist%3E%0A**Permissions%3A**%20%3Clist%3E%0A**Description%3A**%20%3Cdescription%3E&labels=suggestion
[bugs]: https://github.com/PantherMan594/BungeeEssentials/issues/new?title=Bug%20Report&body=**Steps%20to%20replicate%3A**%20%3Csteps%3E%0A**BungeeEssentials%20Version%3A**%20%3Cbeversion%3E%0A**Minecraft%20Version%3A**%20%3Cmcversion%3E%0A**Description%3A**%20%3Cdescription%3E&labels=bug
[resource]: http://www.spigotmc.org/resources/bungeeessentials.1488/