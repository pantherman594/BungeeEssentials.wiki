Announcements were added in 2.2.0 as an easy way for server owners to give users information, without having to actually be online.

### Configuration
`announcement` is enabled by default in the `enabled` section of the config, but can be easily removed.

|Key|Explanation|
|---|-----------|
|`announcements.AnncName`|This is the name of the announcement. It is used to check for the `gssentials.announcement.AnncName` permission.|
|`announcements.AnncName.delay`|The time (in seconds) before that announcement starts cycling.|
|`announcements.AnncName.interval`|The time (in seconds) before that announcement is broadcasted again.|
|`announcements.AnncName.message`|The message that is broadcasted.|
|`announcements.AnncName.server` (optional)|The server that the message is broadcasted to (can be "ALL" or not included at all).|