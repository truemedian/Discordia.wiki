Represents a custom emoji object usable in message content and reactions. Standard unicode emojis do not have a class; they are just strings.

#### Methods
> [setName](#setname-name-)  
> [setRoles](#setroles-roles-)  
> [delete](#delete--)  
> [hasRole](#hasrole-id-)  

#### Properties
> [name](#name)  
> [guild](#guild)  
> [mentionString](#mentionstring)  
> [url](#url)  
> [managed](#managed)  
> [requireColons](#requirecolons)  
> [hash](#hash)  
> [animated](#animated)  
> [roles](#roles)  

# Methods
## :setName( **name** )
> Sets the emoji's name. The name must be between 2 and 32 characters in length.
> 
> | Name | Type   |
> |------|--------|
> | name | string |
> 
> **Returns: boolean**

## :setRoles( **roles** )
> Sets the roles that can use the emoji.
> 
> | Name  | Type                |
> |-------|---------------------|
> | roles | Role ID Resolvables |
> 
> **Returns: boolean**

## :delete(  )
> Permanently deletes the emoji. This cannot be undone!
> 
> **Returns: boolean**

## :hasRole( **id** )
> Returns whether or not the provided role is allowed to use the emoji.
> 
> | Name | Type               |
> |------|--------------------|
> | id   | Role ID Resolvable |
> 
> **Returns: boolean**

# Properties
## .name
> The name of the emoji.
> 
> **Type: string**

## .guild
> The guild in which the emoji exists.
> 
> **Type: Guild**

## .mentionString
> A string that, when included in a message content, may resolve as an emoji image
in the official Discord client.
> 
> **Type: string**

## .url
> The URL that can be used to view a full version of the emoji.
> 
> **Type: string**

## .managed
> Whether this emoji is managed by an integration such as Twitch or YouTube.
> 
> **Type: boolean**

## .requireColons
> Whether this emoji requires colons to be used in the official Discord client.
> 
> **Type: boolean**

## .hash
> An iterable array of roles that may be required to use this emoji, generally
related to integration-managed emojis. Object order is not guaranteed.
> 
> **Type: string**

## .animated
> Whether this emoji is animated. (a .gif)
> 
> **Type: boolean**

## .roles
> An iterable of roles that have access to the emoji.
> 
> **Type: ArrayIterable**

