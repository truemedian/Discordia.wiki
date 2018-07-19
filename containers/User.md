**Inherits [[Snowflake]]**

Represents a single user of Discord, either a human or a bot, outside of any specific guild's context.

#### Methods
> [getAvatarURL](#getavatarurl--size---ext--)  
> [getDefaultAvatarURL](#getdefaultavatarurl--size--)  
> [getPrivateChannel](#getprivatechannel--)  
> [send](#send-content-)  
> [sendf](#sendf-content-)  

#### Properties
> [bot](#bot)  
> [name](#name)  
> [username](#username)  
> [discriminator](#discriminator)  
> [tag](#tag)  
> [avatar](#avatar)  
> [defaultAvatar](#defaultavatar)  
> [avatarURL](#avatarurl)  
> [defaultAvatarURL](#defaultavatarurl)  
> [mentionString](#mentionstring)  
> [mutualGuilds](#mutualguilds)  
> 
> **Inherited from [[Container]]**  
> [client](#client)  
> [parent](#parent)  
> 
> **Inherited from [[Snowflake]]**  
> [id](#id)  
> [createdAt](#createdat)  
> [timestamp](#timestamp)  

# Methods
## :getAvatarURL( [ **size** ], [ **ext** ] )
> Returns a URL that can be used to view the user's full avatar. If provided, the size must be a power of 2 while the extension must be a valid image format. If the user does not have a custom avatar, the default URL is returned.
> 
> | Name | Type   | Optional | Optional |
> |------|--------|:--------:|----------|
> | size | number | **x**    |          |
> | ext  | string | **x**    |          |
> 
> **Returns: string**

## :getDefaultAvatarURL( [ **size** ] )
> Returns a URL that can be used to view the user's default avatar.
> 
> | Name | Type   | Optional |
> |------|--------|:--------:|
> | size | number | **x**    |
> 
> **Returns: string**

## :getPrivateChannel(  )
> Returns a private channel that can be used to communicate with the user. If the channel is not cached an HTTP request is made to open one.
> 
> **Returns: PrivateChannel**

## :send( **content** )
> Equivalent to `User:getPrivateChannel():send(content)`
> 
> | Name    | Type         |
> |---------|--------------|
> | content | string|table |
> 
> **Returns: Message**

## :sendf( **content** )
> Equivalent to `User:getPrivateChannel():sendf(content)`
> 
> | Name    | Type   |
> |---------|--------|
> | content | string |
> 
> **Returns: Message**

# Properties
## .bot
> Whether this user is a bot.
> 
> **Type: boolean**

## .name
> Equivalent to `User.username`.
> 
> **Type: string**

## .username
> The name of the user. This should be between 2 and 32 characters in length.
> 
> **Type: string**

## .discriminator
> The discriminator of the user. This is a 4-digit string that is used to
discriminate the user from other users with the same username.
> 
> **Type: number**

## .tag
> The user's username and discriminator concatenated by an `#`.
> 
> **Type: string**

## .avatar
> The hash for the user's custom avatar, if one is set.
> 
> **Type: string|nil**

## .defaultAvatar
> The user's default avatar. See the `defaultAvatar` enumeration for a
human-readable representation.
> 
> **Type: number**

## .avatarURL
> Equivalent to the result of calling `User:getAvatarURL()`.
> 
> **Type: string**

## .defaultAvatarURL
> Equivalent to the result of calling `User:getDefaultAvatarURL()`.
> 
> **Type: string**

## .mentionString
> A string that, when included in a message content, may resolve as user
notification in the official Discord client.
> 
> **Type: string**

## .mutualGuilds
> A iterable cache of all guilds where this user shares a membership with the
current user. The guild must be cached on the current client and the user's
member object must be cached in that guild in order for it to appear here.
> 
> **Type: FilteredIterable**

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

