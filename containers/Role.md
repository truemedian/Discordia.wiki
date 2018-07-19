**Inherits [[Snowflake]]**

Represents a Discord guild role, which is used to assign priority, permissions, and a color to guild members.

#### Methods
> [delete](#delete--)  
> [moveDown](#movedown-n-)  
> [moveUp](#moveup-n-)  
> [setName](#setname-name-)  
> [setColor](#setcolor-color-)  
> [setPermissions](#setpermissions-permissions-)  
> [hoist](#hoist--)  
> [unhoist](#unhoist--)  
> [enableMentioning](#enablementioning--)  
> [disableMentioning](#disablementioning--)  
> [enablePermissions](#enablepermissions--)  
> [disablePermissions](#disablepermissions--)  
> [enableAllPermissions](#enableallpermissions--)  
> [disableAllPermissions](#disableallpermissions--)  
> [getColor](#getcolor--)  
> [getPermissions](#getpermissions--)  

#### Properties
> [hoisted](#hoisted)  
> [mentionable](#mentionable)  
> [managed](#managed)  
> [name](#name)  
> [position](#position)  
> [color](#color)  
> [permissions](#permissions)  
> [mentionString](#mentionstring)  
> [guild](#guild)  
> [members](#members)  
> [emojis](#emojis)  
> 
> **Inherited from [[Snowflake]]**  
> [id](#id)  
> [createdAt](#createdat)  
> [timestamp](#timestamp)  
> 
> **Inherited from [[Container]]**  
> [client](#client)  
> [parent](#parent)  

# Methods
## :delete(  )
> Permanently deletes the role. This cannot be undone!
> 
> **Returns: boolean**

## :moveDown( **n** )
> Moves a role down its list. The parameter `n` indicates how many spaces the role should be moved, clamped to the lowest position, with a default of 1 if it is omitted. This will also normalize the positions of all roles. Note that the default everyone role cannot be moved.
> 
> | Name | Type   |
> |------|--------|
> | n    | number |
> 
> **Returns: boolean**

## :moveUp( **n** )
> Moves a role up its list. The parameter `n` indicates how many spaces the role should be moved, clamped to the highest position, with a default of 1 if it is omitted. This will also normalize the positions of all roles. Note that the default everyone role cannot be moved.
> 
> | Name | Type   |
> |------|--------|
> | n    | number |
> 
> **Returns: boolean**

## :setName( **name** )
> Sets the role's name. The name must be between 1 and 100 characters in length.
> 
> | Name | Type   |
> |------|--------|
> | name | string |
> 
> **Returns: boolean**

## :setColor( **color** )
> Sets the role's display color.
> 
> | Name  | Type             |
> |-------|------------------|
> | color | Color Resolvable |
> 
> **Returns: boolean**

## :setPermissions( **permissions** )
> Sets the permissions that this role explicitly allows.
> 
> | Name        | Type                   |
> |-------------|------------------------|
> | permissions | Permissions Resolvable |
> 
> **Returns: boolean**

## :hoist(  )
> Causes members with this role to display above unhoisted roles in the member list.
> 
> **Returns: boolean**

## :unhoist(  )
> Causes member with this role to display amongst other unhoisted members.
> 
> **Returns: boolean**

## :enableMentioning(  )
> Allows anyone to mention this role in text messages.
> 
> **Returns: boolean**

## :disableMentioning(  )
> Disallows anyone to mention this role in text messages.
> 
> **Returns: boolean**

## :enablePermissions( **...** )
> Enables individual permissions for this role. This does not necessarily fully allow the permissions.
> 
> | Name | Type                    |
> |------|-------------------------|
> | ...  | Permissions Resolvables |
> 
> **Returns: boolean**

## :disablePermissions( **...** )
> Disables individual permissions for this role. This does not necessarily fully disallow the permissions.
> 
> | Name | Type                    |
> |------|-------------------------|
> | ...  | Permissions Resolvables |
> 
> **Returns: boolean**

## :enableAllPermissions(  )
> Enables all permissions for this role. This does not necessarily fully allow the permissions.
> 
> **Returns: boolean**

## :disableAllPermissions(  )
> Disables all permissions for this role. This does not necessarily fully disallow the permissions.
> 
> **Returns: boolean**

## :getColor(  )
> Returns a color object that represents the role's display color.
> 
> **Returns: Color**

## :getPermissions(  )
> Returns a permissions object that represents the permissions that this role has enabled.
> 
> **Returns: Permissions**

# Properties
## .hoisted
> Whether members with this role should be shown separated from other members
in the guild member list.
> 
> **Type: boolean**

## .mentionable
> Whether this role can be mentioned in a text channel message.
> 
> **Type: boolean**

## .managed
> Whether this role is managed by some integration or bot inclusion.
> 
> **Type: boolean**

## .name
> The name of the role. This should be between 1 and 100 characters in length.
> 
> **Type: string**

## .position
> The position of the role, where 0 is the lowest.
> 
> **Type: number**

## .color
> Represents the display color of the role as a decimal value.
> 
> **Type: number**

## .permissions
> Represents the total permissions of the role as a decimal value.
> 
> **Type: number**

## .mentionString
> A string that, when included in a message content, may resolve as a role
notification in the official Discord client.
> 
> **Type: string**

## .guild
> The guild in which this role exists.
> 
> **Type: Guild**

## .members
> A filtered iterable of guild members that have this role. If you want to check
whether a specific member has this role, it would be better to get the member
object elsewhere and use `Member:hasRole` rather than check whether the member
exists here.
> 
> **Type: FilteredIterable**

## .emojis
> An iterable of all emojis this Role has access to and can use.
> 
> **Type: type**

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

