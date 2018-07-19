Represents a Discord group channel. Essentially a private channel that may have more than one and up to ten recipients. This class should only be relevant to user-accounts; bots cannot normally join group channels.

#### Methods
> [setName](#setname-name-)  
> [setIcon](#seticon-icon-)  
> [addRecipient](#addrecipient-id-)  
> [removeRecipient](#removerecipient-id-)  
> [leave](#leave--)  

#### Properties
> [recipients](#recipients)  
> [name](#name)  
> [ownerId](#ownerid)  
> [owner](#owner)  
> [icon](#icon)  
> [iconURL](#iconurl)  

# Methods
## :setName( **name** )
> Sets the channel's name. This must be between 1 and 100 characters in length.
> 
> | Name | Type   |
> |------|--------|
> | name | string |
> 
> **Returns: boolean**

## :setIcon( **icon** )
> Sets the channel's icon. To remove the icon, pass `nil`.
> 
> | Name | Type              |
> |------|-------------------|
> | icon | Base64 Resolvable |
> 
> **Returns: boolean**

## :addRecipient( **id** )
> Adds a user to the channel.
> 
> | Name | Type               |
> |------|--------------------|
> | id   | User ID Resolvable |
> 
> **Returns: boolean**

## :removeRecipient( **id** )
> Removes a user from the channel.
> 
> | Name | Type               |
> |------|--------------------|
> | id   | User ID Resolvable |
> 
> **Returns: boolean**

## :leave(  )
> Removes the client's user from the channel. If no users remain, the channel is destroyed.
> 
> **Returns: boolean**

# Properties
## .recipients
> A secondary cache of users that are present in the channel.
> 
> **Type: SecondaryCache**

## .name
> The name of the channel.
> 
> **Type: string**

## .ownerId
> The Snowflake ID of the user that owns (created) the channel.
> 
> **Type: string**

## .owner
> Equivalent to `GroupChannel.recipients:get(GroupChannel.ownerId)`.
> 
> **Type: User|nil**

## .icon
> The hash for the channel's custom icon, if one is set.
> 
> **Type: string|nil**

## .iconURL
> The URL that can be used to view the channel's icon, if one is set.
> 
> **Type: string|nil**

