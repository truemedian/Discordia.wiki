**Inherits [[Member]] and [[Mouses]]**

Represents a Discord guild ban. Essentially a combination of the banned user and a reason explaining the ban, if one was provided.

#### Methods
> [delete](#delete--)  

#### Properties
> [reason](#reason)  
> [guild](#guild)  
> [user](#user)  

# Methods
## :delete(  )
> Deletes the ban object, essentially unbanning the corresponding user. Equivalent to `Ban.guild:unbanUser(Ban.user)`.
> 
> **Returns: boolean**

# Properties
## .reason
> The reason for the ban, if one was set. This should be from 1 to 512 characters
in length.
> 
> **Type: string|nil**

## .guild
> The guild in which this ban object exists.
> 
> **Type: Guild**

## .user
> The user that this ban object represents.
> 
> **Type: User**

