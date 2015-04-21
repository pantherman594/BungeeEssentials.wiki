This page is _probably_ temporary but serves as a changelog for anyone who is interested in it.

#### 1.0.9
- New: Players must now have the `gssentials.message.color` permission node to send messages of color.
- New: `/a` and `/sc` added as aliases for staff chat

#### 1.0.8a
\+ Added an option for rule logging  
\* Rules will not affect chat unless `spam-chat` and/or `rules-chat` are found in the `enable` list

#### 1.0.8
- New: A simple bot prevention system
- Improved: `rules` and `spam` in the `enabled` section of the config now affect chat as well

#### 1.0.7
- Fixed: Fixed up antispam

#### 1.0.6
- Fixed: Implemented a few bug fixes over previous version

#### 1.0.5
- New: Some new commands were introduced
    - [[Reload]]
    - [[Join]]
    - [[Hide]]
- Improved: [[social spy]] with user exemption
- Improved: [[server list]] command
    - Allow users to see offline servers via permissions
    - Allow users to see restricted servers via permissions
- Removed: `-a` flag from [[server list]] command
- Improved: Annoyingly big configuration changes

#### 1.0.4
- Improved: Completely rewrite permission system to be class and static field based  
- New: Introduction of socialspy command  
- Improved: "Better" reply system (actually works :stuck_out_tongue_closed_eyes:)  
- Fixed: Warn users on load if the plugin cannot read part of the configuration file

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