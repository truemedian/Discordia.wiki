Discordia uses an event emitter class to broadcast various named events, most of which originate from Discord's gateway via WebSocket payloads. This is a list of all Discordia client events and their arguments.

## Event Emitters

The [[Client]] class extends the [[Emitter]] class. This makes it acceptable to subscribe callbacks or listeners to client events. The callbacks are fired when the events are emitted. All of the events listed here are called by the Discordia library and should not be manually emitted by the user.

For example, a listener can be subscribed to the `messageCreate` event:

```lua
local client = discordia.Client()

client:on('messageCreate', function(message)
	print(message.author.username, message.content)
end)
```

This event would print the message's author's name and the message content every time Discordia receives an event for a message creation from Discord.

#### Index
> #### Discord
> [ready](#ready)  
> [shardReady](#shardready)  
> [shardResumed](#shardresumed)  
> [channelCreate](#channelcreate)  
> [channelUpdate](#channelupdate)  
> [channelDelete](#channeldelete)  
> [recipientAdd](#recipientadd)  
> [recipientRemove](#recipientremove)  
> [guildAvailable](#guildavailable)  
> [guildCreate](#guildcreate)  
> [guildUpdate](#guildupdate)  
> [guildUnavailable](#guildunavailable)  
> [guildDelete](#guilddelete)  
> [userBan](#userban)  
> [userUnban](#userunban)  
> [emojisUpdate](#emojisupdate)  
> [memberJoin](#memberjoin)  
> [memberLeave](#memberleave)  
> [memberUpdate](#memberupdate)  
> [roleCreate](#rolecreate)  
> [roleUpdate](#roleupdate)  
> [roleDelete](#roledelete)  
> [messageCreate](#messagecreate)  
> [messageUpdate](#messageupdate)  
> [messageUpdateUncached](#messageupdateuncached)  
> [messageDelete](#messagedelete)  
> [messageDeleteUncached](#messagedeleteuncached)  
> [reactionAdd](#reactionadd)  
> [reactionAddUncached](#reactionadduncached)  
> [reactionRemove](#reactionremove)  
> [reactionRemoveUncached](#reactionremoveuncached)  
> [pinsUpdate](#pinsupdate)  
> [presenceUpdate](#presenceupdate)  
> [relationshipUpdate](#relationshipupdate)  
> [relationshipAdd](#relationshipadd)  
> [relationshipRemove](#relationshipremove)  
> [typingStart](#typingstart)  
> [userUpdate](#userupdate)  
> [voiceConnect](#voiceconnect)  
> [voiceDisconnect](#voicedisconnect)  
> [voiceUpdate](#voiceupdate)  
> [voiceChannelJoin](#voicechanneljoin)  
> [voiceChannelLeave](#voicechannelleave)  
> [webhooksUpdate](#webhooksupdate)  
> 
> #### Logging
> [debug](#debug)  
> [info](#info)  
> [warning](#warning)  
> [error](#error)  
> 
> #### Other
> [heartbeat](#heartbeat)  
> [raw](#raw)  

## Discord Events

### ready
> Emitted after all shards and guilds are fully loaded.

### shardReady
> Emitted after a shard successfully connects to a Discord gateway and loads all corresponding guilds.
> 
> | Name    | Type   | Description     |
> | ------- | ------ | --------------- |
> | shardId | number | ID of the shard |

### shardResumed
> Emitted after the client successfully resumes a severed gateway connection.
> 
> | Name    | Type   | Description     |
> | ------- | ------ | --------------- |
> | shardId | number | ID of the shard |

### channelCreate
> Emitted when a guild channel is created, when a private channel is opened, or when a group channel is joined.
> 
> | Name    | Type        | Description         |
> | ------- | ----------- | ------------------- |
> | channel | [[Channel]] | the deleted channel |

### channelUpdate
> Emitted when a channel property is updated, such as its name, topic, bitrate, etc.
> 
> | Name    | Type        | Description         |
> | ------- | ----------- | ------------------- |
> | channel | [[Channel]] | the deleted channel |

### channelDelete
> Emitted when a guild channel is deleted, when a private channel is closed, or when a group channel is left.
> 
> | Name    | Type        | Description         |
> | ------- | ----------- | ------------------- |
> | channel | [[Channel]] | the deleted channel |

### recipientAdd
> Emitted when a new recipient is added to a group channel. User-accounts only.
> 
> | Name    | Type             | Description                                   |
> | ------- | ---------------- | --------------------------------------------- |
> | channel | [[GroupChannel]] | the group channel to which the user was added |
> | user    | [[User]]         | the user that was added                       |

### recipientRemove
> Emitted when a new recipient is removed from a group channel. User-accounts only.
> 
> | Name    | Type             | Description                                     |
> | ------- | ---------------- | ----------------------------------------------- |
> | channel | [[GroupChannel]] | the group channel to which the user was removed |
> | user    | [[User]]         | the user that was removed                       |

### guildAvailable
> Emitted when a guild becomes available. This can occur after a server outage or as guild data is streamed in after login.
> 
> | Name  | Type      | Description         |
> | ----- | --------- | ------------------- |
> | guild | [[Guild]] | the available guild |

### guildCreate
> Emitted when a guild is created from the perspective of the current user, usually after the client user joins a new one.
> 
> | Name  | Type      | Description       |
> | ----- | --------- | ----------------- |
> | guild | [[Guild]] | the created guild |

### guildUpdate
> Emitted when a guild property is updated such as its name, region, icon, etc.
> 
> | Name  | Type      | Description       |
> | ----- | --------- | ----------------- |
> | guild | [[Guild]] | the updated guild |

### guildUnavailable
> Emitted when a guild becomes unavailable, potentially due to a server outage.  Unavailable guilds may lack significant data.
> 
> | Name  | Type      | Description           |
> | ----- | --------- | --------------------- |
> | guild | [[Guild]] | the unavailable guild |

### guildDelete
> Emitted when a guild is deleted from the perspective of the current user, usually after the client leaves one.
> 
> | Name  | Type      | Description       |
> | ----- | --------- | ----------------- |
> | guild | [[Guild]] | the deleted guild |

### userBan
> Emitted when a user is banned from a guild.
> 
> | Name  | Type      | Description                              |
> | ----- | --------- | ---------------------------------------- |
> | user  | [[User]]  | the user that was banned                 |
> | guild | [[Guild]] | the guild from which the user was banned |

### userUnban
> Emitted when a user is unbanned from a guild.
> 
> | Name  | Type      | Description                                |
> | ----- | --------- | ------------------------------------------ |
> | user  | [[User]]  | the user that was unbanned                 |
> | guild | [[Guild]] | the guild from which the user was unbanned |

### emojisUpdate
> Emitted when a guild's custom emoji is updated.
> 
> | Name  | Type      | Description                         |
> | ----- | --------- | ----------------------------------- |
> | guild | [[Guild]] | the guild in which the emoji exists |

### memberJoin
> Emitted when a new user joins a guild.
> 
> | Name   | Type       | Description                      |
> | ------ | ---------- | -------------------------------- |
> | member | [[Member]] | the member that joined the guild |

### memberLeave
> Emitted when a user leaves a guild.
> 
> | Name   | Type       | Description                    |
> | ------ | ---------- | ------------------------------ |
> | member | [[Member]] | the member that left the guild |

### memberUpdate
> Emitted when a guild member property is updated, such as its roles or nickname. See [presenceUpdate](#presenceUpdate) for status changes.
> 
> | Name   | Type       | Description                 |
> | ------ | ---------- | --------------------------- |
> | member | [[Member]] | the member that was updated |

### roleCreate
> Emitted when a guild role is created.
> 
> | Name  | Type      | Description               |
> | ----- | --------- | ------------------------- |
> | role  | [[Role]]  | the role that was created |

### roleUpdate
> Emitted when a guild role property is updated, such as its name, color, permissions, etc.
> 
> | Name  | Type      | Description               |
> | ----- | --------- | ------------------------- |
> | role  | [[Role]]  | the role that was updated |

### roleDelete
> Emitted when a guild role is deleted.
> 
> | Name  | Type      | Description               |
> | ----- | --------- | ------------------------- |
> | role  | [[Role]]  | the role that was deleted |

### messageCreate
> Emitted when a text channel message is created.
> 
> | Name    | Type        | Description                  |
> | ------- | ----------- | ---------------------------- |
> | message | [[Message]] | the message that was created |

### messageUpdate
> Emitted when the content of a text channel message is edited.
> 
> | Name    | Type        | Description                  |
> | ------- | ----------- | ---------------------------- |
> | message | [[Message]] | the message that was updated |

### messageUpdateUncached
> Emitted when the content of a text channel message is edited, but the message is not cached by the client.
> 
> | Name      | Type        | Description                                  |
> | --------- | ----------- | -------------------------------------------- |
> | channel   | [[Channel]] | the channel in which the message was created |
> | messageId | string      | the Snowflake ID of the message              |

### messageDelete
> Emitted when a text channel message is deleted. Bulk deletions will fire this for every message that is deleted.
> 
> | Name    | Type        | Description                  |
> | ------- | ----------- | ---------------------------- |
> | message | [[Message]] | the message that was deleted |

### messageDeleteUncached
> Emitted when a text channel message is deleted, but the message is not cached by the client. Bulk deletions will fire this for every message that is deleted, but not cached.
> 
> | Name      | Type        | Description                                  |
> | --------- | ----------- | -------------------------------------------- |
> | channel   | [[Channel]] | the channel in which the message was deleted |
> | messageId | string      | the Snowflake ID of the message              |

### reactionAdd
> Emitted when an emoji reaction is added to message.
> 
> | Name     | Type         | Description                                          |
> | -------- | ------------ | ---------------------------------------------------- |
> | reaction | [[Reaction]] | the reaction object that was added                   |
> | userId   | string       | the Snowflake ID of the user that added the reaction |

### reactionAddUncached
> Emitted when an emoji reaction is added to message, but the message is not cached by the client.
> 
> | Name      | Type        | Description                                                |
> | --------- | ----------- | ---------------------------------------------------------- |
> | channel   | [[Channel]] | the channel in which the reaction was added                |
> | messageId | string      | the Snowflake ID of the reacted message                    |
> | hash      | string      | the hash of the reaction; either an emoji ID or emoji name |
> | userId    | string      | the Snowflake ID of the user that added the reaction       |

### reactionRemove
> Emitted when an emoji reaction is removed from a message.
> 
> | Name     | Type         | Description                                            |
> | -------- | ------------ | ------------------------------------------------------ |
> | reaction | [[Reaction]] | the reaction object that was removed                   |
> | userId   | string       | the Snowflake ID of the user that removed the reaction |

### reactionRemoveUncached
> Emitted when an emoji reaction is removed from a message, but the message is not cached by the client.
> 
> | Name      | Type        | Description                                                |
> | --------- | ----------- | ---------------------------------------------------------- |
> | channel   | [[Channel]] | the channel in which the reaction was removed              |
> | messageId | string      | the Snowflake ID of the reacted message                    |
> | hash      | string      | the hash of the reaction; either an emoji ID or emoji name |
> | userId    | string      | the Snowflake ID of the user that removed the reaction     |

### pinsUpdate
> Emitted when a message is pinned or unpinned in a channel.
> 
> | Name    | Type        | Description                                             |
> | ------- | ----------- | ------------------------------------------------------- |
> | channel | [[Channel]] | the channel in which the message was pinned or unpinned |

### presenceUpdate
> Emitted when a guild member's status or user properties change. See [memberUpdate](#memberUpdate) for role and nickname changes.
> 
> | Name   | Type       | Description                           |
> | ------ | ---------- | ------------------------------------- |
> | member | [[Member]] | the member whose presence has changed |

### relationshipUpdate
> Emitted when a relationship's (friend, blocked user)  status or user properties change. User-accounts only.
> 
> | Name         | Type             | Description                       |
> | ------------ | ---------------- | --------------------------------- |
> | relationship | [[Relationship]] | the relationship that was updated |

### relationshipAdd
> Emitted when a relationship (friend, blocked user) is added. User-accounts only.
> 
> | Name         | Type             | Description                       |
> | ------------ | ---------------- | --------------------------------- |
> | relationship | [[Relationship]] | the relationship that was added   |

### relationshipRemove
> Emitted when a relationship (friend, blocked user) is removed. User-accounts only.
> 
> | Name         | Type             | Description                       |
> | ------------ | ---------------- | --------------------------------- |
> | relationship | [[Relationship]] | the relationship that was removed |

### typingStart
> Emitted when a user starts typing in a text channel.
> 
> | Name      | Type   | Description                                                      |
> | --------- | ------ | ---------------------------------------------------------------- |
> | userId    | string | the Snowflake ID of the user that started typing                 |
> | channelId | string | the Snowflake ID of the channel in which the user started typing |
> | timestamp | string | Unix timestamp in seconds at which the user started typing       |

### userUpdate
> Emitted when the client user updates itself.
> 
> | Name | Type     | Description                                            |
> | ---- | -------- | ------------------------------------------------------ |
> | user | [[User]] | the user that was updated. Equivalent to `client.user` |

### voiceConnect
> Emitted when a guild member connects to voice chat.
> 
> | Name   | Type       | Description               |
> | ------ | ---------- | ------------------------- |
> | member | [[Member]] | the member that connected |

### voiceDisconnect
> Emitted when a guild member disconnects from voice chat.
> 
> | Name   | Type       | Description                  |
> | ------ | ---------- | ---------------------------- |
> | member | [[Member]] | the member that disconnected |
- `member` - the member that connected

### voiceUpdate
> Emitted when a guild member's mute/deaf status changes.
> 
> | Name   | Type       | Description                         |
> | ------ | ---------- | ----------------------------------- |
> | member | [[Member]] | the member that had a status change |

### voiceChannelJoin
> Emitted when a guild member joins a voice channel.
> 
> | Name    | Type                  | Description                 |
> | ------- | --------------------- | --------------------------- |
> | member  | [[Member]]            | the member that joined      |
> | channel | [[GuildVoiceChannel]] | the channel that was joined |

### voiceChannelLeave
> Emitted when a guild member leaves a voice channel.
> 
> | Name    | Type                  | Description               |
> | ------- | --------------------- | ------------------------- |
> | member  | [[Member]]            | the member that left      |
> | channel | [[GuildVoiceChannel]] | the channel that was left |

### webhooksUpdate
> Emitted when a guild's text channel's webhooks have updated.
> 
> | Name    | Type        | Description                              |
> | ------- | ----------- | ---------------------------------------- |
> | channel | [[Channel]] | the channel in which the webhook updated |

## Logging Events

### debug
> Emitted to provide detailed information regarding specific library behavior.
> 
> | Name    | Type   | Description                   |
> | ------- | ------ | ----------------------------- |
> | message | string | The unformatted debug message |

### info
> Emitted to provide helpful information regarding general library behavior.
> 
> | Name    | Type   | Description                  |
> | ------- | ------ | ---------------------------- |
> | message | string | The unformatted info message |

### warning
> Emitted when something went wrong, but your code will probably continue operating normally.
> 
> | Name    | Type   | Description                     |
> | ------- | ------ | ------------------------------- |
> | message | string | The unformatted warning message |

### error
> Emitted when something went wrong and your code may not continue operating normally.
> 
> | Name    | Type   | Description                   |
> | ------- | ------ | ----------------------------- |
> | message | string | The unformatted error message |

## Other Events

### heartbeat
> Emitted when Discord responds with a heartbeat acknowledgement.
> 
> | Name    | Type   | Description                                           |
> | ------- | ------ | ----------------------------------------------------- |
> | shardId | number | the ID of the shard that received the acknowledgement |
> | latency | number | round-trip latency of the heartbeat in milliseconds   |

### raw
> Emitted for every Discord gateway event.
> 
> | Name    | Type   | Description                            |
> | ------- | ------ | -------------------------------------- |
> | payload | string | raw JSON string of the gateway payload |
