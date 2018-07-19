Abstract base class that defines the base methods and/or properties for all Discord guild channels.

#### Methods
> [setName](#setname-name-)  
> [setCategory](#setcategory-id-)  
> [moveUp](#moveup-n-)  
> [moveDown](#movedown-n-)  
> [createInvite](#createinvite-payload-)  
> [getInvites](#getinvites--)  
> [getPermissionOverwriteFor](#getpermissionoverwritefor-obj-)  
> [delete](#delete--)  

#### Properties
> [permissionOverwrites](#permissionoverwrites)  
> [name](#name)  
> [position](#position)  
> [guild](#guild)  
> [category](#category)  

# Methods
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

