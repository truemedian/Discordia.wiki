Mutual exclusion class used to control Lua coroutine execution order.

#### Methods
> [lock](#lock--prepend--)  
> [unlock](#unlock--)  
> [unlockAfter](#unlockafter-delay-)  

# Methods
## :lock( [ **prepend** ] )
> If the mutex is not active (if a coroutine is not queued), this will activate the mutex; otherwise, this will yield and queue the current coroutine.
> 
> | Name    | Type    | Optional |
> |---------|---------|:--------:|
> | prepend | boolean | **x**    |
> 
> **Returns: nil**

## :unlock(  )
> If the mutex is active (if a coroutine is queued), this will dequeue and resume the next available coroutine; otherwise, this will deactivate the mutex.
> 
> **Returns: nil**

## :unlockAfter( **delay** )
> Asynchronously unlocks the mutex after a specified time in milliseconds. The relevant `uv_timer` object is returned.
> 
> | Name  | Type   |
> |-------|--------|
> | delay | number |
> 
> **Returns: uv_timer**

