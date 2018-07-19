Represents an entry made into a guild's audit log.

#### Methods
> [getBeforeAfter](#getbeforeafter--)  
> [getTarget](#gettarget--)  
> [getUser](#getuser--)  
> [getMember](#getmember--)  

#### Properties
> [changes](#changes)  
> [options](#options)  
> [actionType](#actiontype)  
> [targetId](#targetid)  
> [reason](#reason)  
> [guild](#guild)  

# Methods
## :getBeforeAfter(  )
> Returns two table's of the target's properties before the change, and after the change.
> 
> **Returns: table, table**

## :getTarget(  )
> Gets the target object of the affected entity. The returned object can be:  - [[Guild]]  - [[GuildChannel]]  - [[User]]  - [[Member]]  - [[Role]]  - [[Webhook]]  - [[Emoji]]  - nil
> 
> **Returns: ***

## :getUser(  )
> Gets the user who performed the changes.
> 
> **Returns: User**

## :getMember(  )
> Gets the member object of the user who performed the changes.
> 
> **Returns: Member**

# Properties
## .changes
> A table of audit log change objects. The key represents the property of the changed target and the value contains a table of `new` and possibly `old`, representing the property's new and old value.
> 
> **Type: table|nil**

## .options
> A table of optional audit log information.
> 
> **Type: table|nil**

## .actionType
> The action type. Use the `actionType `enumeration for a human-readable representation.
> 
> **Type: number**

## .targetId
> The Snowflake ID of the affected entity. Will be `nil` for certain targets.
> 
> **Type: string|nil**

## .reason
> The reason provided by the user for the change.
> 
> **Type: string|nil**

## .guild
> The guild in which this audit log entry was found.
> 
> **Type: Guild**

