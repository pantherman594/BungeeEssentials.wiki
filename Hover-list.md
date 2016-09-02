Ever wished you could easily see if any of your friends were online, without having to actually join the server? Well, this fixes that!

### Command
No commands at all!.

### Configuration
When you first install BungeeEssentials the module will be enabled, though if you wish you can disable it by removing `hoverlist` from the `enable` section of the config file. The configuration has 3 sections, friend, staff, and other, which corresponds to your online friends, the online staff (who have the `gssentials.admin.hover-list` permission), and any other players (up to a maximum of 12 total lines). The order orders how they show up, and any value less than 1 will not be shown. The header is the header shown before the list of players. If you want to set your own custom message, you can just set staff as the only one shown (set all other orders to 0), and set the header to what you want the message to be (if you want to use \n for new lines, make sure to use double quotes!).

When adjusting the message format you may include any [global variables](https://github.com/PantherMan594/BungeeEssentials/wiki/Global-Variables) as well as those listed below.