Represents a single moment in time and provides utilities for converting to and from different date and time formats. Although microsecond precision is available, most formats are implemented with only second precision.

#### Static Methods
> [parseISO](#parseiso-str-)  
> [parseHeader](#parseheader-str-)  
> [parseSnowflake](#parsesnowflake-str-)  
> [parseTable](#parsetable-str-)  
> [parseTableUTC](#parsetableutc-str-)  
> [fromISO](#fromiso-str-)  
> [fromHeader](#fromheader-str-)  
> [fromSnowflake](#fromsnowflake-str-)  
> [fromTable](#fromtable-tbl-)  
> [fromTableUTC](#fromtableutc-tbl-)  
> [fromSeconds](#fromseconds-t-)  
> [fromMilliseconds](#frommilliseconds-t-)  
> [fromMicroseconds](#frommicroseconds-t-)  

#### Methods
> [toString](#tostring--)  
> [toISO](#toiso--sep---tz--)  
> [toSnowflake](#tosnowflake--)  
> [toSnowflake](#tosnowflake--)  
> [toTable](#totable--)  
> [toTableUTC](#totableutc--)  
> [toSeconds](#toseconds--)  
> [toMilliseconds](#tomilliseconds--)  
> [toMicroseconds](#tomicroseconds--)  
> [toParts](#toparts--)  

# Static Methods
## .parseISO( **str** )
> Converts an ISO 8601 string into a Unix time in seconds. For compatibility with Discord's timestamp format, microseconds are also provided as a second return value.
> 
> | Name | Type   |
> |------|--------|
> | str  | string |
> 
> **Returns: number, number**

## .parseHeader( **str** )
> Converts an RFC 2822 string (an HTTP Date header) into a Unix time in seconds.
> 
> | Name | Type   |
> |------|--------|
> | str  | string |
> 
> **Returns: number**

## .parseSnowflake( **str** )
> Converts a Discord/Twitter Snowflake ID into a Unix time in seconds. Additional decimal points may be present, though only the first 3 (milliseconds) should be considered accurate.
> 
> | Name | Type   |
> |------|--------|
> | str  | string |
> 
> **Returns: number**

## .parseTable( **str** )
> Interprets a Lua date table as a local time and converts it to a Unix time in seconds. Equivalent to `os.time(tbl)`.
> 
> | Name | Type   |
> |------|--------|
> | str  | string |
> 
> **Returns: number**

## .parseTableUTC( **str** )
> Interprets a Lua date table as a UTC time and converts it to a Unix time in seconds. Equivalent to `os.time(tbl)` with a correction for UTC.
> 
> | Name | Type   |
> |------|--------|
> | str  | string |
> 
> **Returns: number**

## .fromISO( **str** )
> Constructs a new Date object from an ISO 8601 string. Equivalent to `Date(Date.parseISO(str))`.
> 
> | Name | Type   |
> |------|--------|
> | str  | string |
> 
> **Returns: Date**

## .fromHeader( **str** )
> Constructs a new Date object from an RFC 2822 string. Equivalent to `Date(Date.parseHeader(str))`.
> 
> | Name | Type   |
> |------|--------|
> | str  | string |
> 
> **Returns: Date**

## .fromSnowflake( **str** )
> Constructs a new Date object from a Discord/Twitter Snowflake ID. Equivalent to `Date(Date.parseSnowflake(id))`.
> 
> | Name | Type   |
> |------|--------|
> | str  | string |
> 
> **Returns: Date**

## .fromTable( **tbl** )
> Constructs a new Date object from a Lua date table interpreted as a local time. Equivalent to `Date(Date.parseTable(tbl))`.
> 
> | Name | Type  |
> |------|-------|
> | tbl  | table |
> 
> **Returns: Date**

## .fromTableUTC( **tbl** )
> Constructs a new Date object from a Lua date table interpreted as a UTC time. Equivalent to `Date(Date.parseTableUTC(tbl))`.
> 
> | Name | Type  |
> |------|-------|
> | tbl  | table |
> 
> **Returns: Date**

## .fromSeconds( **t** )
> Constructs a new Date object from a Unix time in seconds.
> 
> | Name | Type   |
> |------|--------|
> | t    | number |
> 
> **Returns: Date**

## .fromMilliseconds( **t** )
> Constructs a new Date object from a Unix time in milliseconds.
> 
> | Name | Type   |
> |------|--------|
> | t    | number |
> 
> **Returns: Date**

## .fromMicroseconds( **t** )
> Constructs a new Date object from a Unix time in microseconds.
> 
> | Name | Type   |
> |------|--------|
> | t    | number |
> 
> **Returns: Date**

# Methods
## :toString(  )
> Returns a string from this Date object in human-readable form.
> 
> **Returns: string**

## :toISO( [ **sep** ], [ **tz** ] )
> Returns an ISO 8601 string that represents the stored date and time. If `sep` and `tz` are both provided, then they are used as a custom separator and timezone; otherwise, `T` is used for the separator and `+00:00` is used for the timezone, plus microseconds if available.
> 
> | Name | Type   | Optional | Optional |
> |------|--------|:--------:|----------|
> | sep  | string | **x**    |          |
> | tz   | string | **x**    |          |
> 
> **Returns: string**

## :toSnowflake(  )
> Returns an RFC 2822 string that represents the stored date and time.
> 
> **Returns: string**

## :toSnowflake(  )
> Returns a synthetic Discord Snowflake ID based on the stored date and time. Note that `Date.fromSnowflake(id):toSnowflake()` will most likely not return the original Snowflake.
> 
> **Returns: string**

## :toTable(  )
> Returns a Lua date table that represents the stored date and time as a local time. Equivalent to `os.date('*t', s)` where `s` is the Unix time in seconds.
> 
> **Returns: table**

## :toTableUTC(  )
> Returns a Lua date table that represents the stored date and time as a UTC time. Equivalent to `os.date('!*t', s)` where `s` is the Unix time in seconds.
> 
> **Returns: table**

## :toSeconds(  )
> Returns a Unix time in seconds that represents the stored date and time.
> 
> **Returns: number**

## :toMilliseconds(  )
> Returns a Unix time in milliseconds that represents the stored date and time.
> 
> **Returns: number**

## :toMicroseconds(  )
> Returns a Unix time in microseconds that represents the stored date and time.
> 
> **Returns: number**

## :toParts(  )
> Returns the seconds and microseconds that are stored in the date object.
> 
> **Returns: number, number**

