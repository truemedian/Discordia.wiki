Represents a voice channel in a Discord guild, where guild members can connect and communicate via voice chat.

#### Methods
> [setBitrate](#setbitrate-bitrate-)  
> [setUserLimit](#setuserlimit-userlimit-)  
> [join](#join--)  

#### Properties
> [bitrate](#bitrate)  
> [userLimit](#userlimit)  
> [connectedMembers](#connectedmembers)  
> [connection](#connection)  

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

