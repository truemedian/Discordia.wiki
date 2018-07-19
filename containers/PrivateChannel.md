Represents a private Discord text channel used to track correspondences between the current user and one other recipient.

#### Methods
> [close](#close--)  

#### Properties
> [name](#name)  
> [recipient](#recipient)  

# Methods
## :close(  )
> Closes the channel. This does not delete the channel. To re-open the channel, use `User:getPrivateChannel`.
> 
> **Returns: boolean**

# Properties
## .name
> Equivalent to `PrivateChannel.recipient.username`.
> 
> **Type: string**

## .recipient
> The recipient of this channel's messages, other than the current user.
> 
> **Type: User**

