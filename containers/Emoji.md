**Inherits [[Snowflake]]**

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

