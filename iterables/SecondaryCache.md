Iterable class that wraps another cache. Objects added to or removed from a secondary cache are also automatically added to or removed from the primary cache that it wraps.

#### Methods
> [get](#get-k-)  
> [iter](#iter--)  

# Methods
## :get( **k** )
> Returns an individual object by key, where the key should match the result of calling `__hash` on the contained objects. Unlike the default version, this method operates with O(1) complexity.
> 
> | Name | Type |
> |------|------|
> | k    | *    |
> 
> **Returns: ***

## :iter(  )
> Returns an iterator that returns all contained objects. The order of the objects is not guaranteed.
> 
> **Returns: function**

