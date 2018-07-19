**Inherits [[UserPresence]]**

Represents a relationship between the current user and another Discord user. This is generally either a friend or a blocked user. This class should only be relevant to user-accounts; bots cannot normally have relationships.

#### Properties
> [name](#name)  
> [type](#type)  
> 
> **Inherited from [[Container]]**  
> [client](#client)  
> [parent](#parent)  
> 
> **Inherited from [[UserPresence]]**  
> [status](#status)  
> [user](#user)  
> [activity](#activity)  

# Properties
## .name
> Equivalent to `Relationship.user.username`.
> 
> **Type: string**

## .type
> The relationship type. See the `relationshipType` enumeration for a
human-readable representation.
> 
> **Type: number**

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

### **Inherited from [[UserPresence]]**  

## .status
> The user's online status (online, dnd, idle, offline).
> 
> **Type: string**

## .user
> The user that this presence represents.
> 
> **Type: User**

## .activity
> The Activity that this presence represents.
> 
> **Type: Activity**

