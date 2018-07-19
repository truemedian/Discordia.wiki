**Inherits [[GuildChannel]]**

Represents a voice channel in a Discord guild, where guild members can connect and communicate via voice chat.

#### Methods
> [setBitrate](#setbitrate-bitrate-)  
> [setUserLimit](#setuserlimit-userlimit-)  
> [join](#join--)  
> [leave](#leave--)  
> 
> **Inherited from [[GuildChannel]]**  
> [setName](#setname-name-)  
> [setCategory](#setcategory-id-)  
> [moveUp](#moveup-n-)  
> [moveDown](#movedown-n-)  
> [createInvite](#createinvite-payload-)  
> [getInvites](#getinvites--)  
> [getPermissionOverwriteFor](#getpermissionoverwritefor-obj-)  
> [delete](#delete--)  

#### Properties
> [bitrate](#bitrate)  
> [userLimit](#userlimit)  
> [connectedMembers](#connectedmembers)  
> [connection](#connection)  
> 
> **Inherited from [[Container]]**  
> [client](#client)  
> [parent](#parent)  
> 
> **Inherited from [[Snowflake]]**  
> [id](#id)  
> [createdAt](#createdat)  
> [timestamp](#timestamp)  
> 
> **Inherited from [[Channel]]**  
> [type](#type)  
> [mentionString](#mentionstring)  
> 
> **Inherited from [[GuildChannel]]**  
> [permissionOverwrites](#permissionoverwrites)  
> [name](#name)  
> [position](#position)  
> [guild](#guild)  
> [category](#category)  

# Methods
## :setBitrate( **bitrate** )
> Sets the channel's audio bitrate in bits per second (bps). This must be between 8000 and 96000 (or 128000 for partnered servers). If `nil` is passed, the default is set, which is 64000.
> 
> | Name    | Type   |
> |---------|--------|
> | bitrate | number |
> 
> **Returns: boolean**

## :setUserLimit( **user_limit** )
> Sets the channel's user limit. This must be between 0 and 99 (where 0 is unlimited). If `nil` is passed, the default is set, which is 0.
> 
> | Name       | Type   |
> |------------|--------|
> | user_limit | number |
> 
> **Returns: boolean**

## :join(  )
> Join this channel and form a connection to the Voice Gateway.
> 
> **Returns: VoiceConnection**

## :leave(  )
> Leave this channel if there is an existing voice connection to it. Equivalent to GuildVoiceChannel.connection:close()
> 
> **Returns: **

### **Inherited from [[GuildChannel]]**  

## :setName( **name** )
> Sets the channel's name. This must be between 2 and 100 characters in length.
> 
> | Name | Type   |
> |------|--------|
> | name | string |
> 
> **Returns: boolean**

## :setCategory( **id** )
> Sets the channel's parent category.
> 
> | Name | Type                  |
> |------|-----------------------|
> | id   | Channel ID Resolvable |
> 
> **Returns: boolean**

## :moveUp( **n** )
> Moves a channel up its list. The parameter `n` indicates how many spaces the channel should be moved, clamped to the highest position, with a default of 1 if it is omitted. This will also normalize the positions of all channels.
> 
> | Name | Type   |
> |------|--------|
> | n    | number |
> 
> **Returns: boolean**

## :moveDown( **n** )
> Moves a channel down its list. The parameter `n` indicates how many spaces the channel should be moved, clamped to the lowest position, with a default of 1 if it is omitted. This will also normalize the positions of all channels.
> 
> | Name | Type   |
> |------|--------|
> | n    | number |
> 
> **Returns: boolean**

## :createInvite( **payload** )
> Creates an invite to the channel. Optional payload fields are: - max_age:number time in seconds until expiration, default = 86400 (24 hours) - max_uses:number total number of uses allowed, default = 0 (unlimited) - temporary:boolean whether the invite grants temporary membership, default = false - unique:boolean whether a unique code should be guaranteed, default = false
> 
> | Name    | Type  |
> |---------|-------|
> | payload | table |
> 
> **Returns: Invite**

## :getInvites(  )
> Returns a newly constructed cache of all invite objects for the channel. The cache and its objects are not automatically updated via gateway events. You must call this method again to get the updated objects.
> 
> **Returns: Cache**

## :getPermissionOverwriteFor( **obj** )
> Returns a permission overwrite object corresponding to the provided member or role object. If a cached overwrite is not found, an empty overwrite with zero-permissions is returned instead. Therefore, this can be used to create a new overwrite when one does not exist. Note that the member or role must exist in the same guild as the channel does.
> 
> | Name | Type        |
> |------|-------------|
> | obj  | Role|Member |
> 
> **Returns: PermissionOverwrite**

## :delete(  )
> Permanently deletes the channel. This cannot be undone!
> 
> **Returns: boolean**

# Properties
## .bitrate
> The channel's bitrate in bits per second (bps). This should be between 8000 and
96000 (or 128000 for partnered servers).
> 
> **Type: number**

## .userLimit
> The amount of users allowed to be in this channel. Users with `moveMembers` permission ignore this limit.
> 
> **Type: number**

## .connectedMembers
> The channel's user limit. This should between 0 and 99 (where 0 is unlimited).
> 
> **Type: TableIterable**

## .connection
> The VoiceConnection for this channel if one exists.
> 
> **Type: VoiceConnection|nil**

### **Inherited from [[Container]]**  

## .client
> A shortcut to the client object to which this container is visible.
> 
> **Type: Client**

## .parent
> The parent object of to which this container is a child. For example, the parent
of a role is the guild in which the role exists.
> 
> **Type: Container|Client**

### **Inherited from [[Snowflake]]**  

## .id
> The Snowflake ID that can be used to identify the object. This is guaranteed to
be unique except in cases where an object shares the ID of its parent.
> 
> **Type: string**

## .createdAt
> The Unix time in seconds at which this object was created by Discord. Additional
decimal points may be present, though only the first 3 (milliseconds) should be
considered accurate.
> 
> **Type: number**

## .timestamp
> The date and time at which this object was created by Discord, represented as
an ISO 8601 string plus microseconds when available.

Equivalent to `Date.fromSnowflake(Snowflake.id):toISO()`.
> 
> **Type: string**

### **Inherited from [[Channel]]**  

## .type
> The channel type. See the `channelType` enumeration for a human-readable
representation.
> 
> **Type: number**

## .mentionString
> A string that, when included in a message content, may resolve as a link to
a channel in the official Discord client.
> 
> **Type: string**

### **Inherited from [[GuildChannel]]**  

## .permissionOverwrites
> An iterable cache of all overwrites that exist in this channel. To access an
overwrite that may exist, but is not cached, use `GuildChannel:getPermissionOverwriteFor`.
> 
> **Type: Cache**

## .name
> The name of the channel. This should be between 2 and 100 characters in length.
> 
> **Type: string**

## .position
> The position of the channel, where 0 is the highest.
> 
> **Type: number**

## .guild
> The guild in which this channel exists.
> 
> **Type: Guild**

## .category
> The parent channel category that may contain this channel.
> 
> **Type: GuildCategoryChannel|nil**

