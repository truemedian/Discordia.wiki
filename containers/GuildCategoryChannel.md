Represents a channel category in a Discord guild, used to organize individual text or voice channels in that guild.

#### Methods
> [createTextChannel](#createtextchannel-name-)  
> [createVoiceChannel](#createvoicechannel-name-)  

#### Properties
> [textChannels](#textchannels)  
> [voiceChannels](#voicechannels)  

# Methods
## :createTextChannel( **name** )
> Creates a new GuildTextChannel with this category as it's parent. `Guild:createTextChannel(name)`
> 
> | Name | Type   |
> |------|--------|
> | name | string |
> 
> **Returns: GuildTextChannel**

## :createVoiceChannel( **name** )
> Creates a new GuildVoiceChannel with this category as it's parent. Similar to `Guild:createVoiceChannel(name)`
> 
> | Name | Type   |
> |------|--------|
> | name | string |
> 
> **Returns: GuildVoiceChannel**

# Properties
## .textChannels
> Returns all textChannels in the Category
> 
> **Type: FilteredIterable**

## .voiceChannels
> Returns all voiceChannels in the Category
> 
> **Type: FilteredIterable**

