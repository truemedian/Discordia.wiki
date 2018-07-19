Represents a text channel in a Discord guild, where guild members and webhooks can send and receive messages.

#### Methods
> [createWebhook](#createwebhook-name-)  
> [getWebhooks](#getwebhooks--)  
> [bulkDelete](#bulkdelete-messages-)  
> [setTopic](#settopic-topic-)  
> [enableNSFW](#enablensfw--)  
> [disableNSFW](#disablensfw--)  

#### Properties
> [topic](#topic)  
> [nsfw](#nsfw)  
> [members](#members)  

# Methods
## :createWebhook( **name** )
> Creates a webhook for this channel. The name must be between 2 and 32 characters in length.
> 
> | Name | Type   |
> |------|--------|
> | name | string |
> 
> **Returns: Webhook**

## :getWebhooks(  )
> Returns a newly constructed cache of all webhook objects for the channel. The cache and its objects are not automatically updated via gateway events. You must call this method again to get the updated objects.
> 
> **Returns: Cache**

## :bulkDelete( **messages** )
> Bulk deletes multiple messages, from 2 to 100, from the channel.
> 
> | Name     | Type                   |
> |----------|------------------------|
> | messages | Message ID Resolvables |
> 
> **Returns: boolean**

## :setTopic( **topic** )
> Sets the channel's topic. This must be between 1 and 1024 characters. Pass `nil` to remove the topic.
> 
> | Name  | Type   |
> |-------|--------|
> | topic | string |
> 
> **Returns: boolean**

## :enableNSFW(  )
> Enables the NSFW setting for the channel. NSFW channels are hidden from users until the user explicitly requests to view them.
> 
> **Returns: boolean**

## :disableNSFW(  )
> Disables the NSFW setting for the channel. NSFW channels are hidden from users until the user explicitly requests to view them.
> 
> **Returns: boolean**

# Properties
## .topic
> The channel's topic. This should be between 1 and 1024 characters.
> 
> **Type: string|nil**

## .nsfw
> Whether this channel is marked as NSFW (not safe for work).
> 
> **Type: boolean**

## .members
> A filtered iterable of guild members that have permission to read this channel.
If you want to check whether a specific member has permission to read this
channel, it would be better to get the member object elsewhere and use
`Member:hasPermission` rather than check whether the member exists here.
> 
> **Type: FilteredIterable**

